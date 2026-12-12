# Getting Started

## For Users

Platform-specific user guides are maintained in the project repository:

- Web
- Windows
- Linux
- Android
- macOS
- iOS

The guides cover installation, application usage, data management, and platform-specific behavior.

## For Developers

The application source code is located in the `daftar/` directory.

Main technologies:

- **React and TypeScript** — user interface
- **Vite** — web development and build tooling
- **Dexie and IndexedDB** — local data storage
- **Tauri 2 and Rust** — native desktop application shell

### Development Setup

From the repository root:

```bash
cd daftar
npm ci
npm run typecheck
npm run lint
npm test
npm run build
```

These are the documented development commands. Their execution is not implied by this guide. Native platform builds may require additional platform-specific dependencies.

## Important Development Principles

- The product interface is Persian and RTL.
- The application must remain usable offline.
- Until real multi-device synchronization is implemented, data transfer between installations uses Backup and Restore.
- Backup files may contain sensitive business information and must be handled securely.
- `main` is the permanent development branch. Short-lived branches should be used for focused changes.

## Further Information

See the project repository for the detailed documentation:

- Project status
- Roadmap
- Platform-specific guides
- Architecture documentation

Repository: https://github.com/payamsystem/DaftarKar-Private