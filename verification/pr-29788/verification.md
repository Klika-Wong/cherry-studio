# MCP catalog prewarming

Head `57cd0a11da037d9bc3d9c0c73e55ca79bcdd046b`. Baseline `49d0cfda8886bdaf31152a594fe39c56ff6c7333`. Windows 11 x64, Node 26.15.1, pnpm 12.6.0. The local build used `CHERRY_RELEASE_JS_ONLY=true`. The MSVC toolchain was unavailable for the native terminal helper. After the default SQLite rebuild failed, I used the lockfile's bundled win32-x64 SQLite binary, checked an in-memory query in both Node and Electron and ran the workspace postinstall builds. No dependency changes.

Both changes were tested in a shared checkout before splitting the identical file bytes into independent PRs. `pnpm typecheck:node`, `pnpm typecheck:web`, scoped Oxlint, Oxfmt, `pnpm docs:check` and `git diff --check` passed. The full cross-platform CI matrix and native terminal build were not run.

## Regression

The original scheduler left server 4 uncached until slow servers 1 and 3 returned, even after server 2 failed. After the change, server 4 populated the shared cache before the slow pair settled. Limits 1, 4, invalid values and the ceiling of 16 are covered. Stopping the service while calls were pending prevented the next server starting.

Run from the repository root with the profile above.

```sh
node node_modules/vitest/vitest.mjs run src/main/ai/mcp/__tests__/McpCatalogService.test.ts src/main/ai/mcp/__tests__/McpRuntimeService.test.ts src/main/ipc/handlers/__tests__/mcp.test.ts
```

154 tests passed in 3 files.

## Controlled timing comparison

The timer covers the real McpCatalogService.prewarmActiveServerTools method through completion of all 12 tool listings. It excludes application startup. Use the mocks in McpCatalogService.test.ts. Start with a fresh service and empty cache. Return 12 active servers with IDs 0 through 11 in order. Have the runtime's listTools resolve with a single ready tool after 120 ms for IDs divisible by three, 15 ms otherwise. In each run, assert all 12 listings finished, each server's cache includes ready and peak concurrency equals the expected limit.

Alternate baseline, default candidate and candidate with CHERRY_MCP_PREWARM_CONCURRENCY=6 in that order. Discard one warm-up cycle. The five timed cycles used performance.now() in milliseconds.

| Version | Peak | Samples (ms) | Median | Range (ms) |
| --- | ---: | --- | ---: | --- |
| Baseline | 3 | 502.0, 499.5, 501.7, 507.2, 500.3 | 501.7 | 499.5–507.2 |
| Default | 3 | 281.1, 282.9, 280.9, 268.9, 268.5 | 280.9 | 268.5–282.9 |
| Configured | 6 | 155.2, 154.8, 157.2, 155.3, 140.4 | 155.2 | 140.4–157.2 |

At the same peak, median elapsed time dropped by 220.8 ms (44.0%). The six-slot result changes the resource budget. This test measures scheduling under controlled latency. The reporter's 56-server fleet and full cold start time have not been measured.

## Reproduce the timings

Save [bench.cjs](./bench.cjs) locally. From the root of the PR checkout with dependencies installed and the baseline commit available in Git, run `node path/to/bench.cjs`. The script creates two temporary files in the checkout and removes them on exit. In the [recorded output](./measurements.txt), round -1 is the warm-up. Each row lists the round, variant, elapsed milliseconds, peak concurrency and number of completed listings.
