# #45 Revendor the standard at v0.3.2 (ShellCheck 0.12.0 pin and SC2337 fixes)

- Kind: issue, state: closed, by cody, created 2026-12-07T16:44:23-08:00
- Labels: type:chore; milestone: none

The vendored standard moves to v0.3.2, which fixes ShellCheck 0.12.0 SC2337 in the shared scripts and bumps the shared ShellCheck pin in `packaging/shellcheck-all.sh` to 0.12.0 so the Linux gate fails on what the macOS runners' newer ShellCheck fails on.

Plan: revendor with `packaging/revendor-standard.sh` after bumping `PROJECT_STANDARD`, check that this repo's own scripts are clean under ShellCheck 0.12.0, and keep the standard-sync check green.
