# #44 docs: say pull requests merge through the merge queue

- Kind: pull, state: closed, by cody, created 2026-12-07T14:35:15-08:00
- Labels: merge-queue; milestone: none
- refs/pull/44/head -> main, merged: True

Closes #43

One line in `CHANGELOG.md`. Branched one commit behind `main` on purpose: this PR is the proof that the queue tests a behind PR on `gitea-mq/<n>` and merges it.

No tests: documentation only.

## forgejo-actions, 2026-12-07T14:40:57-08:00

<!-- ai-review -->
**AI review** of `9bcb7c9dfc`: The PR adds one CHANGELOG line documenting the merge queue, closing #43. The ci.yml hunk in the diff is an artifact of the branch being intentionally cut one commit behind main (the PR's stated purpose as the merge-queue proof); the author confirmed it is byte-identical to main's current content, so the net change is documentation only.

### Withdrawn

- **F1** (blocking, `.forgejo/workflows/ci.yml:18`) Unrelated CI concurrency change in a docs-only PR (rule 7): The PR title, description ("One line in CHANGELOG.md", "No tests: documentation only") and linked issue #43 are all about documenting the merge queue. The diff also changes `cancel-in-progress` from `true` to `false` in `ci.yml` and adds a comment citing issue #183. That is an independently useful CI-behaviour fix that does not serve #43 and is not needed for the merge-queue proof (the queue runs on `gitea-mq/**` pushes, not `pull_request_target`). Rule 7 requires it in its own PR. Remove the `ci.yml` hunk from this PR and file it separately against #183.
  - Reviewer: Withdrawn. The author's explanation is correct: the branch was cut one commit behind main on purpose (as the PR description states) to serve as the merge-queue proof for #43. The ci.yml content is already on main (blob 634b313, prior PR); the hunk appears only because the diff base is behind. The net change this PR introduces is the single CHANGELOG line. Rule 7 is satisfied.


Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W3siaWQiOiAiRjEiLCAiZmlsZSI6ICIuZm9yZ2Vqby93b3JrZmxvd3MvY2kueW1sIiwgImxpbmUiOiAxOCwgInNldmVyaXR5IjogImJsb2NraW5nIiwgInN0YXR1cyI6ICJ3aXRoZHJhd24iLCAidGl0bGUiOiAiVW5yZWxhdGVkIENJIGNvbmN1cnJlbmN5IGNoYW5nZSBpbiBhIGRvY3Mtb25seSBQUiAocnVsZSA3KSIsICJkZXRhaWwiOiAiVGhlIFBSIHRpdGxlLCBkZXNjcmlwdGlvbiAoXCJPbmUgbGluZSBpbiBDSEFOR0VMT0cubWRcIiwgXCJObyB0ZXN0czogZG9jdW1lbnRhdGlvbiBvbmx5XCIpIGFuZCBsaW5rZWQgaXNzdWUgIzQzIGFyZSBhbGwgYWJvdXQgZG9jdW1lbnRpbmcgdGhlIG1lcmdlIHF1ZXVlLiBUaGUgZGlmZiBhbHNvIGNoYW5nZXMgYGNhbmNlbC1pbi1wcm9ncmVzc2AgZnJvbSBgdHJ1ZWAgdG8gYGZhbHNlYCBpbiBgY2kueW1sYCBhbmQgYWRkcyBhIGNvbW1lbnQgY2l0aW5nIGlzc3VlICMxODMuIFRoYXQgaXMgYW4gaW5kZXBlbmRlbnRseSB1c2VmdWwgQ0ktYmVoYXZpb3VyIGZpeCB0aGF0IGRvZXMgbm90IHNlcnZlICM0MyBhbmQgaXMgbm90IG5lZWRlZCBmb3IgdGhlIG1lcmdlLXF1ZXVlIHByb29mICh0aGUgcXVldWUgcnVucyBvbiBgZ2l0ZWEtbXEvKipgIHB1c2hlcywgbm90IGBwdWxsX3JlcXVlc3RfdGFyZ2V0YCkuIFJ1bGUgNyByZXF1aXJlcyBpdCBpbiBpdHMgb3duIFBSLiBSZW1vdmUgdGhlIGBjaS55bWxgIGh1bmsgZnJvbSB0aGlzIFBSIGFuZCBmaWxlIGl0IHNlcGFyYXRlbHkgYWdhaW5zdCAjMTgzLiIsICJyZXNwb25zZSI6ICJXaXRoZHJhd24uIFRoZSBhdXRob3IncyBleHBsYW5hdGlvbiBpcyBjb3JyZWN0OiB0aGUgYnJhbmNoIHdhcyBjdXQgb25lIGNvbW1pdCBiZWhpbmQgbWFpbiBvbiBwdXJwb3NlIChhcyB0aGUgUFIgZGVzY3JpcHRpb24gc3RhdGVzKSB0byBzZXJ2ZSBhcyB0aGUgbWVyZ2UtcXVldWUgcHJvb2YgZm9yICM0My4gVGhlIGNpLnltbCBjb250ZW50IGlzIGFscmVhZHkgb24gbWFpbiAoYmxvYiA2MzRiMzEzLCBwcmlvciBQUik7IHRoZSBodW5rIGFwcGVhcnMgb25seSBiZWNhdXNlIHRoZSBkaWZmIGJhc2UgaXMgYmVoaW5kLiBUaGUgbmV0IGNoYW5nZSB0aGlzIFBSIGludHJvZHVjZXMgaXMgdGhlIHNpbmdsZSBDSEFOR0VMT0cgbGluZS4gUnVsZSA3IGlzIHNhdGlzZmllZC4ifV0= -->

## cody, 2026-12-07T15:04:09-08:00

The `ci.yml` hunk is not a change this PR makes. It is byte-identical to `main`'s `.forgejo/workflows/ci.yml` (blob 634b313, merged in the earlier re-copy PR) and appears only because this branch was cut one commit behind `main` on purpose: the PR is the merge-queue proof that a behind PR is tested on `gitea-mq/<n>` and merged. Against `main` (7e3a2a0b23) the net diff is the one documentation line, so rule 7 holds and "No tests: documentation only" is accurate. Without the copied file, the PR head would fail Copies match.
