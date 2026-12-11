# .github

Organization-wide **community health defaults and shared engineering policies** for the `alkimiya-works` organization.

Supported community health files in this repository (`CONTRIBUTING.md`, `pull_request_template.md`) are automatically inherited by repositories in `alkimiya-works` that do not define their own local overrides. Additional guidelines under `docs/` are linked directly rather than duplicated into individual repositories.

## Contents

- [Contribution Policy](./CONTRIBUTING.md) — Simplified Gitflow branch model, Conventional Commits, pull request workflow, and fast-forward promotion
- [Pull Request Template](./pull_request_template.md) — Default pull request checklist and review structure
- [Release and Versioning Process](./docs/release-process.md) — Semantic Versioning, maturity channels, release evidence, checksums, and immutable GitHub Releases

## Repository Branch-Policy Exception

- **Status:** Accepted
- **Accepted on:** 2026-12-11
- **Owner:** `alkimiya-works` organization maintainers
- **Scope:** This `.github` governance repository only
- **Effect on other repositories:** None. Other repositories follow [`CONTRIBUTING.md`](./CONTRIBUTING.md) (`main` + `dev` simplified Gitflow) unless they document an explicit repository-local exception.
- **Exception:** This repository has no `dev` branch. Normal changes use focused work branches from the latest `origin/main` and pull requests targeting `main` (or bounded maintainer maintenance updates).
- **Rationale:** GitHub reads inherited community health defaults directly from the default branch (`main`) of `.github`.
- **Risks:** Merged policy changes become the organization default immediately.
- **Controls:** Focused work branches, Conventional Commits, and pre-merge review against `main`.
- **Exit conditions:** Create and operate `dev`, target pull requests to `dev`, and resume fast-forward promotion to `main` if sustained multi-PR integration becomes necessary.

## Notes

Individual repositories should link to policies in this repository instead of copying them. Repository-specific build commands, manifests, target game/runtime versions, release history, and implementation status remain in their owning repositories.
