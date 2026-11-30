---
updated: 2026-11-30
program_commits:
  minios-installer: bec06adcd0fd717d1184edaf6995b68ed1ee6d4f
---
# MiniOS Installer


MiniOS Installer is a GTK wizard and command-line backend for deploying a system from a running MiniOS live session. Writing or copying MiniOS to removable media is already an installation method; MiniOS Installer is the managed deployment tool used when you want a controlled target layout, persistence setup, or optional native conversion.

## Before starting

An incorrect target or partitioning choice can destroy data. Back up important files, disconnect disks that are not needed, and identify the target by device path, model, and capacity. The final confirmation is the last point at which an installation can be cancelled safely.

The disk containing the running MiniOS live system is excluded from target selection. For general capacity guidance, see the [Hardware compatibility guide](/getting-started/Hardware-Compatibility).

## Installation modes

**Live mode** copies the selected compressed MiniOS modules and boot assets. The result remains MiniOS: it keeps the modular live-system layout, MiniOS boot configuration, MiniOS management workflows, and optional session persistence.

**Native mode** creates a conventional Debian desktop from the selected MiniOS image. It expands the selected modules into a writable root filesystem, keeps the selected desktop environment and ordinary applications, removes the MiniOS live runtime and live-specific utilities, installs required Debian packages, generates a conventional initramfs, and installs the bootloader. The installer detects native support from the booted image. If required kernel metadata and the EFI architecture contract are absent, compatibility mode permits only live installation.

::: warning Native mode changes how the system is managed
The installed system keeps the familiar MiniOS desktop experience — its appearance, selected desktop environment, and ordinary applications — but it no longer uses the MiniOS live architecture. During conversion, the installer removes the `minios-*` packages and other live-specific utilities because sessions, `.sb` modules, modular kernel management, and live boot configuration no longer apply. After reboot, maintain the system as a conventional Debian desktop with APT, Debian kernel packages, the normal initramfs, and the installed bootloader. See [About MiniOS](/getting-started/About-MiniOS).
:::

This deployment is different from a raw ISO write, a Ventoy ISO-file multiboot setup, or a file-based live installation. See [Installation methods](/installing-minios/Installation-Methods) for the distinction.

## Start the graphical installer

Open MiniOS Installer from the **MiniOS** application-menu category. It can also be started from a terminal and request administrator authorization when needed:

```bash
minios-installer
```

The wizard collects installation mode, security, location, wired network, keyboard, account, module, storage, and boot settings. Review the exact partition geometry and operation summary before accepting the final destructive confirmation.

## Placement and boot layouts

The graphical installer offers these placement choices when the target is eligible:

- Erase all creates a new partition table and destroys all data on the target disk.
- Free space uses suitable unallocated space without shrinking an existing filesystem.
- In Live mode, **Install Live in /minios on an existing partition** keeps the partition and its label. This option accepts ext2, ext3, ext4, FAT32 or eligible NTFS. On ext2 and FAT32, `/minios` must not already exist. On ext3/ext4, replacement requires support for atomic directory exchange; NTFS must be clean and writable. Confirming replacement replaces the **whole tree**, including saved sessions and custom modules. Back them up first.
- Alongside shrinks an eligible, unmounted final ext2, ext3, ext4, or NTFS partition. Dirty, mounted, nested, ambiguous, and otherwise unsafe layouts are refused. The installer may ask before downloading missing filesystem tools.
- Manual partitioning is available only for native conversions in the GUI on eligible direct disks. Changes are staged until final confirmation.

Automatic boot layouts are BIOS/MBR, UEFI/MBR, and UEFI/GPT. UEFI works with GPT or primary MBR layouts. BIOS is supported on primary MBR, not GPT. Extended or logical MBR preserve layouts are unsupported.

For **Erase all** in Live mode, **Automatic** selects MBR even when the installer runs under UEFI. MBR Live targets retain EFI files and receive a BIOS bootloader, so they support both firmware modes. Disks of 2 TiB or larger require an explicit **UEFI/GPT** choice; GPT Live targets are UEFI-only. Native erase-all follows its separate firmware-dependent policy. Free-space and alongside installations keep the existing partition table.

Manual mode can create, delete, format, and reuse partitions; shrink a supported filesystem from its end; assign mount points, an EFI system partition, and swap; and undo or reset staged changes. It does not support LVM, RAID, native LUKS roots, mapped or nested storage, bcache, ZFS, or Btrfs subvolume editing. LUKS2 encryption for a live persistence session does not encrypt a native root filesystem.

## Filesystems

- Live layouts can use ext2, ext4, Btrfs, FAT32, or NTFS when the required tools are installed.
- The root filesystem created by native conversion can use ext2, ext4, or Btrfs. Ext4 is the general-purpose default.
- Existing ext3 filesystems may be reused or shrunk where supported, but ext3 is not offered for new formatting.
- FAT32 is limited to files smaller than 4 GiB and is available only for live layouts.
- NTFS is available only for live layouts, although an eligible NTFS partition may be shrunk for alongside placement.

Required space includes the selected module data, boot assets, requested persistence, and a 25 percent filesystem reserve. EFI and native swap space are calculated separately.

## Configuration and security

The installer can set locale, timezone, keyboard, username, passwords, user groups, hostname, services, boot menu, and module selection. Selecting a higher system layer includes its required lower system layers. Custom modules from `minios/modules/` are selected independently, even when their filenames resemble system or kernel modules.

Security profiles are `convenient`, `balanced`, and `strict`. Live mode defaults to `convenient`; native conversion starts from `balanced`. SSH and XRDP controls are separate from the selected profile. Review remote-access services before the first network connection. After native conversion, subsequent security configuration follows the normal Debian system-administration workflow.

Network configuration covers the hostname and wired DHCP or static IPv4. The installer does not create or modify Wi-Fi profiles. Native conversion and some alongside operations may need network access, with your consent, to obtain GRUB, EFI, initramfs, `os-prober`, or filesystem resize packages before disk changes.

## Live session persistence

Persistence applies only to live installations. When `minios-session` is available, MiniOS Installer can create and activate a real numbered session directly on the target before installation finishes. **Set up automatically on first boot** skips this step; MiniOS can then create session storage later through its normal boot-time persistence logic.

The installer offers these storage backends when the running system and target support them:

- `native` stores live-session changes directly in the session directory on a POSIX-compatible target filesystem. Despite the name, this is a **live persistence backend** and is unrelated to native installation. It is not offered on FAT32 or NTFS.
- DynFileFS creates expandable file-backed ext4 storage using format 600. The selected size is the logical maximum rather than space reserved in advance. Its default size is 4000 MiB.
- DynBlk creates an ext4 filesystem on a thin block device provided by the DynBlk kernel driver. Session data is backed by segmented `volumeNNN.db` files that are allocated as needed, so the selected size is a logical maximum rather than preallocated disk usage. The installer defaults new DynBlk sessions to 16384 MiB. For unencrypted DynBlk sessions, the installer can select a compression codec supported by both the running system and the initrd copied to the target.
- VMDK uses the DynBlk driver to create standard split sparse VMDK storage (`volume.vmdk` and `volume-sNNN.vmdk`). It has the same thin-allocation model and 16384 MiB default as DynBlk, but backend compression is unavailable.
- Raw creates a fixed-size ext4 image and reserves the selected capacity immediately. Its default size is 4000 MiB.

LUKS2 is a separate encryption layer that can wrap Raw, DynFileFS, DynBlk, or VMDK session storage. The installer collects the confirmed passphrase only for session creation, sends it to `minios-session` through standard input, and does not place it in command-line arguments, logs, or persistent configuration. The passphrase is then required when the encrypted session is unlocked at boot. LUKS2 is offered only when the running environment and the copied target initrd advertise compatible support. DynBlk compression is disabled when LUKS2 is selected.

DynBlk and VMDK session storage are unavailable while UEFI Secure Boot is enabled because the external DynBlk kernel module used by these backends is not signed by MiniOS. Raw containers are limited to 4000 MiB on FAT32; DynFileFS, DynBlk, and split VMDK storage do not depend on one file exceeding FAT32's 4 GiB limit, although their own backend and free-space limits still apply.

Because the installer creates and activates the selected session on the target, it does not rely on `perchmode` and `perchsize` to create that storage on first boot. Those boot parameters still describe initrd-driven persistence creation and selection outside the installer's pre-created-session path. See [Session management](/using-minios/Sessions-and-Persistence), [Initrd persistence](/reference/boot-process/Persistence-Internals), and [Boot parameters](/reference/Boot-Parameters).

<a id="command-line-deployment"></a>

## Command-line deployment

`minios-deploy` is intended for automation, testing, and recovery. Manual partitioning and interactive wired network setup remain GUI-only.

List the disks recognized as installable:

```bash
minios-deploy list-disks
```

For a Live directory installation, use `--placement directory --data-partuuid UUID` with `plan` and `install`. Supply the target partition's **PARTUUID**, not its filesystem UUID. The installer sets up boot selection itself and requires `bootuuid-v1` support in every initrd it copies. If the source image lacks that support, use a newer image. Add `--replace-directory` only when you intend to replace an existing `/minios` on a filesystem that supports replacement.

Replace `/dev/sdb` in every example with the verified target disk. First print a non-destructive plan:

```bash
minios-deploy plan /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000
```

Preview the matching deployment commands without writing to disk:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --dry-run
```

Run the real installation only after checking the plan, target identity, and dry-run output. `--yes` authorizes destructive changes:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --yes
```

If you deliberately want a native conversion into existing free space, use the same storage options for planning and installation:

```bash
minios-deploy plan /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto
sudo minios-deploy install /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto --security-profile balanced \
  --download-packages --yes
```

Native conversion may not appear in CLI help on an image that lacks native-install support. The CLI also accepts configuration options for accounts, locale, timezone, keyboard, hostname, services, and a base `config.conf`. Check the exact options provided by the running image:

```bash
minios-deploy install --help
man minios-deploy
```

Avoid `--password` and `--root-password` in shared environments because plaintext command-line arguments can be exposed in shell history and the process list. Use the graphical installer or a protected configuration workflow instead.
