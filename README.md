# my-linux-setup

A prompt skill for creating a personalized, minimal **Linux From AI x86_64** system from scratch. It audits the actual PC, builds a hardware-specific kernel and userspace, and installs to persistent storage only after an explicit deployment review.

## What the setup targets

| Component | Choice |
|---|---|
| Kernel | Latest upstream Linux mainline (including RCs), customized from tinyconfig |
| Optional kernel tuning | Selective CachyOS-inspired performance features, verified against the detected CPU and latest mainline |
| Init | Dinit |
| Bootloader | Limine |
| Filesystem | Btrfs with Zstd compression and snapshots |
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

See the [kernel performance menu in the skill](SKILL.md#optional-cachyos-inspired-kernel-performance-menu) and the general [Linux From AI kernel tuning guide](https://github.com/deactivated0/linux-from-ai/blob/main/docs/kernel-tuning.md). Inspiration and version-specific references are listed in the skill.

The base is deliberately console-only. Desktop software, gaming libraries, compilers and AI agents are not preinstalled. Install them separately as needed.

## Use the skill

Clone this repository on the intended build host, or open the [SKILL.md](SKILL.md) in your coding agent and ask:

> Use SKILL.md to audit my actual PC and build my Linux From AI setup. Begin with a read-only hardware audit, offer compatible optional kernel optimizations, prepare a reproducible plan and staged system, test in a disposable VM, and wait for my approval before physical deployment.

The agent must have access to the actual hardware inventory and a suitable Linux build environment; a cloud sandbox cannot detect your PC automatically.

## Safety and status

This is an **agent instruction skill**, not a finished installer, bootable image, or benchmarked distro. Physical installation can cause data loss if misconfigured. Preserve current partitions and boot entries, maintain backups and Secure Boot, and approve the target only after reviewing the plan. VM success does not verify all physical drivers.

This personal build is independent of the official Linux From Scratch project.

Linux is a registered trademark of Linus Torvalds.
