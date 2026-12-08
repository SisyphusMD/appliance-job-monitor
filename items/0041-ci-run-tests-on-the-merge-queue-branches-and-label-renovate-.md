# #41 ci: run Tests on the merge queue branches and label Renovate updates for the queue

- Kind: pull, state: closed, by cody, created 2026-12-07T11:11:49-08:00
- Labels: none; milestone: none
- refs/pull/41/head -> main, merged: True

Closes #40

Step 1 of the merge queue (cody/agents#720), per project-rules docs/adopting.md.

- `tests.yml` also runs on push to `gitea-mq/**`. The `if:` on `lint` and `test` only skips fork and AGit pull requests, so all three required jobs run on push. Concurrency was already per ref. `publish.yml` runs only on `v*` tags and the release workflows only on dispatch, so nothing publishes.
- `.renovaterc.json`: `automerge: true` on patch, minor and digest becomes `addLabels: ["merge-queue"]`. `SisyphusMD/project-rules` is excluded from it with `excludeDepNames` because that bump is held for review (the old `automerge: false` is dropped as redundant).
- CONTRIBUTING and CHANGELOG updated.

Proof: this commit pushed to `gitea-mq/proof-40` (branch based on current main, so identical to the merge) ran `Tests / Lint and repository checks (push)`, `Tests / Test on Home Assistant floor (push)` and `Tests / Test on Home Assistant latest (push)`, all success. The proof branch is deleted.

Until the queue and protection (steps 2 and 3) land, Renovate updates wait for a maintainer.


## forgejo-actions, 2026-12-07T11:16:24-08:00

<!-- ai-review -->
**AI review** of `4883367227`: Clean, focused CI config change that adds gitea-mq/** to the Tests workflow push trigger and switches Renovate from automerge to merge-queue labelling, with the standard bump correctly excluded. The proof branch run validates the trigger, and the docs/CHANGELOG updates match the behaviour.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
