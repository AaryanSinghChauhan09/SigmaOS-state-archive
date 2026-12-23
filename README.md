# SigmaOS-state-archive

SigmaOS system state backup/restore — timestamped compressed archives with rotation and optional borg/restic backend support.

- **Category:** Virtualization
- **Language:** Bash

## Features

- Creates compressed tar archives of system state (configs, package lists, unit files)
- Timestamped archives with rotation by count
- Optional borg or restic backend for deduplicated, encrypted backups
- Restore functionality with safety confirmation
- Configurable paths and retention policy

## Usage

```bash
# tar backend (default)
sigmaos-state-archive create [name]      # Create a state archive
sigmaos-state-archive list               # List archives
sigmaos-state-archive restore <name>     # Extract an archive over /
sigmaos-state-archive prune [N]          # Keep newest N archives (default 10)

# borg backend
SIGMAOS_STATE_BACKEND=borg sigmaos-state-archive init-borg
SIGMAOS_STATE_BACKEND=borg sigmaos-state-archive create [name]
SIGMAOS_STATE_BACKEND=borg sigmaos-state-archive list
SIGMAOS_STATE_BACKEND=borg sigmaos-state-archive restore <name>
SIGMAOS_STATE_BACKEND=borg sigmaos-state-archive prune [N]

# restic backend
SIGMAOS_STATE_BACKEND=restic sigmaos-state-archive init-restic
SIGMAOS_STATE_BACKEND=restic sigmaos-state-archive create [name]
SIGMAOS_STATE_BACKEND=restic sigmaos-state-archive list
SIGMAOS_STATE_BACKEND=restic sigmaos-state-archive restore <name>
SIGMAOS_STATE_BACKEND=restic sigmaos-state-archive prune [N]
```

## Build & Test

```sh
bash -n sigmaos-state-archive
./sigmaos-state-archive --help
```

## Environment Variables

- `SIGMAOS_STATE_BACKEND` — Backend: tar, borg, or restic (default: tar)
- `SIGMAOS_STATE_ARCHIVE_DIR` — Storage directory (default: /var/lib/sigmaos/state-archive)
- `SIGMAOS_STATE_ARCHIVE_KEEP` — Retention count (default: 10)
- `SIGMAOS_STATE_PATHS` — Colon-separated paths to archive
- `SIGMAOS_BORG_REPO` — Borg repository path (default: /var/lib/sigmaos/borg)
- `SIGMAOS_RESTIC_REPO` — Restic repository path (default: /var/lib/sigmaos/restic)

## What's next

- Declared next milestone: VM profile presets
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — The shipping distribution images (Arch + Debian trixie tracks)
- [SigmaOS-snapshot](https://github.com/AaryanSinghChauhan09/SigmaOS-snapshot) — Btrfs snapshot management
- [SigmaOS-timeshift](https://github.com/AaryanSinghChauhan09/SigmaOS-timeshift) — Copy engine for snapshots
