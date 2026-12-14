# System Updates

Calculinux uses a dual-layer update strategy combining RAUC for system images and OPKG for packages, with automatic reconciliation to keep everything in sync.

## Overview

Calculinux employs an A/B slot update system powered by RAUC (Robust Auto-Update Controller). When you install an update, it writes to the inactive slot, leaving your current system untouched. After reboot, the system switches to the new slot, and the old one becomes your rollback option.

### Update Architecture

```mermaid
graph TD
    subgraph base["Read-Only Base Image (RAUC Slot)"]
        kernel[Kernel]
        basepkgs[Base System Packages]
        statusimage[/var/lib/opkg/status.image]
    end

    subgraph overlay["Writable Overlay"]
        userpkgs[User-Installed Packages]
        config[Configuration Files]
        status[/var/lib/opkg/status]
    end

    base -.-> overlay

    style base fill:#e1f5ff,stroke:#0288d1,stroke-width:2px
    style overlay fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

### The Calculinux Update Tool (`cup`)

The `calculinux-update` package provides the `cup` command for managing system updates. Two additional internal commands (`cup-hook` and `cup-postreboot`) are automatically invoked by the system during the update process—you typically won't need to run these manually.

## Installing Updates

### Interactive Update

The easiest way to update is interactively:

```shell
sudo cup install
```

This will:

1. List available channels (if you have multiple enabled)
2. Show available bundles sorted by date (newest first)
3. Let you select which bundle to install
4. Extract bundle metadata (OPKG configuration and package list)
5. Download any installed packages the new system needs reinstalled (only when the
   release or kernel changes), while the device is still online
6. Prompt for confirmation before installing

Each RAUC bundle includes metadata about the new system's package configuration, allowing the update tool to prepare everything needed for a smooth transition.

### Update Specific Channel

```shell
sudo cup install --channel "Release"
```

### Update with Specific Bundle

If you know the bundle name:

```shell
sudo cup install --bundle calculinux-bundle-walnascar-20251120.raucb
```

### Non-Interactive Update

For automation or when you're confident:

```shell
sudo cup install --bundle <name> --yes
```

## Listing Available Updates

### List All Updates

```shell
cup list
```

### List Updates from Specific Channel

```shell
cup list --channel "Continuous"
```

## Download Without Installing

To download a bundle without installing (useful for offline installation later):

```shell
cup download --bundle <name>
```

By default, bundles are downloaded to `/var/cache/calculinux-update/`.

## Package Reconciliation

### Why Reconciliation Matters

Calculinux uses a dual-layer package system:

- **Base layer**: System packages baked into the read-only RAUC image
- **Overlay layer**: User-installed packages stored in writable storage

When you update the base image, this can create problems:

1. **Duplicate packages**: A package you installed is now in the new base image
2. **Missing packages**: The new image removed a package your other packages depend on
3. **Version conflicts**: Your overlay packages conflict with newer base versions

### Automatic Reconciliation

The update process automatically handles these issues:

#### During Update Installation

When you run `sudo cup install`, the system:

1. **Extracts bundle metadata** - Gets OPKG configuration and package information from the bundle
2. **Plans reconciliation** - Finds packages you installed that the new image now provides, and works out which of your packages must be reinstalled: all of them for a new release, kernel modules for a new kernel, none otherwise
3. **Prefetches packages** - Downloads those reinstalls and their dependencies from the new system's package repositories

Because the downloads happen before the reboot, the update does not need the network afterwards. See [Maintaining Feed Packages](../developer/package-maintenance.md) for the details.

#### During RAUC Installation (via `cup-hook`)

When RAUC installs the new slot:

1. **Drops stale entries** - Removes package entries that have no files of their own
2. **Records the plan** - Saves which duplicates to remove and which packages to reinstall
3. **Prepares for reboot** - Everything is ready for the post-reboot phase

#### After Reboot (via `cup-postreboot`)

When the system boots into the new slot:

1. **Removes duplicates** - Uninstalls your copies of packages the new image provides, so the image's versions show through
2. **Reinstalls packages** - From the packages downloaded before the reboot, without needing the network
3. **Waits for anything else** - Packages that could not be downloaded stay queued; the login message and `cup status` list them, and `cup reconcile` installs them once you are online.

```shell
cup status
sudo cup reconcile
```

### Checking Reconciliation Status

After an update, check the systemd journal:

```shell
journalctl -u cup-postreboot.service
```

Look for messages like:

```log
cup-hook: release change: 4 overlay package(s) will be reinstalled
cup-hook: queued 4 packages for reinstall
cup-hook: reinstalling 4 package(s) from the prefetch cache
```

## Configuration

### Update Channels

Edit `/etc/calculinux-update/calculinux-update.toml`:

```toml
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

Set `enable = true` to show a channel in `cup list`.

### Skipping Prefetch

In some cases you might want to skip prefetch (though metadata extraction still occurs):

```shell
sudo cup install --no-prefetch
```

!!! warning
    Without prefetch, packages that need reinstalling wait until the device is
    online and you run `cup reconcile` - the post-reboot service never touches the
    network itself. No retry timer exists: the login notice reminds you, and
    `cup status` lists what is still pending. The bundle metadata will still be
    validated to ensure compatibility.

## Update Process Flow

```mermaid
graph TD
    A[cup install] --> B[Select Bundle]
    B --> C[Extract Bundle Metadata]
    C --> D[Plan Reconciliation]
    D --> E[Prefetch Packages]
    E --> F[Download Bundle]
    F --> G[Confirm Install]
    G --> H[RAUC Install]
    H --> I[cup-hook: Prepare Reconciliation]
    I --> J[System Reboots]
    J --> K[Boot New Slot]
    K --> L[cup-postreboot: Reconcile Packages]
    L --> M[Update Complete]
```

## Troubleshooting

### Update Fails to Install

Check RAUC status:

```shell
rauc status
```

View detailed logs:

```shell
journalctl -u rauc -e
```

### Packages Not Reconciling After Reboot

Check the post-reboot service:

```shell
systemctl status cup-postreboot.service
journalctl -u cup-postreboot.service -e
cup status
```

Pending operations are stored in:

- `/var/lib/calculinux-update/update-state.pending-reinstalls`
- `/var/lib/calculinux-update/update-state.pending-duplicates`
- `/var/lib/calculinux-update/update-state.leftovers` (packages that could not be reinstalled)

### Modified Config Files After Update

To check which config files need review:

```shell
# Check post-reboot service logs
journalctl -u cup-postreboot.service | grep "Modified config"

# View the state file directly
cat /var/lib/calculinux-update/update-state.modified-conffiles

# Find all .dpkg-new files
find /etc /usr /var -name "*.dpkg-new" 2>/dev/null
```

See the [Modified Config Files After Update](#modified-config-files-after-update) section for how to resolve conflicts.

### Prefetch Fails

If bundle metadata extraction or prefetch fails, you have these options:

**Check if bundle is corrupted:**

```shell
# Download again if needed
cup download --bundle <bundle-name>
```

**Skip prefetch (requires network after reboot):**

```shell
sudo cup install --no-prefetch
```

**Verify OPKG configuration:**

```shell
cat /etc/opkg/opkg.conf
opkg update
```

Prefetch failures are harmless in most cases - packages that could not be downloaded are installed later with `cup reconcile` once the device is online. However, if bundle metadata extraction fails, the bundle may be corrupted and should be re-downloaded.

### Rolling Back an Update

RAUC maintains the previous slot as a fallback:

```shell
# Mark current slot as bad and reboot to previous
sudo rauc status mark-bad booted
sudo reboot
```

Or select the other slot in your bootloader (if supported).

!!! warning "Package State After Rollback"
    Rollbacks are detected: on the next boot `cup-postreboot` compares the booted
    slot with the recorded pre-update and updated slots, and if you came back to the
    pre-update slot it restores the package status snapshot taken before the update
    (look for `rollback detected` in `journalctl -u cup-postreboot.service`). Packages
    you installed by hand after the update are the ones to check. A saved list helps:

    ```shell
    # Before updating, save your package list
    opkg list-installed > ~/my-packages.txt

    # After rollback, reinstall if needed
    cat ~/my-packages.txt | awk '{print $1}' | xargs opkg install
    ```

    Future versions will include automatic rollback detection and reconciliation.

### Dry Run

Test the update process without actually installing:

```shell
sudo cup install --dry-run
```

`cup` refuses to run as a non-root user even for a dry run, because the check
happens before the dry-run branch.

This downloads and prepares but doesn't invoke RAUC.

## Best Practices

### Before Updating

1. **Check free space**: Ensure `/var/cache` has room for downloads
2. **Backup critical data**: Though updates are safe, backups are always good
3. **Note your packages**: `opkg list-installed > my-packages.txt`

### After Updating

1. **Check reconciliation**: `journalctl -u cup-postreboot.service`
2. **Test your applications**: Ensure everything still works
3. **Keep previous slot**: Don't mark it bad until you're confident

### For Development Machines

Use `--no-prefetch` and ensure network access:

```shell
sudo cup install --no-prefetch
```

## Advanced Usage

### Testing PR Builds

Enable the Builds channel and install PR bundles:

```shell
# Edit /etc/calculinux-update/calculinux-update.toml, set Builds enable = true
cup list --channel "Builds"
sudo cup install --channel "Builds" --bundle luckfox-lyra-pr123.raucb
```

### Automated Updates

For kiosk or embedded deployments:

`cup install` always selects interactively unless `--bundle` names a bundle, and
`--yes` only skips the confirmation prompt - `cup list` prints a human-readable
panel, so it cannot be piped for a name. Read the newest name from the mirror's
`index.json` instead:

```shell
#!/bin/bash
set -euo pipefail
BASE=https://opkg.calculinux.org
BUNDLE=$(curl -fsSL "$BASE/update/walnascar/release/index.json" |
  python3 -c 'import json,sys
a = json.load(sys.stdin)["artifacts"]["rauc"]
print(max(a, key=lambda x: x["last_modified"])["name"])')
sudo cup install --channel Release --bundle "$BUNDLE" --yes
```

`python3` is in the image (`python3-core`), so this needs nothing extra.

### Custom Mirrors

Set `mirror_base_url` in `/etc/calculinux-update/calculinux-update.toml`:

```toml
mirror_base_url = "https://my-mirror.example.com"
```

## Related Topics

- [Package Management](package-management.md) - Installing and managing packages with opkg
- [Configuration](configuration.md) - System configuration files
- [Boot Problems](../troubleshooting/common-issues.md#boot-problems) - Recovering from boot issues
- [RAUC Documentation](https://rauc.readthedocs.io/) - Upstream RAUC docs

---

*For developers working on the update system, see [Developer Guide: Calculinux Update](../developer/calculinux-update.md)*
