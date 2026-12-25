# Linux From Scratch x86_64

A hardware-specific Linux installation with Dinit, Limine, Btrfs and a Wayland desktop powered by labwc and Weylume. The audited system uses independently managed native software with no traditional system package manager detected.

This snapshot describes the running installation on December 20, 2026. This project is independent of the official Linux From Scratch project. Earlier Artix observations in [the reference PC profile](docs/reference-pc.md) describe the previous installation.

## System at a glance

| Component | Current system |
|---|---|
| OS | Linux From Scratch x86_64 |
| Kernel | 7.4.0-rc7-lfs-x86_64 |
| Init | Dinit 0.23.0 |
| Bootloader | Limine 12.12.0 |
| CPU | AMD Ryzen 5 3600, Zen 2, 6 cores / 12 threads |
| GPU | AMD Radeon RX 590, 8 GiB |
| Memory | Approximately 23.4 GiB usable |
| Desktop | labwc 0.20.3, Weylume, Quickshell 0.3.2 |
| Root filesystem | Btrfs, Zstd level 3 |
| Package manager | No traditional system package manager detected |
| Secure Boot | Disabled at audit time |

## Hardware

The CPU supports x86-64-v3. The running kernel has native CPU tuning configured. Workspace records identify Zen 2 as the build target.

| Device | Driver or support |
|---|---|
| RX 590 | amdgpu, Polaris firmware |
| NVMe system SSD | nvme |
| SATA storage | ahci |
| Realtek Ethernet | r8169 |
| Realtek RTL8821CU USB Wi-Fi | rtw88_8821cu |
| USB Bluetooth | btusb, BlueZ 5.88 |
| Audio | AMD HDMI, Realtek ALC887-VD, HyperX USB and FIFINE USB |
| Platform | AMD IOMMU, k10temp, CCP, TPM 2.0 |

Earlier records identify the motherboard as a Gigabyte B450M DS3H. Live DMI access was unavailable during the audit.

## Kernel

The running kernel was built with Clang and LLD 23.1.5. Its configuration is readable through §/proc/config.gz§.

| Feature | Running kernel configuration |
|---|---|
| CPU scheduling | EEVDF fair scheduler |
| Timer | 1000 Hz, high-resolution timers, tickless idle |
| Preemption | Dynamic, full preemption configured by default |
| Link-time optimization | Clang ThinLTO |
| Size optimization | -Os |
| sched_ext / BORE | Neither present in the running configuration |
| NTSYNC | Built in, device present |
| KVM | Built in with AMD support |
| Storage | Btrfs and Zstd built in |
| TCP | BBR configured as default; reno, bbr and cubic available |
| I/O scheduling | none on NVMe, mq-deadline on SATA disks |
| CPU frequency | amd-pstate-epp, performance governor and EPP |

The active dynamic preemption mode could not be read. PGO and CFI are not configured. The live config differs from earlier build records that listed sched_ext and BTF.

Seven module files were installed and zero modules were loaded during the audit. Active hardware drivers are built in. Workspace records list a 13.25 MiB kernel image. The current boot file could not be inspected.

## Weylume desktop

The active Wayland session uses labwc as compositor and Weylume as its Quickshell desktop.

| Component | Version |
|---|---|
| labwc | 0.20.3 |
| wlroots | 0.20.2 |
| Quickshell | 0.3.2 |
| weylume-native | 1.0.0 |
| XWayland | 24.1.15 |
| Qt | 6.12.1 and 5.15.19 |
| Wayland | 1.26.0 |

Weylume provides the taskbar, launcher, notification center, quick settings, desktop icons and clipboard history. Its configuration enables dark mode and animations. The labwc theme is Weylume, with a light variant available.

Session services run through a user Dinit instance. PipeWire, WirePlumber, D-Bus and xdg-desktop-portal-wlr are active. Weylume supplies notifications through Quickshell IPC.

The audit inspected configuration and process state. Visual appearance and individual interactive features were not tested. Portal processes being active does not establish that individual windows can be shared in Discord.

## Graphics and gaming

| Component | Current state |
|---|---|
| Mesa | 26.3.1, radeonsi and ACO |
| Vulkan | RADV on Polaris 10, loader 1.4.363 |
| OpenGL | 4.6 |
| OpenGL ES | 3.2 |
| EGL | 1.5 |
| Steam | Running |
| Proton | Experimental, GE-Proton11-1 and CachyOS compatibility tool present |
| MangoHud | 0.8.4 |
| Wine | Standalone commands not detected |
| 32-bit runtime | Installed; kernel supports IA32 execution |

No game compatibility or anti-cheat tests were performed during the audit.

## Native userspace

| Component | Version |
|---|---|
| glibc | 2.44 |
| Bash | 5.3.0 |
| BusyBox | 1.38.0 |
| curl | 8.24.0 |
| OpenSSL | 3.5.10 |
| GNU tar | 1.35 |
| gzip | 1.14 |
| xz | 5.8.5 |
| zstd | 1.6.0 |
| util-linux | 2.42 |
| btrfs-progs | 7.3 |
| kmod | 34.4 |
| libstdc++ | 6.0.36 (library filename version) |
| efibootmgr | 18 |
| pciutils | 3.15.0 |
| usbutils | 020 |
| iproute2 | 7.3.0 |
| chrony | 4.9 |
| Fastfetch | 2.73.0 |

The audit counted 599 regular ELF executables and 101 scripts in standard binary directories. The 700 entries include system utilities and scripts and do not represent distinct applications. BusyBox exposes 324 applet links. Its dpkg and rpm applets do not indicate functioning package databases.

The workspace contains maintenance scripts and build reports. The referenced manifests directory was absent at audit time.

## Boot and storage

Limine boots the system using UEFI. The NVMe drive has a 4 GiB FAT32 EFI partition mounted at §/boot§ and a 234.5 GiB Btrfs partition. Root and home are mounted as §@lfs§ and §@home§ with Zstd level 3.

The kernel command line specifies direct root boot without an initramfs argument. Workspace records describe a signed kernel artifact. The unprivileged audit could not inspect the current Limine configuration or boot files.

Snapper was not installed. Earlier workspace reports describe pre-migration snapshots and a backup on a separate ext4 volume. Snapshot existence and restoration were unverified. Additional NTFS and ext4 volumes are mounted, and the system uses a 24 GiB swap file.

## Security

Secure Boot was disabled in the live firmware variables. TPM 2.0 was detected. Enrolled keys alone do not establish Secure Boot enforcement.

The kernel config includes strict RWX protections, hardened usercopy, stack protection, seccomp, KASLR and SHA-512 module signing. Forced module signature enforcement was not configured. Live lockdown and LSM state could not be confirmed.

The audit observed no block-device encryption. An nftables configuration and Dinit unit exist, but active firewall rules were inaccessible without privileges.

## Performance observations

During an active desktop session, a one-second CPU sample recorded approximately 68% idle and 32% busy across 12 logical CPUs. Reported memory usage was 7.8 GiB with 14.0 GiB available. These observations describe one workload sample.

Boot timing and idle performance were not measured.

## Recovery and maintenance

Workspace reports include recovery instructions, kernel build records and maintenance scripts. Verify backups and boot entries before making changes. Keep an independently tested recovery copy of critical data.

The audit could not inspect Limine configuration or enumerate Btrfs snapshots without elevated permissions. Consult the local recovery report and verify the actual boot entries before relying on them.

## Audit limitations

The read-only, unprivileged audit could not verify firmware load logs, the exact motherboard model, boot timing, active firewall rules or snapshot listings. Some build details come from workspace records.

## Build specification

The following describes the repository's default build workflow. The skill currently uses the Linux From AI identity for new builds. The system snapshot above records the existing Linux From Scratch installation.

## What the setup targets

| Component | Choice |
|---|---|
| Kernel | Latest upstream Linux mainline (including RCs), customized from tinyconfig |
| Optional kernel tuning | Selective CachyOS-inspired performance features, verified against the detected CPU and latest mainline |
| Init | Dinit |
| Bootloader | Limine |
| Filesystem | Btrfs with Zstd compression and snapshots |
| Additional kernel filesystems | Built-in EROFS and loop devices, with supported EROFS options enabled |
| Userspace | BusyBox, GNU Bash, glibc |
| Downloads | cURL, TLS, CA certificates |
| Essential tools | tar, gzip, xz, zstd, btrfs-progs, kmod, minimal networking, Fastfetch |
| C++ runtime | libstdc++ and required runtime libraries |
| Disk and system operations | util-linux |
| EFI management | dosfstools, efibootmgr |
| Hardware detection | pciutils, usbutils |
| Network configuration | iproute2 |
| Accurate system time | chrony under Dinit |
| Drivers | Exact detected device IDs, required driver dependencies and matching firmware only |
| Software | Native ELF binaries; no traditional package manager |
| Deployment | Persistent SSD, no ISO |

The kernel follows the latest published upstream mainline tag at build time, including release candidates, not linux-next or the stable/LTS branches. Mainline candidates can regress; test them and retain a known-good recovery boot entry before deployment.

Hardware minimization is mandatory: enumerate the real PC, map each device ID to the selected kernel's drivers and Kconfig options, generate a driver/firmware allowlist, and audit the resulting kernel, module tree and firmware files against it. Do not copy a full distribution's modules or firmware bundle. Retain essential boot, security, recovery and required hotplug support; report uncertainty and validate before physical deployment.

## Reference PC

The supplied [reference PC profile](docs/reference-pc.md) covers the Ryzen 5 3600, RX 590, storage, networking and proposed kernel choices. The agent must verify the actual target before building. Other PCs require their own audit.

## Optional performance tuning

The kernel starts from tinyconfig and the actual PC's driver and firmware allowlist. Choose a minimal, balanced, gaming/low-latency, throughput, power-sensitive or custom configuration; leave unwanted tweaks out.

| Feature | Optional choices |
|---|---|
| CPU tuning | Supported x86-64-v2/v3/v4, AMD Zen or Intel-specific targets |
| Scheduling | Mainline EEVDF, compatible BORE, sched_ext (scx_lavd, scx_bpfland or another compatible scheduler) |
| Responsiveness | Supported timer frequencies including 1000 Hz, preemption and tickless policies |
| Compiler | GCC, Clang, ThinLTO/full LTO, PGO/AutoFDO/Propeller with valid profiles |
| Networking | CUBIC, BBR or verified BBRv3, optional FQ |
| Storage | none, mq-deadline, Kyber or BFQ per device |
| Extra subsystems | NTSYNC for compatible gaming runtimes, KVM if requested |
| Patches | Version-matched CachyOS, BORE, Clear Linux-derived or other explicitly requested patches |

The agent detects CPU support, verifies the exact mainline revision and normalized Kconfig, checks patch compatibility and resolves added dependencies. No blanket patchset or generic distribution config. Unsupported features require a reviewed alternative; no silent kernel downgrade. No security weakening or guaranteed performance claims. Profile-guided optimization without a compatible representative profile is deferred. The required Dinit, Btrfs, Limine and package-manager-free base remain unchanged.

### Preferred reference-PC performance preset

For Ryzen 5 3600 / RX 590 performance builds, prefer compatible BORE, sched_ext with BPF/JIT/BTF, optional Dinit-managed scx_lavd, AutoFDO/Propeller with valid profiles, NTSYNC, supported AMD P-State/CPPC, MGLRU, madvise transparent huge pages, tickless idle and automatic AMDGPU runtime power management. Offer ZRAM when memory pressure warrants it and verified BBRv3 when compatible. Retain native Zen 2 tuning, ThinLTO, latest mainline, Waydroid support and security protections. These are proposed build choices, not claims about the currently running kernel; unsupported features are deferred and recorded.

Additional selective CachyOS candidates for the reference PC: POC idle selection, wakeup affinity, preempt-IPI, applicable scheduler/MM changes, vmalloc, MGLRU/reclaim/compaction and shmem hugepage improvements; supported Zen 2 AMD P-State changes, applicable Polaris DRM fairness, and device-specific BFQ/mq-deadline or optional ADIOS. Only integrate reviewed, version-matched, hardware-relevant changes not already upstream; exclude unrelated hardware and experimental features. See SKILL.md for validation and deferral rules.

### Custom reference-PC kernel development

The performance roadmap additionally targets Zen 2 CCX/SMT-aware scheduling, adaptive migration and wakeups, Polaris DMA fences/interrupts/TTM, Btrfs latency, adaptive reclaim, CPU frequency response, boot initcalls, RTL8169 networking and workload-specific compiler profiles. These are custom patch development objectives, not implemented kernel changes. See SKILL.md for implementation, regression testing, native CachyOS comparison and promotion gates. Preserve Waydroid, security and recovery.

See the [kernel performance menu in the skill](SKILL.md#optional-cachyos-inspired-kernel-performance-menu) and the general [Linux From AI kernel tuning guide](https://github.com/deactivated0/linux-from-ai/blob/main/docs/kernel-tuning.md). Inspiration and version-specific references are listed in the skill.

The kernel baseline also includes built-in EROFS and loop device support. For Waydroid compatibility, retain required EROFS compression formats, loop devices, Android Binder IPC, BinderFS and memfd support. Disable unnecessary EROFS debugging and leave experimental features off unless required or explicitly approved. Resolve all symbols against the pinned kernel and validate actual Android image mounting and Waydroid startup.

The default build specification describes a console-only base. The audited installation above additionally includes the user's labwc and Weylume desktop and gaming components.

## Use the skill

Clone this repository on the intended build host, or open the [SKILL.md](SKILL.md) in your coding agent and ask:

> Use SKILL.md to audit my actual PC and build my Linux From AI setup. Begin with a read-only hardware audit, offer compatible optional kernel optimizations, prepare a reproducible plan and staged system, test in a disposable VM, and wait for my approval before physical deployment.

The agent must have access to the actual hardware inventory and a suitable Linux build environment; a cloud sandbox cannot detect your PC automatically.

## Safety and status

This is an **agent instruction skill**, not a finished installer, bootable image, or benchmarked distro. Physical installation can cause data loss if misconfigured. Preserve current partitions and boot entries, maintain backups and Secure Boot, and approve the target only after reviewing the plan. VM success does not verify all physical drivers.

This personal build is independent of the official Linux From Scratch project.

Linux is a registered trademark of Linus Torvalds.
