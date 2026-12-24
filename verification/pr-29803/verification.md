# Legacy stdio discovery and recovery

[Cherry Studio #29803](https://github.com/CherryHQ/cherry-studio/pull/29803) · Tested revision `4e4d65ef83e45cd404160fcc007ea404668b32c3` · Previous head `e7321b92e407281bcdddb0fec4f7a6a8cd6112bd`

## Reproducing the three review findings

[Real stdio regressions](https://github.com/Klika-Wong/cherry-studio/blob/4e4d65ef83e45cd404160fcc007ea404668b32c3/src/main/ai/mcp/connections/__tests__/ExternalMcpConnection.test.ts#L1408) · [Cache policy tests](https://github.com/Klika-Wong/cherry-studio/blob/4e4d65ef83e45cd404160fcc007ea404668b32c3/src/main/ai/mcp/__tests__/stdioLegacyHint.test.ts)

Each case starts a real Node child and learns a legacy hint before reconnecting to the same command. The test uses the project's pinned SDK. The three regressions below failed against the previous head, then passed with the patch.

| Scenario | Previous head | Candidate |
| --- | --- | --- |
| Valid `initialize` result offering `2026-07-28` | SDK threw a plain unsupported-version error | Discarded the hint, probed once and connected in modern mode |
| Rejected prior, 1.5 s deadline, discovery delayed by 2.5 s | Returned a modern connection after the deadline | Returned `TimeoutError`. The probe PID was gone and no session child started after discovery |
| Child exited before answering `initialize` | Three starts for one reconnect | One start, `ConnectionClosed` propagated, hint cleared |

An additional case cancels during launch preparation and observes zero starts on reconnect. To check the deadline assertion, I removed only the abort listener in a temporary variant. It still rejected the late result, but the launch trace caught the extra session. Restoring the listener passed. The version mismatch check depends on the SDK's specific plain error text. The wire test covers that dependency.

Run from the checkout with dependencies installed. For the failing comparison, copy the two linked test files from the candidate into a checkout of the previous head and run the same focused command.

```sh
node node_modules/vitest/vitest.mjs run src/main/ai/mcp/connections/__tests__/ExternalMcpConnection.test.ts src/main/ai/mcp/__tests__/stdioLegacyHint.test.ts -t "cached stdio handshake|does not retry|does not loop"
```

## Prewarming 56 legacy servers

Baseline `3316b722758b40aff2e881713e924e525d7e56c6`. The scheduler comparison uses `McpCatalogService` from [#29788](https://github.com/CherryHQ/cherry-studio/pull/29788) at `57cd0a11da037d9bc3d9c0c73e55ca79bcdd046b`. Only the two rows marked Both combine those changes with this PR.

| Profile | Code | Five runs (ms) | Median (ms) | Range (ms) | Starts | Probes |
| --- | --- | --- | ---: | --- | ---: | ---: |
| Cold | Baseline | 9446, 9929, 10010, 9666, 9029 | 9666 | 9029–10010 | 112 | 56 |
| Cold | #29788 | 5251, 5178, 6008, 6034, 4953 | 5251 | 4953–6034 | 112 | 56 |
| Cold | #29803 | 10218, 9430, 9863, 10835, 9155 | 9863 | 9155–10835 | 112 | 56 |
| Cold | Both | 5289, 5301, 5265, 5332, 5017 | 5289 | 5017–5332 | 112 | 56 |
| Repeat | Baseline | 9331, 10151, 10420, 9773, 9336 | 9773 | 9331–10420 | 112 | 56 |
| Repeat | #29788 | 5284, 5870, 5759, 5483, 5622 | 5622 | 5284–5870 | 112 | 56 |
| Repeat | #29803 | 5375, 5074, 4971, 4731, 5084 | 5074 | 4731–5375 | 56 | 0 |
| Repeat | Both | 2844, 2930, 2799, 2950, 2746 | 2844 | 2746–2950 | 56 | 0 |

On repeat, this PR saved 4,699 ms (48.1%) on the original scheduler. With slot refilling it saved 2,778 ms (49.4%) compared with the scheduler alone. Together they cut prewarm time by 70.9% relative to baseline. The cold differences from adding hints were within run-to-run variation. Every timed run completed 56 initializations, 56 tool lists and 56 distinct cached tool names, with at most three listings in flight.

### Replay

Use Windows 11 x64, Node 26.15.1, Python 3.11 and pnpm 12.6.0. Select the baseline or candidate runtime and external connection with each scheduler in the same test harness. Baseline uses the original runtime and transport with the same cache schema available. For each round, use a fresh cache directory per configuration, then restart Vitest for the repeat run with those files. Rotate configuration order across rounds and reverse it on repeat.

Launch 56 local Python stdio fixtures with stable IDs and arguments. Each process logs a start and its JSON-RPC methods. Delay indices 0, 6, 12 and so on by 320 ms per launch. Return -32601 for `server/discover`, accept legacy `initialize` with version `2025-03-26` and expose one tool named for the PID. Time `prewarmActiveServerTools()` through completion with `performance.now()`. Check per-server method counts against the traces.

The four-way runs used the real catalog, runtime, SDK, stdio and disk persistence. Application registration, server records, shared cache and IPC used test substitutes. This is a controlled Windows prewarm measurement. Full Electron startup, the reporter's fleet and other platforms were outside the test.

### Compatibility and local checks

With eight legacy and four modern fixtures, all four configurations listed 12 tools on both runs. Each hint-enabled variant probed only the four modern servers on repeat. With both changes enabled, an upgraded server recovered, changing arguments triggered a new probe and a deliberate list failure left 11 of 12 available. Stopping prewarm let the first three tasks settle and dispatched none of the remaining nine. Across 40 timing and 10 compatibility samples, 4,121 child starts were cross-checked against the method traces.

The PR branch passed 312 tests across 11 files. With #29788 the same selection passed 319 tests, including the scheduler cases. Both passed `pnpm typecheck:node` and `pnpm typecheck:web`. Scoped Oxlint and Oxfmt, filename collision checks, `pnpm docs:check` and `git diff --check` passed locally. These checks used the JS-only Windows setup. The native terminal build and full cross-platform matrix were not run.

```sh
node node_modules/vitest/vitest.mjs run src/main/ai/mcp/__tests__/McpRuntimeService.test.ts src/main/ai/mcp/connections/__tests__/ExternalMcpConnection.test.ts src/main/ai/mcp/__tests__/stdioLegacyHint.test.ts src/main/ai/mcp/__tests__/McpCatalogService.test.ts src/main/data/__tests__/CacheService.persist.test.ts src/main/ai/mcp/__tests__/McpRuntimeService.timeoutPolicy.test.ts src/main/ipc/handlers/__tests__/mcp.test.ts src/main/data/__tests__/CacheService.test.ts src/main/data/__tests__/CacheService.shared.test.ts src/main/ai/mcp/__tests__/createMcpBridgeServer.test.ts src/main/ai/mcp/__tests__/LocalAgentMcpBridgeService.test.ts --maxWorkers=2
```

[Previous verification report](https://github.com/Klika-Wong/cherry-studio/blob/cec169db1b4fbb935c1eb7cd917a5758a521d1d9/verification/pr-29803/verification.md)
