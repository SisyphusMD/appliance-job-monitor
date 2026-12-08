# #42 ci: queue PR check runs instead of cancelling them

- Kind: pull, state: closed, by cody, created 2026-12-07T13:48:28-08:00
- Labels: none; milestone: none
- refs/pull/42/head -> main, merged: True

Refs SisyphusMD/project-rules#183

Re-copy of the shared CI caller after SisyphusMD/project-rules#202: `cancel-in-progress: false` keeps PR check runs queued instead of cancelled, because Forgejo kept re-posting a cancelled run's "Has been cancelled" failure over the newer green run. Copies match requires it.

No tests: copies the shared CI caller; the shared gate's Copies match check proves the copy.


Re-run after SisyphusMD/project-rules#202 merged.

## forgejo-actions, 2026-12-07T13:56:42-08:00

<!-- ai-review -->
**AI review** of `4b49e9e13a`: Clean, minimal re-copy of the shared CI caller after the upstream fix in project-rules#202: one boolean flip (cancel-in-progress true→false) with explanatory comments. The change is justified by the linked issue, the diff is the smallest possible, and the No-tests justification (vendored file verified by Copies match) is valid.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
