## T5 Learnings

### BusEvent pattern in OpenCode
- `BusEvent.define(type, zodSchema)` — ephemeral, not persisted. Registered in a global registry (bus-event.ts).
- `SyncEvent.define({type, version, aggregate, schema})` — persisted to DB via sync system.
- Both imported from `@/bus/bus-event` and `../sync` respectively.
- The `BusEvent.payloads()` function auto-discovers all registered events via the registry map — no manual wiring needed for SDK event bridge.

### TokensLive event added
- Added as `Event.TokensLive` in `MessageV2.Event` namespace in `message-v2.ts`
- Type string: `"message.tokens.live"`
- Used plain `z.string()` for sessionID/messageID/modelID/providerID (not branded `.zod` types) since this is ephemeral and doesn't need DB-level type safety
- `buildLiveTokenEvent()` helper validates via `schema.parse()` — will be called by processor.ts in T8
- `TokensLivePayload` type exported for downstream consumers

### Typecheck
- `bun run typecheck` in packages/opencode runs `tsgo --noEmit`
- Clean pass after changes, no pre-existing errors

## T6 Learnings

### raw-chunk-anthropic.ts parser
- Pure function `parseAnthropicRawChunk(rawValue: unknown): ParsedRawChunk | null` — zero imports, zero side effects
- Discriminated union `ParsedRawChunk` with `kind: "message_start" | "message_delta"`
- Anthropic SSE `message_start` nests usage at `rawValue.message.usage` (NOT top-level)
- Anthropic SSE `message_delta` has usage at `rawValue.usage` (top-level)
- `cache_read_input_tokens` and `cache_creation_input_tokens` are optional (default 0)
- Manual type guards used instead of Zod for hot-path performance
- 16 tests pass covering all event types, null/undefined/malformed inputs, and type mismatches

## Final Session Learnings (2026-04-19)

### Build Environment
- OpenCode build script targets linux-arm64 — fails on x64 hosts. Dev mode (`bun run dev`) works fine.
- `tsgo` not on PATH — LSP diagnostics serve as equivalent typecheck.
- SDK event bridge uses `BusEvent.payloads()` auto-discovery — no manual wiring needed.

### Architecture Decisions
- T2 (mock SSE server) deferred — not on critical path
- T11-T14 combined into single context.tsx edit (63→189 lines, under 200 limit)
- `(event as any)` cast in sync.tsx for new event type — pragmatic until SDK rebuild
- 500ms debounce on phase:final → clear prevents flicker
- 60s dedup on plugin toast prevents spam

### Tech Debt
- pricing.ts duplicated between plugin and OpenCode — rate changes must propagate to both
- SDK needs rebuild (`bun --cwd packages/sdk/js run build`) to add typed event union entry
- OpenCode build script needs x64 target for this dev environment
