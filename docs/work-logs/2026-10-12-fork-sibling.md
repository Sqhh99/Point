# Work Log: fix/fork-sibling (2026-10-12)

- Branched from `origin/main` `b7ff2a4`, which already includes #44 and #45.
- The task mentioned `conversations:send`, but this project has no such IPC—sending goes through `tasks:run`, so `siblingOf` was added to `TaskRequest`.
- Simply copying the branch origin was not enough: core's original `siblingsOf` only returned the question itself when a branch origin was present, so edit & re-ask still would not show 2/2. Updated it to group questions as siblings by "same source reply, same `start`, `end`, and `quote`".
- The Tester's `it.fails` test used the old interface `parentId: bq.parentId`; when promoting it to `it`, updated it to `siblingOf: bq.id`. This matches the new interface required by this fix, while the expected outcome remained unchanged.
- Known issue: When multiple edit & re-ask questions exist for the same text span, the "⑂ n branches" chip counts each one separately instead of merging them.
- Results: `lint` and `typecheck` exited with 0; core 149 passed; main 646 passed, 14 skipped; build passed; e2e 14 passed, 1 skipped.
