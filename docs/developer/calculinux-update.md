# Calculinux Update System

Calculinux updates two things at once: the read-only root filesystem (A/B
slots managed by RAUC) and the packages a user installed on top of it, which
live in the `/etc`, `/home`, `/var`, `/usr` and `/opt` overlays. A plain RAUC
update would leave those overlay packages built against the old image, so
`calculinux-update` reconciles them across the slot switch.

The code lives in the
[calculinux-update repository](https://github.com/Calculinux/calculinux-update)
(pinned by `meta-calculinux-distro/recipes-core/calculinux-update/`). This page
documents the 0.9.x design, which is what ships in 1.0.0.

## Components

| Path | Role |
|------|------|
| `/usr/bin/cup` | User-facing CLI: browse, download, install, inspect, reconcile |
| `/usr/lib/calculinux-update/cup-hook` | Runs *during* the RAUC install, on the old system |
| `/usr/lib/calculinux-update/cup-postreboot` | Runs at the first boot of the new slot |
| `/usr/lib/systemd/system/cup-postreboot.service` | `Type=oneshot` unit that runs `cup-postreboot` |
| `/usr/lib/rauc/post-install-handler.sh` | RAUC `post-install` handler; extracts bundle extras, then calls `cup-hook` |
| `/etc/profile.d/cup-pending.sh` | Login notice while package work still waits |

`/etc/rauc/system.conf` registers the handler with a single `[handlers]`
group:

```ini
[handlers]
post-install=/usr/lib/rauc/post-install-handler.sh
```

## Lifecycle

```mermaid
flowchart TD
    A[cup install] --> B[Fetch index.json, pick bundle]
    B --> C[Download .raucb, verify sha256]
    C --> D[Confirm]
    D --> E[Prefetch: download reinstalls while still online]
    E --> F[rauc install]
    F --> G[post-install-handler.sh]
    G --> H[Extract bundle-extras.tar.gz]
    H --> I[Install new /etc/opkg feed config]
    I --> J[Rebuild merged DT-overlay FIT]
    J --> K[cup-hook: compute plan, prune status]
    K --> L[Reboot into the new slot]
    L --> M[cup-postreboot: local work only]
    M --> N{Anything left?}
    N -->|no| O[Done]
    N -->|yes| P[cup reconcile, once online]
```

### 1. Before the reboot (`cup install`)

`cup install` lists bundles from the mirror's `index.json`, downloads the
bundle, checks its SHA-256, asks for confirmation and then prefetches the
packages the new image will need reinstalled (see below). Only then does it
hand the bundle to `rauc install`.

### 2. During the install (`cup-hook`)

RAUC unpacks the bundle to a read-only squashfs, writes the rootfs slot and
calls the handler, which:

1. rebuilds the merged device-tree FIT for the new slot, so the first boot
   already has the user's overlays;
2. extracts `bundle-extras.tar.gz` and copies its `etc/opkg` over `/etc/opkg`,
   so the overlay does not keep pointing at the old release's feeds;
3. calls `cup-hook slot-post-install <slot>` with `RAUC_BUNDLE_STATUS_IMAGE`
   and `RAUC_BUNDLE_VERSION_MANIFEST` exported.

`cup-hook` then compares the new image's package status (`status.image` from
the extras) with the overlay's `/var/lib/opkg/status`, and writes the work
list. Nothing is installed or removed here beyond pruning status entries that
the new image supersedes — the filesystem being modified is the one that will
boot.

If the extras are missing (no `status.image`), the handler logs a warning,
prints `Skipping package reconciliation` and exits 0: RAUC finishes the
update, but no packages are reconciled. If `cup-hook` itself fails, the
handler exits 1.

### 3. First boot of the new slot (`cup-postreboot`)

The unit has no network ordering, because the work at this point is local:

- **rollback detection**: if the booted slot is the pre-update slot, the
  pre-update package status is restored instead of reconciling;
- **duplicate removal**: overlay copies of packages the new image also ships
  are removed, so the image's copy wins;
- **reinstalls**: packages that must be rebuilt against the new image are
  installed from the prefetch cache, which needs no feed access;
- **conffile handling**: `.dpkg-new` files are created for configuration files
  that changed upstream, and modified conffiles are reported;
- **state cleanup**: the update state files are deleted after a successful
  pass.

What cannot be done offline stays queued: `cup-postreboot` never runs
`opkg update` and never touches the feed.

### 4. After the network is up (`cup reconcile`)

The login notice tells the user to run `cup reconcile`, which finishes the
queued reinstalls from the feed. No retry timer exists: older releases had
`cup-reconcile.timer`, and `cup-postreboot` deletes leftover enablement for
it. `cup status` shows what is still waiting, and what failed with a reason.

## Reconciliation model

Reconciliation works on package *status*, not on the filesystem. The image
status (`/var/lib/opkg/status.image`) describes the read-only base; the
writable status (`/var/lib/opkg/status`) describes the overlay. Every overlay
entry falls into one of these groups (`ReconcilePlan` in
`opkg/reconcile.py`):

| Field | Meaning | Action |
|-------|---------|--------|
| `duplicates` | Also in the new image, and has files in the overlay's upper layer | Remove the overlay copy before and after reboot |
| `status_only_duplicates` | Also in the new image, no files in the upper layer | Drop the status entry only (needs no reboot) |
| `leaked` | Image packages `opkg` copied into the writable status, or stale entries | Prune the status entry |
| `journaled` | Base-image packages the user removed with `opkg remove` | Left alone: the removal's whiteouts persist |
| `overlay` | What the user installed on top of the image | Kept as installed |
| `reinstall` | Overlay packages the new image invalidates | Reinstall after the reboot |

Two conditions trigger reinstalls:

- **release change** (`CALCULINUX_CODENAME` or `YOCTO_VERSION` differs in the
  two version manifests): every overlay package is reinstalled;
- **kernel change**: only the overlay's `kernel-module-*` packages, and only
  those that do not already end in the new kernel ABI.

Anything else stays exactly as installed — that is the common case, and the
reason an update does not need the network.

Ignored legacy state: `update-state.pending-upgrades` was written by
calculinux-update before 0.8 (it queued *every* overlay package for an
upgrade). `cup-postreboot` deletes it.

## State files

All under `/var/lib/calculinux-update/`:

| File | Written by | Content |
|------|-----------|---------|
| `update-state.pre-update-slot` | `cup-hook` | Slot name before the update |
| `update-state.updated-slot` | `cup-hook` | Slot that was written |
| `update-state.pre-update-writable` | `cup-hook` | Snapshot of the writable status, used to restore a rollback |
| `update-state.pending-duplicates` | `cup-hook` | Duplicate packages to remove after reboot |
| `update-state.pending-reinstalls` | `cup-hook` | Packages to reinstall after reboot |
| `update-state.modified-conffiles` | `cup-hook` | Conffiles changed upstream |
| `update-state.leftovers` | `cup-postreboot` | Packages that could not be reinstalled, with reasons |
| `update-state.boot-id` | `cup-postreboot` | Boot ID of the pass that already ran |
| `status-pruned` | `cup-hook` | Informational marker; systemd uses the `pending-*` files |
| `.lock` | both | `flock` lock so two runs cannot interleave |

`cup-postreboot` is guarded by `ConditionPathExists=|...updated-slot` and the
`pending-*` files, OR-combined, so an update that ships no changed packages
still gets its conffile pass and a system that boots normally does nothing.

Prefetch state lives outside that directory:
`/var/lib/calculinux-update/prefetch.json`, the cached IPKs under
`/var/cache/calculinux-update/prefetch/`, and the feed lists in
`/var/lib/calculinux-update/prefetch-lists/`.

## Bundle extras

`calculinux-image.bb` exports two files into `IMGDEPLOYDIR`, and
`calculinux-bundle.bb` packs them into the RAUC bundle:

```text
bundle-extras.tar.gz
├── extras/
│   ├── opkg/
│   │   ├── etc/opkg/        # base-feeds.conf etc. from the new image
│   │   └── status.image     # the new image's opkg status database
│   └── version-manifest.env
```

`version-manifest.env` is also installed in the image at
`/var/lib/calculinux/version-manifest.env`, and carries:

```text
CALCULINUX_VERSION, CALCULINUX_CODENAME, MIN_CALCULINUX_VERSION,
MIN_BUILD_TIMESTAMP, YOCTO_VERSION, KERNEL_VERSION, PYTHON_VERSION,
FEED_BASE_URL, FEED_PATH, BUILD_TIMESTAMP
```

The handler passes `status.image` and the manifest to `cup-hook` through
`RAUC_BUNDLE_STATUS_IMAGE` and `RAUC_BUNDLE_VERSION_MANIFEST`. Older handlers
pointed `RAUC_BUNDLE_MOUNT_POINT` at the extras instead; `cup-hook` still
accepts that layout.

## Prefetch

For a release or kernel change, the packages that need reinstalling are
usually in the overlay, so the new image does not ship them. Downloading them
after the reboot would need the network at the worst possible moment, so
`cup install` resolves them beforehand:

- it builds an offline opkg root from the bundle's `etc/opkg` and its
  `status.image`, with an empty writable status;
- runs `opkg install --download-only` for the reinstall list, which also
  fetches dependencies the new image lacks;
- stores the IPKs in opkg's own cache layout and the feed lists next to it, so
  the post-reboot install needs neither `opkg update` nor the network.

`prefetch.json` records which image the cache belongs to (SHA-256 of the
status file), what was fetched and what could not be. `cup install
--no-prefetch` skips all of it; anything missing then stays queued for `cup
reconcile`. A prefetch failure is reported but does not abort the update.

## Rollback

If the new slot does not boot and you end up back on the pre-update slot,
`cup-postreboot` notices: it compares the booted slot with the recorded
pre-update and updated slots, and when they match the pre-update slot it
restores `update-state.pre-update-writable` over the writable status
(`_detect_rollback` / `_handle_rollback`). Look for `rollback detected` in
`journalctl -u cup-postreboot.service`.

The update state is removed after a successful pass, so a rollback is only
handled for the boot that follows the failed update.

## Configuration

`cup` uses the first existing candidate: `--config`,
`$CALCULINUX_UPDATE_CONFIG`,
`/etc/calculinux-update/calculinux-update.toml`,
`~/.config/calculinux-update/calculinux-update.toml`, then the copy next to
the source tree. The image installs the `/etc` one.

```toml
mirror_base_url = "https://opkg.calculinux.org"
machine = "luckfox-lyra"
download_dir = "/var/cache/calculinux-update"

[[channels]]
name = "Release"
path = "/update/walnascar/release"
enable = true

[[channels]]
name = "Continuous"
path = "/update/walnascar/continuous"
enable = false

[[channels]]
name = "Builds"
path = "/update/walnascar/pr"
enable = false
```

Each channel is a directory on the mirror with an `index.json` that lists the
bundles, sizes, timestamps, SHA-256 sums and the version metadata. Channels
without `index.json` are skipped with a warning; no `bundles.txt` exists.

## CLI

```shell
cup list [--channel NAME]          # browse bundles (interactive paging)
cup download [--channel NAME] [-b SUBSTRING]
cup install [--channel NAME] [-b SUBSTRING] [--dry-run] [--no-prefetch] [--yes] [--force]
cup status                         # work left over from the last update
cup reconcile                      # finish it (needs the network; exits 2 if still waiting)
```

Notes that bite:

- everything except `list` needs root, including `--dry-run` — the root check
  runs before the dry-run branch;
- `--bundle` is a substring match on the bundle filename; without it the CLI
  pages through the available bundles and prompts, so unattended runs must
  pass `--bundle`;
- `--yes` skips the confirmation prompt only;
- `--force` skips the `MIN_CALCULINUX_VERSION` gate.

`man cup` documents the same surface.

## Modules

| Module | Responsibility |
|--------|----------------|
| `cli.py` | Typer app, option handling, pagination, version gates |
| `config.py` | TOML loading and the config file search order |
| `mirror.py` | `index.json` parsing, bundle listing |
| `bundle.py` | `bundle-extras.tar.gz` extraction (unsquashfs + tarfile) |
| `installer.py` | Download, SHA-256 verification, `rauc install` |
| `prefetch.py` | Offline-root download of post-reboot packages |
| `hooks.py` | `cup-hook` and `cup-postreboot` entry points, state files, rollback |
| `version_compat.py` | Version manifest parsing, minimum-version and upgrade-type checks |
| `opkg/status.py` | Reading and writing opkg status files |
| `opkg/reconcile.py` | `ReconcilePlan`, release/kernel policy, status pruning |
| `opkg/overlayfs.py` | Upper-layer inspection and file restoration ioctls |
| `opkg/conffiles.py` | Modified-conffile detection, `.dpkg-new` creation |

## Testing

```shell
# In the calculinux-update checkout
pytest                                  # all tests
pytest tests/test_opkg_reconcile.py     # one module
pytest --cov=calculinux_update          # coverage
```

CI enforces `--cov-fail-under=80`. Tests build status files as fixtures and
mock at the process boundary (`subprocess.run`, `rauc`), so a test asserts
which packages a plan contains, not the exact command line used to get there.

## Debugging an update

```shell
# During the install: the handler and cup-hook log to the RAUC unit
journalctl -u rauc -e

# After the reboot
journalctl -u cup-postreboot.service
systemctl status cup-postreboot.service
cup status

# The plan the hook computed (the handler logs into the rauc unit)
journalctl -u rauc | grep -E "duplicate|reinstall|release change|kernel"

# What is on disk
ls -l /var/lib/calculinux-update/
```

`cup-hook` and `cup-postreboot` log at INFO to stderr with a `cup-hook: `
prefix. The logging level is set in code, not from the environment — the
`LOGLEVEL` mentioned in the old man page does nothing. Add `LOG.debug` calls
and rebuild the recipe when you need more detail.

## Related topics

- [Updating the System](../user-guide/updates.md) — the user-facing flow
- [Package Management](../user-guide/package-management.md) — `opkg` on the device
- [Building Calculinux](building.md) — image and bundle recipes
