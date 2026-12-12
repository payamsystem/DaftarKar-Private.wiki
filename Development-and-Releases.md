# Development, Contribution, and Releases

## Project Identity

- **Project:** DaftarKar
- **Publisher:** Payam System
- **Official website:** https://psqh.ir/
- **Repository:** https://github.com/payamsystem/DaftarKar-Private
- **Primary branch:** `main`

## Development Workflow

The project uses GitHub for source control and automated workflows.

Development should follow these principles:

1. Keep `main` as the permanent integration branch.
2. Use focused branches for individual changes.
3. Review dependencies and possible regressions before modifying shared components.
4. Keep documentation synchronized with actual implementation.
5. Preserve database migration history.
6. Do not claim a feature is complete based only on source code or a successful build.

## Verification and Testing

Testing must distinguish between:

- Static analysis and type checking
- Unit and integration tests
- End-to-end tests
- Native platform builds
- Installation and upgrade checks
- Offline and data-persistence verification
- Cross-platform compatibility

A green CI workflow is useful evidence, but it does not replace real-device and real-installation testing.

## Release Requirements

Before a production release:

- Confirm the release version and changelog.
- Review all applicable third-party licenses and notices.
- Generate and inspect platform artifacts.
- Sign packages where required.
- Complete macOS notarization where applicable.
- Verify Android and iOS signing and distribution requirements.
- Publish checksums and release notes.
- Verify installation and upgrade behavior.
- Keep a record of the source commit used for each release.

## Licensing

The project-owned code is intended to be distributed under **GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)**.

Third-party components remain subject to their respective licenses and notices.

Previously distributed versions and copies under earlier licenses are not automatically relicensed by changing the current repository license file. See `OWNERSHIP_AND_PROVENANCE.md` and `THIRD_PARTY_NOTICES.md` for the project's documented licensing and provenance information.

## Project Planning

Use these documents as the authoritative project records:

- `daftar/docs/ROADMAP.md`
- `daftar/docs/PROJECT_STATUS.md`
- `daftar/docs/OWNERSHIP_AND_PROVENANCE.md`
- `THIRD_PARTY_NOTICES.md`
- `CONTRIBUTING.md`

## Maintenance

Keep this Wiki synchronized with the repository. When implementation or release status changes, update the corresponding documentation and link to the relevant source, issue, or release.

Maintained by **Payam System**.