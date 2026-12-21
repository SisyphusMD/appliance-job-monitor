# #54 Dependency Dashboard

- Kind: issue, state: open, by renovate, created 2026-12-20T09:03:57-08:00
- Labels: none; milestone: none

This issue lists Renovate updates and detected dependencies. Read the [Dependency Dashboard](https://docs.renovatebot.com/key-concepts/dashboard/) docs to learn more.

## Config Migration Needed

 - [ ] <!-- create-config-migration-pr --> Select this checkbox to let Renovate create an automated Config Migration PR.

## Open

The following updates have all been created. To force a retry/rebase of any, click on a checkbox below.

 - [ ] <!-- rebase-branch=renovate/python-3.x -->[chore(deps): update dependency python to 3.15](pulls/51)
 - [ ] <!-- rebase-branch=renovate/uv-0.x -->[chore(deps): update dependency uv to v0.14.0](pulls/52)
 - [ ] <!-- rebase-all-open-prs -->**Click on this checkbox to rebase all open PRs at once**

## Detected Dependencies

<details><summary>github-actions (4)</summary>
<blockquote>

<details><summary>.forgejo/workflows/publish-release.yml (1)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`

</details>

<details><summary>.forgejo/workflows/publish.yml (3)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`

</details>

<details><summary>.forgejo/workflows/release.yml (5)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/setup-python v7.1.0@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`
 - `actions/setup-python v7.1.0@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`

</details>

<details><summary>.forgejo/workflows/tests.yml (8)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/setup-python v7.1.0@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`
 - `actions/setup-python v7.1.0@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/setup-python v7.1.0@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`
 - `actions/setup-python v7.1.0@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`
 - `python 3.14` → [Updates: `3.15`]
 - `python 3.14` → [Updates: `3.15`]

</details>

</blockquote>
</details>

<details><summary>pip_requirements (1)</summary>
<blockquote>

<details><summary>requirements-test.txt (1)</summary>

 - `pytest-homeassistant-custom-component ==0.13.375`

</details>

</blockquote>
</details>

<details><summary>regex (3)</summary>
<blockquote>

<details><summary>.forgejo/workflows/release.yml (1)</summary>

 - `uv 0.12.24` → [Updates: `0.14.0`]

</details>

<details><summary>.forgejo/workflows/tests.yml (3)</summary>

 - `yamllint 1.38.0`
 - `ruff 0.17.8`
 - `uv 0.12.24` → [Updates: `0.14.0`]

</details>

<details><summary>packaging/release-pins.env (1)</summary>

 - `SisyphusMD/project-rules 0.3.2`

</details>

</blockquote>
</details>
