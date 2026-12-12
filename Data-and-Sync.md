# DaftarKar Data and Synchronization

This page describes how DaftarKar stores data today, how users can transfer data between installations, and what remains necessary for automatic multi-device synchronization.

## 1. Current Data Architecture

DaftarKar follows a **Local-first and Offline-first** approach.

- Application data is stored locally using Dexie and IndexedDB.
- Core application functionality does not require a continuous internet connection.
- Local data remains available after closing and reopening the application.
- The Web/PWA application uses local browser storage.
- Native desktop and mobile applications use the application environment provided by their platform.

Local storage and application synchronization are separate capabilities.

## 2. Current Offline Capabilities

The following behavior has been verified or reported:

- Web application routes work after deployment and direct page refresh.
- Notes remain available after logging out and logging in again.
- The Web application can continue operating after network disconnection, provided its application resources have been loaded and cached.
- A real Linux installation retained a created note after the application was completely closed and reopened.

These results demonstrate local data persistence. They do not demonstrate automatic synchronization between devices.

## 3. Backup and Restore

At present, **Backup and Restore is the supported method for transferring data between separate installations**.

Users should create a backup from the source installation and restore it on the destination installation.

Important considerations:

- A backup is a data-transfer mechanism, not a live synchronization service.
- Changes made after creating a backup are not automatically transferred.
- Restoring a backup does not establish a permanent connection between devices.
- Users should retain a separate copy of important backup files before performing restore or destructive operations.

Backup compatibility, migration behavior, and device-specific settings require continued review as the data model evolves.

## 4. Automatic Multi-device Synchronization

<escape>**Status: Not operational yet.**</escape>

DaftarKar does not currently provide working automatic network synchronization between Web, Windows, Linux, Android, macOS, and iOS installations.

The following capabilities are not yet available as an operational end-to-end feature:

- User account and workspace authentication for Sync
- Device registration and authorization
- A production synchronization backend
- Network Push and Pull operations
- Automatic synchronization after reconnecting
- Server-side conflict detection and resolution
- Reliable multi-device synchronization tests

The existence of local Sync-related database structures does not mean that these capabilities are already active.

## 5. Synchronization Architecture — Planned

The accepted architectural direction is a shared synchronization system built around:

- **Local database:** Dexie / IndexedDB
- **Local operation queue:** Transactional Outbox
- **Backend:** Versioned PHP REST API
- **Server database:** MySQL or MariaDB
- **Hosting target:** cPanel-compatible infrastructure
- **Transport:** HTTPS requests, without requiring a permanent Node.js daemon or WebSocket connection

The intended synchronization cycle is:

1. Record changes locally, even when offline.
2. Store the corresponding synchronization operation in the local Outbox.
3. When connectivity is available, send pending operations to the server.
4. Validate permissions, revisions, and business rules on the server.
5. Retrieve remote changes using a server-controlled cursor.
6. Apply accepted changes locally.
7. Preserve unresolved conflicts for explicit handling.

This is the planned architecture, not a claim that the complete workflow is implemented.

## 6. Existing Sync Foundation

Some initial local infrastructure has been implemented:

- Dexie database schema version 2 includes synchronization-related tables.
- `executeLocalCommand` provides a transaction-based foundation for recording local mutations and Outbox operations together.
- Initial tests cover successful execution, rollback, duplicate operations, and validation.

However, the main business services are not yet fully connected to this infrastructure.

The following work remains:

- Connect business-service write operations to explicit commands.
- Implement device identity and workspace context.
- Build the PHP REST API and server database.
- Implement Push, Pull, remote application, and cursor management.
- Add retry handling and conflict resolution.
- Verify the complete workflow across multiple devices.

## 7. Data Ownership and Synchronization Scope

The design distinguishes between two broad categories:

### Workspace Data

Data intended to be shared across authorized devices in the same workspace.

Examples in the proposed scope include:

- Notes and ideas
- Projects and tasks
- Customers and interactions
- Follow-ups and reminders
- Business and financial records, subject to stricter validation rules

### Device-local Data

Data that should remain specific to an individual installation.

Examples include:

- Interface theme and display preferences
- Local notification state
- Local backup history
- Local recovery snapshots

Some existing tables contain a mixture of workspace and device-specific settings. Their final classification and migration rules must be completed before broad synchronization is enabled.

## 8. Conflict Handling and Data Safety

The planned synchronization system must not silently overwrite important data.

Key design requirements:

- Duplicate requests must not apply the same operation twice.
- Server revisions, rather than device clocks alone, must determine synchronization order.
- Deletions must be represented safely so that offline devices do not restore deleted records accidentally.
- Conflicts must remain visible and recoverable.
- Financial operations require domain-specific validation and must not rely on generic last-write-wins behavior.
- Applying remote changes must not generate duplicate local Outbox operations.

These are architectural requirements. They are not yet evidence of a completed conflict-resolution engine.

## 9. Development Roadmap

The implementation sequence is:

1. Complete the database read/write and data-ownership audit.
2. Finalize module boundaries and synchronization contracts.
3. Connect local business operations to the transactional Outbox.
4. Implement device identity, accounts, and workspace membership.
5. Build the PHP REST API and MySQL/MariaDB backend.
6. Implement secure Push/Pull, cursor management, retries, and remote application.
7. Add conflict handling and data recovery.
8. Start with a controlled Notes synchronization pilot.
9. Expand synchronization to other modules only after the pilot is verified.

Financial data will be introduced later, after its validation and conflict rules are established.

## 10. Related Documentation

- `daftar/docs/PROJECT_STATUS.md`
- `daftar/docs/ROADMAP.md`
- `daftar/docs/DECISIONS.md`
- `daftar/docs/ARCHITECTURE_SYNC.md`
- `daftar/docs/SYNC_PROTOCOL.md`
- `daftar/docs/SYNC_ENTITY_MATRIX.md`
- `daftar/docs/SYNC_SCOPE_AND_PLATFORM_AUDIT.md`

---

**Current product status:** Local-first and offline-capable, with Backup and Restore for data transfer. Automatic multi-device network synchronization remains under development.

Maintained by **Payam System**.