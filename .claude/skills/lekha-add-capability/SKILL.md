---
name: lekha-add-capability
description: Use when giving the Lekha LINE bot a new ability, adding or changing an agent tool, adding an action the user must confirm (draft then YES), or when the bot ignores a tool, says it can't do something it can, or claims an action it never performed.
---

# Add a capability to Lekha

Pushing to `main` deploys the live bot. There is no staging.

## Choose the shape

| The capability | Build |
|---|---|
| Reads or computes something | Tool |
| Changes the user's own Lekha data (task, list, fact) | Tool that writes directly |
| Sends, books or changes something outside Lekha | Draft tool plus a **pending action**. Never execute from the tool itself |
| Fixed command, no reasoning needed | `lib/shortcuts.ts` or `lib/admin-commands.ts`, no LLM |

## Tool

1. `lib/tools/<name>.ts`: export `build<Name>Tools(userId)`. Use that bound `userId`, never one from tool arguments.
2. Google calls go through `withGoogleClient` (`lib/tools/with-google.ts`). Return `{ ok: false, error }` for failures: thrown errors get paraphrased by the model.
3. Register it in `lib/tools/index.ts`, gated on the env vars or connection it needs.
4. Set `hints`. Omit only if it is useful in nearly every message. Add `"media"` if it can act on a file just sent.
5. A new intent also needs a pattern in `lib/fast-classify.ts`. When unsure, return `undefined`, which keeps every tool available.
6. Mention it in `lib/llm/prompts.ts`.

## Pending action

1. Variant in `PendingAction` (`lib/confirm.ts`). Queue with `appendPending`, which is atomic because the model drafts in parallel.
2. Case in `executeOne`, with `logSent`, in `lib/pending-runner.ts`.
3. Render it in `lib/llm/render-drafts.ts` from the tool arguments, so the user approves exactly what will run.

## Check

```bash
npm run typecheck && npm test && npm run test:eval && npm run build
```

Add a routing case to `tests/fast-classify.test.ts`. Cover Thai as well as English phrasing. Real-model suites (`npm run eval:small`) cost money, so ask first.

## Bot ignores the tool?

Check in order: is it in the registry for this user (env, Google connection, disabled categories)? Did the hint exclude it? Only then look at the prompt. `/audit <userId>` shows the hint and every tool call of a real turn.
