# my-linux-setup

A prompt skill for creating a personalized, minimal **Linux From AI x86_64** system from scratch. It audits the actual PC, builds a hardware-specific kernel and userspace, and installs to persistent storage only after an explicit deployment review.

## What the setup targets

| Component | Choice |
|---|---|
| Kernel | Latest upstream Linux mainline (including RCs), customized from tinyconfig |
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

The base is deliberately console-only. Desktop software, gaming libraries, compilers and AI agents are not preinstalled. Install them separately as needed.

## My PC hardware profile

Confirm the expected Ryzen 5 3600, Radeon RX 590 and Gigabyte B450M DS3H against actual hardware IDs before selecting drivers:

| Component | Required support |
|---|---|
| CPU | AMD microcode, Zen 2 optimizations |
| GPU | AMDGPU, matching Polaris firmware |
| Chipset | AMD B450, PCIe, ACPI, AMD IOMMU |
| Ethernet | Realtek; r8169 if confirmed by device ID |
| Audio | Realtek HDA, snd_hda_intel and required codecs |
| Storage | AHCI or NVMe as detected |
| USB | xHCI, HID |
| Temperature sensors | k10temp, hwmon |
| Security | TPM 2.0, Secure Boot and existing trusted signing chain |

The profile is a hardware verification checklist, not a hardcoded driver bundle. Include only matched hardware drivers and necessary dependencies; adapt to actual detected devices and test physical hardware after approved deployment.

## Use the skill

Clone this repository on the intended build host, or open the [SKILL.md](SKILL.md) in your coding agent and ask:

> Use SKILL.md to audit my actual PC and build my Linux From AI setup. Begin with a read-only hardware audit, prepare a reproducible plan and staged system, test in a disposable VM, and wait for my approval before physical deployment.

The agent must have access to the actual hardware inventory and a suitable Linux build environment; a cloud sandbox cannot detect your PC automatically.

## Safety and status

This is an **agent instruction skill**, not a finished installer, bootable image, or benchmarked distro. Physical installation can cause data loss if misconfigured. Preserve current partitions and boot entries, maintain backups and Secure Boot, and approve the target only after reviewing the plan. VM success does not verify all physical drivers.

This personal build is independent of the official Linux From Scratch project.

Linux is a registered trademark of Linus Torvalds.
