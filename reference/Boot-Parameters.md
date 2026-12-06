---
updated: 2026-12-04
---
# Boot parameters


## How to use boot parameters
Edit the kernel command line in the boot menu to change one boot. Separate parameters with spaces. After startup, `cat /proc/cmdline` shows what the bootloader passed.

The same line controls several stages. The **initramfs** finds the system, selects modules and opens persistence. **`minios-boot`** applies early storage policy after the live root is assembled. **`live-config`** configures the running system, including accounts and the wired network. For example, `ip=` tells the initramfs to use the network to *load MiniOS*; use `network-method=` to configure Ethernet *after MiniOS has loaded*. Putting `from=` or `perchdir=` in `LIVE_CONFIG_CMDLINE` is too late to change the boot source or session.

### Syslinux
- Press <kbd>Esc</kbd> during the MiniOS boot sequence to access the boot menu.
- Press <kbd>Tab</kbd> to edit the boot options.
- Enter the parameters and press <kbd>Enter</kbd> to boot.

### GRUB
- Press <kbd>E</kbd> at the GRUB menu.
- Edit the boot parameters at the end of the command line.
- Press <kbd>F10</kbd> to boot with the new settings.

## Boot parameters
The application column distinguishes parameters normally accepted on every boot from account settings intended for initial setup. With persistence, live-config components normally run only once; see [live-config](/reference/configuration/live-config).

This table is a quick reference. Source precedence and accepted `from=` forms are defined in [Initrd system discovery](/reference/boot-process/System-Discovery), module filtering in [Initrd module loading](/reference/boot-process/Module-Loading), persistence selection in [Initrd persistence](/reference/boot-process/Persistence-Internals), and supported combinations in [Boot modes](/using-minios/Boot-Modes).

### Live boot, source and persistence

| Parameter | Application | Description | Example |
|---|---|---|---|
| `boot=live` | Live boot | Keep this in custom MiniOS boot entries. The MiniOS Dracut module uses it to select the live root, and `live-config` uses it to enable live configuration. It does not request persistence. | `boot=live` |
| `from` | Every boot | Loads MiniOS data from a directory, supported device path, or ISO. UUID, PARTUUID, and by-id device forms are not parsed. A literal **`http://` only** URL takes precedence over `ip=` and starts [network boot](/reference/boot-process/Network-Boot) through httpfs2. | `from=/minios/`<br>`from=/Downloads/minios.iso`<br>`from=http://domain.com/minios.iso`<br>`from=/dev/sr0/minios`<br>`from=/dev/disk/by-label/MyFlash/minios`<br>`from=askdisk`<br>`from=askdisk:customdir` |
| `bootuuid` | Local discovery without `from=` or networking | Hints at the filesystem UUID of the preferred boot device. MiniOS resolves it with `blkid -U`, trying an active Ventoy mapping first, then the preferred device, then ordinary candidates. It is not a `from=` UUID path. | `bootuuid=1234-ABCD` |
| `load` | Every boot | Keeps `.sb` candidates whose path matches an unanchored extended regular expression; commas become alternation, and a whole ascending numeric range has special expansion. Also filters `toram=trim`. It can exclude core or kernel modules and make the system unbootable. | `load=00-core`<br>`load=core,kernel,firmware`<br>`load=00,01,02`<br>`load=00-03` |
| `noload` | Every boot | Excludes candidates whose path matches an unanchored extended regular expression, including from `toram=trim`; it is applied after `load` and can exclude core or kernel modules. | `noload=05-xfce-apps`<br>`noload=xfce-apps,firefox`<br>`noload=05,06`<br>`noload=04-06` |
| `bext` | Every boot | Sets the bundle extension. Default: `sb`. Kernel coordination still uses literal `.sb` names, so a custom extension cannot coordinate the `01-kernel` module. | `bext=mymod` |
| `timing` | Every boot | Enables startup timing output. | `timing` |
| `union` | Every boot | Selects the union filesystem. | `union=aufs`<br>`union=overlayfs` |
| `ip` | Every boot | Static address for early network fetch. Format: `<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]` (default PXE HTTP port **7529**). A literal `from=http://...` wins over `ip=` and uses its addressing fields; otherwise any non-empty `ip=` forces PXE data download and skips local media. This is not session NetworkManager configuration. See [Network boot](/reference/boot-process/Network-Boot). | `ip=192.168.1.10:192.168.1.1:192.168.1.1:255.255.255.0` |
| `cache` | Every boot | httpfs cache size in MiB for HTTP ISO network boot (`from=http://…`). See [Network boot](/reference/boot-process/Network-Boot). | `cache=512` |
| `rd.break` | Every boot | Opens a debug shell at the end of the initramfs stage. | `rd.break` |
| `perchdir` | Every boot | Selects a numbered persistence session or an action. `resume` opens the default compatible session; `setup` interactively chooses the storage backend and then creates a new numbered session; `new` creates a new session directly from the requested/default `perchmode`, encryption, compression, and size settings; `ask` offers saved sessions and automatically enters setup when none exist. A nonexistent numeric selector can fall back to the metadata default; it does not reserve or create that number. A device/path or `askdisk` form selects another persistence location. Use a colon-delimited suffix for a custom path. Without a persistence parameter, MiniOS starts cleanly. | `perchdir=1`<br>`perchdir=resume`<br>`perchdir=setup`<br>`perchdir=new`<br>`perchdir=ask`<br>`perchdir=/dev/sda1/changes`<br>`perchdir=/dev/disk/by-label/MyFlash/changes`<br>`perchdir=askdisk`<br>`perchdir=askdisk:customdir` |
| `perchsize` | Every boot | Logical container size for `dynfilefs`, `dynblk`, `vmdk`, and `raw`; it does not apply to `native` or `squashfs`. A bare number or `M`/`MB` value is allocated in MiB; `G`/`GB` and `T`/`TB` are converted to 1000 and 1,000,000 MiB. Without an explicit size, initrd-created DynFileFS, DynBlk, and VMDK sessions use up to 16 GiB and reduce that default when less backing space remains after `perchreserve`. Backend capacity checks still apply. DynBlk queries the installed backend limit using `dynblk limits --format dynblk` (or `--format vmdk` for VMDK); there is no separate 512-GiB ceiling. DynFileFS and DynBlk allocate payload on demand. Raw requests are capped at 1,000,000 MiB and by available space after `perchreserve`; Raw is limited to 4000 MiB on FAT32 whether encrypted or not. New raw containers default to 4000 MiB. MiniOS Session Manager defaults manually created DynFileFS containers to 4000 MiB and DynBlk/VMDK to 16 GiB. See [Initrd persistence](/reference/boot-process/Persistence-Internals) for backend memory and storage behavior. | `perchsize=4000`<br>`perchsize=32GB`<br>`perchsize=512GB` |
| `perchreserve` | Every boot | Allocation margin and low-space warning threshold in MiB. It is subtracted when sizing new or growing containers, but it is not a runtime quota and does not prevent later writes from filling the device. Default: 256; maximum: 4096. | `perchreserve=512`<br>`perchreserve=1024` |
| `perchmode` | Every boot | Persistence storage mode.<br>`native` (default): a directory on a writable POSIX filesystem.<br>`dynfilefs`: an expandable FUSE container using format 600, including on FAT32, NTFS, or exFAT.<br>`dynblk`: a separate format-1 kernel block device backed by thin `volumeNNN.db` files; the actual `/dev/dynblkN` number is allocated dynamically and several volumes can coexist.<br>`vmdk`: standard split sparse `volume.vmdk` / `volume-sNNN.vmdk` files exposed by the DynBlk driver; no compression. Requires the versioned `vmdk-session-v1` initrd capability.<br>`raw`: a fixed-size ext4 image.<br>`squashfs`: a compressed snapshot unpacked into a RAM-backed upper layer. Initrd setup creates generation-zero metadata only; the running system creates the first snapshot on demand or at shutdown. | `perchmode=native`<br>`perchmode=dynfilefs`<br>`perchmode=dynblk`<br>`perchmode=vmdk`<br>`perchmode=raw`<br>`perchmode=squashfs` |
| `perchencrypt` | Creation only | Optional encryption layer for a newly created `raw`, `dynfilefs`, `dynblk`, or `vmdk` session. `perchencrypt=luks` requires the versioned `luks-layer-v1` initramfs capability. Existing sessions derive encryption only from `session_encryption[N]`, so this parameter does not reinterpret or convert them. | `perchmode=raw perchencrypt=luks`<br>`perchmode=dynfilefs perchencrypt=luks`<br>`perchmode=dynblk perchencrypt=luks` |
| `perchcomp` | Creation only | Selects DynBlk backend compression for a newly created DynBlk session: `none`, `lz4`, `lz4hc`, `lzo`, `lzo-rle`, `zstd`, `deflate`, or `842`. The selected kernel codec must be available. When `perchencrypt=luks` wraps DynBlk, MiniOS forces DynBlk compression to `none`. VMDK has no compression: boot ignores a non-`none` codec with a warning. | `perchmode=dynblk perchcomp=lz4`<br>`perchmode=dynblk perchcomp=zstd` |
| `perch` | Every boot | Enables the legacy persistence resume path. Unlike `perchdir=resume`, it does not automatically create a compatible replacement when no usable default session exists. | `perch` |
| `toram` | Every boot | Controls copying of the MiniOS **system data** to RAM. Bare `toram` is `full`; `trim` copies the required configuration and selected module set while omitting unrelated source data. Persistence copying is controlled separately by `perchtoram`. When persistence is requested and `perchtoram` is not specified, any active `toram` mode defaults persistence copying to `trim`. Remove media only after confirming that the original source, loops, mappings, and any required persistence store have detached successfully. | `toram`<br>`toram=trim`<br>`toram=full` |
| `perchtoram` | Every boot with persistence | `off` keeps the original store; `trim` copies the selected Raw, DynFileFS, DynBlk, VMDK, or SquashFS session; `full` copies all supported containers/snapshots and matching metadata. Default: `trim` with system `toram`, otherwise `off`. It does not request persistence by itself. Native data is not copied: a successful native RAM request starts a new empty container, except during reset, which disables copying. Failed copying retains on-storage operation. RAM changes require saving to the original writable store or as a new session. Ignored with the selected Ventoy Persistence Plugin backend. | `perchtoram=off`<br>`perchtoram=trim`<br>`perchtoram=full` |
For native creation on FAT32/NTFS/exFAT or a failed POSIX probe, the initrd prefers DynBlk when available and allowed by Secure Boot, otherwise DynFileFS. This fallback does not change the storage mode of an existing session. With a selected Ventoy Persistence Plugin backend, a persistence request uses that one ext4 image instead of numbered sessions; `perchdir` session choices are ignored. See [Persistence internals](/reference/boot-process/Persistence-Internals).

On a normal mount, the current DynFileFS helper automatically converts format 400 or 500 to 600 in place if the legacy split size is an even number of MiB. An odd-MiB split is refused without modification. No boot parameter selects the old formats or enables conversion.

### Console, devices and services

| Parameter | Application | Description | Example |
|---|---|---|---|
| `text` | Every boot | Starts in text console mode. | `text` |
| `automount` | Every boot | Enables automatic mounting of storage devices. | `automount` |
| `noautomount` | Device events after startup | Makes `minios-automount` ignore device events, even when `automount` is also present. This does not disable all mounting: the initramfs separately looks for the text `automount` (also present in `noautomount`) when generating `/etc/fstab`. | `noautomount` |
| `debug` | Every boot | Enables additional startup diagnostics. | `debug` |
| `nozram` | Every boot | Disables zram swap. | `nozram` |
| `zramsize` | Every boot | Sets the zram swap size in MiB. If omitted, MiniOS calculates it from total RAM. | `zramsize=512`<br>`zramsize=2048` |
| `zramcomp` | Every boot | Selects `lzo`, `lzo-rle`, `lz4`, `lz4hc`, or `zstd`; availability depends on the running kernel. If omitted, the kernel default is retained. | `zramcomp=lzo`<br>`zramcomp=lz4` |
| `default-target` | Every boot | Sets the default systemd target. | `default-target=multi-user`<br>`default-target=rescue` |
| `enable-services` | Every boot | Enables specified systemd services at boot. | `enable-services=ssh,docker`<br>`enable-services=ssh` |
| `disable-services` | Every boot | Disables specified systemd services at boot. | `disable-services=apache2`<br>`disable-services=nginx` |
| `novirtres` | Every boot | Disables automatic screen resolution changes in virtual machines. The XFCE default is 1280x800. | `novirtres` |
| `virtres` | Every boot | Sets the XFCE screen resolution in virtual machines. | `virtres=1920x1080`<br>`virtres=1024x768` |
### Live configuration after the root is assembled

These options are consumed by `live-config`. The table uses short names; the [live-config reference](/reference/configuration/live-config) gives the corresponding `live-config.` spellings, configuration variables and component-specific conditions. Passing an option again does not necessarily rerun a component that has already completed in a persistent session.

| Parameter | Application | Description | Example |
|---|---|---|---|
| `components` | Every boot | Runs only the listed live-config components, in component order. | `components=hostname,user-setup,sudo` |
| `nocomponents` | Every boot | Runs all live-config components except those listed. | `nocomponents=anacron,apport` |
| `hostname` | Every boot | Sets the system hostname. | `hostname=minios` |
| `username` | Initial setup | Sets the username created for autologin. | `username=live` |
| `user-default-groups` | Initial setup | Sets the created user's default groups. | `user-default-groups=audio,cdrom,video` |
| `user-fullname` | Initial setup | Sets the created user's full name. | `user-fullname="MiniOS Live User"` |
| `root-password` | Initial setup | Sets the root password in plain text. | `root-password=toor` |
| `root-password-crypted` | Initial setup | Sets the root password as a crypt hash. | `root-password-crypted=$y$j9T$...` |
| `user-password` | Initial setup | Sets the user password in plain text. | `user-password=live` |
| `user-password-crypted` | Initial setup | Sets the user password as a crypt hash. | `user-password-crypted=$y$j9T$...` |
| `locales` | Every boot | Sets one or more system locales. | `locales=en_US.UTF-8` |
| `timezone` | Every boot | Sets the system timezone. | `timezone=Europe/Berlin` |
| `keyboard-model` | Every boot | Sets the keyboard model. | `keyboard-model=pc105` |
| `keyboard-layouts` | Every boot | Sets comma-separated keyboard layouts. | `keyboard-layouts=us,de` |
| `keyboard-variants` | Every boot | Sets comma-separated keyboard variants corresponding to the layouts. | `keyboard-variants=,dvorak` |
| `keyboard-options` | Every boot | Sets keyboard options. | `keyboard-options=grp:alt_shift_toggle` |
| `noroot` | Initial setup | Prevents live-config from granting sudo and policykit privileges. | `noroot` |
| `noautologin` | Every boot | Prevents live-config from setting up console and graphical autologin; existing persistent configuration is not removed. | `noautologin` |
| `nottyautologin` | Every boot | Prevents setup of console autologin only; existing persistent configuration is not removed. | `nottyautologin` |
| `nox11autologin` | Every boot | Prevents setup of graphical autologin only; existing persistent configuration is not removed. | `nox11autologin` |
| `xorg-driver` | Every boot | Selects an Xorg driver instead of autodetection. | `xorg-driver=nouveau` |
| `xorg-resolution` | Every boot | Sets the Xorg resolution instead of autodetection. | `xorg-resolution=1920x1080` |
| `module-mode` | Every boot | Selects `simple` or `merged` [module integration](/reference/configuration/live-config#module-integration-and-package-state). The `merged` mode also refreshes users and caches. | `module-mode=merged` |
| `link-user-dirs` | Every boot | Links the managed user directories to writable MiniOS media. It is mutually exclusive with `bind-user-dirs` and unavailable with any `toram` mode or while the active persistence session is LUKS-encrypted. Active encryption is determined from the running session, not from the `perchencrypt` creation request. | `link-user-dirs` |
| `bind-user-dirs` | Every boot | Bind-mounts the managed user directories from writable MiniOS media. It has the same `toram` and active-session encryption restrictions as `link-user-dirs`. | `bind-user-dirs` |
| `user-dirs-path` | Every boot | Sets the media-relative location used by `link-user-dirs` or `bind-user-dirs`. Default: `/minios/userdata`. | `user-dirs-path=/minios/userdata` |
| `hooks` | Every boot | Fetches and executes hooks from the filesystem, live medium, or wget-supported URLs. | `hooks=filesystem`<br>`hooks=http://example.com/script.sh` |

## Security considerations

The kernel command line is plaintext and is normally visible in bootloader configuration, `/proc/cmdline`, and diagnostics. Do not put reusable secrets in `root-password=` or `user-password=`. Prefer the corresponding `*-crypted` parameters, while still treating exposed password hashes as sensitive.

Hooks execute as privileged boot code. An `http://` hook has neither transport encryption nor server authentication, so anyone able to alter the network path can replace it. Use only content and delivery mechanisms you trust; do not use an unauthenticated HTTP hook for security-sensitive startup.

See `man 7 bootparam` for general Linux kernel parameters.

For detailed information about live-config parameters, see [live-config](/reference/configuration/live-config).

For loading MiniOS over the network (PXE and HTTP ISO), see [Network boot](/reference/boot-process/Network-Boot).

## Persistent-session cache and log parameters

| Parameter | Application | Description | Example |
|---|---|---|---|
| `log-storage` or `live-config.log-storage` | Every boot with validated persistence | `persistent` (default) or `volatile`. In volatile mode, journald uses up to 32 MiB and ordinary `/var/log` uses a 32 MiB tmpfs. Boot diagnostics are retained separately; with durable persistence they remain on storage. A full RAM log filesystem does not overflow onto the USB device. | `log-storage=volatile` |
| `apt-cache` or `live-config.apt-cache` | Every boot with validated persistence | `persistent` (default) or `volatile` for `/var/cache/apt/archives`. The tmpfs is 256 MiB with at least 1 GiB available, or 512 MiB with at least 2 GiB available. Non-zRAM swap disables it; large downloads can exhaust it. Repository lists and dpkg state remain in the session layer. | `apt-cache=volatile` |
| `browser-cache` or `live-config.browser-cache` | Every boot with validated persistence | `persistent` (default) or `volatile`. With at least 1 GiB available and no non-zRAM swap, standard live-user browser cache directories use a shared 512 MiB tmpfs. A managed Firefox policy disables disk caching when no other policy file exists. Profiles and unrelated caches remain in the session layer. | `browser-cache=volatile` |

The three storage-policy parameters are parsed by `minios-boot` before the normal init system, **not** by the early persistence selector. They do not enable `perch`. They require successful activation on durable storage or a writable RAM session with protected `ram-origin` information; they do not make RAM changes durable without saving. A compatible initrd advertises `perch-storage-v1` at `/run/initramfs/etc/minios-initramfs-storage`. Configurator and `config.conf` provide the same choices; see [Performance](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch) for limits, precedence, and browser installation caveats.
