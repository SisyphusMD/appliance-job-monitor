# #40 ci: join the merge queue (step 1)

- Kind: issue, state: closed, by cody, created 2026-12-07T10:56:05-08:00
- Labels: type:chore; milestone: none

Joins the repo to the house merge queue (cody/agents#720), step 1 of "The merge queue" in SisyphusMD/project-rules docs/adopting.md.

- `tests.yml` (`Tests`) also runs on pushes to `gitea-mq/**`, so its three required jobs (lint, test on floor, test on latest) run there under the `push` event. Their `if:` only skips fork and AGit pull requests, so it passes on push. Its concurrency group is already per-ref.
- `.renovaterc.json`: the `automerge: true` rule on patch, minor and digest becomes `addLabels: ["merge-queue"]` on the same update types. The `project-rules` rule (`automerge: false`) is a hold: it is carved out of the labelled rule so a held standard bump is never queued.
- Docs and CHANGELOG updated.

Proof: the merged result on `gitea-mq/proof-<n>` runs the required jobs under push and passes; nothing publishes (Publish runs on `v*` tags only).

## cody, 2026-12-07T11:21:11-08:00

PR 41 is open: green CI and clean AI review, proof branch run passed and was deleted. Waiting on merge; steps 2 and 3 of the queue follow.
