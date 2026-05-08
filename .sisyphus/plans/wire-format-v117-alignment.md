# Wire Format v117 Alignment + Permanent Diagnostics

## TL;DR

> **Quick Summary**: Fix the 400 "out of extra usage" false rejection by aligning system block structure with v117's wire format (`cacheScope` field instead of `type`), add permanent diagnostic logging for both 200/400 responses, and add wire-format regression tests to catch future divergence.
>
> **Deliverables**:
> - System blocks use `cacheScope` (null/org) instead of `type: "text"` — matches v117
> - Permanent `[200-wire]` + `[400-debug]` diagnostic logs with system block metadata
> - Wire-format regression test suite (5+ cases)
> - v116 + v117 beautified bundles extracted and aligned (already done)
>
> **Estimated Effort**: Small (3 implementation tasks)
> **Parallel Execution**: YES — 1 wave
> **Critical Path**: T1 → T3 (tests validate T1's changes)

---

## Context

### The bug

All 4 enabled Anthropic accounts returned 400 "out of extra usage" on a 536KB request (215 messages, 36 tools) while having only 7% 5h utilization. Curl tests with the SAME tokens + SAME betas succeeded immediately. The error is a false rejection — accounts are not actually exhausted.

### Root cause (from 3 parallel explores)

v117 sends system blocks as:
```json
{ "text": "x-anthropic-billing-header: ...", "cacheScope": null }
{ "text": "You are Claude Code...", "cacheScope": "org" }
```

Our plugin sends:
```json
{ "type": "text", "text": "x-anthropic-billing-header: ..." }
{ "type": "text", "text": "You are Claude Code..." }
```

Missing `cacheScope`, has spurious `type: "text"`. For small requests Anthropic tolerates this. For large requests (536KB+), the billing validator appears stricter and rejects the malformed system blocks with the misleading "out of extra usage" message.

### v114→v117 diff confirms

- Billing header format: **IDENTICAL** (cc_version, cc_entrypoint, cch — all unchanged)
- SALT + fingerprint indices: **IDENTICAL** (`59cf53e54c78`, `[4,7,20]`)
- Betas: **IDENTICAL** (no new required betas)
- System prompt text: **IDENTICAL**
- Rate limit gates: **IDENTICAL**
- New: `messageClientPlatform` field (optional, not blocking)
- New: `GIT_SHA` in version metadata (informational)
- **Changed**: System block structure now uses `cacheScope` instead of `type`

---

## Work Objectives

### Concrete Deliverables

1. Plugin system blocks use `{ text, cacheScope }` format matching v117
2. Permanent wire-format diagnostics on every 200 and 400 response
3. Regression test suite preventing future wire-format divergence

### Must Have

- Billing header block: `{ text: "x-anthropic-billing-header: ...", cacheScope: null }` — NO `type` field
- Identity block: `{ text: "You are Claude Code...", cacheScope: "org" }` — NO `type` field
- Security framing block (opt-in): `{ text: "...", cacheScope: null }` — NO `type`, NO `cache_control`
- `[400-debug]` logs include system block keys + cacheScope presence
- `[200-wire]` logs include model + system block count + tools + messages + body length
- ≥5 wire-format regression test cases
- All existing 145 tests still pass
- Build clean

### Must NOT Have

- Don't strip `type` from CALLER-PROVIDED system blocks (OpenCode sends `type: "text"` — leave those untouched)
- Don't change billing header format (cc_version, cch computation stays the same)
- Don't change system block ORDER (billing=0, identity=1 — established and correct)
- Don't remove existing log lines (only ADD new ones)
- Don't add new npm dependencies

---

## Execution Strategy

```
Wave 1 (Start immediately — all 3 independent):
├── T1: Fix system block structure (cacheScope + remove type)  [quick]
├── T2: Add permanent wire-format diagnostic logging           [quick]
└── T3: Add wire-format regression test suite                  [quick]

Wave FINAL:
├── F1: Verify all 3 fixes + existing tests
└── F2: Rebuild + confirm 400 no longer fires on real request
```

---

## TODOs

- [ ] 1. **Fix system block structure: add cacheScope, remove type**

  **What to do**:
  - File: `src/index.ts`
  - Find billing header injection (search `system.unshift`): change `{ type: "text", text: ... }` → `{ text: ..., cacheScope: null }`
  - Find identity injection (search `identityBlock` or `splice(1, 0`): change `{ type: "text", text: ... }` → `{ text: ..., cacheScope: "org" as const }`
  - Find security framing injection (search `SECURITY_RESEARCH_FRAMING` + `push`): change `{ type: "text" as const, text: ..., cache_control: ... }` → `{ text: ..., cacheScope: null }`
  - File: `src/types.ts` (or wherever `SystemBlock` type is defined): update interface to include `cacheScope?: "global" | "org" | null` and make `type` optional

  **Must NOT do**:
  - Don't strip `type` from caller-provided blocks (OpenCode sends them with type — leave those)
  - Don't change billing header text format
  - Don't change block ordering

  **Acceptance Criteria**:
  - [ ] `grep -c '"type": "text"' dist/bundle.js` should NOT match in our injected blocks (hard to grep minified — verify via test instead)
  - [ ] New test from T3 passes asserting no `type` field on injected blocks
  - [ ] Build clean: `bun run build`

- [ ] 2. **Add permanent wire-format diagnostic logging**

  **What to do**:
  - File: `src/index.ts`
  - Find `[400-debug]` logging block (around line 2880). AFTER existing lines, add:
    ```
    log(`[400-debug] system[0] keys=${Object.keys(system0).join(",")} cacheScope=${system0?.cacheScope ?? "absent"} hasType=${"type" in (system0 || {})}`)
    log(`[400-debug] system[1] keys=${Object.keys(system1).join(",")} cacheScope=${system1?.cacheScope ?? "absent"} hasType=${"type" in (system1 || {})}`)
    log(`[400-debug] system_block_count=${parsed.system?.length ?? 0}`)
    ```
  - Find `[usage]` log line (around line 3340). BEFORE it, add:
    ```
    log(`[200-wire] model=${requestModelId ?? "unknown"} system_blocks=${...} tools=${...} messages=${...} body_len=${...}`)
    ```
  - These are PERMANENT — never remove them. They're the diagnostic trail for future 400 investigations.

  **Must NOT do**:
  - Don't remove existing log lines
  - Don't log the full body (too large) — just metadata

  **Acceptance Criteria**:
  - [ ] `grep -c '\[400-debug\] system\[0\]' src/index.ts` ≥ 1
  - [ ] `grep -c '\[200-wire\]' src/index.ts` ≥ 1

- [ ] 3. **Wire-format regression test suite**

  **What to do**:
  - New file: `src/plugin/wire-format.test.ts`
  - Test cases:
    1. Billing header block has `cacheScope: null` and NO `type` field
    2. Identity block has `cacheScope: "org"` and NO `type` field
    3. System block order: billing at [0], identity at [1]
    4. Billing header format matches v117 regex: `cc_version=\d+\.\d+\.\d+\.[a-f0-9]{3}`
    5. `cch` attestation is exactly 5 hex chars
    6. `cch` placeholder `00000` is replaced after attestation

  **Must NOT do**:
  - Don't test Anthropic API directly (no live calls in tests)
  - Don't mock the entire plugin — test the block structure + attestation independently

  **Acceptance Criteria**:
  - [ ] `bun test src/plugin/wire-format.test.ts` → ≥5 pass, 0 fail
  - [ ] Tests cover: block structure, block order, billing format, cch length, cch replacement

---

## Commit Strategy

- One commit: `fix(plugin): align system block wire format with v117 (cacheScope + diagnostics + tests)`
- Push to `origin/master`
- Rebuild bundle

Pre-commit: `bun run build && bun test` must pass.

---

## Success Criteria

```bash
cd ~/WebstormProjects/opencode-anthropic-auth
bun run build                           # no errors
bun test                                # all pass (145 existing + 5+ new)
bun test src/plugin/wire-format.test.ts # 5+ pass, 0 fail
grep -c '\[200-wire\]' src/index.ts     # ≥ 1
grep -c '\[400-debug\] system' src/index.ts  # ≥ 1
```

After rebuild + restart OpenCode: large request (500K+ body) should no longer get 400 "out of extra usage" on accounts with 7% utilization.
