# OMO v119 Alignment + Plugin Thinking Controls

## TL;DR

> **Quick Summary**: Align OMO + anthropic-auth plugin with v119 CC wire format. Add three user-facing controls for thinking/effort (enable/disable, Opus 4.7 `xhigh` auto-upgrade in OMO layer, classifier-truncation diagnostic). Provider-aware gating so OpenWebUI (non-Anthropic) doesn't get Anthropic-specific params. Clean up OMO hooks that are obsolete post-v119.
>
> **Deliverables**:
> - Plugin: `alwaysThinkingEnabled: false` honored → sends `thinking: { type: "disabled" }`
> - Plugin: `[classifier-truncation-suspect]` diagnostic log on short responses
> - OMO: `anthropic-effort` hook updated to include Opus 4.7 `xhigh` variant (currently only knows `max`)
> - OMO: `/thinking-off`, `/thinking-on` slash commands
> - OMO: provider gate — effort/xhigh only applied to `anthropic*` provider, not `openwebui` etc.
> - Cleanup: audit OMO hooks for pre-v119 obsolete code paths
> - Tests: live API verifying all combinations
>
> **Estimated Effort**: Medium (7 implementation tasks across 2 repos, 2 waves)
> **Parallel Execution**: YES — 2 waves
> **Critical Path**: T1 → T4 (plugin changes first, OMO depends on plugin behavior)

---

## Context

### The v119 discoveries

1. **`alwaysThinkingEnabled: false`** in user settings makes CC send `thinking: { type: "disabled" }`. Accepted by the API on ALL models including Opus 4.7 (one of three valid types alongside `adaptive` and `enabled`).

2. **Opus 4.7 has a new `xhigh` effort level** (between `high` and `max`) — per v117 skill docs, it's CC's default for coding work. OMO's `anthropic-effort` hook currently only handles `max`, doesn't know about `xhigh`.

3. **`tengu_cobalt_wren`** is the kill switch for LLM-based classifier summaries. Server-controlled via `CLAUDE_CODE_CLASSIFIER_SUMMARY` env var. Not actionable client-side, but understanding it explains the degradation pattern.

4. **`tengu_hazel_osprey_floor`** sets a 75K-token floor for the `context-hint-2026-04-09` beta. Gated by `querySource.startsWith("repl_main_thread")` — our plugin strips this querySource, so we can't hit the beta. Not actionable.

5. **Classifier summaries**: when Anthropic's classifier fires, responses show as short `end_turn` stops. Users have no visibility into this degradation. We can detect it heuristically and log it.

### What OMO currently has

- ✅ `anthropic-effort` hook: handles `max` variant for Opus 4.6+, clamps to `high` for older
- ✅ `thinking-block-validator`: validates structural integrity of thinking blocks
- ✅ `preemptive-compaction*`: handles autocompact at 78-95% thresholds
- ❌ No knowledge of `xhigh` (Opus 4.7)
- ❌ No `alwaysThinkingEnabled` passthrough
- ❌ No runtime toggle for thinking (requires config edit + restart)
- ❌ No classifier-truncation detection
- ❌ No provider gate — `max` variant could theoretically apply to non-Anthropic providers

### What the plugin currently has

- ✅ Auto-upgrades `effort: high` → `xhigh` on Opus 4.7 (`ANTHROPIC_AUTH_UPGRADE_EFFORT` env var)
- ✅ Strips `budget_tokens`, `temperature`, `top_p`, `top_k` for Opus 4.7 (API rejects)
- ✅ Normalizes `thinking.type: enabled` → `adaptive` for Opus 4.7
- ✅ Defaults `thinking.display` to `summarized` when not set
- ❌ No `thinking: { type: "disabled" }` passthrough (never gets set, always overridden)
- ❌ No classifier-truncation detection in `[usage]` logs

### Provider context

OMO's `anthropic-effort` already gates on `isClaudeProvider()` — good. But the set `["anthropic", "google-vertex-anthropic", "opencode"]` includes `opencode` which is suspicious (OpenCode's own provider wrapper, not an Anthropic endpoint). Need to audit.

OpenWebUI plugin uses an OpenAI-compatible API — does NOT support Anthropic's `thinking`/`effort`/`budget_tokens` params. Must not receive them.

---

## Work Objectives

### Core Objective

Make the OMO + plugin stack correctly handle v119's thinking/effort model across all supported providers, with user-visible controls and degradation diagnostics. Ensure provider-appropriate parameters (Anthropic-only params stay out of OpenWebUI/OpenAI requests).

### Concrete Deliverables

1. **Plugin (`opencode-anthropic-auth`)**:
   - Honor `thinking: { type: "disabled" }` when present in request (don't force-upgrade to `adaptive`)
   - `[classifier-truncation-suspect]` log when `output_tokens < 10` + `stop_reason === "end_turn"` + non-null input (heuristic for classifier-driven degradation)
   - Regression tests for disabled-thinking passthrough

2. **OMO (`oh-my-opencode`)**:
   - `anthropic-effort` hook: add `xhigh` variant for Opus 4.7 (currently only knows `max`)
   - Verify provider gating — `"opencode"` in `isClaudeProvider` needs justification or removal
   - New `/thinking-off` and `/thinking-on` slash commands
   - New `/effort-xhigh` convenience command for Opus 4.7

3. **Cleanup (OMO)**:
   - Audit hooks for v114/v115/v116 assumptions that are obsolete in v119
   - Remove stale comments referencing removed APIs (e.g., `budget_tokens` on Opus 4.7)
   - Consolidate duplicate Opus 4.6+/Opus 4.7 detection regexes

### Must Have

- Plugin preserves `{ type: "disabled" }` when caller explicitly sets it
- OMO `anthropic-effort` handles `xhigh` variant on Opus 4.7
- Provider gate prevents `effort`/`xhigh`/`thinking` from leaking to non-Anthropic providers (OpenWebUI etc.)
- Live API tests pass all permutations (4 models × 3 thinking modes × 4 effort levels = validate subset)
- OMO slash commands update settings without requiring restart
- Classifier truncation heuristic: zero false positives on normal short-response cases (greetings, confirmations)

### Must NOT Have (Guardrails)

- **MUST NOT** remove existing `max` variant handling (backward compat with OMO agents using `max`)
- **MUST NOT** auto-disable thinking (user-initiated only; Opus 4.7 without thinking is strictly worse than Sonnet 4.6 with thinking)
- **MUST NOT** apply Anthropic-specific params to OpenWebUI provider
- **MUST NOT** break `ANTHROPIC_AUTH_UPGRADE_EFFORT=0` escape hatch
- **MUST NOT** introduce new betas that require `querySource === "repl_main_thread"` (we strip that)
- **MUST NOT** remove existing live tests
- **MUST NOT** add npm dependencies
- **MUST NOT** emit new tengu telemetry events (we want to NOT be fingerprinted)

---

## Verification Strategy

### Test Decision
- **Infrastructure exists**: YES — plugin has 159 tests including live API, OMO has ~4000+ tests
- **Automated tests**: TDD for new plugin paths, tests-after for OMO hook additions
- **Framework**: `bun test`

### QA Policy
Each task has agent-executed verification:
- **Plugin changes**: live API curl test using recorded-then-replayed bodies with different `thinking` config
- **OMO hook changes**: unit tests + grep-based wiring checks
- **Slash commands**: tmux-based TUI execution with `capture-pane` evidence
- Evidence in `.sisyphus/evidence/task-{N}-*.txt`

---

## Execution Strategy

```
Wave 1 (Plugin-side, 3 tasks, start immediately):
├── T1: thinking: { type: "disabled" } passthrough (plugin)         [quick]
├── T2: [classifier-truncation-suspect] diagnostic (plugin)         [quick]
└── T3: Regression tests: thinking modes × models matrix           [unspecified-high]

Wave 2 (OMO-side, 4 tasks, depends on T1 behavior):
├── T4: anthropic-effort: add xhigh variant for Opus 4.7            [quick]   (depends: T1)
├── T5: Provider gate audit + remove "opencode" from isClaudeProvider if spurious  [quick]
├── T6: Slash commands /thinking-off, /thinking-on, /effort-xhigh   [unspecified-high]
└── T7: Hook cleanup — audit for v114-v116 obsolete code paths      [deep]

Wave FINAL (4 parallel reviews):
├── F1: Plan compliance audit (oracle)
├── F2: Code quality review (unspecified-high)
├── F3: Real manual QA via tmux (unspecified-high)
└── F4: Scope fidelity check (deep)
→ User okay required before closing
```

### Dependency Matrix

- **T1**: — (blocks T3, T4, F-wave)
- **T2**: — (blocks T3, F-wave)
- **T3**: T1, T2 (blocks F-wave)
- **T4**: T1 (blocks T6, F-wave)
- **T5**: — (blocks F-wave)
- **T6**: T4 (blocks F-wave)
- **T7**: — (blocks F-wave)

### Agent Dispatch Summary

- **Wave 1**: **3** — T1 → `quick`, T2 → `quick`, T3 → `unspecified-high`
- **Wave 2**: **4** — T4 → `quick`, T5 → `quick`, T6 → `unspecified-high`, T7 → `deep`
- **FINAL**: **4** — F1 → `oracle`, F2 → `unspecified-high`, F3 → `unspecified-high`, F4 → `deep`

---

## TODOs

- [x] 1. **Plugin: honor `thinking: { type: "disabled" }` when explicitly set**

  **What to do**:
  - File: `/home/cole/WebstormProjects/opencode-anthropic-auth/src/index.ts`
  - Find the thinking transform block (search `thinking.type` or `thinking.*adaptive`)
  - Current behavior: converts `"enabled"` → `"adaptive"` on Opus 4.7; always ensures thinking is set
  - New behavior: if caller explicitly sets `{ type: "disabled" }`, pass through untouched. Only transform when type is `"enabled"` or absent.
  - Add log line: `[thinking] caller-set disabled; passing through` when this branch fires

  **Must NOT do**:
  - Don't auto-disable thinking on any condition — explicit user/caller action only
  - Don't remove the `enabled → adaptive` conversion (still needed for Opus 4.7 API compat)
  - Don't change `thinking.display` defaulting (stays `summarized`)

  **Recommended Agent Profile**:
  - **Category**: `quick` — one-line condition addition
  - **Skills**: none

  **Parallelization**: Wave 1, blocks T3, T4. Independent of T2, T5, T7.

  **References**:
  - v119 line 45087: `alwaysThinkingEnabled` Zod schema
  - v119 line 209968: `if (H.alwaysThinkingEnabled === !1) return !1;` — how CC decides
  - v117 line 207616-207626: thinking type union `adaptive | enabled | disabled`

  **Acceptance Criteria**:
  - [ ] `grep -c '"disabled"' /home/cole/WebstormProjects/opencode-anthropic-auth/src/index.ts` — ≥ 1 new match for the passthrough branch
  - [ ] Live API test: `{ model: "claude-opus-4-7", thinking: { type: "disabled" }, ... }` returns 200
  - [ ] Live API test: `{ model: "claude-haiku-4-5", thinking: { type: "disabled" }, ... }` returns 200

  **QA Scenarios**:

  ```
  Scenario: Caller-set disabled thinking passes through untouched
    Tool: Bash
    Steps:
      1. cd /home/cole/WebstormProjects/opencode-anthropic-auth
      2. TOKEN=$(python3 -c "import json; print(json.load(open('/home/cole/.config/opencode/anthropic-accounts.json'))['accounts'][0]['accessToken'])")
      3. curl -sS --max-time 15 -o /tmp/resp.json -w '%{http_code}\n' https://api.anthropic.com/v1/messages \
         -H 'content-type: application/json' -H 'anthropic-version: 2023-06-01' \
         -H "authorization: Bearer $TOKEN" \
         -H 'anthropic-beta: oauth-2025-04-20,claude-code-20250219' \
         -H 'x-app: cli' \
         -d '{"model":"claude-opus-4-7","max_tokens":50,"thinking":{"type":"disabled"},"system":[{"type":"text","text":"x-anthropic-billing-header: cc_version=2.1.119.abc; cc_entrypoint=unknown; cch=00000;"},{"type":"text","text":"You are Claude Code, Anthropic official CLI for Claude."}],"messages":[{"role":"user","content":"say hi"}]}' | tee .sisyphus/evidence/task-1-disabled-opus47.txt
    Expected Result: HTTP 200 in the final line; response body contains valid message
    Failure Indicators: HTTP 400 with "thinking.type" in error message
    Evidence: .sisyphus/evidence/task-1-disabled-opus47.txt

  Scenario: Plugin log shows caller-set disabled branch fired
    Tool: Bash
    Steps:
      1. After T1 shipped + plugin rebuilt + OpenCode restarted, send a request with thinking.type=disabled
      2. grep -c '\[thinking\] caller-set disabled' ~/.config/opencode/anthropic-auth/logs/anthropic-auth.log | tee .sisyphus/evidence/task-1-log-grep.txt
    Expected Result: Count ≥ 1
    Failure Indicators: Count 0 (branch not firing)
    Evidence: .sisyphus/evidence/task-1-log-grep.txt
  ```

  **Commit**: NO (grouped with T2, T3 as Wave 1 commit)

- [x] 2. **Plugin: `[classifier-truncation-suspect]` diagnostic log**

  **What to do**:
  - File: `/home/cole/WebstormProjects/opencode-anthropic-auth/src/index.ts`
  - In the usage-extraction IIFE (search for `[usage]` log line), add a sibling log after extracting `stop_reason`
  - Heuristic condition: `output_tokens < 10 && stop_reason === "end_turn" && cacheReadTokens > 0 && !isAbort`
  - Rationale: real user-visible stops usually produce ≥10 tokens. Under 10 with `end_turn` (not `stop_sequence`, not `max_tokens`, not `tool_use`) + cache context loaded strongly suggests classifier-driven truncation.
  - Log: `[classifier-truncation-suspect] ${accountForUsage} model=${modelID}: out=${output} cache_read=${cacheRead} stop_reason=end_turn — possible classifier degradation`

  **Must NOT do**:
  - Don't emit a toast (too noisy, false positives possible)
  - Don't retry automatically (user should decide)
  - Don't fire on greetings — `cacheReadTokens > 0` filters the first-turn case (no cache yet)

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: none

  **Parallelization**: Wave 1, blocks T3. Independent of T1, T5, T7.

  **References**:
  - v119 line 345897-345904: classifier summary mode selector
  - v119 lines for `tengu_classifier_summary_heuristic_emit / _llm_emit`

  **Acceptance Criteria**:
  - [ ] `grep -c 'classifier-truncation-suspect' /home/cole/WebstormProjects/opencode-anthropic-auth/src/index.ts` ≥ 1
  - [ ] New unit test in `src/plugin/classifier-detection.test.ts` (pure function test of heuristic)
  - [ ] Zero-false-positive test: greeting "hi" (no cache, short response) does NOT match

  **QA Scenarios**:

  ```
  Scenario: Heuristic fires on short response with cache context
    Tool: Bash
    Steps:
      1. bun test src/plugin/classifier-detection.test.ts 2>&1 | tee .sisyphus/evidence/task-2-heuristic.txt
      2. Assert: 0 fail, ≥ 3 pass (positive case, negative-greeting case, negative-tool-use case)
    Expected Result: All tests pass
    Failure Indicators: Any fail
    Evidence: .sisyphus/evidence/task-2-heuristic.txt
  ```

  **Commit**: NO (Wave 1 grouped)

- [x] 3. **Plugin regression tests: thinking modes × models matrix**

  **What to do**:
  - File: `/home/cole/WebstormProjects/opencode-anthropic-auth/src/live.test.ts`
  - Add `describe("Live API — thinking modes")` block with cases:
    - Opus 4.7 + `{ type: "disabled" }` → 200
    - Opus 4.7 + `{ type: "adaptive" }` → 200
    - Opus 4.7 + `{ type: "enabled", budget_tokens: 1024 }` → 400 (confirms API rejection)
    - Sonnet 4.6 + `{ type: "disabled" }` → 200
    - Sonnet 4.6 + `{ type: "adaptive" }` → 200
    - Haiku 4.5 + `{ type: "disabled" }` → 200
    - Haiku 4.5 + `{ type: "enabled", budget_tokens: 1024 }` → 200 (older model still supports enabled)
  - Each test uses `it.skipIf(SKIP)` matching existing style

  **Must NOT do**:
  - Don't hammer the API (sleep between requests if rate-limited)
  - Don't hardcode account tokens in tests (use accounts.json pick)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high` — coordinating 7+ live API calls with rate awareness
  - **Skills**: none

  **Parallelization**: Wave 1, blocks F-wave. Depends on T1 + T2.

  **Acceptance Criteria**:
  - [ ] 7 new tests in live.test.ts
  - [ ] All 7 pass
  - [ ] No regressions in existing 159 tests

  **QA Scenarios**:

  ```
  Scenario: Thinking matrix tests pass
    Tool: Bash
    Steps:
      1. cd /home/cole/WebstormProjects/opencode-anthropic-auth
      2. bun test src/live.test.ts 2>&1 | tee .sisyphus/evidence/task-3-matrix.txt
      3. Count "thinking modes" passes: grep -c 'thinking modes.*✓\|type.*disabled.*✓' .sisyphus/evidence/task-3-matrix.txt
    Expected Result: Matrix block has 7 passes; total test count ≥ 166 (159 baseline + 7 new)
    Failure Indicators: Any fail in thinking-modes block
    Evidence: .sisyphus/evidence/task-3-matrix.txt
  ```

  **Commit**: YES — Wave 1 grouped commit
  - Message: `feat(plugin): thinking disabled passthrough + classifier-truncation diagnostic + test matrix`
  - Files: `src/index.ts`, `src/plugin/classifier-detection.test.ts`, `src/live.test.ts`
  - Push: `origin/master`
  - Pre-commit: `bun test && bun run build`

- [x] 4. **OMO: `anthropic-effort` add `xhigh` variant for Opus 4.7**

  **What to do**:
  - File: `/home/cole/WebstormProjects/forks/oh-my-opencode/src/hooks/anthropic-effort/hook.ts`
  - Current: only understands `max` variant; clamps to `high` for non-Opus-4.6+
  - New: add `xhigh` variant recognition
  - Logic:
    - If `message.variant === "xhigh"`:
      - If model is Opus 4.7 → keep as `xhigh`
      - If model is Opus 4.6 → clamp to `max` (highest available, still a step up)
      - Else → clamp to `high`
  - Extract an `isOpus47(modelID)` helper (mirror of existing `isOpus46OrNewer`)
  - Add to `MAX_VARIANT_BY_TIER`: `{ opus47: "xhigh", opus46: "max", default: "high" }`

  **Must NOT do**:
  - Don't change the `max` variant behavior (backward compat)
  - Don't apply to non-Claude providers (existing `isClaudeProvider` gate stays)
  - Don't touch the `INTERNAL_SKIP_AGENTS` list

  **Recommended Agent Profile**:
  - **Category**: `quick` — ~15-20 LOC change in one file
  - **Skills**: none

  **Parallelization**: Wave 2, blocks T6, F-wave. Depends on T1.

  **References**:
  - Current hook: `src/hooks/anthropic-effort/hook.ts` (93 LOC)
  - v117 skill docs line 483383: `xhigh` is CC default for coding on Opus 4.7
  - Plugin side: `src/index.ts` already auto-upgrades `high → xhigh` on Opus 4.7 (this task adds the variant-level control)

  **Acceptance Criteria**:
  - [ ] `grep -c 'xhigh' src/hooks/anthropic-effort/hook.ts` ≥ 2
  - [ ] New test: `max` variant on Opus 4.6 still produces `effort: max` (unchanged)
  - [ ] New test: `xhigh` variant on Opus 4.7 produces `effort: xhigh`
  - [ ] New test: `xhigh` variant on Haiku 4.5 clamps to `effort: high` with log warning
  - [ ] New test: `xhigh` variant on OpenWebUI provider → untouched (no effort injected)

  **Commit**: NO (Wave 2 grouped)

- [x] 5. **OMO: Provider gate audit — `"opencode"` in isClaudeProvider**

  **What to do**:
  - File: `/home/cole/WebstormProjects/forks/oh-my-opencode/src/hooks/anthropic-effort/hook.ts`
  - Line 7: `if (["anthropic", "google-vertex-anthropic", "opencode"].includes(providerID)) return true`
  - Investigate: does `providerID === "opencode"` exist in OpenCode's provider registry? It's ambiguous — could be OpenCode's own provider wrapper (acceptable) OR a routing shim that sends to non-Anthropic (bad).
  - Check: `grep -rn '"opencode"' ~/WebstormProjects/forks/opencode/packages/opencode/src/provider/`
  - If it's always an Anthropic-routing wrapper → keep
  - If it can route to OpenWebUI/OpenAI → remove (or add explicit sub-check)
  - Same-file audit: `google-vertex-anthropic` OK (dedicated Anthropic). `github-copilot` with Claude substring check also OK.

  **Must NOT do**:
  - Don't remove `"anthropic"` or `"google-vertex-anthropic"` (confirmed Anthropic)
  - Don't add providers without evidence they route to Anthropic

  **Recommended Agent Profile**:
  - **Category**: `quick` — grep + decision
  - **Skills**: none

  **Parallelization**: Wave 2, blocks F-wave. Independent of T4, T6, T7.

  **References**:
  - OpenCode provider registry: `~/WebstormProjects/forks/opencode/packages/opencode/src/provider/models.ts` and `provider.ts`

  **Acceptance Criteria**:
  - [ ] Evidence file with grep output of all `"opencode"` string usages in OpenCode's provider dir
  - [ ] Decision documented: keep or remove
  - [ ] If remove: test added for non-Anthropic provider passthrough

  **QA Scenarios**:

  ```
  Scenario: Provider routing investigation
    Tool: Bash
    Steps:
      1. grep -rn '"opencode"' ~/WebstormProjects/forks/opencode/packages/opencode/src/provider/ --include='*.ts' | tee .sisyphus/evidence/task-5-provider-grep.txt
      2. grep -rn 'providerID.*===.*"opencode"' ~/WebstormProjects/forks/opencode/packages/opencode/src/ --include='*.ts' | tee -a .sisyphus/evidence/task-5-provider-grep.txt
      3. Analyze: does the "opencode" providerID route to api.anthropic.com or elsewhere?
    Expected Result: Clear evidence of where requests go
    Evidence: .sisyphus/evidence/task-5-provider-grep.txt
  ```

  **Commit**: NO (Wave 2 grouped)

- [x] 6. **OMO slash commands: `/thinking-off`, `/thinking-on`, `/effort-xhigh`**

  **What to do**:
  - Directory: `/home/cole/WebstormProjects/forks/oh-my-opencode/src/features/builtin-commands/templates/`
  - Create 3 new template files following existing pattern (e.g., how `/handoff` is defined):
    - `thinking-off.ts` — sets `alwaysThinkingEnabled: false` in user config, emits confirmation
    - `thinking-on.ts` — deletes `alwaysThinkingEnabled` (reverts to default: enabled)
    - `effort-xhigh.ts` — sets session default `variant: xhigh` (Opus 4.7 only; warn on non-Opus-4.7)
  - Wire registrations alongside existing slash commands
  - Each command includes docstring showing: what it changes, which models it affects, how to undo

  **Must NOT do**:
  - Don't auto-restart OpenCode (config hot-reload only)
  - Don't change the command output format convention
  - Don't apply `xhigh` to non-Opus-4.7 models (show error instead)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high` — 3 new files + registration wiring
  - **Skills**: none

  **Parallelization**: Wave 2, blocks F-wave. Depends on T4.

  **References**:
  - Existing slash command pattern: `src/features/builtin-commands/templates/handoff.ts`
  - Registration: `src/features/builtin-commands/index.ts` (wherever templates are imported)

  **Acceptance Criteria**:
  - [ ] 3 new template files exist, each < 150 LOC
  - [ ] `bun run build` passes
  - [ ] Manual tmux test: each command executes, shows confirmation, updates config
  - [ ] `/effort-xhigh` on Haiku shows warning "not supported on this model"

  **QA Scenarios**:

  ```
  Scenario: /thinking-off updates config and persists
    Tool: interactive_bash (tmux)
    Steps:
      1. Restart OpenCode with new OMO build
      2. tmux new-session -d -s omo-cmd 'opencode'
      3. sleep 3
      4. tmux send-keys -t omo-cmd '/thinking-off' Enter
      5. sleep 2
      6. tmux capture-pane -t omo-cmd -e -p > .sisyphus/evidence/task-6-thinking-off.txt
      7. cat ~/.config/opencode/opencode.json | grep alwaysThinkingEnabled | tee -a .sisyphus/evidence/task-6-thinking-off.txt
    Expected Result: Capture shows success confirmation; opencode.json has "alwaysThinkingEnabled": false
    Failure Indicators: Command unknown OR config not updated
    Evidence: .sisyphus/evidence/task-6-thinking-off.txt

  Scenario: /effort-xhigh rejects non-Opus-4.7 model
    Tool: tmux
    Steps:
      1. Switch model to claude-haiku-4-5
      2. tmux send-keys '/effort-xhigh' Enter
      3. Capture output
    Expected Result: Warning message "xhigh only supported on Opus 4.7"
    Failure Indicators: Silent application to Haiku
    Evidence: .sisyphus/evidence/task-6-xhigh-haiku.txt
  ```

  **Commit**: NO (Wave 2 grouped)

- [x] 7. **OMO hook cleanup: audit for v114-v116 obsolete code paths**

  **What to do**:
  - Grep all OMO hooks for references to:
    - `budget_tokens` used on Opus 4.6 / 4.7 (removed in v117+)
    - `thinking: { type: "enabled" }` assumed as default (was pre-v114; now `adaptive` default)
    - Hardcoded 200K context limits for models that have 1M
    - References to `cch=00000` as a static requirement (it's dynamic now)
    - Beta headers removed from v119 (compare to current list)
  - For each hit: decide keep (legacy-model support), remove (dead), or update (stale comment)
  - Write findings to `.sisyphus/evidence/task-7-cleanup-audit.md`

  **Must NOT do**:
  - Don't delete legacy-model code paths (users might still use Sonnet 4.5, Haiku 3.5)
  - Don't change behavior; only remove/update comments and dead code

  **Recommended Agent Profile**:
  - **Category**: `deep` — systematic audit across 60+ hook files
  - **Skills**: none

  **Parallelization**: Wave 2, blocks F-wave. Independent of T4, T5, T6.

  **Acceptance Criteria**:
  - [ ] Audit report exists at `.sisyphus/evidence/task-7-cleanup-audit.md` with all findings
  - [ ] At least 3 concrete cleanups performed (renames, comment fixes, dead branch removal)
  - [ ] `bun test` in OMO — no regressions
  - [ ] `bun run build` — passes

  **QA Scenarios**:

  ```
  Scenario: No obsolete budget_tokens references remain for 4.6+
    Tool: Bash
    Steps:
      1. cd /home/cole/WebstormProjects/forks/oh-my-opencode
      2. grep -rn 'budget_tokens' src/ --include='*.ts' | grep -v '\.test\.' | grep -v 'older model\|sonnet-4-5\|legacy' | tee .sisyphus/evidence/task-7-budget-tokens.txt
      3. Manual review: each remaining match is justified (legacy model path)
    Expected Result: Every remaining match clearly gated on older-model detection
    Failure Indicators: Any unconditional use of budget_tokens in active code paths
    Evidence: .sisyphus/evidence/task-7-budget-tokens.txt

  Scenario: Stale 200K context assumptions removed
    Tool: Bash
    Steps:
      1. grep -rn '200_000\|200000' src/ --include='*.ts' | grep -v '\.test\.' | grep -v 'DEFAULT_ANTHROPIC_ACTUAL_LIMIT' | tee .sisyphus/evidence/task-7-200k.txt
      2. Review: only DEFAULT_ANTHROPIC_ACTUAL_LIMIT (our constant) and Haiku/legacy-tier references should remain
    Expected Result: All 200K references are either the constant or clearly gated on models that actually have 200K
    Failure Indicators: Hardcoded 200K for models that now have 1M
    Evidence: .sisyphus/evidence/task-7-200k.txt

  Scenario: Build + existing tests pass after cleanup
    Tool: Bash
    Steps:
      1. cd /home/cole/WebstormProjects/forks/oh-my-opencode
      2. bun run build 2>&1 | tail -3
      3. bun test 2>&1 | tail -5
    Expected Result: 0 errors, baseline test pass count maintained
    Failure Indicators: Build failures OR new test failures
    Evidence: .sisyphus/evidence/task-7-build-test.txt
  ```

  **Commit**: YES — Wave 2 grouped commit
  - Message: `feat(omo): xhigh variant + slash commands + provider gate audit + v119 cleanup`
  - Push: `fork/feat/event-driven-task-completion`

---

## Final Verification Wave (MANDATORY — after ALL implementation tasks)

- [ ] F1. **Plan Compliance Audit** — `oracle`

  **QA Scenarios**:

  ```
  Scenario: All Must Have grep-verified
    Tool: Bash
    Steps:
      1. cd /home/cole/WebstormProjects/opencode-anthropic-auth && grep -c 'caller-set disabled\|classifier-truncation-suspect' src/index.ts | tee -a .sisyphus/evidence/final-f1.txt
      2. cd /home/cole/WebstormProjects/forks/oh-my-opencode && grep -c 'xhigh' src/hooks/anthropic-effort/hook.ts | tee -a .sisyphus/evidence/final-f1.txt
      3. ls src/features/builtin-commands/templates/thinking-off.ts src/features/builtin-commands/templates/thinking-on.ts src/features/builtin-commands/templates/effort-xhigh.ts | tee -a .sisyphus/evidence/final-f1.txt
    Expected Result: All greps ≥1; all 3 files exist
    Evidence: .sisyphus/evidence/final-f1.txt
  ```

  **VERDICT format**: `Must Have [N/N] | Must NOT Have [N/N] | Evidence [N/N] | VERDICT`

- [ ] F2. **Code Quality Review** — `unspecified-high`

  **QA Scenarios**:

  ```
  Scenario: Both repos build + test clean
    Tool: Bash
    Steps:
      1. cd /home/cole/WebstormProjects/opencode-anthropic-auth && bun run build 2>&1 | tail -3 | tee .sisyphus/evidence/final-f2-plugin-build.txt
      2. bun test 2>&1 | tail -5 | tee .sisyphus/evidence/final-f2-plugin-tests.txt
      3. cd /home/cole/WebstormProjects/forks/oh-my-opencode && bun run build 2>&1 | tail -3 | tee .sisyphus/evidence/final-f2-omo-build.txt
      4. bun test src/hooks/anthropic-effort src/features/builtin-commands 2>&1 | tail -5 | tee .sisyphus/evidence/final-f2-omo-tests.txt
    Expected Result: 0 build errors in both; test fail count ≤ baseline
    Evidence: 4 evidence files
  ```

  **VERDICT format**: `Plugin build [PASS/FAIL] | Plugin tests [N pass/N fail] | OMO build [PASS/FAIL] | OMO tests [N pass/N fail] | VERDICT`

- [ ] F3. **Real Manual QA** — `unspecified-high`

  **QA Scenarios**:

  ```
  Scenario: /thinking-off and /thinking-on round-trip
    Tool: tmux
    Steps:
      1. Rebuild both plugin and OMO
      2. Restart OpenCode
      3. tmux session: run /thinking-off, send message, verify response comes back without thinking
      4. Run /thinking-on, send message, verify response includes thinking
      5. Capture all three pane states
    Evidence: .sisyphus/evidence/final-f3-thinking-roundtrip.txt

  Scenario: Opus 4.7 xhigh effort visible in log
    Tool: Bash
    Steps:
      1. Send a complex coding request on Opus 4.7
      2. tail ~/.config/opencode/anthropic-auth/logs/anthropic-auth.log | grep 'upgraded effort\|effort.*xhigh' | tee .sisyphus/evidence/final-f3-xhigh.txt
    Expected Result: Log shows effort was xhigh

  Scenario: OpenWebUI provider request does NOT include effort/thinking
    Tool: Bash
    Steps:
      1. Switch to OpenWebUI provider
      2. Send request
      3. Check dumped body — no "effort" or "thinking" fields
    Evidence: .sisyphus/evidence/final-f3-openwebui-clean.txt
  ```

- [ ] F4. **Scope Fidelity Check** — `deep`

  **QA Scenarios**:

  ```
  Scenario: Only in-scope files touched in both repos
    Tool: Bash
    Steps:
      1. cd /home/cole/WebstormProjects/opencode-anthropic-auth && git rev-parse HEAD > .sisyphus/evidence/baseline-plugin.txt && git log --oneline HEAD..HEAD | wc -l (capture baseline before starting)
      2. Actually: capture baselines BEFORE T1 starts. For F4: use those baselines.
      3. BASE_PLUGIN=$(cat .sisyphus/evidence/baseline-plugin.txt) && git diff $BASE_PLUGIN..HEAD --name-only | sort | tee .sisyphus/evidence/final-f4-plugin-files.txt
      4. Same for OMO
      5. Verify only expected files: plugin = src/index.ts, src/plugin/classifier-detection.test.ts, src/live.test.ts. OMO = src/hooks/anthropic-effort/hook.ts, src/features/builtin-commands/templates/{thinking-off,thinking-on,effort-xhigh}.ts, any test files
    Expected Result: Diff contains only expected files
    Failure Indicators: Changes to atlas, hephaestus, compaction, or other out-of-scope hooks
    Evidence: final-f4-plugin-files.txt + final-f4-omo-files.txt
  ```

---

## Pre-Execution: Baseline Capture (MANDATORY — run BEFORE T1)

```bash
# Plugin repo
cd /home/cole/WebstormProjects/opencode-anthropic-auth
mkdir -p .sisyphus/evidence
git rev-parse HEAD > .sisyphus/evidence/baseline-plugin.txt
bun test 2>&1 | tail -3 | tee .sisyphus/evidence/baseline-plugin-tests.txt

# OMO repo
cd /home/cole/WebstormProjects/forks/oh-my-opencode
mkdir -p .sisyphus/evidence
git rev-parse HEAD > .sisyphus/evidence/baseline-omo.txt
bun test src/hooks/anthropic-effort src/features/builtin-commands 2>&1 | tail -3 | tee .sisyphus/evidence/baseline-omo-tests.txt
```

F-wave uses `$(cat .sisyphus/evidence/baseline-*.txt)..HEAD` instead of `HEAD~N..HEAD` to isolate this plan's changes.

---

## Commit Strategy

- **Wave 1** (plugin): single commit after T1+T2+T3
  - `feat(plugin): thinking disabled passthrough + classifier-truncation diagnostic + live test matrix`
  - Push: `origin/master`

- **Wave 2** (OMO): single commit after T4+T5+T6+T7
  - `feat(omo): xhigh variant + slash commands + provider gate audit + v119 cleanup`
  - Push: `fork/feat/event-driven-task-completion`

Pre-commit hooks on both: `bun test && bun run build` must pass.

---

## Success Criteria

### Verification Commands

```bash
# Plugin
cd /home/cole/WebstormProjects/opencode-anthropic-auth
bun test                                    # ≥ 166 pass (159 baseline + 7 new)
bun run build                               # 0 errors
grep -c '\[thinking\] caller-set disabled' src/index.ts      # ≥ 1
grep -c 'classifier-truncation-suspect' src/index.ts         # ≥ 1

# OMO
cd /home/cole/WebstormProjects/forks/oh-my-opencode
bun run build                               # 0 errors
bun test src/hooks/anthropic-effort src/features/builtin-commands  # all pass
grep -c 'xhigh' src/hooks/anthropic-effort/hook.ts          # ≥ 2
ls src/features/builtin-commands/templates/thinking-off.ts \
   src/features/builtin-commands/templates/thinking-on.ts \
   src/features/builtin-commands/templates/effort-xhigh.ts  # all exist

# Manual QA (tmux)
opencode                                   # restart to load new builds
# /thinking-off                            # verify command works
# /effort-xhigh                            # verify rejects non-Opus-4.7
# send Opus 4.7 request                    # verify log shows effort=xhigh
```

### Final Checklist

- [ ] All Must Have items present
- [ ] All Must NOT Have items absent
- [ ] Pre-Execution baselines captured
- [ ] Plugin: 166+ tests pass, build clean, 7 new live tests added
- [ ] OMO: existing tests pass + new xhigh tests added
- [ ] 3 new slash commands working via tmux QA
- [ ] Provider gate investigation documented
- [ ] v119 cleanup audit file exists with at least 3 concrete cleanups
- [ ] Both repos committed + pushed
- [ ] F1-F4 reviews APPROVED
- [ ] User gave explicit okay
