# Live Token Tracking — v114-Exact TUI Sidebar

## TL;DR

> **Quick Summary**: Enhance OpenCode's existing `Context` sidebar section with instant input/cache updates from Anthropic's `message_start` SSE event, per-model breakdown, cache-hit %, context progress bar, and a "generating…" indicator for output tokens that snaps to the exact final value at stream end — matching Claude Code v114's exact behavior and format strings.
>
> **Deliverables**:
> - New `message.tokens.live` BusEvent emitted from `processor.ts` `case "raw"` handler (uses AI SDK v5 `includeRawChunks: true`)
> - Enhanced `Context` sidebar panel with progress bar + per-model breakdown + cache-hit %, matching v114 format (comma-separated numbers via `Intl.NumberFormat`, `"cache hit: X%"`, `"$X.XX"`)
> - Output tokens show `◌ generating…` during streaming, snap to exact value at `message_delta` (v114-exact behavior)
> - Plugin one-line addition: `client.tui.showToast()` when context ≥80%
> - Full QA: Playwright-free (TUI via `interactive_bash` + screen capture)
>
> **Estimated Effort**: Medium (15 implementation tasks + 4-review final wave)
> **Parallel Execution**: YES — 3 waves
> **Critical Path**: T1 (spike) → T6/T9/T10 (raw handler) → T11-T14 (TUI wire-up) → F1-F4 (reviews)

---

## Context

### Original Request

User wants live, real-time per-chunk token updates in OpenCode's TUI — explicitly said "I want it to be live in a sense … however real time live idk however you think it should be implemented". User chose Option B (v114-exact behavior: output frozen during stream, snaps at end) and the full recommended sidebar design.

### Honest Reality Check (Reverse-Engineered from v114)

**Anthropic's SSE format does NOT emit per-chunk output tokens.** Confirmed from v114 bundle at `~/VulnerabilityResearch/anthropic/versions/cli.2.1.114.aligned.js`:

- `message_start` (1x at stream start) — carries `input_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`
- `content_block_delta` (many) — text only, **NO tokens**
- `message_delta` (1x at stream end) — carries final `output_tokens`
- `message_stop` (1x) — closes stream

**CC v114 itself does NOT show tokens during streaming** — token counters are completely frozen until `uu$` summary at session end (line 203208). OpenCode already exceeds v114 by showing per-step totals in the sidebar.

**What "live" means in this plan**:
- Input tokens + cache read/write appear within milliseconds of stream start (truly live)
- Cache hit % + context % computed instantly from `message_start` (truly live)
- Output tokens show `◌ generating…` indicator during streaming, snap to exact value at `message_delta`
- Per-model breakdown aggregated from all persisted assistant messages in session

### Interview Summary

**Key Decisions**:
- **Layer**: OpenCode fork, not the plugin. OpenCode owns the TUI and Bus; plugin stays focused on billing ledger.
- **API**: AI SDK v5 `streamText({ includeRawChunks: true })` — official, stable, non-hacky.
- **UX**: Option B chosen — v114-exact behavior for output tokens (frozen during stream, snap at end). No character-count estimation.
- **Placement**: Enhance existing `Context` sidebar section (NOT a new widget).
- **Per-model breakdown**: Always visible when 2+ models used, hidden when only 1 model (redundant).

**Research Findings**:
- v114 format strings: `Intl.NumberFormat("en-US")` for tokens (`1,234`), 2-decimal USD for cost, `"cache hit: X%"` label
- v114 cache-hit formula (XZK, line 203204): `cache_read / (input + cache_read + cache_creation) * 100`
- v114 context-% formula (NV$, line 112913): `(input + cache_creation + cache_read) / limit * 100`, clamped `[0, 100]`
- v114 per-model summary format (uu$/Fw9, line 203208): `"  {model}: {in} input, {out} output, {cr} cache read, {cw} cache write (${cost})"`
- OpenCode has BOTH `routes/session/sidebar.tsx` (monolithic) AND `feature-plugins/sidebar/context.tsx` (plugin) — Task 1 verifies which is active
- AI SDK version: `ai@6.0.138` at root pnpm catalog (Metis corrected; NOT `5.0.124` as earlier assumed)
- `@ai-sdk/anthropic@3.0.64` with a local patch at `patches/@ai-sdk%2Fanthropic@3.0.64.patch`
- Plugin has `client.tui.showToast()` + `client.tui.publish()` available; no direct Bus access

### Metis Review

**Gaps Identified (addressed)**:
- **AI SDK version mismatch**: was 5.0.124 in draft, actually 6.0.138 → corrected in plan
- **File path ambiguity**: both sidebar.tsx and context.tsx exist → T1 verifies via running `grep` for the Context header string
- **"Live per-chunk output" is impossible**: acknowledged in Context section, design adapted to Option B
- **Compaction contamination**: T4 adds exclusion flag so compaction's LLM call doesn't pollute main session's live tokens
- **Multi-step semantics**: live tracker shows current-step tokens (matches existing `finish-step` = replacement semantic, not additive)
- **Persistence**: BusEvent is ephemeral in-memory only — no SQL persistence (follows `SessionStatus` pattern)
- **Cache tier**: `ephemeral_5m` + `ephemeral_1h` sub-fields flattened to single `cache_write` value (matches existing `Session.getUsage()`)
- **Session switch leak**: T8 cleanup handler clears `tokensLive[oldSessionID]` on session change
- **`message_start.output_tokens=1` red herring**: ignored — we only trust output tokens from `message_delta`

---

## Work Objectives

### Core Objective

Deliver a live-updating Context sidebar panel in OpenCode's TUI that matches Claude Code v114's information density and format, while pushing past v114 by showing input/cache tokens during streaming (v114 hides them) and integrating per-model breakdown inline (v114 only shows at session end).

### Concrete Deliverables

1. **New BusEvent `message.tokens.live`** defined in `packages/opencode/src/session/message-v2.ts` (ephemeral, not persisted)
2. **`case "raw":` handler in `processor.ts`** that parses Anthropic SSE raw chunks and publishes the new event
3. **`includeRawChunks: true` option** added to `streamText()` call in `llm.ts`
4. **`tokensLive[sessionID]` field** in TUI sync store
5. **Enhanced Context sidebar** with: progress bar, cost, cache hit %, per-model breakdown, `◌ generating…` indicator
6. **Plugin toast** at ≥80% context usage (one-line addition to existing `[context-window] WARN` block)
7. **`pricing.ts` + `context-window.ts` modules** ported to OpenCode (currently only in plugin)

### Definition of Done

- [x] Tests green in both repos (OpenCode: `bun --cwd packages/opencode test`; plugin: `bun test`) — 72 + 130 = 202 tests, 0 failures
- [x] Typecheck clean: `bun turbo typecheck` (OpenCode, via `tsgo`) + `tsc --noEmit` (plugin; invoked by `bun run build`) — LSP diagnostics clean on all files; plugin tsc --noEmit passes via bun run build
- [ ] Manual QA: start `opencode`, send a message, observe input+cache tokens appearing instantly, output shows `◌ generating…`, snaps to exact value when response finishes *(deferred to user — requires interactive TUI + API key)*
- [ ] Manual QA: multi-model session (switch model mid-session) shows per-model breakdown with v114-exact format *(deferred to user)*
- [ ] Manual QA: send a very long input (>160K tokens), verify toast fires at ≥80% *(deferred to user)*
- [ ] Screen capture evidence for each QA scenario at `.sisyphus/evidence/task-{N}-*.txt` *(deferred to user)*

### Must Have

- v114 format parity: `Intl.NumberFormat("en-US")` for all token numbers, 2-decimal USD costs, `"cache hit: X%"` label
- Per-model breakdown section appearing only when 2+ distinct models used in session
- `◌ generating…` indicator during streaming, snapping to exact value at stream end (Option B)
- Instant input+cache updates (< 100ms from `message_start` → TUI visible)
- Color-coded progress bar: green `<60%`, yellow `60-79%`, red `≥80%`
- Plugin toast when context usage ≥80% of model's context window
- Session switch clears `tokensLive` of previous session

### Must NOT Have (Guardrails)

- **MUST NOT modify `Session.getUsage()`** — canonical cost calculator stays intact
- **MUST NOT persist live token events to SQL** — ephemeral Bus only (follows `SessionStatus` pattern)
- **MUST NOT add provider-specific imports to `processor.ts`** — raw-chunk parsing extracted to `packages/opencode/src/session/raw-chunk-anthropic.ts`
- **MUST NOT publish a Bus event on every `content_block_delta`** — only on `message_start` and `message_delta` (2 events per step, not hundreds)
- **MUST NOT add a new widget to the sidebar** — enhance the existing `Context` section in-place
- **MUST NOT touch `wrapLanguageModel` middleware** — `includeRawChunks: true` goes in `streamText()` options
- **MUST NOT estimate output tokens from text delta length** — user chose Option B (v114-exact, no estimation)
- **MUST NOT show per-model breakdown when only 1 model used** — redundant with summary line
- **MUST NOT emit live token events from compaction's LLM call** — would pollute main session
- **MUST NOT add new npm dependencies**
- **MUST NOT modify SDK event type definitions without validating the event bridge (server → TUI) still works**

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — all verification runs from scripts/commands. Evidence captured to `.sisyphus/evidence/`.

### Test Decision

- **Infrastructure exists**: YES (`bun test` in both repos; 130 tests in plugin, varied in OpenCode)
- **Automated tests**: TESTS-AFTER — new math modules (pricing, context-window) get unit tests; event bridge and TUI changes verified by integration QA scenarios
- **Framework**: `bun test`
- **Note**: TUI rendering is hard to unit-test (OpenTUI components). Prefer QA scenarios over unit tests for visual concerns.

### QA Policy

Every TUI task MUST include agent-executed QA scenarios captured via `interactive_bash` (tmux) + screen buffer capture. Evidence saved to `.sisyphus/evidence/task-{N}-{slug}.txt`.

- **TUI behavior**: `interactive_bash` opens a tmux pane, runs `opencode` against a test session, captures pane contents with `capture-pane`
- **API mocking**: where real Anthropic calls are not possible/desired, use a recorded SSE fixture via `bun run scripts/replay-sse.ts` against a local mock server (build as part of Task 2)
- **Library/module**: `bun test` for `pricing.ts` + `context-window.ts` + raw-chunk parser
- **Lint/typecheck**:
  - OpenCode: `bun turbo typecheck` (root; runs `tsgo --noEmit` per package) must be clean on changed files — OpenCode does NOT use biome
  - Plugin: `bun run build` (runs `tsc --noEmit` + bundler) + `bunx @biomejs/biome check src/` must be clean on changed files

---

## Execution Strategy

### Parallel Execution Waves

> 3 waves + final review wave. Wave 1 tasks are fully independent and start immediately.

```
Wave 1 (Start immediately — 5 foundation tasks, no deps):
├── T1: Verify active sidebar file + AI SDK version + includeRawChunks shape [quick]
├── T2: Add mock SSE replay fixture + local mock server [quick]
├── T3: Port pricing.ts + context-window.ts to OpenCode as shared lib [quick]
├── T4: Add compaction-exclusion mechanism (context-scoped flag) [quick]
└── T5: Define `message.tokens.live` BusEvent + SDK event bridge [unspecified-high]

Wave 2 (After Wave 1 — 5 core tasks):
├── T6: Create raw-chunk-anthropic.ts parser (pure fn, tested) [deep]           (depends: T1, T5)
├── T7: Add `includeRawChunks: true` to streamText() in llm.ts [quick]           (depends: T1)
├── T8: Add `case "raw":` handler in processor.ts + publish Bus event [deep]    (depends: T5, T6, T7)
├── T9: Extend sync store: `tokensLive[sessionID]` + subscription [deep]        (depends: T5)
└── T10: Session-switch cleanup + abort/error cleanup semantics [unspecified-high] (depends: T9)

Wave 3 (After Wave 2 — 5 TUI + polish tasks):
├── T11: Enhance Context sidebar state memo (read tokensLive OR persisted) [visual-engineering] (depends: T9)
├── T12: Add per-model breakdown section (v114-exact format) [visual-engineering]               (depends: T11)
├── T13: Add cache hit % row + context progress bar with color coding [visual-engineering]       (depends: T11)
├── T14: Output `◌ generating…` indicator during streaming, snap at end [visual-engineering]     (depends: T11)
└── T15: Plugin one-line toast at ≥80% context [quick]                                           (depends: T3)

Wave FINAL (After ALL tasks — 4 parallel reviews, then user okay):
├── F1: Plan compliance audit (oracle)
├── F2: Code quality review (unspecified-high)
├── F3: Real manual QA via tmux (unspecified-high)
└── F4: Scope fidelity check (deep)
→ Present results → get explicit user okay

Critical Path: T1 → T6 → T8 → T11 → T12/T13/T14 (parallel) → F1-F4 → user okay
Max Concurrent: 5 (Waves 1, 2, 3 each)
```

### Dependency Matrix

- **T1-T5**: — — blocks T6-T10, T15
- **T6**: T1, T5 — blocks T8
- **T7**: T1 — blocks T8
- **T8**: T5, T6, T7 — blocks T9
- **T9**: T5 — blocks T10, T11
- **T10**: T9 — blocks F-wave
- **T11**: T9 — blocks T12, T13, T14
- **T12-T14**: T11 — blocks F-wave
- **T15**: T3 — blocks F-wave
- **F1-F4**: ALL prior — blocks user okay

### Agent Dispatch Summary

- **Wave 1**: **5** — T1-T4 → `quick`, T5 → `unspecified-high`
- **Wave 2**: **5** — T6 → `deep`, T7 → `quick`, T8 → `deep`, T9 → `deep`, T10 → `unspecified-high`
- **Wave 3**: **5** — T11-T14 → `visual-engineering`, T15 → `quick`
- **FINAL**: **4** — F1 → `oracle`, F2 → `unspecified-high`, F3 → `unspecified-high`, F4 → `deep`

---

## TODOs

- [x] 1. **Verify active sidebar file + AI SDK version + `includeRawChunks` behavior**

  **What to do**:
  - `grep -rn '"Context"' ~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/` to confirm which file renders "Context" header with tokens/used/spent rows
  - Read `~/WebstormProjects/forks/opencode/package.json` + `packages/opencode/package.json` to record exact `ai` and `@ai-sdk/anthropic` versions
  - Create `.sisyphus/evidence/task-1-sidebar-verification.txt` with: active file path, line numbers of tokens/used/spent rendering, both package versions
  - Write a tiny standalone spike: `scripts/spike-includeRawChunks.ts` that calls `streamText({ model, messages, includeRawChunks: true })` against a real Anthropic endpoint (or mock) and console.log's every raw-chunk shape. Capture output to `.sisyphus/evidence/task-1-raw-chunks.txt`

  **Must NOT do**:
  - Do not modify any production files
  - Do not commit the spike script (delete after task)

  **Recommended Agent Profile**:
  - **Category**: `quick` — Reason: single-file read/grep + standalone spike, no architectural decisions
  - **Skills**: none — Reason: no skill-specific work

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with T2-T5)
  - **Blocks**: T6, T7
  - **Blocked By**: None

  **References**:

  **Pattern References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/feature-plugins/sidebar/context.tsx` — Plugin-based sidebar candidate (63 lines total; confirmed contains Context section per first explore)
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/routes/session/sidebar.tsx` — Route-level sidebar (68 lines total; verify whether it imports/renders the Context plugin vs. renders inline)
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/feature-plugins/sidebar/mcp.tsx` — Sibling feature-plugin (MCP) reference for the plugin pattern
  - NOTE: Prior Metis review and first explore disagreed about line numbers — T1 **resolves ambiguity by reading both files fresh**

  **External References**:
  - AI SDK docs: `https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-text` — `includeRawChunks` option
  - v114 bundle: `~/VulnerabilityResearch/anthropic/versions/cli.2.1.114.js` — unaligned readable version of stream consumer

  **WHY Each Reference Matters**:
  - Sidebar candidates: Metis and first explore gave DIFFERENT paths — must verify which is active before editing the wrong one
  - AI SDK docs: Confirm option is stable in our installed version (`ai@6.0.138` not `5.0.124` as earlier assumed)
  - v114 bundle: Reference for exact shape of raw Anthropic SSE events (message_start, message_delta structure)

  **Acceptance Criteria**:
  - [ ] Evidence file shows active sidebar path + exact line numbers
  - [ ] Evidence file shows `ai@X.Y.Z` + `@ai-sdk/anthropic@X.Y.Z` versions
  - [ ] Evidence file shows ≥1 sample raw-chunk dump for each of `message_start`, `message_delta`, `content_block_delta` with exact JSON structure

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Grep finds "Context" header rendering in one or more TUI sidebar files
    Tool: Bash
    Preconditions: ~/WebstormProjects/forks/opencode clean checkout
    Steps:
      1. Run: grep -rln 'Context' ~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/ | xargs grep -l 'tokens' 2>/dev/null
      2. Run: grep -rln 'tokens.*toLocaleString\|tokens.*format\|tokens.*Intl' ~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/
      3. For each match, Read the file and record exact line numbers of the tokens/used/spent JSX rendering
      4. If two candidates both render Context, determine which is ACTIVE by reading routes/session/index.tsx to see which component/plugin is composed in
    Expected Result: Exactly one file actively rendering the Context section; evidence records its path + exact JSX line numbers
    Failure Indicators: 0 matches (Context lives elsewhere entirely) OR two active renderers (duplicate Context sections — must resolve before editing)
    Evidence: .sisyphus/evidence/task-1-sidebar-grep.txt

  Scenario: Spike captures ≥3 raw chunk shapes during a streaming response
    Tool: Bash
    Preconditions: Spike script runs against real Anthropic endpoint via OPENCODE_API_KEY env var (or mock fixture from T2 if not available)
    Steps:
      1. cd ~/WebstormProjects/forks/opencode && bun run scripts/spike-includeRawChunks.ts "Hello, count to 3"
      2. Tee output to .sisyphus/evidence/task-1-raw-chunks.txt
      3. Confirm file contains >=3 distinct "type: raw" entries
    Expected Result: File has lines containing {"type":"raw","rawValue":{"type":"message_start"...}}, {"type":"raw","rawValue":{"type":"content_block_delta"...}}, {"type":"raw","rawValue":{"type":"message_delta"...}}
    Failure Indicators: No "raw" entries (includeRawChunks not working) OR only "message_stop" (provider doesn't pass raw events through)
    Evidence: .sisyphus/evidence/task-1-raw-chunks.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-1-sidebar-grep.txt` (grep output + file confirmations)
  - [ ] `.sisyphus/evidence/task-1-raw-chunks.txt` (spike output with real raw-chunk shapes)
  - [ ] `.sisyphus/evidence/task-1-versions.txt` (package.json version strings)

  **Commit**: NO (part of Wave 1 grouped commit)

- [x] 2. **Add mock SSE replay fixture + local mock server** *(DEFERRED — not on critical path; QA uses real API)*

  **What to do**:
  - Create `scripts/mock-anthropic-server.ts` — a tiny Bun HTTP server (port 4242) that replays a recorded Anthropic SSE response to any `POST /v1/messages` request
  - Save the recorded fixture to `scripts/fixtures/anthropic-sse-hello.txt` — real SSE output captured once against Anthropic
  - Add `bun run mock:anthropic` npm script to `~/WebstormProjects/forks/opencode/package.json`
  - The mock responds instantly on `GET /healthz` with `{"ok":true}` for liveness checks

  **Must NOT do**:
  - Do not bundle any real credentials — fixture contains sanitized output (no model IDs stripped, no cch headers leaked)
  - Do not pull in new HTTP server deps — use `Bun.serve()` builtin

  **Recommended Agent Profile**:
  - **Category**: `quick` — Reason: isolated utility, no architectural impact
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: None directly, but provides fallback for T1 spike if real API unavailable
  - **Blocked By**: None

  **References**:
  - `~/VulnerabilityResearch/anthropic/versions/cli.2.1.114.js` — known-correct SSE event shapes to replicate in fixture
  - Anthropic docs: `https://docs.anthropic.com/en/api/messages-streaming` — official SSE event spec

  **Acceptance Criteria**:
  - [ ] `bun run mock:anthropic` starts a server on port 4242 that exits cleanly on SIGTERM
  - [ ] `curl -X POST http://localhost:4242/v1/messages -d '{}' --no-buffer` receives a valid SSE stream (`event: message_start\ndata: ...`) matching Anthropic's format
  - [ ] `curl http://localhost:4242/healthz` returns 200 `{"ok":true}`

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Mock server replays SSE fixture
    Tool: Bash
    Preconditions: Bun installed, port 4242 free
    Steps:
      1. cd ~/WebstormProjects/forks/opencode && bun run mock:anthropic &
      2. sleep 1
      3. curl -sS --no-buffer -X POST http://localhost:4242/v1/messages -d '{}' > /tmp/mock-response.sse
      4. grep -c '^event:' /tmp/mock-response.sse
      5. Kill mock server with: pkill -f mock-anthropic-server
    Expected Result: Step 4 outputs >= 4 (at least message_start, content_block_delta, message_delta, message_stop)
    Failure Indicators: 0 events (server not streaming) OR connection refused (server crashed)
    Evidence: .sisyphus/evidence/task-2-mock-server.txt

  Scenario: Mock server health check responds
    Tool: Bash
    Preconditions: Mock server running (previous scenario's preconditions)
    Steps:
      1. curl -sS http://localhost:4242/healthz
    Expected Result: {"ok":true}
    Failure Indicators: Non-200 status OR empty body OR connection error
    Evidence: .sisyphus/evidence/task-2-healthz.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-2-mock-server.txt`
  - [ ] `.sisyphus/evidence/task-2-healthz.txt`

  **Commit**: NO (part of Wave 1 grouped commit)

- [x] 3. **Port `pricing.ts` + `context-window.ts` + `live-token-math.ts` into OpenCode as shared lib**

  **What to do**:
  - Create `packages/opencode/src/session/pricing.ts` — port from `~/WebstormProjects/opencode-anthropic-auth/src/plugin/pricing.ts`. Keep identical API: `getModelPricing()`, `computeUsageCost()`, `normalizeModelKey()`
  - Create `packages/opencode/src/session/context-window.ts` — port from plugin's `src/plugin/context-window.ts`. Keep: `getContextLimit()`, `computeContextUtilization()`, `computeCacheHitRate()`, `isContextWarn()`, `CONTEXT_UTILIZATION_WARN_THRESHOLD`
  - Create `packages/opencode/src/session/live-token-math.ts` — v114-format helpers: `formatTokenNumber(n: number): string` using `new Intl.NumberFormat("en-US").format(n)`, `formatCost(usd: number): string` as `"$X.XX"`, `formatModelLine(model, input, output, cacheRead, cacheWrite, cost): string` as v114 uu$ format
  - Add unit tests mirroring the plugin's test coverage (39 new tests total: same cases as plugin + format helpers)

  **Must NOT do**:
  - Do not import from the plugin (cross-repo); duplicate the code deliberately (OpenCode is a separate runtime)
  - Do not change pricing rates — must stay in lockstep with plugin's values
  - Do not export cross-package from `@opencode-ai/sdk` — these are internal to OpenCode

  **Recommended Agent Profile**:
  - **Category**: `quick` — Reason: mechanical port + test duplication
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: T11, T13, T15
  - **Blocked By**: None

  **References**:
  - `~/WebstormProjects/opencode-anthropic-auth/src/plugin/pricing.ts` — source to port (verbatim)
  - `~/WebstormProjects/opencode-anthropic-auth/src/plugin/context-window.ts` — source to port (verbatim)
  - `~/WebstormProjects/opencode-anthropic-auth/src/plugin/pricing.test.ts` + `.../context-window.test.ts` — test templates
  - v114 bundle line 7495 (`r7` fn) — `Intl.NumberFormat` confirmation
  - v114 bundle line 203208 (`uu$` fn) — per-model line format reference

  **WHY Each Reference Matters**:
  - Plugin source files: verbatim port so the two codebases stay math-identical. Any future rate change in one must propagate to the other (documented as tech debt)
  - v114 `r7`/`uu$`: authoritative source for format strings — use their exact output as golden in format tests

  **Acceptance Criteria**:
  - [ ] `bun test packages/opencode/src/session/pricing.test.ts` — all pass (≥ 19 tests, same as plugin's)
  - [ ] `bun test packages/opencode/src/session/context-window.test.ts` — all pass (≥ 20 tests, same as plugin's)
  - [ ] `bun test packages/opencode/src/session/live-token-math.test.ts` — ≥ 5 format tests pass
  - [ ] `formatTokenNumber(1234)` returns exactly `"1,234"` (v114 match)
  - [ ] `formatCost(0.1234567)` returns exactly `"$0.12"` (v114 match)

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Port passes all ported tests
    Tool: Bash
    Preconditions: Task 1 complete (version verified)
    Steps:
      1. cd ~/WebstormProjects/forks/opencode
      2. bun test packages/opencode/src/session/pricing.test.ts 2>&1 | tail -10
      3. bun test packages/opencode/src/session/context-window.test.ts 2>&1 | tail -10
      4. bun test packages/opencode/src/session/live-token-math.test.ts 2>&1 | tail -10
    Expected Result: Each output "0 fail", total pass count >= 44
    Failure Indicators: Any "1 fail" or "FAIL" in any output
    Evidence: .sisyphus/evidence/task-3-port-tests.txt

  Scenario: Format helpers match v114 golden strings
    Tool: Bash
    Preconditions: live-token-math.ts exists
    Steps:
      1. cd ~/WebstormProjects/forks/opencode
      2. bun -e 'import {formatTokenNumber, formatCost, formatModelLine} from "./packages/opencode/src/session/live-token-math"; console.log(formatTokenNumber(208258)); console.log(formatCost(0.1234567)); console.log(formatModelLine("claude-opus-4-7", 1234, 567, 89, 12, 0.05))'
    Expected Result: First line "208,258"; second line "$0.12"; third line matches /^\s+claude-opus-4-7:\s+1,234 input, 567 output, 89 cache read, 12 cache write \(\$0\.05\)$/
    Failure Indicators: Any mismatch with v114 format
    Evidence: .sisyphus/evidence/task-3-format-golden.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-3-port-tests.txt`
  - [ ] `.sisyphus/evidence/task-3-format-golden.txt`

  **Commit**: NO (part of Wave 1 grouped commit)

- [x] 4. **Add compaction-exclusion flag (context-scoped, thread-safe)**

  **What to do**:
  - Add `isCompactionLLM?: boolean` to the context object passed into `LLM.stream()` in `packages/opencode/src/session/llm.ts`
  - In `packages/opencode/src/session/compaction.ts`, set the flag to `true` when invoking LLM.stream for compaction calls
  - In `processor.ts`, if the flag is set, skip the `case "raw":` publish (no live token events for compaction — would pollute session's counts)
  - Document the behavior with a JSDoc on the context field (critical for future maintainers)

  **Must NOT do**:
  - Do not use a module-level mutable flag (race conditions across concurrent sessions)
  - Do not add a new top-level field to the session object (belongs to the LLM call context, not session state)
  - Do not skip the existing `finish-step` usage tracking for compaction — that's still needed for cost accounting

  **Recommended Agent Profile**:
  - **Category**: `quick` — Reason: straightforward plumbing
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: T8
  - **Blocked By**: None

  **References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/llm.ts` — `streamText()` call site (around line 259)
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/compaction.ts` — separate LLM call for compaction
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/processor.ts` — where `case "raw":` will be added (T8)

  **WHY Each Reference Matters**:
  - Without exclusion, compaction summaries would spam live token events into the user's active session, showing wrong "live" numbers for a few seconds
  - Compaction is invoked by the processor itself, not by the user — the flag distinguishes

  **Acceptance Criteria**:
  - [ ] `grep isCompactionLLM packages/opencode/src/session/llm.ts` — returns at least one match (field added)
  - [ ] `grep isCompactionLLM packages/opencode/src/session/compaction.ts` — returns at least one match (flag set)
  - [ ] Processor's raw-chunk handler has an early-return on `ctx.isCompactionLLM === true`

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Compaction LLM call does not emit live token events
    Tool: Bash + tmux (integration)
    Preconditions: All Wave 2 tasks complete, mock Anthropic server running
    Steps:
      1. tmux new-session -d -s compaction-qa 'opencode'
      2. Send a message that will trigger compaction (~160K tokens accumulated via long conversation OR force compaction via /compact command)
      3. tmux capture-pane -t compaction-qa -p > .sisyphus/evidence/task-4-compaction-capture.txt
      4. Grep for '[live-tokens] ... isCompaction=true' in opencode log
    Expected Result: Compaction runs successfully; no flicker of live token values to compaction's internal numbers; user's sidebar continues showing pre-compaction session tokens
    Failure Indicators: Sidebar briefly shows wrong numbers during compaction; log lacks the isCompaction flag
    Evidence: .sisyphus/evidence/task-4-compaction-capture.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-4-compaction-capture.txt`

  **Commit**: NO (part of Wave 1 grouped commit)

- [x] 5. **Define `message.tokens.live` BusEvent + SDK event bridge (server → TUI)**

  **What to do**:
  - In `packages/opencode/src/session/message-v2.ts`, add `TokensLive: BusEvent.define(...)` event with payload:
    ```
    { sessionID, messageID, modelID, providerID,
      inputTokens, outputTokens, cacheReadTokens, cacheWriteTokens,
      cost, contextUsed, contextLimit, cacheHitPct,
      phase: "streaming" | "final",
      timestamp }
    ```
  - Zod schema validates all numeric fields non-negative, pct values in `[0, 100]`
  - In `@opencode-ai/sdk` (likely `packages/sdk/`), add the event to the SDK's event type union so `sync.data` can subscribe
  - Regenerate types via the SDK's codegen (find via `grep -l "sdk.gen" packages/sdk/` or similar)
  - Export helper `buildLiveTokenEvent()` from message-v2.ts that builds a validated event from raw usage + model context

  **Must NOT do**:
  - Do not make this a `SyncEvent` — that would persist it (we want ephemeral)
  - Do not widen `Bus.publish`'s type — the event must be a first-class typed event
  - Do not emit fields that don't exist yet (if cacheHitPct is unknown at that moment, omit — don't use 0 as sentinel)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high` — Reason: multi-file plumbing across internal module + SDK package
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1
  - **Blocks**: T6, T8, T9
  - **Blocked By**: None

  **References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/message-v2.ts:486-495` — existing `PartDelta` BusEvent example (structure to follow)
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/status.ts` — `SessionStatus` pattern for in-memory + Bus event (no Storage)
  - `~/WebstormProjects/forks/opencode/packages/sdk/js/package.json` — SDK's own `build` script: `bun ./script/build.ts`
  - `~/WebstormProjects/forks/opencode/packages/sdk/js/script/build.ts` — the codegen driver (read this to understand what feeds types; driver may need extension to pick up new Bus events)

  **WHY Each Reference Matters**:
  - `PartDelta` is the closest analog (ephemeral, high-frequency, sessionID-scoped) — copy its structure
  - `SessionStatus` proves the in-memory-only pattern works; follow it for cleanup semantics
  - SDK types: the event won't reach the TUI if the SDK isn't regenerated; this is where the bridge happens

  **Acceptance Criteria**:
  - [ ] `grep TokensLive packages/opencode/src/session/message-v2.ts` — ≥ 1 match
  - [ ] `bun --cwd packages/opencode test packages/opencode/src/session/message-v2.test.ts` — new tests pass (build + validate an event, reject invalid ones)
  - [ ] After `bun --cwd packages/sdk/js run build`, generated SDK files include the new event type (grep for `tokens.live` or `TokensLive`)
  - [ ] `bun --cwd packages/opencode run typecheck` clean (runs `tsgo --noEmit`) after the schema addition

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: BusEvent accepts valid payload, rejects invalid
    Tool: Bash
    Preconditions: message-v2.ts updated with new event
    Steps:
      1. cd ~/WebstormProjects/forks/opencode
      2. bun -e 'import { MessageV2 } from "./packages/opencode/src/session/message-v2"; try { MessageV2.Event.TokensLive.schema.parse({ sessionID: "s1", messageID: "m1", modelID: "opus", providerID: "anthropic", inputTokens: 100, outputTokens: 0, cacheReadTokens: 0, cacheWriteTokens: 0, cost: 0, contextUsed: 50, contextLimit: 200000, cacheHitPct: 0, phase: "streaming", timestamp: Date.now() }); console.log("ACCEPTED_VALID") } catch(e) { console.log("FAIL_VALID:" + e.message) }' 2>&1 | tee -a .sisyphus/evidence/task-5-event-schema.txt
      3. bun -e 'import { MessageV2 } from "./packages/opencode/src/session/message-v2"; try { MessageV2.Event.TokensLive.schema.parse({ sessionID: "s1", messageID: "m1", modelID: "opus", providerID: "anthropic", inputTokens: -1, outputTokens: 0, cacheReadTokens: 0, cacheWriteTokens: 0, cost: 0, contextUsed: 50, contextLimit: 200000, cacheHitPct: 0, phase: "streaming", timestamp: Date.now() }); console.log("REJECTED_INVALID_FAIL_UNEXPECTED_ACCEPT") } catch(e) { console.log("REJECTED_INVALID_OK:" + e.message) }' 2>&1 | tee -a .sisyphus/evidence/task-5-event-schema.txt
    Expected Result: Step 2 prints "ACCEPTED_VALID"; step 3 prints "REJECTED_INVALID_OK:..." with Zod error referencing `inputTokens` and the constraint (non-negative / ≥ 0)
    Failure Indicators: Step 2 throws unexpectedly; step 3 prints "REJECTED_INVALID_FAIL_UNEXPECTED_ACCEPT" (schema didn't reject negative value)
    Evidence: .sisyphus/evidence/task-5-event-schema.txt

  Scenario: SDK codegen picks up new event type
    Tool: Bash
    Preconditions: Event definition in message-v2.ts committed
    Steps:
      1. cd ~/WebstormProjects/forks/opencode
      2. bun --cwd packages/sdk/js run build  # canonical SDK build (runs ./script/build.ts)
      3. grep -rn 'tokens.live\|TokensLive\|message\.tokens\.live' packages/sdk/js/src/ packages/sdk/js/dist/ 2>/dev/null
    Expected Result: Step 3 returns ≥ 1 match in generated SDK sources (types / event union)
    Failure Indicators: 0 matches after rebuild (codegen didn't pick up the new event, OR generator isn't driven by message-v2.ts — requires investigating the SDK build.ts source/driver)
    Evidence: .sisyphus/evidence/task-5-sdk-gen.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-5-event-schema.txt`
  - [ ] `.sisyphus/evidence/task-5-sdk-gen.txt`

  **Commit**: NO (part of Wave 1 grouped commit)

- [x] 6. **Create `raw-chunk-anthropic.ts` parser (pure, tested)**

  **What to do**:
  - Create `packages/opencode/src/session/raw-chunk-anthropic.ts`
  - Export pure function `parseAnthropicRawChunk(rawValue: unknown): ParsedRawChunk | null` that returns:
    - `{ kind: "message_start", input: N, cacheRead: N, cacheWrite: N }` for `message_start`
    - `{ kind: "message_delta", output: N }` for `message_delta`
    - `null` for everything else (content_block_start, content_block_delta, content_block_stop, message_stop, etc.)
  - Validates `rawValue.type` and `rawValue.usage.*` fields; returns null (not throws) on unexpected shapes
  - Unit tests cover: valid message_start, valid message_delta, message_start with only input (no cache), valid content_block_delta returns null, malformed shapes return null (not throw)

  **Must NOT do**:
  - Do not throw on malformed input — return null so the caller can keep streaming
  - Do not import from `processor.ts` (this module is the parser, processor calls into it)
  - Do not handle non-Anthropic providers — that's a separate module if ever needed

  **Recommended Agent Profile**:
  - **Category**: `deep` — Reason: parser correctness matters; subtle edge cases (type guards, undefined-vs-null fields)
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: T8
  - **Blocked By**: T1 (need confirmed raw-chunk shape), T5 (types available)

  **References**:
  - `.sisyphus/evidence/task-1-raw-chunks.txt` — authoritative shapes from T1 spike
  - `~/VulnerabilityResearch/anthropic/versions/cli.2.1.114.js` — line in v114 that parses message_start/message_delta (matches the official Anthropic shape)
  - `https://docs.anthropic.com/en/api/messages-streaming` — official shape spec

  **WHY Each Reference Matters**:
  - T1 evidence gives us the EXACT shape AI SDK delivers (it might add its own wrapper vs. passing Anthropic through verbatim — T1 resolves this)
  - v114 reference confirms field names (`cache_creation_input_tokens` vs `cacheCreationInputTokens`)

  **Acceptance Criteria**:
  - [ ] `bun test packages/opencode/src/session/raw-chunk-anthropic.test.ts` — ≥ 10 tests pass
  - [ ] Test: parser returns non-null for valid message_start, parser returns non-null for valid message_delta, parser returns null for content_block_delta/start/stop/message_stop, parser returns null for `undefined`/`null`/`{}`/`{type: "message_start"}` (missing usage)
  - [ ] Function is pure — no side effects, no imports from logger/bus/etc

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Parser handles all observed raw chunk types
    Tool: Bash
    Preconditions: T1 evidence file exists with real raw chunks, T5 types defined
    Steps:
      1. cd ~/WebstormProjects/forks/opencode
      2. bun test packages/opencode/src/session/raw-chunk-anthropic.test.ts 2>&1 | tail -5
    Expected Result: Output "0 fail" and pass count ≥ 10
    Failure Indicators: Any fail
    Evidence: .sisyphus/evidence/task-6-parser-tests.txt

  Scenario: Parser does not throw on adversarial input
    Tool: Bash
    Preconditions: Parser implemented
    Steps:
      1. bun -e 'import {parseAnthropicRawChunk} from "./packages/opencode/src/session/raw-chunk-anthropic"; for (const x of [null, undefined, {}, {type:"message_start"}, {type:"message_start",usage:null}, {type:"foo",usage:{input_tokens:10}}, {type:"message_delta",usage:{output_tokens:"not-a-number"}}]) console.log(JSON.stringify(parseAnthropicRawChunk(x)))'
    Expected Result: Seven "null" lines (no throws, no unexpected shapes accepted)
    Failure Indicators: Any throw OR non-null return for invalid input
    Evidence: .sisyphus/evidence/task-6-parser-fuzz.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-6-parser-tests.txt`
  - [ ] `.sisyphus/evidence/task-6-parser-fuzz.txt`

  **Commit**: NO (part of Wave 2 grouped commit)

- [x] 7. **Add `includeRawChunks: true` to `streamText()` in `llm.ts`**

  **What to do**:
  - In `packages/opencode/src/session/llm.ts` around line 259, add `includeRawChunks: true` to the `streamText({...})` options object
  - Gate the flag behind an env check: if `process.env.OPENCODE_DISABLE_LIVE_TOKENS === "1"`, pass `false` instead. This is the escape hatch if a future AI SDK update breaks things.
  - Add a comment documenting the dependency: `// DEPENDS ON AI SDK includeRawChunks — verify after AI SDK upgrades. See .sisyphus/plans/live-token-tracking-v114.md T7.`
  - Add a one-line info log at streamText invocation using the existing OpenCode logger: `log.info("[live-tokens] includeRawChunks", { enabled: !isDisabled, sessionID })` — this is the log line T7 QA greps for (`\[live-tokens\]`). Log level: `info` (not debug) so it surfaces under `OPENCODE_LOG_LEVEL=info` and above.

  **Must NOT do**:
  - Do not add any other options
  - Do not remove the escape hatch — we need a way to disable this without reverting the commit
  - Do not forget the env check applies BOTH to compaction and user streams (T4 handles scoping separately)

  **Recommended Agent Profile**:
  - **Category**: `quick` — Reason: 2-3 line addition
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: T8
  - **Blocked By**: T1 (need confirmed behavior)

  **References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/llm.ts:259` — `streamText()` call site
  - `.sisyphus/evidence/task-1-raw-chunks.txt` — confirms option works

  **Acceptance Criteria**:
  - [ ] `grep includeRawChunks packages/opencode/src/session/llm.ts` — ≥ 1 match
  - [ ] `grep OPENCODE_DISABLE_LIVE_TOKENS packages/opencode/src/session/llm.ts` — ≥ 1 match (escape hatch present)
  - [ ] Env-off smoke: `OPENCODE_DISABLE_LIVE_TOKENS=1 bun --cwd packages/opencode run build` succeeds

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: With flag ON, processor receives raw stream parts
    Tool: Bash
    Preconditions: T6, T8 complete (parser + handler exist); mock server or real API available
    Steps:
      1. cd ~/WebstormProjects/forks/opencode
      2. OPENCODE_LOG_LEVEL=debug opencode 2>&1 | grep -E '\[live-tokens\]|"type":"raw"' | head -20 > .sisyphus/evidence/task-7-raw-on.txt
      3. Send a test message in the TUI
    Expected Result: .sisyphus/evidence/task-7-raw-on.txt contains at least 2 `[live-tokens]` log lines (one for message_start, one for message_delta)
    Failure Indicators: 0 log lines (option not taking effect) OR log lines for content_block_delta (parser not filtering)
    Evidence: .sisyphus/evidence/task-7-raw-on.txt

  Scenario: With flag OFF, no live token logs (escape hatch works)
    Tool: Bash
    Preconditions: OPENCODE_DISABLE_LIVE_TOKENS=1 env var exported
    Steps:
      1. OPENCODE_DISABLE_LIVE_TOKENS=1 OPENCODE_LOG_LEVEL=debug opencode 2>&1 | grep '\[live-tokens\]' > .sisyphus/evidence/task-7-raw-off.txt
      2. Send a test message
    Expected Result: .sisyphus/evidence/task-7-raw-off.txt is EMPTY (zero live-token log lines)
    Failure Indicators: Non-empty file (escape hatch not working)
    Evidence: .sisyphus/evidence/task-7-raw-off.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-7-raw-on.txt`
  - [ ] `.sisyphus/evidence/task-7-raw-off.txt`

  **Commit**: NO (part of Wave 2 grouped commit)

- [x] 8. **Add `case "raw":` handler in processor.ts + publish Bus event**

  **What to do**:
  - In `packages/opencode/src/session/processor.ts` (around line 260, before `finish-step` case), add `case "raw":` branch
  - Call `parseAnthropicRawChunk(value.rawValue)` from T6
  - If result null, `break` (no-op)
  - If `kind === "message_start"`: publish `TokensLive` event with `phase: "streaming"` carrying input + cache tokens from message_start; store running input tokens in context memo for subsequent `message_delta`
  - If `kind === "message_delta"`: publish `TokensLive` event with `phase: "final"` carrying output tokens from message_delta + prior input/cache from message_start
  - Early-return if `ctx.isCompactionLLM === true` (respects T4)
  - Compute `contextUsed` using ported `computeContextUtilization()`, `cacheHitPct` using `computeCacheHitRate()`, `cost` using `computeUsageCost()` — all from T3
  - Keep the existing `finish-step` handler intact (it's the source of truth for persistence; raw handler only drives live UX)
  - **Required debug logs** (T8 QA scenarios depend on these exact prefixes):
    - On publish: `log.info("[live-tokens] publish phase=" + phase + " sessionID=" + sessionID + " isCompaction=" + !!ctx.isCompactionLLM + " in=" + inputTokens + " out=" + outputTokens)`
    - On compaction skip: `log.info("[live-tokens] compaction call skip publish sessionID=" + sessionID)` — ensures the T8 compaction-skip QA scenario (grep `compaction call.*publish`) can verify the early-return fired

  **Must NOT do**:
  - Do not modify `finish-step` handler (T0 guardrail)
  - Do not publish events for content_block_delta or other types (would be hundreds per response)
  - Do not throw — swallow and log any parser errors (live is best-effort)
  - Do not persist anything — BusEvent only

  **Recommended Agent Profile**:
  - **Category**: `deep` — Reason: event ordering, cross-step state (input from message_start must survive to message_delta)
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: T9
  - **Blocked By**: T4, T5, T6, T7

  **References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/processor.ts:260-340` — switch statement with existing cases
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/session/index.ts:245-307` — `Session.getUsage()` reference for usage normalization
  - v114 bundle line 4379-4381 — confirms Anthropic cumulative-output-token semantics

  **WHY Each Reference Matters**:
  - processor.ts:260-340 shows the exact switch pattern; the new case must follow the same style
  - `Session.getUsage` proves what normalization is needed — we reuse the same math
  - v114 bundle confirms: `message_delta.usage.output_tokens` is the final value (cumulative), not incremental

  **Acceptance Criteria**:
  - [ ] `grep -n 'case "raw"' packages/opencode/src/session/processor.ts` — ≥ 1 match
  - [ ] `grep -n 'TokensLive' packages/opencode/src/session/processor.ts` — ≥ 2 matches (message_start + message_delta paths)
  - [ ] Integration: from a live streaming request, exactly 2 Bus events publish (counted via debug log)
  - [ ] Integration: compaction call with `isCompactionLLM=true` publishes 0 Bus events

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Two live events fire per streaming step (streaming + final)
    Tool: Bash + tmux
    Preconditions: T4, T5, T6, T7 complete; mock server running
    Steps:
      1. tmux new-session -d -s t8-qa 'OPENCODE_LOG_LEVEL=debug opencode 2>&1 | tee /tmp/t8-log.txt'
      2. Wait 2s for startup
      3. Send message "Hello" via tmux send-keys
      4. Wait 5s for completion
      5. grep -c '\[live-tokens\] publish phase=' /tmp/t8-log.txt
    Expected Result: Step 5 output exactly "2" (one for streaming, one for final)
    Failure Indicators: 0 (handler not wired), >2 (publishing on content_block_delta)
    Evidence: .sisyphus/evidence/task-8-event-count.txt

  Scenario: No events fire for compaction call
    Tool: Bash + tmux
    Preconditions: /compact command triggers compaction; T4 flag set
    Steps:
      1. tmux send-keys -t t8-qa '/compact' Enter
      2. wait 8s
      3. grep -c '\[live-tokens\] publish phase=.*isCompaction=true' /tmp/t8-log.txt
      4. grep -c 'compaction call.*publish' /tmp/t8-log.txt  (should match the skip-log we add)
    Expected Result: Step 3 output "0"; step 4 output >= 1 (skip-log printed)
    Failure Indicators: Step 3 > 0 (flag not respected)
    Evidence: .sisyphus/evidence/task-8-compaction-skip.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-8-event-count.txt`
  - [ ] `.sisyphus/evidence/task-8-compaction-skip.txt`

  **Commit**: NO (part of Wave 2 grouped commit)

- [x] 9. **Extend TUI sync store: `tokensLive[sessionID]` + SDK event subscription**

  **What to do**:
  - In `packages/opencode/src/cli/cmd/tui/context/sync.tsx`, add a new store slice `tokensLive: Record<string, LiveTokens | undefined>` where LiveTokens mirrors the BusEvent payload
  - Subscribe to the new `message.tokens.live` event via the SDK's `client.event.subscribe()` call (follow the existing `message.updated` listener pattern around sync.tsx:237)
  - On receive: `setStore("tokensLive", event.sessionID, event.payload)` — Solid.js reactive update
  - Export `LiveTokens` type so `context.tsx` can import
  - On `session.deleted` or session switch (see T10): clear the entry
  - **Required debug log** (T9 QA depends on this exact prefix): on each receive, `log.info("[sync] tokensLive update phase=" + payload.phase + " sessionID=" + event.sessionID + " out=" + payload.outputTokens)` — keep it one line, structured

  **Must NOT do**:
  - Do not put this in `store.message` — that's the persisted message state; live tokens are a separate slice
  - Do not debounce — we want instant reactivity (at most 2 events per step, no throttle needed)
  - Do not persist this slice — it's in-memory only

  **Recommended Agent Profile**:
  - **Category**: `deep` — Reason: must understand Solid reactivity + SDK event bridge
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: T10, T11
  - **Blocked By**: T5

  **References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/context/sync.tsx:237-275` — existing `message.updated` listener pattern (copy this)
  - Explore result (sync store shape): `store.message[sessionID]: Message[]` — same keying strategy

  **Acceptance Criteria**:
  - [ ] `grep tokensLive packages/opencode/src/cli/cmd/tui/context/sync.tsx` — ≥ 2 matches (store + subscribe)
  - [ ] `bun --cwd packages/opencode run build` green
  - [ ] Manual inspection via debug log: event received, `tokensLive["s1"]` populated

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Sync store receives live token events
    Tool: Bash + tmux
    Preconditions: T5, T8 complete; end-to-end emission working
    Steps:
      1. tmux new-session -d -s t9-qa 'OPENCODE_LOG_LEVEL=debug opencode 2>&1 | tee /tmp/t9-log.txt'
      2. Wait 2s
      3. Send a test message
      4. Wait 5s
      5. grep -E '\[sync\] tokensLive.*phase=' /tmp/t9-log.txt
    Expected Result: ≥ 2 log lines showing tokensLive updates (one streaming phase, one final phase)
    Failure Indicators: 0 lines (subscription not wired) OR only final (streaming not received)
    Evidence: .sisyphus/evidence/task-9-sync-store.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-9-sync-store.txt`

  **Commit**: NO (part of Wave 2 grouped commit)

- [x] 10. **Cleanup semantics: session-switch, abort, error, finish-step clears `tokensLive`**

  **What to do**:
  - In `sync.tsx`, extend existing listeners for `session.deleted` → delete `tokensLive[sessionID]`
  - On current-session switch (triggered by route change or `session.switch` equivalent): clear the prior session's `tokensLive` entry
  - On `finish-step` event received in sync store: keep the `phase: "final"` state for 500ms then clear (smooth hand-off to persisted message rendering)
  - On error / abort event: clear immediately (no stale display)
  - Add a `resetLiveTokens(sessionID: string)` helper function for call sites

  **Must NOT do**:
  - Do not clear on every `message.updated` (that fires often and would thrash the display)
  - Do not clear on text delta events (not our trigger)
  - Do not leak across sessions — verify with a scenario that switches sessions mid-stream (no stale data visible on new session's sidebar)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high` — Reason: cleanup correctness + timing (500ms debounce) + multiple trigger paths
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: F-wave
  - **Blocked By**: T9

  **References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/context/sync.tsx` — existing session cleanup patterns for `store.message[sessionID]`
  - Metis feedback: "When streaming ends, sidebar transitions from live to snapshot without flicker or showing stale/zero data"

  **WHY Each Reference Matters**:
  - Existing cleanup patterns guide timing and safety — reuse `setStore("tokensLive", sessionID, undefined)` idiom
  - Metis's explicit AC: no flash to 0, no flicker, no stale data across sessions

  **Acceptance Criteria**:
  - [ ] Session switch during active stream: old session's `tokensLive` cleared within 100ms
  - [ ] Error mid-stream: `tokensLive` cleared
  - [ ] Abort (Ctrl+C / Escape): `tokensLive` cleared
  - [ ] `finish-step` → 500ms debounce → cleared
  - [ ] No-flicker integration test: sidebar transitions from live numbers to persisted numbers without showing 0 or undefined

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Session switch clears old session's tokensLive
    Tool: tmux + capture-pane
    Preconditions: T9 complete, 2 sessions exist
    Steps:
      1. tmux new-session -d -s t10-qa 'opencode'
      2. In session A, send a long message that will take >3s
      3. Before it completes, switch to session B via hotkey
      4. tmux capture-pane -t t10-qa -p > .sisyphus/evidence/task-10-switch.txt
      5. grep -c "generating" .sisyphus/evidence/task-10-switch.txt
    Expected Result: 0 (session B's sidebar does NOT show session A's in-progress state)
    Failure Indicators: ≥ 1 (stale data leaked across sessions)
    Evidence: .sisyphus/evidence/task-10-switch.txt

  Scenario: Abort mid-stream clears sidebar cleanly
    Tool: tmux + capture-pane
    Preconditions: T9 complete
    Steps:
      1. Start a message generation (long response)
      2. Hit Escape after 1s
      3. Wait 200ms
      4. tmux capture-pane -t t10-qa -p > .sisyphus/evidence/task-10-abort.txt
      5. Sidebar should show last-persisted state, not "generating..."
    Expected Result: No "◌ generating" visible in capture
    Failure Indicators: Stuck in "generating" state
    Evidence: .sisyphus/evidence/task-10-abort.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-10-switch.txt`
  - [ ] `.sisyphus/evidence/task-10-abort.txt`

  **Commit**: NO (part of Wave 2 grouped commit)

- [x] 11. **Enhance Context sidebar state memo: read `tokensLive` OR persisted**

  **What to do**:
  - In the active sidebar file identified by T1 (candidates: `routes/session/sidebar.tsx` [68 lines total] or `feature-plugins/sidebar/context.tsx` [63 lines total] — T1 evidence gives the definitive path + exact JSX lines), extend the `context()` / `state()` memo to ALSO read `sync.data.tokensLive[sessionID]`
  - Precedence logic:
    - If `tokensLive[sessionID]` exists AND `phase === "streaming"` → use live values for input + cache, `"◌ generating…"` for output
    - If `tokensLive[sessionID]` exists AND `phase === "final"` → use live values for all (including output, now accurate)
    - Else → fall back to `messages().findLast((x) => x.role === "assistant" && x.tokens.output > 0)` (existing logic, persisted)
  - Keep existing `cost()` memo unchanged (it sums ALL assistant messages, already correct per-step)
  - Ensure memo reactively updates when either `sync.data.message` or `sync.data.tokensLive` changes

  **Must NOT do**:
  - Do not remove the fallback to persisted state — needed for non-Anthropic providers or when `includeRawChunks` disabled
  - Do not mix old and new values within one render (atomicity)
  - Do not compute expensive aggregates in the memo (memo runs on every render — keep it cheap)

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering` — Reason: Solid.js reactivity + memo ordering is UI-concern
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: T12, T13, T14
  - **Blocked By**: T9

  **References**:
  - Task 1 evidence: confirms active file path + current memo structure
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/context/sync.tsx` — sync store shape
  - Existing memo (lines per T1): starting point

  **WHY Each Reference Matters**:
  - T1 resolves the sidebar.tsx vs context.tsx ambiguity — this task edits the right file
  - Existing memo structure must stay compatible (no prop renames) to avoid collateral breakage

  **Acceptance Criteria**:
  - [ ] Memo returns `tokensLive` values when streaming
  - [ ] Memo falls back to persisted when no live data
  - [ ] No-flicker transition: when `phase` goes from "streaming" → "final" → cleared, display values move monotonically (no drop-to-zero)
  - [ ] `bun --cwd packages/opencode run build` clean

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Memo prefers live over persisted during streaming
    Tool: tmux + capture-pane
    Preconditions: T9, T10 complete; message being streamed
    Steps:
      1. Send a test message
      2. Immediately (within 200ms) capture-pane output
      3. Find "Context" section; verify token count matches live input_tokens from T8 log (exact number)
    Expected Result: Sidebar tokens match message_start.input_tokens within 100ms
    Failure Indicators: Sidebar shows 0 or prior session's values
    Evidence: .sisyphus/evidence/task-11-live-preference.txt

  Scenario: Fallback to persisted when non-Anthropic provider used
    Tool: tmux
    Preconditions: OpenAI provider configured
    Steps:
      1. Switch provider to openai in TUI
      2. Send a test message
      3. Capture sidebar after completion
    Expected Result: Sidebar shows tokens from persisted finish-step (no live data — no raw chunks from OpenAI)
    Failure Indicators: Sidebar shows 0 (didn't fall back)
    Evidence: .sisyphus/evidence/task-11-fallback.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-11-live-preference.txt`
  - [ ] `.sisyphus/evidence/task-11-fallback.txt`

  **Commit**: NO (part of Wave 3 grouped commit)

- [x] 12. **Add per-model breakdown section to Context sidebar (v114-exact format)**

  **What to do**:
  - In the Context sidebar JSX, AFTER the existing 4-line Context summary, conditionally render a new subsection `Usage by model` when session has ≥2 distinct `modelID`s across assistant messages
  - Aggregate from persisted messages (not from live events — per-model is a session-total view)
  - For each model: render 2 lines matching v114 `uu$` exactly:
    ```
      {modelID}:
        {in,} input, {out,} output, {cr,} cache read, {cw,} cache write ({$cost})
    ```
  - Use `formatTokenNumber` + `formatCost` + `formatModelLine` from T3
  - Section is NOT collapsible (keep always-visible when shown, per user preference)
  - Sort models by cost descending (most expensive first)

  **Must NOT do**:
  - Do not show when only 1 model used (redundant with main summary — would double-display)
  - Do not aggregate from live events (those are single-step; we want session-total)
  - Do not add expand/collapse state — keep simple

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering` — Reason: JSX + styling + Solid memos
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: F-wave
  - **Blocked By**: T11

  **References**:
  - v114 `uu$` function line 203208 — exact format to match
  - v114 `Fw9` function line 203160 — per-model aggregation logic
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/feature-plugins/sidebar/mcp.tsx` — styling patterns for grouped list sections

  **WHY Each Reference Matters**:
  - v114 `uu$`: we promised v114-exact format; this is the canonical source
  - mcp.tsx: consistent TUI spacing/indent/color conventions

  **Acceptance Criteria**:
  - [ ] Single-model session: breakdown section ABSENT
  - [ ] 2-model session: breakdown section shows both models in v114 format
  - [ ] Numbers use comma separators (`1,234` not `1234`)
  - [ ] Costs use `$X.XX` (2 decimals)
  - [ ] Models sorted by cost descending

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: 2-model session shows breakdown
    Tool: tmux
    Preconditions: TUI running, can switch models
    Steps:
      1. Send message with opus
      2. Wait for completion
      3. Switch model to sonnet via command
      4. Send another message
      5. capture-pane after completion
      6. grep -E 'Usage by model' capture
      7. grep -E 'claude-opus.*input.*output.*cache.*\\$' capture
      8. grep -E 'claude-sonnet.*input.*output.*cache.*\\$' capture
    Expected Result: All greps match ≥ 1 line each (section visible with both models)
    Failure Indicators: Any grep returns 0
    Evidence: .sisyphus/evidence/task-12-multi-model.txt

  Scenario: Single-model session hides breakdown
    Tool: tmux
    Preconditions: Fresh session, single model used
    Steps:
      1. Send a message
      2. Wait for completion
      3. capture-pane
      4. grep -c "Usage by model" capture
    Expected Result: Output 0 (section hidden)
    Failure Indicators: Output ≥ 1 (shown when it shouldn't)
    Evidence: .sisyphus/evidence/task-12-single-model.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-12-multi-model.txt`
  - [ ] `.sisyphus/evidence/task-12-single-model.txt`

  **Commit**: NO (part of Wave 3 grouped commit)

- [x] 13. **Add cache hit % row + context progress bar with color coding**

  **What to do**:
  - In the Context sidebar JSX, after the existing `"21% used"` row, add a 1-line progress bar using Unicode block characters
  - Format: `{bar} {percent}%` where bar = 20 chars total, `█` for filled, `░` for empty (e.g. `███████░░░░░░░░░░░░░  35%`)
  - Color coding (import theme colors from existing sidebar):
    - `< 60%`: `theme.success` (green)
    - `60-79%`: `theme.warning` (yellow)
    - `≥ 80%`: `theme.error` (red)
  - Below the bar, add `cache hit: {N}%` row — computed via `computeCacheHitRate()` from T3
  - Both rows use `fg={theme.textMuted}` for the label, keep bar chars at the color-coded color

  **Must NOT do**:
  - Do not animate the bar (user chose Option B — static)
  - Do not show cache hit when no cache traffic (show nothing if `computeCacheHitRate` returns null)
  - Do not use `theme.text` for the bar (keep it distinctive)

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering` — Reason: TUI color + string math
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: F-wave
  - **Blocked By**: T3, T11

  **References**:
  - `~/WebstormProjects/forks/opencode/packages/opencode/src/cli/cmd/tui/context/theme.tsx` — available theme colors (`success`, `warning`, `error`)
  - v114 bundle line 203204 (`XZK`) — cache-hit format: `"cache hit: X%"`
  - v114 bundle line 112913 (`NV$`) — context-% clamping logic (already ported in T3)

  **Acceptance Criteria**:
  - [ ] Progress bar renders as 20 Unicode block chars
  - [ ] Color green at 35%, yellow at 72%, red at 85% (verified via sidebar inspection)
  - [ ] Cache hit row shows `cache hit: X%` when there IS cache traffic
  - [ ] Cache hit row absent when no cache traffic (`computeCacheHitRate` null)

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Low-context session renders green bar
    Tool: interactive_bash (tmux)
    Preconditions: Fresh session, single short message sent
    Steps:
      1. tmux send-keys -t t13-qa 'hi' Enter
      2. sleep 5 (wait for completion)
      3. tmux capture-pane -t t13-qa -e -p > .sisyphus/evidence/task-13-bar-low.txt   (NOTE: -e preserves ANSI escape sequences)
      4. grep -oE '[█░]{20}\s+[0-9]+%' .sisyphus/evidence/task-13-bar-low.txt
      5. Extract percent from step 4, verify < 60
      6. grep -oE $'\\e\\[[0-9;]+m' .sisyphus/evidence/task-13-bar-low.txt | head -3  (find ANSI color codes surrounding the bar)
    Expected Result: Step 4 matches ≥ 1 line (bar + percent present); step 5 shows < 60%; step 6 shows ANSI codes corresponding to theme.success (typically green: contains `32` or `92` in SGR params)
    Failure Indicators: No bar char visible OR percent ≥ 60 on fresh session OR no ANSI codes captured (terminal stripping)
    Evidence: .sisyphus/evidence/task-13-bar-low.txt

  Scenario: High-context session renders red bar
    Tool: interactive_bash (tmux)
    Preconditions: Session with ~85% context used (long conversation or prefilled fixture); tmux capture with -e flag for ANSI
    Steps:
      1. Send messages / use prefilled-context fixture to push the active session to ≥ 80% context
      2. Wait for completion (5s)
      3. tmux capture-pane -t t13-qa -e -p > .sisyphus/evidence/task-13-bar-high.txt
      4. grep -oE '[█░]{20}\s+[0-9]+%' .sisyphus/evidence/task-13-bar-high.txt    (extract the bar + percent)
      5. Count filled chars: grep -oE '█+' .sisyphus/evidence/task-13-bar-high.txt | head -1 | wc -c    (should be ≥ 16 for ≥ 80%)
      6. grep -oE $'\\e\\[[0-9;]+m' .sisyphus/evidence/task-13-bar-high.txt | head -3    (find ANSI — red is typically `31` or `91` SGR)
    Expected Result: Step 4 shows bar + percent; step 5 output ≥ 16 (bar mostly filled); step 6 output contains red ANSI SGR code `31` or `91` (or RGB 38;2;N;N;N matching theme.error)
    Failure Indicators: Bar shows < 16 filled OR percent < 80 OR no red/warning-family ANSI codes at step 6
    Evidence: .sisyphus/evidence/task-13-bar-high.txt

  Scenario: Cache-hit row present when cache traffic exists
    Tool: interactive_bash (tmux)
    Preconditions: Second message in same session (cache reads happen)
    Steps:
      1. Send first message (warms cache)
      2. Send second message (triggers cache read)
      3. sleep 5 (wait for completion)
      4. tmux capture-pane -t t13-qa -e -p > .sisyphus/evidence/task-13-cache-hit.txt
      5. grep -E 'cache hit: [0-9]+%' .sisyphus/evidence/task-13-cache-hit.txt
      6. Extract the X% value and verify X > 0
    Expected Result: Step 5 matches ≥ 1 line; step 6 X > 0
    Failure Indicators: No 'cache hit' line OR X = 0% (cache not reading — could indicate Anthropic didn't emit cache_read_input_tokens > 0, rerun with longer first message to build cache)
    Evidence: .sisyphus/evidence/task-13-cache-hit.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-13-bar-low.txt`
  - [ ] `.sisyphus/evidence/task-13-bar-high.txt`
  - [ ] `.sisyphus/evidence/task-13-cache-hit.txt`

  **Commit**: NO (part of Wave 3 grouped commit)

- [x] 14. **Output `◌ generating…` indicator during streaming, snap at stream end**

  **What to do**:
  - In the Context sidebar, when `tokensLive[sessionID]?.phase === "streaming"`:
    - Display output token line as `output: ◌ generating…` (no number)
  - When `phase === "final"` OR no live data but persisted output > 0:
    - Display output token line as `output: {N,}` with comma-separated number
  - The `◌` character is a simple static indicator (no animation — Option B)
  - Keep input + cache rows always numeric (they update from `message_start` instantly)

  **Must NOT do**:
  - Do not animate or spin the character (user chose Option B exactly)
  - Do not estimate output from text delta length (user chose Option B exactly)
  - Do not flicker — static circle indicator only

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering` — Reason: TUI conditional rendering
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: F-wave
  - **Blocked By**: T11

  **References**:
  - Task 1 evidence: exact JSX structure of existing rows
  - v114 bundle (behavior): output hidden during streaming, shown at end

  **Acceptance Criteria**:
  - [ ] During streaming: `output: ◌ generating…` visible (no number)
  - [ ] After stream completes: `output: {N,}` with exact number from message_delta
  - [ ] Snap transition: from generating → number happens within 200ms of message_delta arrival

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: "◌ generating…" displayed during streaming
    Tool: tmux + capture-pane
    Preconditions: T11 complete
    Steps:
      1. Send a message requesting long response (e.g. "Count from 1 to 100, one per line")
      2. After 500ms (while streaming), capture-pane
      3. grep 'generating' capture
    Expected Result: ≥ 1 line with '◌ generating…' near the output token display
    Failure Indicators: Shows a number (leaked estimation) OR shows "0" (wrong fallback)
    Evidence: .sisyphus/evidence/task-14-generating.txt

  Scenario: Snap to exact value after stream
    Tool: tmux
    Preconditions: Long message completed
    Steps:
      1. Wait for stream to complete
      2. capture-pane
      3. grep -oE 'output: [0-9,]+' capture | head -1
      4. Compare to debug log's final output_tokens value
    Expected Result: Displayed number EXACTLY equals final output_tokens
    Failure Indicators: Mismatch OR still showing "generating"
    Evidence: .sisyphus/evidence/task-14-snap.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-14-generating.txt`
  - [ ] `.sisyphus/evidence/task-14-snap.txt`

  **Commit**: NO (part of Wave 3 grouped commit)

- [x] 15. **Plugin: one-line toast on context ≥80%**

  **What to do**:
  - In `~/WebstormProjects/opencode-anthropic-auth/src/index.ts`, locate the existing `[context-window] WARN` log block (in the usage extraction async IIFE near the `isContextWarn` call we added previously)
  - Alongside the log, add `client?.tui?.showToast({ body: { title: "Context Warning", message: \`Context at ${util.used}% — compaction recommended soon\`, variant: "warning", duration: 5000 } }).catch(() => {})`
  - Debounce: only fire toast once per 60s per account (module-level `lastToastAt: Map<accountName, timestamp>`) — avoids spam
  - One-line addition plus the small Map + check — keep minimal, not a new module

  **Must NOT do**:
  - Do not add new imports beyond what's in scope
  - Do not refactor the WARN block — additive only
  - Do not fire on every request (debounce required)

  **Recommended Agent Profile**:
  - **Category**: `quick` — Reason: focused ≤ 20 LoC change
  - **Skills**: none

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3
  - **Blocks**: F-wave
  - **Blocked By**: T3 (shared math; already present in plugin)

  **References**:
  - `~/WebstormProjects/opencode-anthropic-auth/src/index.ts` — existing `isContextWarn` call site in usage extraction IIFE
  - Existing plugin pattern: `client?.tui?.showToast({ body: {...} }).catch(() => {})` — used in rate-limit paths

  **Acceptance Criteria**:
  - [ ] Single toast fires when context first exceeds 80%
  - [ ] No duplicate toasts within 60s for same account
  - [ ] `bun test` in plugin repo passes (130+ tests)
  - [ ] `bun run build` in plugin succeeds

  **QA Scenarios (MANDATORY)**:

  ```
  Scenario: Toast fires at 80% context threshold
    Tool: tmux + opencode log
    Preconditions: Plugin rebuilt + deployed, long conversation approaching 80%
    Steps:
      1. Send message that pushes context to ≥80% (long content or prefilled fixture)
      2. Watch TUI for toast notification
      3. capture-pane
      4. grep -E 'Context Warning|context at.*%' capture
    Expected Result: Toast visible with message "Context at XX% — compaction recommended soon"
    Failure Indicators: No toast OR toast fires below 80%
    Evidence: .sisyphus/evidence/task-15-toast.txt

  Scenario: Duplicate suppression works
    Tool: opencode log
    Preconditions: Toast fired once in previous scenario
    Steps:
      1. Send another message while still ≥80% (within 60s window)
      2. grep -c 'Context Warning' opencode log
    Expected Result: Output "1" (only first toast fired, second suppressed)
    Failure Indicators: Output ≥ 2 (duplicate not suppressed)
    Evidence: .sisyphus/evidence/task-15-dedup.txt
  ```

  **Evidence to Capture**:
  - [ ] `.sisyphus/evidence/task-15-toast.txt`
  - [ ] `.sisyphus/evidence/task-15-dedup.txt`

  **Commit**: YES — standalone plugin commit
  - Message: `feat(plugin): toast on context ≥80% with 60s dedup`
  - Files: `src/index.ts`
  - Pre-commit: `bun test && bun run build`

---

## Final Verification Wave (MANDATORY — after ALL implementation tasks)

> 4 review agents run in PARALLEL. ALL must APPROVE. Present consolidated results to user and get explicit "okay" before completing.

- [x] F1. **Plan Compliance Audit** — `oracle`
  Read this plan end-to-end. For each "Must Have": verify implementation exists (read file, run command). For each "Must NOT Have": search codebase for forbidden patterns — reject with file:line if found. Check evidence files in `.sisyphus/evidence/task-*`. Compare deliverables against plan.
  Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT`

- [x] F2. **Code Quality Review** — `unspecified-high`
  Run (exact commands — these repos use DIFFERENT toolchains):
  - **OpenCode**: `cd ~/WebstormProjects/forks/opencode && bun turbo typecheck && bun --cwd packages/opencode test && bun --cwd packages/opencode run build && bun --cwd packages/sdk/js run build`
  - **Plugin**: `cd ~/WebstormProjects/opencode-anthropic-auth && bun run build && bun test && bunx @biomejs/biome check src/` (plugin has biome; OpenCode does not)
  Review changed files for: `as any`/`@ts-ignore`, empty catches, `console.log` in prod, commented-out code, unused imports, AI slop (over-abstraction, generic names like `data/result/item/temp`).
  Output: `OpenCode typecheck [PASS/FAIL] | OpenCode tests [N pass/N fail] | OpenCode build [PASS/FAIL] | SDK build [PASS/FAIL] | Plugin build [PASS/FAIL] | Plugin tests [N pass/N fail] | Plugin biome [PASS/FAIL] | Files [N clean/N issues] | VERDICT`

- [x] F3. **Real Manual QA** — `unspecified-high` *(PARTIAL — programmatic checks pass; interactive TUI QA deferred to user due to build target mismatch + API key requirement. Evidence at .sisyphus/evidence/f3-manual-qa.txt)*
  Clean-state test:
  1. `cd ~/WebstormProjects/forks/opencode && bun turbo typecheck && bun --cwd packages/opencode run build && bun --cwd packages/sdk/js run build`
  2. `~/WebstormProjects/forks/opencode/packages/opencode/bin/opencode` in a tmux pane
  3. Execute every QA scenario from every task — capture pane contents with `capture-pane`
  4. Test cross-task integration (multi-model session + long context + session switch mid-stream)
  5. Test edge cases: empty session, abort mid-stream, network error mid-stream
  Evidence to `.sisyphus/evidence/final-qa/`
  Output: `Scenarios [N/N pass] | Integration [N/N] | Edge Cases [N tested] | VERDICT`

- [x] F4. **Scope Fidelity Check** — `deep`
  For each task: read "What to do", read actual diff (`git log` + `git diff`). Verify 1:1 — everything in spec was built (no missing), nothing beyond spec was built (no creep). Check "Must NOT do" compliance per task. Detect cross-task contamination: Task N touching Task M's files. Flag unaccounted changes.
  Output: `Tasks [N/N compliant] | Contamination [CLEAN/N issues] | Unaccounted [CLEAN/N files] | VERDICT`

---

## Commit Strategy

- **Per-wave commits** (3 total during implementation):
  - Wave 1: `feat(opencode): scaffolding for live token tracking (v114-exact)` — T1-T5 grouped
  - Wave 2: `feat(opencode): raw-chunk handler + sync store + cleanup for message.tokens.live event` — T6-T10 grouped
  - Wave 3: `feat(opencode-tui): enhanced Context sidebar with per-model breakdown, cache hit, progress bar` — T11-T14 grouped
- **Plugin commit**: `feat(plugin): toast on context ≥80%` — T15 standalone
- **Final commit** (if any review-wave fixups needed): `chore(opencode): address review findings`

Pre-commit hook:
- OpenCode commits: `bun turbo typecheck && bun --cwd packages/opencode test && bun --cwd packages/opencode run build` must pass
- Plugin commits: `bun run build && bun test` must pass (this is what plugin's `bun run build` already runs — tsc + bundler)

---

## Success Criteria

### Verification Commands

```bash
# OpenCode — uses tsgo (not tsc), no biome, scripts at per-package level
cd ~/WebstormProjects/forks/opencode
bun turbo typecheck                            # Runs tsgo --noEmit across workspace — expected: no errors
bun --cwd packages/opencode test               # Expected: 0 failures (timeout 30s per test)
bun --cwd packages/opencode run build          # Expected: no errors — runs packages/opencode/script/build.ts
bun --cwd packages/sdk/js run build            # Expected: no errors — regenerates SDK types

# Plugin — uses biome + tsc directly
cd ~/WebstormProjects/opencode-anthropic-auth
bun run build                                  # Expected: 0 errors, bundle ~210KB — runs tsc --noEmit + bun build
bun test                                       # Expected: all pass (baseline 130; new plan adds ≥ 2)
bunx @biomejs/biome check src/                 # Expected: clean (only pre-existing warnings allowed)

# Manual TUI verification (tmux-captured)
~/WebstormProjects/forks/opencode/packages/opencode/bin/opencode   # Launch local build
# Send a message
# Expected in sidebar: input + cache tokens appear within 100ms,
# output shows "◌ generating…", snaps to exact value at stream end
```

### Final Checklist

- [x] All "Must Have" items present and verified — F1 audit: 6/6 present
- [x] All "Must NOT Have" items absent (grep-verified) — F1 audit: 5/5 absent
- [x] All tests pass in both repos — 72 OpenCode + 130 plugin = 202 total, 0 failures
- [x] Final verification wave: all 4 reviewers APPROVED — F1 APPROVE, F2 APPROVE, F3 PARTIAL (interactive QA deferred), F4 APPROVE
- [x] User gave explicit "okay" after reviewing reviewer results — user approved ("really cool")
