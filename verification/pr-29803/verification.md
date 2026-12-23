# Repeat legacy stdio launch verification

[Real stdio regression](https://github.com/Klika-Wong/cherry-studio/blob/e7321b92e407281bcdddb0fec4f7a6a8cd6112bd/src/main/ai/mcp/__tests__/McpRuntimeService.test.ts#L1132) · [Cache policy tests](https://github.com/Klika-Wong/cherry-studio/blob/e7321b92e407281bcdddb0fec4f7a6a8cd6112bd/src/main/ai/mcp/__tests__/stdioLegacyHint.test.ts) · Tested head `e7321b92e407281bcdddb0fec4f7a6a8cd6112bd` against `3316b722758b40aff2e881713e924e525d7e56c6`.

The new wire test failed on the original runtime with an extra `server/discover` and process start. On this branch it observes one repeat launch with a fresh `initialize` and `tools/list`, a fresh probe after manual restart, and successful recovery after switching the fixture to modern-only. Six temporary faulty variants were caught by the tests for expiry, identity, capacity, cancellation, late success and rejected-prior recovery.

| 56 local legacy stdio servers | Process starts | Discovery probes | Prewarm time (ms) | Median (ms) |
| --- | ---: | ---: | --- | ---: |
| Original runtime | 112 | 56 | 8998, 8902, 9008 | 8998 |
| First launch on this branch | 112 | 56 | 8922 | Single run |
| Subsequent launches | 56 | 0 | 4552, 4664, 4537 | 4552 |

Repeat prewarming took **4446 ms less (49.4%)** at the same peak of three. Each run completed 56 initializations and 56 tool lists. This measures a controlled all-legacy workload, not application startup or the reporter's production fleet.

<details>
<summary>Replay and scope</summary>

Windows 11 x64, Node 26.15.1, Python 3.11, pnpm 12.6.0. Run from the checkout with dependencies installed.

```sh
node node_modules/vitest/vitest.mjs run src/main/ai/mcp/__tests__/McpRuntimeService.test.ts src/main/ai/mcp/connections/__tests__/ExternalMcpConnection.test.ts src/main/ai/mcp/__tests__/stdioLegacyHint.test.ts src/main/ai/mcp/__tests__/McpCatalogService.test.ts src/main/data/__tests__/CacheService.persist.test.ts src/main/ai/mcp/__tests__/McpRuntimeService.timeoutPolicy.test.ts src/main/ipc/handlers/__tests__/mcp.test.ts src/main/data/__tests__/CacheService.test.ts src/main/data/__tests__/CacheService.shared.test.ts --maxWorkers=2
```

All 286 tests in nine files passed. Both type checks, scoped Oxlint and Oxfmt, `pnpm docs:check`, pairing and `git diff --check` passed.

For the separate timing run, use a fresh Vitest process per sample. Keep server IDs, command, arguments and cache path fixed. Run the original batch scheduler with 56 local Python stdio fixtures in order. Delay every sixth fixture by 320 ms per process start, beginning at index zero. Log launches and methods per PID. Reply to `server/discover` with JSON-RPC -32601, accept `initialize` with protocol 2025-03-26 and return one tool named for the PID. Measure `prewarmActiveServerTools()` through completion using `performance.now()`. Check all 56 distinct tool names in the shared cache.

Use the real runtime, SDK, stdio transport and main persist tier with isolated cache.json, with test doubles for the application registry, server records, shared cache and IPC. Seed with one cold run, then run baseline, repeat, repeat, baseline, baseline, repeat. Baseline uses the original runtime and external connection files. No changes from #29788 are required.
</details>
