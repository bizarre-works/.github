<!--
Title: use Conventional Commits in English — e.g. `feat(scope): ...`, `fix(scope): ...`, `refactor(scope): ...`.
Conventions: no issue ID in the branch name or commit subject — link related issues at the bottom instead.
History must be ready for rebase + fast-forward (no merge or squash commits).
Keep the PR focused so a reviewer can grasp it quickly. Delete any section that does not apply.
-->

## Summary

<!-- What this change does and why, in one short paragraph. A reviewer should understand the purpose from this alone. -->

## Scope & non-goals

<!-- What is included, and what this PR deliberately does NOT change. -->

## Type of change

- [ ] Feature (`feat`)
- [ ] Fix (`fix`)
- [ ] Refactor (`refactor`)
- [ ] Performance (`perf`)
- [ ] Chore / build / tooling (`chore`, `build`, `ci`)
- [ ] Docs (`docs`)
- [ ] Tests (`test`)

## What changed

<!-- Area-level overview so the reviewer knows where to look. One bullet per area. -->

-

## Key decisions

<!-- Notable implementation or design decisions and alternatives weighed. Omit for mechanical changes. -->

## Verification

<!-- List the exact offline/automated commands run and their outcomes, and keep offline checks clearly separated from manual/live testing. -->

- [ ] Build / compiler warnings check passes
- [ ] Automated tests / verification gates pass
- [ ] Manual / live verification completed (describe environment, version, and observations below, or mark N/A)

<!-- For larger or higher-risk changes, add a short summary of what was tested manually. Specifics beat ticks. -->

<details>
<summary>Screenshots / recordings / logs (optional)</summary>

<!-- Before / after screenshots, UI captures, or key log excerpts. Delete if not applicable. -->

</details>

## Risks & rollback

<!-- Delete entirely for docs / chore / test-only PRs. -->

- **Failure mode:** <!-- what breaks if this change is wrong -->
- **Rollback:** <!-- how to revert safely (e.g., git revert, uninstall/remove files, restore prior release) -->
- **Breaking changes:** none <!-- or describe compatibility impact + migration steps -->
- **Data / save / state impact:** none <!-- note any config, profile, or save-file impact -->
- **Config / flags:** none <!-- new INI keys, environment variables, or toggles -->

## Pre-integration checklist

- [ ] Self-reviewed the diff; no leftover debug code, stray logs, or commented-out blocks
- [ ] Reproducible from a clean checkout using the repository's documented build and test commands
- [ ] No secrets, personal paths, save backups, or large binary build artifacts committed
- [ ] Docs / README / technical references updated where behavior or contracts changed
- [ ] Branch is rebased onto the latest base; commits follow Conventional Commits in English and are ready for rebase + fast-forward

## Related issues and references (optional)

<!-- Link GitHub Issues (e.g., `Closes #7`), ADRs, reports, or related PRs. -->

-
