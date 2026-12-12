<html><body>
<!--StartFragment--><h1><span>DaftarKar Architecture</span></h1><p><span>This page distinguishes the current application architecture from accepted architectural decisions and proposed future components.</span></p><p><span>A documented architectural design does not automatically mean that the corresponding feature has been implemented.</span></p><h2><span>1. Current Application Architecture</span></h2><p><span>DaftarKar currently uses the following technology stack:</span></p>
Layer | Technology | Current Role
-- | -- | --
User Interface | React | Application screens and interactions
Language | TypeScript | Application logic and type definitions
Build System | Vite | Development and production builds
Local Database | Dexie / IndexedDB | Local application data storage
Native Application Framework | Tauri 2 | Desktop and mobile application packaging
Web Application | Vite PWA | Browser-based application and offline app shell

<p><span>These boundaries are documented architectural proposals. Final ownership and Essential/Optional classification are still under review.</span></p><h2><span>5. Static Module Registry — Planned</span></h2><p><span>The proposed module system uses a </span><strong><span>Static Module Registry</span></strong><span>.</span></p><p><span>Under this design:</span></p><ul><li><p><span>Module definitions are known at build time.</span></p></li><li><p><span>Each module declares its identity and dependencies.</span></p></li><li><p><span>Each module owns its designated data and migrations.</span></p></li><li><p><span>Routes and navigation are registered through controlled interfaces.</span></p></li><li><p><span>Modules communicate through public contracts.</span></p></li><li><p><span>Dependency cycles and duplicate module identifiers are rejected.</span></p></li><li><p><span>Disabling an optional module must not delete its data.</span></p></li></ul><p><span>The Registry contract has not yet been fully implemented in the application.</span></p><p><span>Installing arbitrary third-party executable plugins at runtime is outside the current architectural scope.</span></p><h2><span>6. Module Communication and Data Ownership</span></h2><p><span>The intended rules are:</span></p><ol start="1"><li><p><span>Each</span></p></li></ol><!--EndFragment-->
</body>
</html>