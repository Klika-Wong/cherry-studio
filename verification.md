## Chat context usage during a reply

Baseline `38c8372ee153efa9db2a9147614fbe37aa1b8008` and tested head `70b93e2c270207e9942187d34ae604c51f208228`. Windows 11 x64, Node 26.15.1, Electron 45.8.2. Each run used a separate profile with a local OpenAI-compatible Chat Completions endpoint, the same model mapping and a 10,000-token window. No paid model or personal chat history was used.

### Regression 1 · A tool step reports usage

1. Enable the built-in `render_ui` tool and send a sample message in Chat.
2. Have the endpoint return a tool call and usage totaling 2,100 tokens. Check that the follow-up request contains the tool result. Start returning text and hold that second stream open.
3. Inspect the composer meter while the reply is still streaming. Finish with usage totaling 4,200 tokens and inspect it again.

| Composer | Original | Updated |
| --- | --- | --- |
| While step two streams | No meter | 21% |
| After the reply finishes | 42% | 42% |

Both follow-up requests contained the tool result. The meter's `aria-valuenow` matched the percentages above. The final step replaces the earlier measurement.

![Before, no meter during the second step](https://raw.githubusercontent.com/Klika-Wong/cherry-studio/124fddd448ff478d8cf5622340a3c6a90c6829d6/before-step.png)
![After, 21% during the second step](https://raw.githubusercontent.com/Klika-Wong/cherry-studio/124fddd448ff478d8cf5622340a3c6a90c6829d6/after-step.png)
![After, 42% once the reply finishes](https://raw.githubusercontent.com/Klika-Wong/cherry-studio/124fddd448ff478d8cf5622340a3c6a90c6829d6/final-step.png)

### Regression 2 · Usage arrives only at the end

Use the same setup for an ordinary text reply. Hold the stream open without sending usage. Finish with 4,200 tokens, start another reply without a count and stop it.

Originally there was no indication that usage was pending. The new composer shows a waiting hint and no numeric meter. Both versions ended at 42%. The next reply did not inherit 42%, and stopping it removed the hint.

![Before, waiting for the first report](https://raw.githubusercontent.com/Klika-Wong/cherry-studio/124fddd448ff478d8cf5622340a3c6a90c6829d6/before-step.png)
![After, waiting for the first report](https://raw.githubusercontent.com/Klika-Wong/cherry-studio/124fddd448ff478d8cf5622340a3c6a90c6829d6/after-pending.png)
![After stopping the next reply](https://raw.githubusercontent.com/Klika-Wong/cherry-studio/124fddd448ff478d8cf5622340a3c6a90c6829d6/after-cancel.png)

### Automated checks and limits

The active-reply test failed on the original implementation. On the tested head, run `node node_modules/vitest/vitest.mjs run src/renderer/pages/home/__tests__/ChatContent.test.tsx src/renderer/components/composer/variants/__tests__/ChatComposer.test.tsx src/main/ai/runtime/aiSdk/observers/__tests__/usage.test.ts src/main/ai/streamManager/__tests__/pipeMessageStream.test.ts src/renderer/hooks/__tests__/useHistoryReplies.test.ts src/renderer/pages/home/__tests__/ChatComposerSlot.test.tsx --maxWorkers=1` from the repo root. All 303 tests passed. A prior two-worker run had a failure in an unrelated voice dictation test. The single-worker run passed. One local run timed out while the endpoint held the response open. The final run used SSE keepalive comments while waiting.

The web TypeScript check, scoped lint and formatting, translation checks, built-in knowledge, theme and docs checks passed. This used the JS runtime, with declaration generation skipped for the agent runtime after a build error. Native speech, installers, other operating systems and live providers weren't tested.