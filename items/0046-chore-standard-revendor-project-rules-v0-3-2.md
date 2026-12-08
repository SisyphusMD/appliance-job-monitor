# #46 chore(standard): revendor project-rules v0.3.2

- Kind: pull, state: closed, by cody, created 2026-12-07T16:45:42-08:00
- Labels: merge-queue; milestone: none
- refs/pull/46/head -> main, merged: True

Closes #45

Revendors the standard at v0.3.2 with `packaging/revendor-standard.sh`: the shared ShellCheck pin becomes 0.12.0 and the vendored release verifier updates. The release-pins value is corrected from 0.2.0 to match the lock. All 17 vendored files match the tag, and ShellCheck 0.12.0 over every script is clean.

No tests: a mechanical revendor of vendored files, checked by the standard-sync check and the ShellCheck gate.


## forgejo-actions, 2026-12-07T16:47:16-08:00

<!-- ai-review -->
**AI review** of `61073668d2`: Clean mechanical revendor of the shared standard from v0.3.1 to v0.3.2 (ShellCheck pin bump, release verifier update, file mode fix), with a necessary correction to release-pins.env to match the lock. Well-scoped, linked to #45, changelog updated, and the 'No tests' justification is appropriate for vendored files guarded by the standard-sync check and ShellCheck gate.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
