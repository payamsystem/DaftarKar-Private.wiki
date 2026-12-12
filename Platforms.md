<html><body>
<!--StartFragment--><h1><span>Platforms and Releases</span></h1><p><span>DaftarKar targets six platforms: Web/PWA, Windows, Linux, Android, macOS, and iOS.</span></p><p><span>A configured build target does not automatically mean that a platform is ready for public distribution.</span></p><h2><span>Platform Status</span></h2><p><strong><span>Status snapshot: 2026-12-12</span></strong></p>
Platform | Verified status | Remaining work
-- | -- | --
Web/PWA | Version 1.0.0 released. cPanel deployment ZIP packaging has been validated in CI. The owner previously verified basic operation on the test domain. | Verify the deployed commit SHA, deployment integrity, routing fallback, and privacy/support pages.
Windows | Version 1.0.0 released. CI installation, packaged-app E2E, upgrade over an existing installation, and data-retention checks passed in Run #289. | Manual owner-device verification and Microsoft Store MSIX packaging.
Linux | Version 1.0.0 released. AppImage and DEB builds and Debian smoke test passed. The owner confirmed real installation and data persistence after closing and reopening the application. | Record the exact distribution and package used by the owner; test upgrades and compatibility across target distributions.
Android | Version 1.1.2 configured. APK and emulator CI checks passed. | Verify production signing, prepare store packages, and complete store submission requirements.
macOS | Universal DMG build completed in CI. The current DMG is unsigned and not notarized. | Developer ID signing and notarization, or a separately prepared Mac App Store distribution.
iOS | Simulator build, installation, and launch verified in CI. | Device signing, provisioning, IPA generation, and real-device testing.

<h2><span>Important Status Notes</span></h2><ul><li><p><span>A successful build does not prove that an artifact has been released.</span></p></li><li><p><span>A successful CI test does not prove that the owner has installed and verified that exact artifact.</span></p></li><li><p><span>The SHA of the Web deployment and the Linux installation has not yet been matched to a specific release commit.</span></p></li><li><p><span>Android CI success does not prove that the APK is signed with the production key.</span></p></li><li><p><span>An iOS Simulator build is not a distributable IPA.</span></p></li><li><p><span>The current macOS DMG is not ready for trusted public distribution.</span></p></li><li><p><span>Automatic network synchronization between multiple installations is not operational. Backup/Restore is currently the supported transfer method.</span></p></li></ul><h2><span>Understanding the Release Stages</span></h2><ol start="1"><li><p><strong><span>Build:</span></strong><span> Generate a platform-specific artifact.</span></p></li><li><p><strong><span>CI validation:</span></strong><span> Run automated checks against the source and artifact.</span></p></li><li><p><strong><span>Release:</span></strong><span> Publish a versioned artifact with its source commit and checksum.</span></p></li><li><p><strong><span>Real installation:</span></strong><span> Install and verify the artifact on the target operating system.</span></p></li></ol><p><span>These stages must be tracked separately.</span></p><h2><span>Release Versioning</span></h2><p><span>Each platform has an independent release track:</span></p><ul><li><p><code><span>web/vMAJOR.MINOR.PATCH</span></code></p></li><li><p><code><span>windows/vMAJOR.MINOR.PATCH</span></code></p></li><li><p><code><span>linux/vMAJOR.MINOR.PATCH</span></code></p></li><li><p><code><span>android/vMAJOR.MINOR.PATCH</span></code></p></li><li><p><code><span>macos/vMAJOR.MINOR.PATCH</span></code></p></li><li><p><code><span>ios/vMAJOR.MINOR.PATCH</span></code></p></li></ul><p><span>A release must identify its exact source commit and artifact checksum. Existing published releases must not be silently replaced.</span></p><h2><span>Platform Developer Guides</span></h2><ul><li><p><span>Web: user guide and developer guide</span></p></li><li><p><span>Windows: user guide and developer guide</span></p></li><li><p><span>Linux: user guide and developer guide</span></p></li><li><p><span>Android: user guide and developer guide</span></p></li><li><p><span>macOS: user guide and developer guide</span></p></li><li><p><span>iOS: user guide and developer guide</span></p></li></ul><p><span>The detailed guides are maintained in the repository under </span><code><span>daftar/docs/platforms/</span></code><span>.</span></p><h2><span>Source of Truth</span></h2><p><span>This page is a concise platform overview. For detailed evidence and current status, consult:</span></p><ul><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PROJECT_STATUS.md"><span>Project Status</span></a></p></li><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md"><span>Platform Release Policy</span></a></p></li><li><p><a href="https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/ROADMAP.md"><span>Roadmap</span></a></p></li></ul><p><strong><span>Documentation rule:</span></strong><span> Update this page whenever a verified build, release, signing, installation, or platform milestone changes.</span></p><!--EndFragment-->
</body>
</html># Platforms and Releases

DaftarKar targets six platforms: Web/PWA, Windows, Linux, Android, macOS, and iOS.

A configured build target does not automatically mean that a platform is ready for public distribution.

## Platform Status

**Status snapshot: 2026-12-12**

| Platform | Verified status | Remaining work |
|---|---|---|
| Web/PWA | Version 1.0.0 released. cPanel deployment ZIP packaging has been validated in CI. The owner previously verified basic operation on the test domain. | Verify the deployed commit SHA, deployment integrity, routing fallback, and privacy/support pages. |
| Windows | Version 1.0.0 released. CI installation, packaged-app E2E, upgrade over an existing installation, and data-retention checks passed in Run #289. | Manual owner-device verification and Microsoft Store MSIX packaging. |
| Linux | Version 1.0.0 released. AppImage and DEB builds and Debian smoke test passed. The owner confirmed real installation and data persistence after closing and reopening the application. | Record the exact distribution and package used by the owner; test upgrades and compatibility across target distributions. |
| Android | Version 1.1.2 configured. APK and emulator CI checks passed. | Verify production signing, prepare store packages, and complete store submission requirements. |
| macOS | Universal DMG build completed in CI. The current DMG is unsigned and not notarized. | Developer ID signing and notarization, or a separately prepared Mac App Store distribution. |
| iOS | Simulator build, installation, and launch verified in CI. | Device signing, provisioning, IPA generation, and real-device testing. |

## Important Status Notes

- A successful build does not prove that an artifact has been released.
- A successful CI test does not prove that the owner has installed and verified that exact artifact.
- The SHA of the Web deployment and the Linux installation has not yet been matched to a specific release commit.
- Android CI success does not prove that the APK is signed with the production key.
- An iOS Simulator build is not a distributable IPA.
- The current macOS DMG is not ready for trusted public distribution.
- Automatic network synchronization between multiple installations is not operational. Backup/Restore is currently the supported transfer method.

## Understanding the Release Stages

1. **Build:** Generate a platform-specific artifact.
2. **CI validation:** Run automated checks against the source and artifact.
3. **Release:** Publish a versioned artifact with its source commit and checksum.
4. **Real installation:** Install and verify the artifact on the target operating system.

These stages must be tracked separately.

## Release Versioning

Each platform has an independent release track:

- `web/vMAJOR.MINOR.PATCH`
- `windows/vMAJOR.MINOR.PATCH`
- `linux/vMAJOR.MINOR.PATCH`
- `android/vMAJOR.MINOR.PATCH`
- `macos/vMAJOR.MINOR.PATCH`
- `ios/vMAJOR.MINOR.PATCH`

A release must identify its exact source commit and artifact checksum. Existing published releases must not be silently replaced.

## Platform Developer Guides

- Web: user guide and developer guide
- Windows: user guide and developer guide
- Linux: user guide and developer guide
- Android: user guide and developer guide
- macOS: user guide and developer guide
- iOS: user guide and developer guide

The detailed guides are maintained in the repository under `daftar/docs/platforms/`.

## Source of Truth

This page is a concise platform overview. For detailed evidence and current status, consult:

- [[Project Status](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PROJECT_STATUS.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PROJECT_STATUS.md)
- [[Platform Release Policy](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/PLATFORM_RELEASE_POLICY.md)
- [[Roadmap](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/ROADMAP.md)](https://github.com/payamsystem/DaftarKar-Private/blob/main/daftar/docs/ROADMAP.md)

**Documentation rule:** Update this page whenever a verified build, release, signing, installation, or platform milestone changes.