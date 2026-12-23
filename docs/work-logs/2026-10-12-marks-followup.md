# Work Log: ④ Marks Follow-Up Fixes (2026-10-12)

- Branched `fix/marks-followup` from `origin/main` in a separate worktree, and later merged the latest `main` commit `f2204b0` (including #41) using a regular merge without rebasing.
- Initially changed region anchors to `{ sha, page, rect }` per requirements. Later instructed to keep the existing structure (#41's tests were written against `sha`, `page`, width, and height), so reverted that part. Confirmed the current anchor has no path fields.
- Root cause: `tasks-ipc` forwarded an empty-string `docId` verbatim, and `loadBatch` short-circuited with `docId && …`, causing "no `docId`" to mean "skip checking which document marks belong to". Fixed both places.
- The `::selection` test was initially tripped by a CSS comment I wrote myself; reworded the comment.
- Results: `lint` and `typecheck` exited with 0; core 143 passed; main 620 passed, 4 skipped; build passed; e2e 13 passed, 1 skipped.
- Merged `main` `90bdd78` (including #43). Updated `capturesDir` to check layer by layer: starting from the workspace realpath, check `.point` then `captures`, verifying at each level that the realpath stays inside the workspace, and creating missing directories one level at a time inside the verified real parent instead of recursive `mkdir`. Promoted the corresponding `it.fails` in #43 to `it`. Junction tests only run on Windows; simulated them locally with directory symlinks via `POINT_JUNCTION_AS_SYMLINK=1`, and all 10 passed.
