<html><body>
<!--StartFragment--><h1><span>Getting Started</span></h1><p><span>This guide explains how to prepare the DaftarKar development environment and run the application locally.</span></p><h2><span>1. Project Repository</span></h2><p><span>The active development repository is:</span></p><ul><li><p><span>Repository: </span><a href="https://github.com/payamsystem/DaftarKar-Private"><span>DaftarKar-Private</span></a></p></li><li><p><span>Main branch: </span><code><span>main</span></code></p></li><li><p><span>Application directory: </span><code><span>daftar/</span></code></p></li><li><p><span>Maintainer and publisher: Payam System</span></p></li></ul><p><span>All development must remain in the private repository. Do not push code or development changes to the public upstream repository.</span></p><h2><span>2. Technology Stack</span></h2><ul><li><p><span>React and TypeScript</span></p></li><li><p><span>Vite</span></p></li><li><p><span>Dexie and IndexedDB for local data</span></p></li><li><p><span>Tauri 2 and Rust for desktop applications</span></p></li><li><p><span>Vitest for unit tests</span></p></li><li><p><span>Playwright for end-to-end tests</span></p></li></ul><h2><span>3. Prerequisites</span></h2><p><span>For web development, prepare:</span></p><ul><li><p><span>Git</span></p></li><li><p><span>Node.js and npm</span></p></li><li><p><span>A compatible operating system and browser</span></p></li></ul><p><span>For native desktop or Android development, additional platform-specific toolchains are required. Follow the relevant platform developer guide before attempting native builds.</span></p><p><span>The repository's current setup documentation does not establish a single pinned Node.js version. Use a version compatible with the project's Vite and dependency requirements.</span></p><h2><span>4. Get the Source Code</span></h2><p><span>Clone the private repository using an account that has access:</span></p><pre><code><span>git clone https://github.com/payamsystem/DaftarKar-Private.git
cd DaftarKar-Private</span></code></pre><p><span>Open the application directory:</span></p><pre><code><span>cd daftar</span></code></pre><h2><span>5. Install Dependencies</span></h2><p><span>Install the dependencies recorded in the lockfile:</span></p><pre><code><span>npm ci</span></code></pre><p><span>If installation fails, record the complete error before changing dependency versions or deleting lockfiles.</span></p><h2><span>6. Run the Development Server</span></h2><pre><code><span>npm run dev</span></code></pre><p><span>Vite starts the local development server and displays its address in the terminal. Open that address in a browser.</span></p><h2><span>7. Available Development Commands</span></h2><p><span>Run commands from the </span><code><span>daftar/</span></code><span> directory.</span></p>
Command | Purpose
-- | --
npm run dev | Start the Vite development server
npm run build | Type-check and build the web application
npm run preview | Preview the production build
npm run typecheck | Run TypeScript checks
npm run lint | Run ESLint
npm test | Run unit tests
npm run test:e2e | Run browser end-to-end tests
npm run audit:modules | Audit module architecture
npm run audit:database | Audit database access
npm run desktop:dev | Start the Tauri desktop development app
npm run desktop:build | Build the desktop application
npm run android:dev | Start Android development
npm run android:build | Build an Android APK

<p><span>Some commands require additional platform tools, emulators, or devices.</span></p><h2><span>8. Project Structure</span></h2><p><span>Important source directories include:</span></p><ul><li><p><code><span>src/db/</span></code><span> — database and persistence</span></p></li><li><p><code><span>src/services/</span></code><span> — application services</span></p></li><li><p><code><span>src/domain/</span></code><span> — domain logic</span></p></li><li><p><code><span>src/store/</span></code><span> — application state</span></p></li><li><p><code><span>src/platform/</span></code><span> — platform-specific adapters</span></p></li><li><p><code><span>src/sync/</span></code><span> — synchronization foundations and related code</span></p></li><li><p><code><span>src-tauri/</span></code><span> — native desktop and Tauri configuration</span></p></li><li><p><code><span>docs/</span></code><span> — project documentation</span></p></li></ul><p><span>The presence of a directory or planned component does not mean every planned feature is implemented.</span></p><h2><span>9. Development Rules</span></h2><ul><li><p><span>Keep the interface Persian-first and RTL-compatible.</span></p></li><li><p><span>Store monetary values as integer تومان.</span></p></li><li><p><span>Store dates in ISO </span><code><span>YYYY-MM-DD</span></code><span> format and display them using the Jalali calendar.</span></p></li><li><p><span>Keep platform-specific behavior inside platform adapters.</span></p></li><li><p><span>Database schema changes require a new Dexie version and corresponding backup-schema updates.</span></p></li><li><p><span>Never edit an already-released database migration in place.</span></p></li><li><p><span>Preserve third-party license notices.</span></p></li></ul><h2><span>10. Data and Offline Behavior</span></h2><p><span>DaftarKar uses local storage for its current application data.</span></p><p><span>Automatic network synchronization between multiple installations is not yet operational. Use Backup/Restore to transfer data between installations.</span></p><p><span>Do not treat the presence of synchronization tables or Outbox code as proof that end-to-end network synchronization is complete.</span></p><p><span>See [[Data and Sync]] for details.</span></p><h2><span>11. Before Submitting Changes</span></h2><p><span>Before proposing a merge into </span><code><span>main</span></code><span>:</span></p><ol start="1"><li><p><span>Review the complete diff.</span></p></li><li><p><span>Check effects on existing modules and data.</span></p></li><li><p><span>Run the relevant checks when testing is authorized.</span></p></li><li><p><span>Confirm no secrets, signing keys, or personal data are included.</span></p></li><li><p><span>Confirm that changes remain in the private repository.</span></p></li></ol><p><span>See [[Development and Releases]] for the release process.</span></p><h2><span>Related Pages</span></h2><ul><li><p><span>[[Home]]</span></p></li><li><p><span>[[Architecture]]</span></p></li><li><p><span>[[Platforms]]</span></p></li><li><p><span>[[Data and Sync]]</span></p></li><li><p><span>[[Development and Releases]]</span></p></li></ul><div><hr></div><p><strong><span>Documentation status:</span></strong><span> Development instructions are based on the repository configuration. Native platform prerequisites and release procedures are maintained in their respective platform guides.</span></p><!--EndFragment-->
</body>
</html># Getting Started

This guide explains how to prepare the DaftarKar development environment and run the application locally.

## 1. Project Repository

The active development repository is:

- Repository: [[DaftarKar-Private](https://github.com/payamsystem/DaftarKar-Private)](https://github.com/payamsystem/DaftarKar-Private)
- Main branch: `main`
- Application directory: `daftar/`
- Maintainer and publisher: Payam System

All development must remain in the private repository. Do not push code or development changes to the public upstream repository.

## 2. Technology Stack

- React and TypeScript
- Vite
- Dexie and IndexedDB for local data
- Tauri 2 and Rust for desktop applications
- Vitest for unit tests
- Playwright for end-to-end tests

## 3. Prerequisites

For web development, prepare:

- Git
- Node.js and npm
- A compatible operating system and browser

For native desktop or Android development, additional platform-specific toolchains are required. Follow the relevant platform developer guide before attempting native builds.

The repository's current setup documentation does not establish a single pinned Node.js version. Use a version compatible with the project's Vite and dependency requirements.

## 4. Get the Source Code

Clone the private repository using an account that has access:

```bash
git clone https://github.com/payamsystem/DaftarKar-Private.git
cd DaftarKar-Private
```

Open the application directory:

```bash
cd daftar
```

## 5. Install Dependencies

Install the dependencies recorded in the lockfile:

```bash
npm ci
```

If installation fails, record the complete error before changing dependency versions or deleting lockfiles.

## 6. Run the Development Server

```bash
npm run dev
```

Vite starts the local development server and displays its address in the terminal. Open that address in a browser.

## 7. Available Development Commands

Run commands from the `daftar/` directory.

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build the web application |
| `npm run preview` | Preview the production build |
| `npm run typecheck` | Run TypeScript checks |
| `npm run lint` | Run ESLint |
| `npm test` | Run unit tests |
| `npm run test:e2e` | Run browser end-to-end tests |
| `npm run audit:modules` | Audit module architecture |
| `npm run audit:database` | Audit database access |
| `npm run desktop:dev` | Start the Tauri desktop development app |
| `npm run desktop:build` | Build the desktop application |
| `npm run android:dev` | Start Android development |
| `npm run android:build` | Build an Android APK |

Some commands require additional platform tools, emulators, or devices.

## 8. Project Structure

Important source directories include:

- `src/db/` — database and persistence
- `src/services/` — application services
- `src/domain/` — domain logic
- `src/store/` — application state
- `src/platform/` — platform-specific adapters
- `src/sync/` — synchronization foundations and related code
- `src-tauri/` — native desktop and Tauri configuration
- `docs/` — project documentation

The presence of a directory or planned component does not mean every planned feature is implemented.

## 9. Development Rules

- Keep the interface Persian-first and RTL-compatible.
- Store monetary values as integer تومان.
- Store dates in ISO `YYYY-MM-DD` format and display them using the Jalali calendar.
- Keep platform-specific behavior inside platform adapters.
- Database schema changes require a new Dexie version and corresponding backup-schema updates.
- Never edit an already-released database migration in place.
- Preserve third-party license notices.

## 10. Data and Offline Behavior

DaftarKar uses local storage for its current application data.

Automatic network synchronization between multiple installations is not yet operational. Use Backup/Restore to transfer data between installations.

Do not treat the presence of synchronization tables or Outbox code as proof that end-to-end network synchronization is complete.

See [[Data and Sync]] for details.

## 11. Before Submitting Changes

Before proposing a merge into `main`:

1. Review the complete diff.
2. Check effects on existing modules and data.
3. Run the relevant checks when testing is authorized.
4. Confirm no secrets, signing keys, or personal data are included.
5. Confirm that changes remain in the private repository.

See [[Development and Releases]] for the release process.

## Related Pages

- [[Home]]
- [[Architecture]]
- [[Platforms]]
- [[Data and Sync]]
- [[Development and Releases]]

---

**Documentation status:** Development instructions are based on the repository configuration. Native platform prerequisites and release procedures are maintained in their respective platform guides.