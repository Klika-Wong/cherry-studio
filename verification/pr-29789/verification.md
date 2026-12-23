# MCP toolbar draft regression

Head `0e1b906b217fb5c3fa3bb946ff7e3a96e5cca41c`. Baseline `49d0cfda8886bdaf31152a594fe39c56ff6c7333`. Windows 11 x64, Node 26.15.1, pnpm 12.6.0. The local build used `CHERRY_RELEASE_JS_ONLY=true`. The MSVC toolchain was unavailable for the native terminal helper. After the default SQLite rebuild failed, I used the lockfile's bundled win32-x64 SQLite binary, checked an in-memory query in both Node and Electron and ran the workspace postinstall builds. No dependency changes.

Both changes were tested in a shared checkout before splitting the identical file bytes into independent PRs. `pnpm typecheck:node`, `pnpm typecheck:web`, scoped Oxlint, Oxfmt, `pnpm docs:check` and `git diff --check` passed. The full cross-platform CI matrix and native terminal build were not run.

## Desktop replay

I ran the compiled app in Electron 45.8.2 with a separate empty CS_DEV_PROFILE_ROOT per revision, the same Windows machine, default assistant in Manual MCP mode, no configured servers, English UI and dark theme. No model request or sign-in was needed. Build with `pnpm build:utility-process` and `pnpm exec electron-vite build`, then launch Electron from the checkout.

1. In Chat, pin MCP on the input toolbar. Click the MCP button.
2. Type **Write a summary of the meeting** into the empty composer. No server matches.
3. Press Enter. Check the editor text and visible dialogs. Press Escape and check the text again.

| Check | Before | After |
| --- | --- | --- |
| Before Enter | Full draft | Full draft |
| After Enter | Empty editor, Edit Assistant opens | Full draft, no dialog |
| After Escape | Empty editor | Full draft, no dialog |

Both captures show the test window after pressing Enter.

### Before
![Before the fix, the settings dialog opens and the editor is empty](./before.png)

### After
![After the fix, the draft stays in the editor](./after.png)

## Renderer coverage

```sh
node node_modules/vitest/vitest.mjs run src/renderer/components/composer/tools/definitions/__tests__/mcpStatusTool.test.tsx src/renderer/components/QuickPanel/__tests__/view.test.tsx src/renderer/components/__tests__/QuickPanelView.test.tsx src/renderer/components/composer/quickPanel/__tests__/unifiedPanel.test.ts src/renderer/components/composer/__tests__/ComposerSurface.test.tsx --maxWorkers=2
```

The original renderer returned an empty editor string after Enter. The repaired panel kept the exact draft and opened neither settings action. All 289 tests in five files passed.
