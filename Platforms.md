<html><body>
<!--StartFragment--><h1><span>DaftarKar Platforms and Releases</span></h1><p><span>DaftarKar targets six platforms:</span></p><ul><li><p><span>Web / PWA</span></p></li><li><p><span>Windows</span></p></li><li><p><span>Linux</span></p></li><li><p><span>Android</span></p></li><li><p><span>macOS</span></p></li><li><p><span>iOS</span></p></li></ul><p><span>Shared source code and build configuration do not automatically mean that every platform is ready for production release.</span></p><h2><span>Platform Status</span></h2>
Platform | Recorded Status | Important Remaining Work
-- | -- | --
Web / PWA | Version 1.0.0 released; cPanel deployment ZIP supported by CI | Verify deployed commit SHA, deployment integrity, and routing fallback
Windows | Version 1.0.0 released; installation and packaged-app E2E checks passed in CI | Manual owner verification, upgrade testing, and Microsoft Store packaging
Linux | Version 1.0.0 released; AppImage and DEB builds passed CI and Debian smoke testing. Real installation and data persistence were confirmed by the project owner | Upgrade testing and compatibility across additional Linux distributions
Android | Version 1.1.2 configured; APK build and emulator checks passed in CI | Production signing, release verification, and store-ready packaging
macOS | Experimental Universal DMG built successfully in CI; unsigned and not notarized | Developer ID signing and notarization, or Mac App Store preparation
iOS | Simulator build, installation, and launch verified in CI; no production IPA available | Apple signing, provisioning, IPA generation, and real-device testing

<p><span>This table reflects the recorded project documentation and CI evidence as of December 12, 2026. It is not a live CI status report. Check </span><code><span>PROJECT_STATUS.md</span></code><span> and </span><code><span>ROADMAP.md</span></code><span> for the latest verified information.</span></p><h2><span>Build, Test, Release, and Installation</span></h2><p></p><!--EndFragment-->
</body>
</html>