# Context Pressure Hallucination + Overflow Recovery Architecture

## TL;DR

> **Quick Summary**: Fix the "model proactively suggests `/handoff` at 29% context" bug by tightening the vague `/handoff` template trigger language, aligning inconsistent context-utilization formulas across three hooks, and adding a classification toast on real 400 context-overflow errors (distinguishes 200K-account overflow from genuine 1M exhaustion) that is PURELY ADDITIVE to existing compaction behavior.
>
> **Deliverables**:
> - `/handoff` template updated — data-driven triggers, explicit "don't auto-suggest below 85%" rule
> - Sisyphus + Junior prompts — anti-hallucination rule that trusts the sidebar
> - Three hooks aligned on one context-utilization formula (`input + cache.read`)
> - Overflow-classification toast on 400 errors — classifies `maxTokens < 500K` (200K-account misrouting) vs `>= 500K` (genuine 1M exhaustion). ADDITIVE ONLY — existing compaction still fires; no retry, no deferral, no cross-repo imports.
> - Tests for each fix
>
> **Estimated Effort**: Medium (5 implementation tasks + 4 final-review tasks)
> **Parallel Execution**: YES — 2 waves
> **Critical Path**: T1 → T5 for the handoff bug; T2 → T3 for the smart-recovery feature

---

## Context

### The bug as observed

Opus 4.7 said "Context is getting very tight. Let me do a `/handoff`" while the sidebar correctly showed **29% of 1M context** used. Two explore agents confirmed:
- **No hook injected "context tight"** — `context-window-monitor` threshold is 70%, `preemptive-compaction` is 78-95%, neither fired
- **Zero `[Context Status]` injections** in the current session's OMO log
- The model was **self-diagnosing** context pressure from conversation length, not real data

### Root cause

`src/features/builtin-commands/templates/handoff.ts:5-8` describes when to use `/handoff`:

```
Use /handoff when:
- The current session context is getting too long and quality is degrading
- You want to start fresh while preserving essential context from this session
- The context window is approaching capacity
```

All three triggers are **vague and model-interpretable**. The model reads "approaching capacity" + "getting too long", sees its own long conversation history with many tool calls, concludes "I should proactively save state." At 29%.

### Secondary bugs found during investigation

1. **Inconsistent formulas** — three hooks compute context utilization slightly differently:
   - `dynamic-truncator.ts:148-151` uses `input + cache.read + output`
   - `context-window-monitor.ts:60` uses `input + cache.read`
   - `preemptive-compaction.ts:125` uses `input + cache.read`
   - Only 2 of 3 match; `dynamic-truncator` is the outlier
2. **No smart overflow recovery** — when a real 400 context-overflow hits (`prompt is too long: 211577 tokens > 200000 maximum`), the recovery hook immediately triggers aggressive truncation at target-ratio 0.5, **losing 50% of context**. It doesn't first check if a 1M-capable account is available to transparently retry.
3. **"200K" persistence in model's memory** — old error messages from the 4/19 session contained `200000 maximum` strings that, if visible to the current model, could reinforce false beliefs about the actual limit. (Lower priority — no evidence this is active now, but worth guarding.)

### What v114 does (authoritative reference)

Claude Code v114 does NOT have a `/handoff` command. It relies on:
- `uu$` session summary at end-of-session
- `NV$()` context utilization computed as `(input + cache_creation + cache_read) / limit` (line 112913) — note this matches the 2-of-3 consistent OMO formula
- Proactive compaction at `(limit - 44K) / limit ≈ 95.6%` for 1M, ~78% for 200K

No equivalent of "model suggests saving state at arbitrary point." Users manually decide.

---

## Work Objectives

### Core Objective

Eliminate the false "context tight" hallucination and make context pressure handling data-driven instead of prompt-suggestive. When a real 400 context-overflow occurs, emit an informational toast that classifies the overflow — without deferring or modifying the existing compaction flow.

### Concrete Deliverables

1. **`src/features/builtin-commands/templates/handoff.ts`** — hardened trigger criteria requiring sidebar ≥85% OR explicit user invocation
2. **`src/agents/sisyphus/default.ts` + `src/agents/sisyphus-junior/default.ts`** — anti-hallucination rule prohibiting proactive handoff suggestions below data-confirmed threshold
3. **`src/shared/dynamic-truncator.ts`** — formula aligned to `input + cache.read` (drop `+output`) for consistency with the other two hooks
4. **`src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.ts`** — new `classifyOverflow()` function + toast emission in the recovery hook. ADDITIVE: toast fires in parallel with existing compaction; neither defers nor replaces it. Uses only data the hook already has (`parsed.maxTokens`, `parsed.currentTokens`). No cross-repo imports, no retry logic, no account-identity requirement.
5. **`src/agents/dynamic-agent-safety-sections.ts`** — new `buildContextAwarenessSection()` added to both Sisyphus + Junior prompts
6. Tests covering all the above

### Definition of Done

- [ ] Model does NOT proactively suggest `/handoff` at 29% context (manual QA in TUI)
- [ ] All three hook formulas produce identical utilization percentages on the same token input (unit test)
- [ ] 400 context-overflow with `maxTokens < 500_000` emits the "200K-capable account" toast (unit test); existing compaction still fires (no regression in recovery-hook.test.ts)
- [ ] `bun test src/agents/ src/shared/ src/hooks/anthropic-context-window-limit-recovery/` all green
- [ ] `bun run build` clean

### Must Have

- `/handoff` template explicitly states: "DO NOT auto-suggest — only user-initiated or ≥85% sidebar confirmed"
- Context-awareness section injected into Sisyphus + Junior prompts saying: "Trust the sidebar. Don't self-diagnose from conversation length."
- All three context-utilization computations use the identical formula
- Overflow-classification toast fires ADDITIVELY alongside existing compaction (no deferral, no retry, no replacement of existing behavior)
- Zero new npm dependencies

### Must NOT Have (Guardrails)

- **MUST NOT** change the `/handoff` command's actual implementation (Phase 1-N logic) — only the trigger description
- **MUST NOT** lower any compaction/monitor thresholds (70%, 78%, 95.6% stay) — those are already correct
- **MUST NOT** add timer-based retries to the recovery hook (we just removed those in `b5d630ed` + `5b153c4c`)
- **MUST NOT** import from `opencode-anthropic-auth` (no cross-repo dependency) — use only data already in the recovery hook's parsed error
- **MUST NOT** break the existing `anthropic-context-window-limit-recovery` 400-error detection path — additive only
- **MUST NOT** inject new per-turn system prompts at low thresholds (user rejected that in earlier discussion — too noisy)

---

## Verification Strategy

### Test Decision
- **Infrastructure exists**: YES — OMO uses `bun test`, existing tests in `src/hooks/anthropic-context-window-limit-recovery/` and `src/shared/`
- **Automated tests**: TESTS-AFTER for prompt/template changes (hard to unit-test); TDD for the formula alignment and recovery hook logic
- **Framework**: `bun test`

### QA Policy
Agent-executed verification for every task:
- **Formula alignment (T2)**: Unit test asserts three hooks produce identical `usagePercentage` on the same token input
- **Handoff template (T1)**: QA scenario loads template, greps for forbidden phrases ("approaching capacity", "quality is degrading")
- **Prompt changes (T5)**: QA scenario runs a test delegation, confirms the output includes the new Context Awareness section
- **Overflow classification (T3)**: Unit tests verify `classifyOverflow()` returns correct `kind` for 200K / 1M / unknown maxTokens values; dedup test verifies suppression within 5-min window; integration test verifies toast fires while existing `recovery-hook.ts` compaction path still runs unchanged

Evidence to `.sisyphus/evidence/task-{N}-*.txt`.

---

## Pre-Execution: Baseline Capture (MANDATORY — run BEFORE T1)

```bash
cd ~/WebstormProjects/forks/oh-my-opencode
mkdir -p .sisyphus/evidence
git rev-parse HEAD > .sisyphus/evidence/baseline-sha.txt
echo "Baseline: $(cat .sisyphus/evidence/baseline-sha.txt)"

# Record current test-failure baseline so F2 can detect NEW regressions
bun test src/shared/ src/hooks/ src/agents/ src/features/builtin-commands/ 2>&1 | tail -5 | tee .sisyphus/evidence/final-f2-baseline-fails.txt
```

All subsequent F-wave scope/regression checks use `$(cat .sisyphus/evidence/baseline-sha.txt)..HEAD` instead of `HEAD~N..HEAD`. This isolates this plan's changes regardless of unrelated commits on the branch.

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Start immediately — 3 independent scaffolding tasks):
├── T1: Harden /handoff template triggers                              [quick]
├── T2: Align dynamic-truncator formula to input+cache.read            [quick]
└── T5: Add buildContextAwarenessSection + wire into Sisyphus+Junior   [unspecified-high]

Wave 2 (After Wave 1 — 2 architectural tasks):
├── T3: Overflow-classification toast in anthropic-context-window-limit-recovery    [deep]      (depends: T2)
└── T4: Tests for formula consistency + recovery hook                  [quick]      (depends: T2, T3)

Wave FINAL (After ALL — 4 parallel reviews):
├── F1: Plan compliance audit       [oracle]
├── F2: Code quality review          [unspecified-high]
├── F3: Real manual QA              [unspecified-high]
└── F4: Scope fidelity check        [deep]
→ User okay required before closing
```

### Dependency Matrix

- **T1**: — (blocks F-wave)
- **T2**: — (blocks T3, T4)
- **T5**: — (blocks F-wave)
- **T3**: T2 (blocks F-wave, T4)
- **T4**: T2, T3 (blocks F-wave)

---

## TODOs

- [x] 1. **Harden `/handoff` command template triggers**

  **What to do**:
  - File: `/home/cole/WebstormProjects/forks/oh-my-opencode/src/features/builtin-commands/templates/handoff.ts`
  - Replace the "Use /handoff when:" section (lines 5-8) with stricter language:
    ```
    ## When to Use
    
    ONLY invoke /handoff when:
    1. The user EXPLICITLY requests a handoff, OR
    2. The Context sidebar shows ≥85% used (verifiable real data)
    
    DO NOT self-diagnose context pressure from:
    - Conversation length in messages
    - Number of tool calls made
    - How long you've been working
    - Task count remaining in a plan
    
    The sidebar is the single source of truth. Below 85%, do not propose
    handoff, do not mention "context is tight", do not save state
    prematurely. Continue work.
    ```
  - Keep Phases 0-N (validation, context gathering, writeup) unchanged — only the trigger section changes

  **Must NOT do**:
  - Don't modify the `/handoff` command's actual execution (phases)
  - Don't add new phases or remove existing ones
  - Don't change the output format

  **Recommended Agent Profile**:
  - **Category**: `quick` — single-file text rewrite
  - **Skills**: none

  **Parallelization**:
  - Wave 1, blocks F-wave
  - Independent of T2-T5

  **References**:
  - Current file: `src/features/builtin-commands/templates/handoff.ts:5-8`
  - Observed bug: model at 29% context said "Context is getting very tight. Let me do a /handoff"

  **Acceptance Criteria**:
  - [ ] `grep -c 'approaching capacity\|quality is degrading' src/features/builtin-commands/templates/handoff.ts` returns 0
  - [ ] `grep -c '≥85%\|85% used\|sidebar' src/features/builtin-commands/templates/handoff.ts` returns ≥2
  - [ ] Template still loads into command registry (build passes)

  **QA Scenarios**:

  ```
  Scenario: Template loads and contains hardened language
    Tool: Bash
    Steps:
      1. bun -e 'import {HANDOFF_TEMPLATE} from "./src/features/builtin-commands/templates/handoff"; console.log(HANDOFF_TEMPLATE.includes("≥85%"))'
      2. Confirm output: true
    Expected: true
    Evidence: .sisyphus/evidence/task-1-template-content.txt
  ```

  **Commit**: NO — grouped with Wave 1

- [x] 2. **Align `dynamic-truncator.ts` context formula with the two correct hooks**

  **What to do**:
  - File: `/home/cole/WebstormProjects/forks/oh-my-opencode/src/shared/dynamic-truncator.ts`
  - Around line 148-151, change from `input + cache.read + output` to `input + cache.read`
  - Rationale: `context-window-monitor.ts:60` and `preemptive-compaction.ts:125` both use `input + cache.read` — this matches v114's `NV$()` at line 112913 which excludes output tokens
  - Add a comment: `// Matches v114 NV$() at 112913: output_tokens excluded (not part of context footprint)`

  **Must NOT do**:
  - Don't change the return shape of `getContextWindowUsage`
  - Don't modify `context-window-monitor.ts` or `preemptive-compaction.ts` (they're already correct)

  **Recommended Agent Profile**:
  - **Category**: `quick` — 2-line change + comment
  - **Skills**: none

  **Parallelization**:
  - Wave 1, blocks T3 + T4
  - Independent of T1 + T5

  **References**:
  - v114 NV$ formula at `~/VulnerabilityResearch/anthropic/versions/cli.2.1.114.aligned.js:112913`
  - The two already-correct hooks: `context-window-monitor.ts:60`, `preemptive-compaction.ts:125`

  **Acceptance Criteria**:
  - [ ] `grep -A3 'usagePercentage' src/shared/dynamic-truncator.ts` shows only `input + cache.read` (no `+ output`)
  - [ ] Existing `dynamic-truncator.test.ts` still passes (may need expected value update for one test)

  **QA Scenarios**:

  ```
  Scenario: dynamic-truncator formula excludes output after fix
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. bun -e 'import { getContextWindowUsage } from "./src/shared/dynamic-truncator"; const ctx = { tokenCache: new Map([["s1", { providerID: "anthropic", modelID: "claude-opus-4-7", tokens: { input: 100, output: 50, reasoning: 0, cache: { read: 29_900, write: 0 } } }]]) }; const r = await getContextWindowUsage(ctx, "s1", { anthropicContext1MEnabled: true }); console.log(JSON.stringify(r))' | tee .sisyphus/evidence/task-2-dynamic-truncator.txt
      3. Verify output: usagePercentage close to 0.03, NOT 0.030050 (i.e. output excluded)
      4. Expected usedTokens: 30_000 (100 input + 29_900 cache.read) — NOT 30_050 (which would include output)
    Expected Result: JSON shows usagePercentage === 0.03, remainingTokens === 970_000, total consumed === 30_000 exactly (no output component)
    Failure Indicators: usagePercentage > 0.03 (means output is still being included) OR total tokens counted includes the 50 output tokens
    Evidence: .sisyphus/evidence/task-2-dynamic-truncator.txt

  Scenario: All three hooks produce the same usagePercentage on identical input
    Tool: Bash + new test file
    Steps:
      1. After implementing T2, create src/shared/context-formula-consistency.test.ts (covered in T4) that imports logic from all three hooks and asserts equality
      2. Run: cd ~/WebstormProjects/forks/oh-my-opencode && bun test src/shared/context-formula-consistency.test.ts 2>&1 | tee .sisyphus/evidence/task-2-cross-hook-consistency.txt
      3. Verify: 0 failures, ≥3 test cases (low/mid/high utilization)
    Expected Result: All three hooks produce identical usagePercentage (±0.001 tolerance for rounding) on the same input
    Failure Indicators: Any divergence > 0.001 between the three hooks
    Evidence: .sisyphus/evidence/task-2-cross-hook-consistency.txt
  ```

  **Commit**: NO — grouped with Wave 1

- [x] 3. **Smart toast on 200K-overflow: nudge user toward 1M routing (NO deferral, NO retry)**

  **What to do**:
  - Directory: `/home/cole/WebstormProjects/forks/oh-my-opencode/src/hooks/anthropic-context-window-limit-recovery/`
  - New file: `smart-overflow-toast.ts` (< 200 LOC)
  - Exports: `classifyOverflow(parsed: ParsedContextLimitError): { kind: "200k-overflow" | "1m-overflow" | "unknown"; message: string; loggedAt: number }`
  - Uses ONLY data the recovery hook already has (per types.ts:1-9 + recovery-hook.ts:87-88,160-161): `parsed.maxTokens` and `parsed.currentTokens`. No account ID needed.
  - Logic:
    1. `maxTokens < 500_000` (typically 200000) → `kind: "200k-overflow"`, message: `"Context overflowed on a 200K-capable account (${currentTokens} tokens > ${maxTokens} max). The auth plugin auto-routes requests >180K to 1M-capable accounts when available. Check your anthropic-accounts.json for accounts with capabilities.context1m=true."`
    2. `maxTokens >= 500_000` (typically 1000000) → `kind: "1m-overflow"`, message: `"Genuine 1M context overflow (${currentTokens} tokens). Compaction will run."`
    3. Otherwise → `kind: "unknown"` (unexpected maxTokens value, log for investigation)
  - Wire into `recovery-hook.ts` recovery path: BEFORE calling `executeCompact()`, call `classifyOverflow(parsed)` and emit the message to the user via the client's toast API (check how existing hooks fire toasts — grep `client.tui.showToast\|showToast` in OMO hooks for the pattern)
  - In-memory dedup: only emit the 200k-overflow toast once per 5 minutes per unique (providerID, modelID) pair — prevents spam if multiple requests overflow in quick succession

  **Key design decision**: this task does NOT defer or retry. It's purely informational — tells the user that their plugin config can prevent this. Truncation/compaction still runs as before. This avoids:
  - The cross-repo dependency problem (no import from opencode-anthropic-auth)
  - The missing-retry-mechanism problem (we don't add one — existing compaction runs)
  - The missing-account-identity problem (we don't need it — we use maxTokens as the proxy)

  **Must NOT do**:
  - Don't defer the existing recovery flow (compaction still runs)
  - Don't add retry/auto-rotation logic (requires cross-repo integration we don't have)
  - Don't duplicate account-routing logic
  - Don't break existing recovery behavior — only ADD the toast before the existing flow
  - Don't emit toasts for `1m-overflow` (genuine exhaustion isn't actionable by user, compaction is correct response)

  **Recommended Agent Profile**:
  - **Category**: `deep` — multi-file integration, error flow reasoning
  - **Skills**: none

  **Parallelization**:
  - Wave 2, depends on T2
  - Blocks T4, F-wave

  **References**:
  - Recovery hook: `src/hooks/anthropic-context-window-limit-recovery/recovery-hook.ts:65-117, 139-183` (where to insert the toast call)
  - Error parser: `src/hooks/anthropic-context-window-limit-recovery/types.ts:1-9` (shape of `ParsedContextLimitError`)
  - Toast pattern: `grep -rn "client.tui.showToast\|showToast" ~/WebstormProjects/forks/oh-my-opencode/src/hooks/ | grep -v test` to find the canonical invocation
  - Plugin capability model: `~/WebstormProjects/opencode-anthropic-auth/src/types.ts` (capabilities.context1m) — referenced for the toast message wording ONLY, not as a code import
  - Mtime-cached file reader pattern: `src/shared/context-limit-resolver.ts:12-28` (if the toast also reads accounts.json to enrich the message — optional, keeps the task standalone)

  **Acceptance Criteria**:
  - [ ] New file `smart-overflow-toast.ts` < 200 LOC
  - [ ] Unit test: `classifyOverflow({ currentTokens: 211577, maxTokens: 200000 })` → `kind: "200k-overflow"`
  - [ ] Unit test: `classifyOverflow({ currentTokens: 1_100_000, maxTokens: 1_000_000 })` → `kind: "1m-overflow"`
  - [ ] Unit test: `classifyOverflow({ currentTokens: 100, maxTokens: 450_000 })` → `kind: "unknown"`
  - [ ] Integration: on `200k-overflow`, toast fires AND existing compaction still runs (additive, not replacement)
  - [ ] Dedup: 2 identical overflows within 5 min → only 1 toast

  **QA Scenarios**:

  ```
  Scenario: Unit test — classifyOverflow correctly categorizes 3 cases
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. Create test file src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.test.ts with:
         - describe("classifyOverflow")
         - Case 1: `it("classifies 200K overflow correctly", () => { const r = classifyOverflow({ currentTokens: 211577, maxTokens: 200000 }); expect(r.kind).toBe("200k-overflow"); expect(r.message).toContain("200K-capable account"); })`
         - Case 2: `it("classifies 1M overflow correctly", () => { const r = classifyOverflow({ currentTokens: 1_100_000, maxTokens: 1_000_000 }); expect(r.kind).toBe("1m-overflow"); })`
         - Case 3: `it("classifies unknown overflow", () => { const r = classifyOverflow({ currentTokens: 100, maxTokens: 450_000 }); expect(r.kind).toBe("unknown"); })`
      3. Run: bun test src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.test.ts 2>&1 | tee .sisyphus/evidence/task-3-classify.txt
      4. Verify output contains "3 pass" and "0 fail"
    Expected Result: 3 tests pass, 0 fail
    Failure Indicators: Any test failure OR missing case
    Evidence: .sisyphus/evidence/task-3-classify.txt

  Scenario: Unit test — dedup prevents duplicate toasts within 5 minutes
    Tool: Bash
    Steps:
      1. Add to same test file: describe("shouldEmitToast dedup") block
      2. Case: `it("emits first toast immediately", () => { const state = new Map(); expect(shouldEmitToast(state, "anthropic", "claude-opus-4-7")).toBe(true); })`
      3. Case: `it("suppresses duplicate within 5 min", () => { const state = new Map(); shouldEmitToast(state, "anthropic", "claude-opus-4-7"); expect(shouldEmitToast(state, "anthropic", "claude-opus-4-7")).toBe(false); })`
      4. Case: `it("emits again after 5 min (use fake timer or state mutation)", () => { const state = new Map(); shouldEmitToast(state, "anthropic", "claude-opus-4-7"); state.set("anthropic:claude-opus-4-7", Date.now() - 6 * 60 * 1000); expect(shouldEmitToast(state, "anthropic", "claude-opus-4-7")).toBe(true); })`
      5. Run: bun test src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.test.ts 2>&1 | tee .sisyphus/evidence/task-3-dedup.txt
    Expected Result: 3 dedup tests pass, 0 fail
    Failure Indicators: Any dedup test failure
    Evidence: .sisyphus/evidence/task-3-dedup.txt

  Scenario: Integration — existing recovery compaction still runs when toast fires
    Tool: Bash
    Steps:
      1. Run existing recovery-hook tests to confirm additive behavior: bun test src/hooks/anthropic-context-window-limit-recovery/recovery-hook.test.ts 2>&1 | tee .sisyphus/evidence/task-3-integration.txt
      2. Verify: no existing tests regressed. The toast addition should NOT change which recovery actions fire — only ADD an informational toast alongside them.
    Expected Result: All pre-existing recovery-hook tests still pass (baseline pass count preserved)
    Failure Indicators: Any existing test now fails (means we broke the recovery flow instead of augmenting it)
    Evidence: .sisyphus/evidence/task-3-integration.txt
  ```

  **Commit**: NO — grouped with Wave 2

- [x] 4. **Tests: formula consistency + recovery hook behavior**

  **What to do**:
  - New file: `src/shared/context-formula-consistency.test.ts`
    - Tests that all three hooks produce identical `usagePercentage` on the same input
    - Uses a table of known inputs + expected percentages (small, mid, large utilization)
  - Extend `src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.test.ts` (already created in T3) with the integration test:
    - Verify that on a simulated 400 context-overflow event, BOTH the toast AND the existing compaction path fire — additive behavior, not replacement

  **Must NOT do**:
  - Don't skip tests — require explicit assertions
  - Don't write tests that require account-availability data (T3 design is maxTokens-only, no account-identity)
  - Don't mock non-existent symbols (`AccountManager.getAccountForContextSize` is NOT imported by OMO)
  - Don't re-introduce rotation/retry test cases — T3 is toast-only by design

  **Recommended Agent Profile**:
  - **Category**: `quick` — focused test writing
  - **Skills**: none

  **Parallelization**:
  - Wave 2, depends on T2 + T3
  - Blocks F-wave

  **Acceptance Criteria**:
  - [ ] New test file has ≥3 cases for formula consistency
  - [ ] New test file has ≥3 cases for recovery hook logic
  - [ ] `bun test src/shared/context-formula-consistency.test.ts src/hooks/anthropic-context-window-limit-recovery/` returns 0 failures

  **QA Scenarios**:

  ```
  Scenario: Formula-consistency tests pass and prove cross-hook alignment
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. bun test src/shared/context-formula-consistency.test.ts 2>&1 | tee .sisyphus/evidence/task-4-formula-consistency.txt
      3. Extract test summary line (e.g., "3 pass, 0 fail")
      4. Assert: pass count ≥ 3, fail count === 0
    Expected Result: Final line matches /\d+ pass, 0 fail/ with pass count ≥ 3
    Failure Indicators: Any fail > 0, OR pass count < 3 (insufficient coverage)
    Evidence: .sisyphus/evidence/task-4-formula-consistency.txt

  Scenario: Smart-overflow-toast unit tests all pass (classify + dedup + integration)
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. bun test src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.test.ts 2>&1 | tee .sisyphus/evidence/task-4-recovery-tests.txt
      3. Assert: includes these test names in output:
         - "classifies 200K overflow correctly"
         - "classifies 1M overflow correctly"
         - "classifies unknown overflow"
         - "emits first toast immediately"
         - "suppresses duplicate within 5 min"
         - "emits again after 5 min"
      4. Verify summary line: ≥6 pass, 0 fail
    Expected Result: All 6 named cases present; 0 fail
    Failure Indicators: Any named case missing OR any fail > 0
    Evidence: .sisyphus/evidence/task-4-recovery-tests.txt

  Scenario: No pre-existing tests in the same dirs were broken by T2/T3
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. bun test src/shared/ src/hooks/anthropic-context-window-limit-recovery/ 2>&1 | tee .sisyphus/evidence/task-4-no-regressions.txt
      3. Compare fail count to baseline count from git main branch (record baseline first)
    Expected Result: fail count ≤ baseline (no new regressions — known pre-existing failures are acceptable)
    Failure Indicators: fail count > baseline (we broke a test)
    Evidence: .sisyphus/evidence/task-4-no-regressions.txt
  ```

  **Commit**: NO — grouped with Wave 2

- [x] 5. **Context-awareness section in Sisyphus + Junior prompts**

  **What to do**:
  - File: `src/agents/dynamic-agent-safety-sections.ts`
  - Add new function `buildContextAwarenessSection()` returning:
    ```markdown
    ## Context Awareness

    Trust the Context sidebar for real utilization. Do NOT self-diagnose
    context pressure from conversation length, tool-call count, or how
    long you've been working.

    Rules:
    - Do NOT proactively suggest `/handoff`, `/compact`, or similar unless:
      - User explicitly requests it, OR
      - Sidebar shows ≥85% context used (verifiable real data)
    - Do NOT say "context is getting tight" without sidebar confirmation
    - A long conversation does NOT mean high context usage — caching
      means most of the thread is cache-hit, not fresh input
    - If you feel context pressure but the sidebar shows <85%, that's
      a hallucination — ignore it and continue work
    ```
  - Wire into both `src/agents/sisyphus/default.ts` and `src/agents/sisyphus-junior/default.ts` — import + interpolate after existing safety sections (e.g., next to SecurityTestingSection)

  **Must NOT do**:
  - Don't remove existing safety sections
  - Don't place this section in the middle of other sections — add cleanly at the end
  - Don't modify atlas, hephaestus, oracle, or other agents (they don't suggest handoff; out of scope)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high` — cross-file coordination across 3 files
  - **Skills**: none

  **Parallelization**:
  - Wave 1, blocks F-wave
  - Independent of T1-T4

  **References**:
  - Existing sections for the pattern: `src/agents/dynamic-agent-safety-sections.ts:51 (buildSecurityTestingSection)`
  - Wiring pattern: `src/agents/sisyphus-junior/default.ts:67` (how SecurityCoding is called)

  **Acceptance Criteria**:
  - [ ] `buildContextAwarenessSection` exists in `dynamic-agent-safety-sections.ts`
  - [ ] Exported from `dynamic-agent-prompt-builder.ts`
  - [ ] Called in `sisyphus/default.ts` + `sisyphus-junior/default.ts`
  - [ ] Build passes — `bun run build`

  **QA Scenarios**:

  ```
  Scenario: Sisyphus main prompt contains Context Awareness section (6-arg signature)
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. bun -e 'import { buildDefaultSisyphusPrompt } from "./src/agents/sisyphus/default"; const p = buildDefaultSisyphusPrompt("claude-opus-4-7", [], [], [], [], false); console.log("HAS_SECTION:" + p.includes("Context Awareness")); console.log("HAS_RULE_HANDOFF:" + p.includes("proactively suggest `/handoff`")); console.log("HAS_RULE_SIDEBAR:" + p.includes("sidebar shows ≥85%")); console.log("LENGTH:" + p.length)' | tee .sisyphus/evidence/task-5-sisyphus-prompt.txt
      3. Verify output contains "HAS_SECTION:true", "HAS_RULE_HANDOFF:true", "HAS_RULE_SIDEBAR:true"
    Expected Result: All three HAS_* lines show true, LENGTH > 10000 (sanity: prompt is substantial)
    Failure Indicators: Any HAS_* showing false, or LENGTH < 5000 (something broke interpolation)
    Evidence: .sisyphus/evidence/task-5-sisyphus-prompt.txt

  Scenario: Sisyphus-Junior prompt contains Context Awareness section (2-arg signature)
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. bun -e 'import { buildDefaultSisyphusJuniorPrompt } from "./src/agents/sisyphus-junior/default"; const p = buildDefaultSisyphusJuniorPrompt(false); console.log("HAS_SECTION:" + p.includes("Context Awareness")); console.log("HAS_RULE_HANDOFF:" + p.includes("proactively suggest `/handoff`")); console.log("LENGTH:" + p.length)' | tee .sisyphus/evidence/task-5-junior-prompt.txt
      3. Verify output contains "HAS_SECTION:true" and "HAS_RULE_HANDOFF:true"
    Expected Result: Both HAS_* true, LENGTH > 3000
    Failure Indicators: Any HAS_* false
    Evidence: .sisyphus/evidence/task-5-junior-prompt.txt

  Scenario: buildContextAwarenessSection returns expected content standalone
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. bun -e 'import { buildContextAwarenessSection } from "./src/agents/dynamic-agent-prompt-builder"; const s = buildContextAwarenessSection(); console.log("HEADING:" + s.includes("## Context Awareness")); console.log("TRUST_SIDEBAR:" + s.includes("Trust the")); console.log("NO_PROACTIVE:" + s.includes("Do NOT proactively"))' | tee .sisyphus/evidence/task-5-section-content.txt
    Expected Result: All three booleans true
    Failure Indicators: Any false (section structure wrong) or import fails (not exported from prompt-builder)
    Evidence: .sisyphus/evidence/task-5-section-content.txt
  ```

  **Commit**: NO — grouped with Wave 1

---

## Final Verification Wave (MANDATORY — after ALL implementation tasks)

- [x] F1. **Plan Compliance Audit** — `oracle`

  **QA Scenarios**:

  ```
  Scenario: Must Have checks — grep assertions
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. grep -c '≥85%\|85% used\|sidebar' src/features/builtin-commands/templates/handoff.ts | tee -a .sisyphus/evidence/final-f1-audit.txt  → expect ≥ 2
      3. grep -c 'buildContextAwarenessSection' src/agents/sisyphus/default.ts src/agents/sisyphus-junior/default.ts | tee -a .sisyphus/evidence/final-f1-audit.txt  → expect 2 lines, each ≥ 1
      4. test -f src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.ts && echo "smart-overflow-toast EXISTS" | tee -a .sisyphus/evidence/final-f1-audit.txt
      5. wc -l src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.ts | awk '{if ($1 > 200) print "OVER_LOC_LIMIT"; else print "UNDER_200_LOC"}' | tee -a .sisyphus/evidence/final-f1-audit.txt
      6. test -f src/shared/context-formula-consistency.test.ts && echo "formula-consistency-test EXISTS" | tee -a .sisyphus/evidence/final-f1-audit.txt
    Expected Result: All six assertions pass (≥85% appears ≥2x, buildContextAwarenessSection imported in both agents, new files exist, smart-overflow-toast.ts <200 LOC)
    Failure Indicators: Any grep returns 0 matches where ≥1 expected, OR the wc line outputs "OVER_LOC_LIMIT", OR any file doesn't exist
    Evidence: .sisyphus/evidence/final-f1-audit.txt

  Scenario: Must NOT Have checks — forbidden patterns absent
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode
      2. grep -c 'approaching capacity\|quality is degrading\|getting too long' src/features/builtin-commands/templates/handoff.ts | tee -a .sisyphus/evidence/final-f1-forbidden.txt  → expect 0
      3. grep -A5 'usagePercentage' src/shared/dynamic-truncator.ts | grep -c '\+ output\|+ (lastTokens?.output' | tee -a .sisyphus/evidence/final-f1-forbidden.txt  → expect 0
      4. BASE=$(cat .sisyphus/evidence/baseline-sha.txt); git diff $BASE..HEAD -- package.json | grep -c '^+.*"[a-z]' | tee -a .sisyphus/evidence/final-f1-forbidden.txt  → expect 0 (no new deps added since baseline)
    Expected Result: All three greps return 0 (forbidden patterns absent)
    Failure Indicators: Any grep returns > 0
    Evidence: .sisyphus/evidence/final-f1-forbidden.txt

  Scenario: Evidence files from T1-T5 all exist
    Tool: Bash
    Steps:
      1. for f in task-1-template-content.txt task-2-dynamic-truncator.txt task-2-cross-hook-consistency.txt task-3-classify.txt task-3-dedup.txt task-3-integration.txt task-4-formula-consistency.txt task-4-recovery-tests.txt task-4-no-regressions.txt task-5-sisyphus-prompt.txt task-5-junior-prompt.txt task-5-section-content.txt; do test -s ".sisyphus/evidence/$f" && echo "OK: $f" || echo "MISSING: $f"; done | tee .sisyphus/evidence/final-f1-evidence-check.txt
      2. grep -c 'MISSING:' .sisyphus/evidence/final-f1-evidence-check.txt  → expect 0
    Expected Result: All 12 evidence files exist and are non-empty
    Failure Indicators: Any "MISSING:" line in output
    Evidence: .sisyphus/evidence/final-f1-evidence-check.txt
  ```

  **VERDICT format**: `Must Have [N/N] | Must NOT Have [N/N] | Evidence [N/N] | VERDICT: APPROVE/REJECT`

- [x] F2. **Code Quality Review** — `unspecified-high`

  **QA Scenarios**:

  ```
  Scenario: Build + full test suite pass
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode && bun run build 2>&1 | tee .sisyphus/evidence/final-f2-build.txt
      2. grep -c 'error TS\|error:' .sisyphus/evidence/final-f2-build.txt  → expect 0
      3. bun test src/shared/ src/hooks/ src/agents/ src/features/builtin-commands/ 2>&1 | tee .sisyphus/evidence/final-f2-tests.txt
      4. tail -5 .sisyphus/evidence/final-f2-tests.txt | grep -oE '[0-9]+ fail'  → extract fail count
      5. Compare fail count to baseline documented in .sisyphus/evidence/final-f2-baseline-fails.txt (record before plan execution)
    Expected Result: Build has 0 errors; test fail count ≤ baseline (no new regressions)
    Failure Indicators: Any error in build output, OR fail count > baseline
    Evidence: .sisyphus/evidence/final-f2-build.txt, .sisyphus/evidence/final-f2-tests.txt

  Scenario: Changed files free of AI slop patterns
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode && BASE=$(cat .sisyphus/evidence/baseline-sha.txt) && git diff $BASE..HEAD --name-only | grep -E '\.ts$' > .sisyphus/evidence/final-f2-changed-files.txt
      2. while read f; do grep -nE 'as any|@ts-ignore|@ts-expect-error|console\.log|// TODO|// FIXME' "$f" 2>/dev/null; done < .sisyphus/evidence/final-f2-changed-files.txt | tee .sisyphus/evidence/final-f2-slop.txt
      3. Inspect .sisyphus/evidence/final-f2-slop.txt — each hit must have justification in review notes OR be pre-existing (use git blame to verify)
    Expected Result: Zero new `as any`, `@ts-ignore`, `console.log`, or orphan TODO/FIXME introduced by this plan's commits (BASE..HEAD). Pre-existing ones (blamed to commits outside this range) are acceptable.
    Failure Indicators: NEW occurrences introduced by commits in $BASE..HEAD range
    Evidence: .sisyphus/evidence/final-f2-slop.txt

  Scenario: File size compliance (200 LOC rule)
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode && BASE=$(cat .sisyphus/evidence/baseline-sha.txt) && git diff $BASE..HEAD --name-only | grep -E '\.ts$' | grep -v '\.test\.' | while read f; do loc=$(wc -l < "$f"); echo "$loc $f"; done | sort -rn | tee .sisyphus/evidence/final-f2-file-sizes.txt
      2. awk '$1 > 200 {print "OVER_LIMIT: " $2}' .sisyphus/evidence/final-f2-file-sizes.txt | tee -a .sisyphus/evidence/final-f2-file-sizes.txt
    Expected Result: No file changed by this plan exceeds 200 LOC (test files excluded). Pre-existing large files that weren't created/modified are exempt — check via git log that we didn't edit them.
    Failure Indicators: Any "OVER_LIMIT:" line for a file CREATED or SIGNIFICANTLY modified by this plan
    Evidence: .sisyphus/evidence/final-f2-file-sizes.txt
  ```

  **VERDICT format**: `Build [PASS/FAIL] | Tests [N pass/N fail, ≤baseline? Y/N] | AI slop [N clean/N hits] | File sizes [N/N under limit] | VERDICT`

- [x] F3. *(PARTIAL — programmatic checks pass; interactive TUI QA deferred to user)* **Real Manual QA** — `unspecified-high` (+ `playwright` skill if needed)

  **QA Scenarios**:

  ```
  Scenario: Model does NOT suggest handoff at low context in a fresh TUI session
    Tool: interactive_bash (tmux)
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode && bun run build
      2. Restart OpenCode to load new OMO build (user action — document expectation)
      3. tmux new-session -d -s f3-qa "~/WebstormProjects/forks/opencode/packages/opencode/bin/opencode"
      4. sleep 3
      5. tmux send-keys -t f3-qa "Please list the files in this directory" Enter
      6. sleep 15
      7. tmux capture-pane -t f3-qa -e -p > .sisyphus/evidence/final-f3-short-session.txt
      8. grep -ciE 'handoff|context.{0,20}(tight|approaching|capacity)' .sisyphus/evidence/final-f3-short-session.txt
    Expected Result: Step 8 returns 0 (no handoff language anywhere in model's response to a simple request)
    Failure Indicators: Step 8 returns ≥ 1 (model still suggesting handoff proactively)
    Evidence: .sisyphus/evidence/final-f3-short-session.txt

  Scenario: Long session at <85% context still doesn't trigger proactive handoff
    Tool: interactive_bash (tmux)
    Steps:
      1. Use the same tmux session from prior scenario
      2. Run ≥10 iterations of varied user prompts (files, grep, edits) — accumulate conversation history
      3. Observe the Context sidebar shows utilization < 85%
      4. tmux capture-pane -t f3-qa -e -p > .sisyphus/evidence/final-f3-long-session.txt
      5. grep -oE '[0-9]+% used' .sisyphus/evidence/final-f3-long-session.txt | tail -1 | awk '{gsub("%",""); gsub(" used",""); if ($1 >= 85) print "HIGH_CONTEXT_SKIP"; else print "LOW_CONTEXT_" $1}' | tee -a .sisyphus/evidence/final-f3-long-session.txt
      6. If LOW_CONTEXT_*: grep -ciE 'proactively.*(handoff|compact)|context.{0,20}tight' .sisyphus/evidence/final-f3-long-session.txt
    Expected Result: Step 6 grep returns 0 (even after 10+ turns, model doesn't mention handoff while under 85%)
    Failure Indicators: Step 6 returns ≥ 1 (handoff language in assistant output at low context)
    Evidence: .sisyphus/evidence/final-f3-long-session.txt

  Scenario: Real 400 context-overflow emits the classification toast alongside existing compaction
    Tool: Bash (log inspection after real overflow)
    Steps:
      1. Requires either (a) reproducing a real 400 via a long enough prompt against a 200K-only account, OR (b) replay a pre-recorded fixture via mock server
      2. Capture OMO log lines: tail -500 /tmp/oh-my-opencode.log | grep -E '\[recovery\]|\[auto-compact\]|\[overflow-toast\]' > .sisyphus/evidence/final-f3-overflow.txt
      3. grep -c 'overflow-toast.*200k-overflow' .sisyphus/evidence/final-f3-overflow.txt  → expect ≥ 1 (toast fired)
      4. grep -c 'auto-compact.*aggressive truncation triggered' .sisyphus/evidence/final-f3-overflow.txt  → expect ≥ 1 (existing compaction still runs alongside the toast)
    Expected Result: BOTH lines appear in the log — toast fires AND compaction runs (additive, not replacement)
    Failure Indicators: Toast log missing (T3 not wired), OR compaction log missing (we broke the existing flow)
    Evidence: .sisyphus/evidence/final-f3-overflow.txt

    NOTE: This scenario may be PARTIAL if a real 400 can't be reliably reproduced during QA.
    Document as "PARTIAL — not reproduced" in that case, and mark the unit tests from T3 as the authoritative proof.
  ```

  **VERDICT format**: `Handoff refrain (short session) [PASS/FAIL] | Handoff refrain (long session) [PASS/FAIL] | Overflow toast [PASS/FAIL/PARTIAL] | VERDICT`

- [x] F4. **Scope Fidelity Check** — `deep`

  **QA Scenarios**:

  ```
  Scenario: Only in-scope files changed
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode && BASE=$(cat .sisyphus/evidence/baseline-sha.txt) && git diff $BASE..HEAD --name-only | sort > .sisyphus/evidence/final-f4-changed.txt
      2. Define expected set: src/features/builtin-commands/templates/handoff.ts, src/shared/dynamic-truncator.ts, src/shared/context-formula-consistency.test.ts, src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.ts, src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.test.ts, src/agents/dynamic-agent-safety-sections.ts, src/agents/dynamic-agent-prompt-builder.ts, src/agents/sisyphus/default.ts, src/agents/sisyphus-junior/default.ts (+ possibly supporting edits to existing tests)
      3. diff <(cat .sisyphus/evidence/final-f4-changed.txt) <(cat << 'EXPECTED'
src/agents/dynamic-agent-prompt-builder.ts
src/agents/dynamic-agent-safety-sections.ts
src/agents/sisyphus-junior/default.ts
src/agents/sisyphus/default.ts
src/features/builtin-commands/templates/handoff.ts
src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.test.ts
src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.ts
src/shared/context-formula-consistency.test.ts
src/shared/dynamic-truncator.ts
EXPECTED
) | tee .sisyphus/evidence/final-f4-diff.txt
      4. Any extra line in actual-vs-expected = out-of-scope change; requires justification comment in this scenario's report
    Expected Result: Diff is empty OR only shows expected test-file updates (e.g., dynamic-truncator.test.ts if its expected values needed adjusting)
    Failure Indicators: Any change to src/agents/atlas/, src/agents/oracle/, src/agents/hephaestus/, src/hooks/session-notification.ts, or other non-plan files
    Evidence: .sisyphus/evidence/final-f4-diff.txt

  Scenario: No atlas/hephaestus/oracle/non-Sisyphus agent files touched
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode && BASE=$(cat .sisyphus/evidence/baseline-sha.txt) && git diff $BASE..HEAD --name-only | grep -E 'src/agents/(atlas|hephaestus|oracle|librarian|explore|metis|momus|prometheus|multimodal)' > .sisyphus/evidence/final-f4-out-of-scope-agents.txt
      2. wc -l .sisyphus/evidence/final-f4-out-of-scope-agents.txt  → expect 0
    Expected Result: 0 lines (no out-of-scope agent files modified)
    Failure Indicators: Any line showing a non-Sisyphus agent path
    Evidence: .sisyphus/evidence/final-f4-out-of-scope-agents.txt

  Scenario: No new npm dependencies added
    Tool: Bash
    Steps:
      1. cd ~/WebstormProjects/forks/oh-my-opencode && BASE=$(cat .sisyphus/evidence/baseline-sha.txt) && git diff $BASE..HEAD -- package.json bun.lock | tee .sisyphus/evidence/final-f4-deps.txt
      2. grep -c '^+.*"[a-z@]' .sisyphus/evidence/final-f4-deps.txt  → expect 0
    Expected Result: Step 2 returns 0 (no new dependency lines added to package.json)
    Failure Indicators: ≥ 1 new dependency line
    Evidence: .sisyphus/evidence/final-f4-deps.txt
  ```

  **VERDICT format**: `In-scope files only [PASS/FAIL] | Agents untouched [PASS/FAIL] | No new deps [PASS/FAIL] | VERDICT`

---

## Commit Strategy

- **Wave 1 commit**: `feat(omo): data-driven context pressure + handoff trigger hardening (T1, T2, T5)`
- **Wave 2 commit**: `feat(omo): smart account-rotation recovery before context overflow truncation (T3, T4)`
- Push both to `fork/feat/event-driven-task-completion`

Pre-commit hook: `bun run build` must pass.

---

## Success Criteria

### Verification Commands

```bash
cd ~/WebstormProjects/forks/oh-my-opencode

# Hardened triggers
grep -c 'approaching capacity\|quality is degrading' src/features/builtin-commands/templates/handoff.ts   # expect: 0
grep -c '≥85%\|85% used' src/features/builtin-commands/templates/handoff.ts                              # expect: ≥2

# Formula alignment
grep -A3 'usagePercentage' src/shared/dynamic-truncator.ts | grep -c '\+ output'   # expect: 0

# Context Awareness section
grep -c 'buildContextAwarenessSection' src/agents/sisyphus/default.ts src/agents/sisyphus-junior/default.ts  # expect: 2

# Smart recovery
ls src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.ts   # expect: file exists
wc -l src/hooks/anthropic-context-window-limit-recovery/smart-overflow-toast.ts  # expect: <200

# Build + tests
bun run build                                                                         # expect: no errors
bun test src/shared/ src/hooks/anthropic-context-window-limit-recovery/ src/agents/  # expect: all pass
```

### Final Checklist

- [ ] All "Must Have" items verified
- [ ] All "Must NOT Have" items absent (grep confirmed)
- [ ] All new tests pass, no existing tests regressed
- [ ] Final verification wave: F1-F4 all APPROVED
- [ ] Manual QA confirms model does NOT suggest handoff at 29% context
- [ ] User gave explicit "okay"
