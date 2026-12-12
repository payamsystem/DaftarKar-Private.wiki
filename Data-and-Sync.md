# Data, Offline Operation, and Synchronization

## Current Status

DaftarKar follows a **Local-First** approach. Operational data is stored locally on the device, and the application remains usable offline.

**Full operational multi-device online synchronization is not yet available.**

The existence of database schemas, an Outbox, or protocol documentation does not mean that network transfer, Push/Pull, conflict resolution, or automatic synchronization is operational.

Until synchronization is implemented and verified, data transfer between installations is handled through Backup and Restore.

## Synchronization Design Principles

The target synchronization architecture must address:

- Independent device identity and workspace membership
- Authentication and authorization for every request
- Idempotent operations and duplicate prevention
- Ordered Push and Pull operations with valid cursors
- Server-side change tracking and revision control
- Visible conflict handling; global last-write-wins must not be used
- Tombstones for synchronized deletions
- Special protection for transactions and financial data
- Safe retries after network disconnection or application restart

## Security and Privacy

- Treat backup files as confidential.
- Never put authentication tokens or sensitive data in URLs or logs.
- Synchronization must use HTTPS and workspace-level access control.
- Sync activation must include clear user information and appropriate consent.
- Backup encryption and secure session storage policies must be finalized before Sync is released.

## Reference Documentation

Detailed technical specifications are maintained in the repository:

- `daftar/docs/ARCHITECTURE_SYNC.md`
- `daftar/docs/SYNC_PROTOCOL.md`
- `daftar/docs/SYNC_ENTITY_MATRIX.md`
- `daftar/docs/SYNC_SCOPE_AND_PLATFORM_AUDIT.md`
- `SECURITY.md`

Repository: https://github.com/payamsystem/DaftarKar-Private