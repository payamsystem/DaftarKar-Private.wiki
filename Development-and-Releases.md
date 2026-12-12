# Development, Releases, and Licensing

## 1. Development Repository

- Active repository: [[payamsystem/DaftarKar-Private](https://github.com/payamsystem/DaftarKar-Private)](https://github.com/payamsystem/DaftarKar-Private)
- Permanent development branch: `main`
- Topic branches should be short-lived and focused.
- Development changes must remain in the active repository.
- Historical commits, contributor records, tags, and workflow runs must remain accurate and unchanged.

Do not publish builds or artifacts without explicit project-owner approval.

## 2. Development Workflow

Before a change is merged into `main`:

1. Review the complete diff.
2. Check dependencies and effects on existing modules.
3. Review database migrations and Backup/Restore compatibility when relevant.
4. Check licensing and third-party notices.
5. Run the required validation after the project owner authorizes testing.
6. Confirm that no secrets, signing keys, or personal data are included.

A successful documentation update does not imply that application tests or platform builds have been run.

## 3. Release Requirements

Every release must be traceable to:

- Platform and version.
- Full source commit SHA.
- Artifact filename.
- SHA-256 checksum.
- Signing and certificate status.
- CI and test results.
- Installation and upgrade verification.

Build, CI validation, Release publication, and real-device installation are separate milestones.

Existing releases must not be silently replaced or rewritten.

## 4. Independent Platform Release Tracks

Each platform has an independent release version:

- `web/vMAJOR.MINOR.PATCH`
- `windows/vMAJOR.MINOR.PATCH`
- `linux/vMAJOR.MINOR.PATCH`
- `android/vMAJOR.MINOR.PATCH`
- `macos/vMAJOR.MINOR.PATCH`
- `ios/vMAJOR.MINOR.PATCH`

A change to one platform's release does not automatically release or upgrade another platform.

See the [[Platform Release Policy](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md).

## 5. Project Identity

The intended project-facing developer and publisher identity is:

**Payam System**

Official website: https://psqh.ir/

The identity transition is proposed in PR #25. Until that pull request is merged, the default `main` branch must not be described as already containing the complete identity transition.

## 6. License Transition — Important Status

### Current default branch

The repository's current default branch is `main`. Its existing MIT license remains in effect until an approved licensing change is merged.

### Proposed future license

PR [[#25 — Align DaftarKar identity and project-owned code licensing with Payam System](https://github.com/payamsystem/DaftarKar-Private/pull/25)](https://github.com/payamsystem/DaftarKar-Private/pull/25) proposes:

- GNU Affero General Public License v3.0 or any later version (`AGPL-3.0-or-later`) for project-owned code controlled by Payam System.
- Payam System as the project-facing developer and publisher.
- Updated copyright and package metadata.
- Updated ownership, provenance, and contributor documentation.

**Live PR status at the time of this documentation update:**

- State: Open
- Draft: Yes
- Merged: No
- Base branch: `main`
- Head branch: `branding/payamsystem-license-transition`

Therefore, AGPL is the proposed license transition on the PR branch, not yet the effective license declaration on `main`.

### Historical MIT grants

Replacing a LICENSE file does not retroactively revoke permissions already granted under MIT.

Previously published copies and versions remain subject to the licenses under which they were distributed. Historical commits, tags, and workflow records must not be rewritten to create a misleading ownership or licensing history.

### Third-party components

Third-party libraries, fonts, icons, SDKs, generated assets, and other external components retain their own licenses and notices.

They must not be relicensed as Payam System-owned code merely because they are included in DaftarKar.

The dependency and attribution inventory in `THIRD_PARTY_NOTICES.md` is not yet complete. A complete license review and versioned SBOM remain release-readiness requirements.

## 7. Ownership and Provenance

The project's ownership and provenance documentation must distinguish:

- Project-owned code.
- Third-party code and assets.
- Historical license grants.
- New contributions.
- Release artifacts and their source commits.

See:

- [[Ownership and Provenance](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/OWNERSHIP_AND_PROVENANCE.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/OWNERSHIP_AND_PROVENANCE.md)
- [[Third-Party Notices](https://github.com/payamsystem/DaftarKar-Private/blob/main/THIRD_PARTY_NOTICES.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/THIRD_PARTY_NOTICES.md)
- [[Contributing Guide](https://github.com/payamsystem/DaftarKar-Private/blob/main/CONTRIBUTING.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/CONTRIBUTING.md)
- [[PR #25](https://github.com/payamsystem/DaftarKar-Private/pull/25)](https://github.com/payamsystem/DaftarKar-Private/pull/25)

## 8. Documentation Maintenance

Update the relevant documentation whenever a verified change affects:

- Architecture.
- Platform readiness.
- Data storage or synchronization.
- Licensing and ownership.
- CI and release procedures.
- Security and privacy requirements.

The Wiki provides an overview. Repository documents remain the technical source of