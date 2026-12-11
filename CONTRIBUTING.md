# Contributing

Repositories in the `alkimiya-works` organization use a simplified Gitflow model. The model keeps release history linear and auditable while allowing lightweight maintenance work to move quickly.

## Language Policy

All repository artifacts—source code, comments, documentation, commit messages, pull request titles and descriptions, GitHub Issues, and release notes—must be written in **English**.

## Branch Roles

| Branch | Role |
| --- | --- |
| `main` | Production / release branch and the sole source for stable releases |
| `dev` | Development and integration branch for the next release |
| Work branches | Isolated feature, fix, refactoring, documentation, test, or maintenance work |

`main` must contain only commits fast-forward promoted from `dev`. Do not implement changes directly on `main`.

This branch model and integration flow are organization policy. Individual repositories own their CI triggers, build scripts, and release workflows within this model; those choices do not redefine branch roles or pull request targets.

A repository that cannot follow this branch model must record an explicit exception in its canonical repository documentation (for example, `README.md` or an ADR). The exception must state its scope, rationale, risks, controls, approval authority, and exit conditions. An implicit or undocumented branch model is not an accepted variation.

## Repository Setup and Quality Gates

Follow the repository's `README.md` or contributor guide after cloning the repository or creating a worktree. Install pinned dependencies and toolchains, enable any repository-managed Git hooks, and run the documented check, test, and build gates for the change.

Do not bypass repository-managed hooks with `git commit --no-verify`.

## Choosing Direct Development or a Pull Request

Direct commits to `dev` are allowed. They are commonly appropriate for small fixes, documentation updates, and routine maintenance, though not strictly restricted to those categories.

Use a dedicated work branch and pull request when a change is substantial, risky, benefits from structured review, or should be discussed independently. Work branches must start from the latest `origin/dev`.

Recommended branch prefixes include:

- `feature/...`
- `fix/...`
- `refactoring/...`
- `docs/...`
- `test/...`
- `chore/...`

This list is descriptive rather than exhaustive. Prefer a clear, specific branch name over a generic one. Do not embed issue tracker IDs in branch names; link relevant GitHub Issues in the pull request body instead.

## Direct Commits to `dev`

Synchronize `dev`, make the change, run the repository's required quality gates, and create a Conventional Commit:

```bash
git switch dev
git pull --ff-only origin dev
git add <paths>
git commit
git push origin dev
```

Do not force-push `dev`.

## Pull Requests

1. Synchronize `dev`.
2. Create a work branch from the latest `origin/dev`.
3. Commit using Conventional Commits in English.
4. Run the repository's documented quality gates after rebases and before opening or updating a pull request.
5. Push the work branch and open a pull request targeting `dev`.
6. Complete the organization [pull request template](./pull_request_template.md).
7. Merge with **rebase merge** after review and required checks pass.

```bash
git switch dev
git pull --ff-only origin dev
git switch -c feature/example
```

Rebase a work branch onto an updated `dev`; do not merge `dev` into the work branch. Do not use merge commits or squash merge. Keep commits independently understandable and ready for rebase and fast-forward integration.

## Commit Messages

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/) in English:

```text
type(scope): imperative summary

- Explain the behavior that changed and why.
- Add implementation or verification details that are not obvious from the diff.
- Call out compatibility, migration, save-safety, or follow-up considerations.
```

Common commit types:

- `feat`: new user- or consumer-facing capability
- `fix`: bug fix
- `docs`: documentation-only change
- `refactor`: internal restructuring without a behavior change
- `test`: test-only change
- `build`: build system or dependency change
- `ci`: CI/CD configuration change
- `chore`: repository maintenance that does not fit another type
- `perf`: performance improvement
- `revert`: revert of an earlier commit

Use a short, lowercase, kebab-case scope when a subsystem or module is clear. Write the summary in the imperative mood describing the outcome. Separate the body from the header with a blank line, and use concise bullet points for non-trivial changes.

Do not include issue identifiers in the commit subject. Link GitHub Issues, ADRs, and related pull requests in the pull request body.

## Promoting `dev` to `main`

Promotion from `dev` to `main` is strictly a **fast-forward-only** operation. Synchronize and validate `dev`, then advance `main` without creating a merge commit:

```bash
git switch dev
git pull --ff-only origin dev

# Run the repository's documented validation and test gates.

git switch main
git pull --ff-only origin main
git merge --ff-only dev
git push origin main

git switch dev
```

If the fast-forward merge fails, stop and resolve branch divergence deliberately. Never replace `--ff-only` with a merge commit.

Hotfixes must not bypass the `dev` -> `main` promotion flow without explicit maintainer direction.

## Releases and Versioning

Validated-`main` publication is the organization default. Every published release must follow the [Release and Versioning Process](./docs/release-process.md):

- Published release tags, versions, and artifacts are **immutable**. Never move, delete, overwrite, or reuse a published version or tag; publish a new correction version instead.
- Every release must be traceable from its version to its exact source commit SHA, immutable Git tag, cryptographic artifact checksums (SHA-256), and human-readable release notes.
- Each repository owns its exact versions, target compatibility metadata, tag format, changelog policy, and release automation, documented in its own `README.md` or development guide.

## Repository-Specific Instructions

Repositories should document setup, build, validation, architecture, and release commands in their own `README.md` or `AGENTS.md`. A repository-local `CONTRIBUTING.md` overrides this organization default and should be added only when a repository genuinely requires a different contribution model.
