# Release and Versioning Process

This document defines how repositories in the `bizarre-works` organization version, verify, publish, and retire software releases—including native binaries/plugins, game mods, archives, libraries, and CLI tools.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) when capitalized.

---

## Core Contract

Every published release **MUST**:

1. **Originate from validated `main`** fast-forward promoted from `dev` under [`CONTRIBUTING.md`](../CONTRIBUTING.md).
2. **Use Semantic Versioning 2.0.0** (`vMAJOR.MINOR.PATCH`, with native prerelease identifiers such as `v0.1.3-poc1`, `v0.2.0-alpha.1`, `v1.0.0-rc.1`).
   A repository that releases several independent units **MAY** put the name of the unit in front of the version in its tags, for example `<unit>-vMAJOR.MINOR.PATCH`. Each unit then has its own sequence of versions, and every rule of this document applies to each unit separately.
3. **Record the immutable source commit SHA** used to produce the release.
4. **Preserve immutability:** published Git tags, version numbers, and downloadable release assets **MUST NOT** be moved, overwritten, or reused for different bytes.
5. **Publish verifiable artifact identities:** every distributed binary or archive **MUST** include a published cryptographic checksum (`SHA-256`).
6. **Provide clear release notes** separating user-facing changes, compatibility targets (e.g., supported game patch or runtime version), and migration/uninstall notes where relevant.
7. **Fail closed** if requested version, source commit, tag state, verification gates, or artifact checksums are inconsistent or incomplete.

Version signal, source revision, release boundary, and artifact identity are distinct axes:

```text
Semantic Version (e.g. v0.2.0)
        |
        v
Immutable Source Commit SHA (validated main)
        |
        v
Immutable Git Tag (e.g. v0.2.0)
        |
        v
Exact Built Artifacts + SHA-256 Checksums
        |
        v
Immutable GitHub Release + Release Notes
```

A version number does not prove exact bytes, and a commit SHA alone does not prove which built archive was distributed. Keeping all four linked ensures every release is reproducible and auditable.

---

## Maturity Channels

Every release line **MUST** declare its maturity expectations clearly:

| Channel | Version Pattern | Contract |
| --- | --- | --- |
| **Development / Snapshot** | Local/CI build IDs | Unstable bounded testing only; **MUST NOT** be published as a stable release |
| **PoC / Alpha** | `0.x.y-pocN`, `0.x.y-alpha.N` | Experimental; breaking changes and format changes may occur with notice |
| **Beta** | `0.x.y-beta.N` | Feature direction stabilized; migration and save/config impact documented |
| **Release Candidate (RC)** | `X.Y.Z-rc.N` | Final validation candidate; intentional changes require a new RC |
| **Incubating (`0.x`)** | `0.MINOR.PATCH` | Usable pre-`1.0` line; compatible fixes increment `PATCH`, breaking changes increment `MINOR` |
| **Stable (`1.x+`)** | `MAJOR.MINOR.PATCH` | Declared compatibility surface protected under SemVer 2.0.0 |

Release units **MAY** skip channels that add no meaningful validation boundary. Promoting a prerelease to final **MUST** publish a new final tag and release rather than mutating or relabeling an existing prerelease tag.

---

## Support States & Defective Releases

```text
Preferred -> Supported -> Deprecated -> EOL
```

- **Preferred:** Default latest line recommended for users (`Stable` when available, otherwise `Incubating`).
- **Supported:** Receives declared bug/compatibility fixes.
- **Deprecated:** Valid release superseded by a newer line; receives no new features.
- **EOL:** End of life; no compatibility or fix guarantees.

Distinguish lifecycle deprecation from defective releases:

- **Deprecated:** Valid release users should upgrade away from.
- **Yanked / Retracted / Marked Defective:** Specific broken release called out in release notes (and excluded from preferred selection) while keeping historical records intact.
- **Deleted:** Reserved strictly for security, secrets, malware, legal, or severe integrity incidents where preservation is unsafe.

Even after retraction or emergency deletion, a published version or tag **MUST NOT** be overwritten or reused for different content—always issue a new version (e.g., `v0.2.1`).

---

## Minimum Release Record & Evidence

Every published GitHub Release **MUST** include:

- Release version and immutable Git tag pointing to the exact validated `main` commit SHA
- Target compatibility statement (e.g., target game patch, executable version/SHA-256, or runtime version)
- Maturity channel (`PoC`, `Alpha`, `Beta`, `RC`, `Incubating`, or `Stable`)
- Human-readable release notes in English covering:
  - User-facing changes and fixes
  - Breaking changes, configuration changes, or upgrade/uninstall notes
  - Verification summary (distinguishing offline automated checks from live testing)
- Downloadable binaries/archives paired with a published **`SHA256SUMS.txt`** (or inline SHA-256 hashes)

When a repository also maintains a committed `CHANGELOG.md`, the changelog and GitHub Release notes **MUST** agree on version, change classification, and breaking-change impact.

---

## Required Publication Sequence

Whether executed manually by a maintainer or via repository automation, publication **MUST** proceed fail-closed in this order:

1. **Validate `main`:** Confirm `dev` has been fast-forward promoted to `main` (`git merge --ff-only dev`) and all required offline checks, tests, and binary gates pass on that exact commit.
2. **Verify version & tag uniqueness:** Confirm the intended SemVer tag does not already exist locally or on `origin`.
3. **Build & verify once:** Produce release artifacts deterministically from the exact validated commit and run all self-tests and loader/smoke checks.
4. **Compute checksums:** Generate `SHA-256` checksums for every artifact to be attached.
5. **Create a draft GitHub Release:** Attach all verified binaries, configs, guides, and `SHA256SUMS.txt`, and populate reviewed release notes.
6. **Verify draft assets:** Confirm every intended asset and checksum matches the verified build output.
7. **Publish immutable release:** Publish the GitHub Release and tag. Once published, never replace assets or move the tag; publish a new patch version if a correction is needed.

---

## Automation Boundaries & Ownership

- **Repository ownership:** Each repository owns its exact version numbering, release triggers, build scripts, and workflows.
- **Least privilege:** GitHub Actions release workflows **MUST** declare explicit minimal `permissions:` (for example, `contents: read` for build/test jobs and `contents: write` scoped strictly to the release-publishing job).
- **Pinned actions:** Third-party GitHub Actions used in publication workflows **SHOULD** be pinned to a full 40-character commit SHA.
- **No mid-publish cancellation:** Release workflows **MUST NOT** cancel an in-progress publication run via concurrency groups once irreversible tagging or asset publication has started.
- **Optional adapters:** Repositories **MAY** adopt maintained tools such as [Release Please](https://github.com/googleapis/release-please) for Conventional Commit release PRs and changelogs, or use a thin repository-local release script that satisfies the sequence above.

---

## References

- [Semantic Versioning 2.0.0](https://semver.org/)
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/)
- [GitHub Immutable Releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)
