---
name: my-linux-setup
description: Build, audit, validate, or update a hardware-specific, disk-installed Linux From AI x86_64 system from scratch using a customized tinyconfig kernel, Dinit, Limine, Btrfs, a minimal BusyBox/GNU userspace, and native binaries without a traditional package manager. Use for hardware audits, staged builds, VM testing, deployment plans, and safe upgrades of this setup.
---

# My Linux Setup

Build an independent, minimal Linux system from verified upstream sources. The installed identity is Linux From AI; the repository is my-linux-setup. Do not generate an ISO. Do not deploy to RAM or derive the target root filesystem from a full existing distribution. Use the host only as a build environment.

## Non-negotiable target

- x86_64, optimized for the detected CPU; use x86-64-v3 or a vendor-specific target only after verifying CPU support. Retain compatibility with required native binaries.
- Latest upstream Linux mainline release (including release candidates) verified at kernel.org at build time. Select the latest published mainline tag rather than linux-next, a stable/LTS branch, or an arbitrary moving development commit. Pin and verify the exact source tag and signature; record the kernel release and commit in the build manifest. Begin with `make tinyconfig` and explicitly enable necessary features. Do not assume tinyconfig is a usable boot or desktop configuration. Mainline release candidates can have regressions: require the VM and native pre-deployment checks described below, preserve the last known-good signed boot entry, and stop for review if a candidate fails. Do not silently switch to a stable kernel.
- Dinit as PID 1 with dinitctl, console login, safe service supervision, shutdown and reboot.
- Limine on a persistent SSD with a Btrfs root and Zstd compression. Keep the EFI System Partition in its required FAT format.
- GNU glibc and Bash, BusyBox utilities, cURL with TLS and trusted CA certificates, archive/decompression tools (tar, gzip, xz, zstd), btrfs-progs, kmod, and a minimal DHCP/DNS networking setup. Include required library dependencies and a working device manager (prefer BusyBox mdev if it meets the detected requirements).
- Install the following required minimal runtime utilities in the final root filesystem, not just on the build host. Build or select only required runtime components and dependencies, with no development toolchain or systemd dependency:
  - libstdc++ (and libgcc_s or other required GCC runtime library components) for Dinit and native C++ application compatibility; do not install a compiler.
  - util-linux for disk and system operations (including suitable mount, lsblk, blkid, findmnt, flock and other essential commands). Resolve overlaps with BusyBox explicitly; retain GNU/standard utility functionality needed by the selected tools.
  - dosfstools for FAT/EFI filesystem inspection and maintenance; do not format storage without explicit target approval.
  - efibootmgr for UEFI boot entry inspection and management; do not create, delete, reorder or alter firmware boot entries without explicit approval.
  - pciutils and usbutils for PCI and USB hardware detection.
  - iproute2 for full network configuration, diagnostics and routing, in addition to the minimal DHCP/DNS setup.
  - chrony (chronyd and chronyc) for accurate system time. Configure a dedicated Dinit service, synchronize after network availability using configured NTP sources, and preserve a working RTC/timekeeping configuration. Use least privilege supported by the build; no unnecessary ancillary services.
- Include Fastfetch and create /etc/os-release with NAME="Linux From AI", PRETTY_NAME="Linux From AI", ID=lfa. Let Fastfetch append the actual architecture, rather than hardcoding it in the OS name.
- No package manager, compiler, graphical desktop, AI agent, browser, GTK, Qt, systemd, or unnecessary drivers, daemons, and firmware in the base target. Host tools may be used to build it. Add optional features only when requested.

## Safety and execution boundaries

Start read-only. Identify whether execution is on the user's actual PC, a build host, or a VM. Never infer hardware from a cloud runner. Do not run provisioning commands against the host root or select production disks automatically. Keep staged output under a dedicated build directory or disposable target image and use a clearly named TARGET_ROOT.

Present the detected destination (including device identity, current mounts, layout, free space, and whether content exists), exact proposed destructive operations, backup and recovery method before requesting explicit approval for any physical installation, partition changes, formatting, EFI entry changes, or reboot. Never overwrite or remove the existing Artix installation or boot entries. Prefer an approved separate disk, partition or isolated Btrfs subvolume where supported. Stop if the target is ambiguous. Preserve Secure Boot, TPM, encryption, existing signing keys, firmware settings and host bootability; do not disable security features to make the build work. A Btrfs snapshot is not a backup.

Use only verified upstream releases; check cryptographic signatures and trusted checksums. Do not pipe remote scripts directly into a privileged shell, blindly run AI-generated root commands, store credentials in build logs, or install untrusted binary blobs.

## Workflow

### 1. Hardware audit and plan

Collect available read-only evidence: `uname -a`, `lscpu`, `lspci -nnk`, `lsusb`, `lsmod`, `lsblk -f`, `findmnt`, `ip link`, `/sys` modaliases, current kernel config if available, firmware requirements, and firmware/boot mode. Identify CPU/microcode, GPU, chipset, storage/controller, filesystem, Ethernet/Wi-Fi, audio, HID, USB, TPM and boot requirements. Exclude serial numbers and credentials from shared reports.

Map every retained device to a Kconfig option and firmware, if needed. Use actual detection, not a fixed driver list. Loaded modules alone are insufficient: account for boot-critical drivers, hotplug, suspend/resume, recovery, and optional peripherals that are required but not active. Report unsupported or uncertain hardware. Ask only for blocking choices. Generate a component/version manifest, build plan, estimated sizes, and a rollback plan.

#### Hardware-driver and firmware allowlist (mandatory)

1. Enumerate the actual physical target's PCI/USB vendor, device and subsystem IDs, sysfs modaliases, bound drivers, platform devices and storage topology. Capture the current driver bindings and hardware capabilities; if building remotely, require a hardware inventory from the physical PC instead of auditing the remote host.
2. Match IDs against the selected mainline kernel's device ID tables, module aliases, Kconfig and Makefiles. Use the existing host driver and `modinfo` as evidence, but resolve names and options against the selected kernel version. Follow each required driver's transitive module, transport, bus, filesystem, firmware-loader and Kconfig dependencies; include necessary built-in features as well as loadable modules. Keep an explicit machine-readable allowlist with device ID, driver, Kconfig symbol, dependencies, firmware paths and justification for every retained hardware driver. Never use a broad distribution config or install all modules to simplify the audit.
3. Resolve firmware from verified upstream linux-firmware and CPU microcode sources for the exact detected devices. Cross-check kernel driver firmware declarations, device variants, firmware logs and known optional fallback paths; a driver's full firmware list can cover many models, so do not blindly include everything returned by `modinfo -F firmware`. Include required firmware files and symlink targets with license notices. If a required firmware variant cannot be verified, retain the smallest defensible compatible subset, flag it, and request targeted hardware validation rather than guessing or silently omitting it.
4. Start from tinyconfig, enable only the allowlist and its dependency closure plus explicitly justified base, boot, recovery and security features. Keep required root-device/Btrfs drivers built in or in the minimal initramfs. Exclude unrelated GPU vendors, unrelated network/storage/audio controllers, unused architectures and legacy peripheral drivers. Preserve USB/HID and hotplug classes needed for current peripherals or explicitly agreed recovery scenarios.
5. Audit the resolved Kconfig, installed module tree, built-in module metadata, firmware files and initramfs against the allowlist. Generate module dependencies for the target kernel; check that every detected required device has a matching driver and firmware, verify module signatures as appropriate, and report both retained and removed components with sizes. Any unexplained driver, missing required device, unresolved dependency, firmware error or broken boot path blocks physical deployment. Do not treat a VM's devices as the PC's hardware or a VM pass as proof of native driver compatibility.

#### Reference profile for my PC (confirm against live hardware)

The expected PC is an AMD Ryzen 5 3600 (Zen 2), Radeon RX 590, and Gigabyte B450M DS3H. Use this profile as an explicit required-support checklist, not as a substitute for hardware detection. Resolve the actual PCI/USB IDs, existing bindings, storage layout, firmware and kernel Kconfig before selecting a driver. If detected hardware differs, report the discrepancy and adapt the allowlist rather than installing incompatible extras.

| Component | Required support on the confirmed hardware |
|---|---|
| CPU | Matching AMD CPU microcode, early microcode loading where applicable, Zen 2 compiler tuning verified against CPU capabilities, AMD power management |
| GPU | AMDGPU kernel driver and only the required Polaris firmware for the RX 590, including compatible dependencies |
| Chipset | AMD B450 platform support, PCI/PCIe, ACPI, and AMD IOMMU |
| Ethernet | Detected Realtek controller; use r8169 if its device ID and actual driver support confirm it, with only required firmware |
| Audio | Realtek HDA codec, snd_hda_intel (also used on AMD hardware), required codec and detected HDMI/DisplayPort audio support |
| Storage | AHCI/SATA or NVMe as detected, retaining both only if required for installed or explicitly agreed recovery devices; boot-critical drivers available before root mount |
| USB | xHCI host controller, USB HID, keyboard/mouse, and dependencies needed by detected peripherals |
| Temperature sensors | k10temp for the supported AMD CPU, hwmon and required sensor dependencies |
| Security | TPM 2.0 access, appropriate EFI/Secure Boot support and verified boot artifact signatures; preserve the existing trust chain |

Validate CPU microcode, GPU initialization, PCIe/IOMMU, actual network connection, audio enumeration, persistent storage, USB input, sensor readings, TPM detection and Secure Boot state on physical hardware after approved deployment. Do not claim that kernel support alone provides a complete graphical desktop, working userspace audio or a fully signed boot chain. Keep graphical and gaming userspace optional, as defined above.

### 2. Build and stage

Compile on the host or in an isolated build environment. Pin versions, source URLs, checksums, configure/build flags, and licenses in a reproducible manifest. Use staged installation and strip debug symbols only where safe. Do not remove required symlinks, license files, runtime libraries, locales needed by applications, or ABI features. Prefer size optimization where it does not harm required capabilities.

From tinyconfig, enable x86_64, ELF execution, process and memory management, console/TTY, devtmpfs, procfs, sysfs, tmpfs, Btrfs, required compression and storage drivers, networking (including Unix sockets, IPv4, IPv6 if needed), PCI/USB, ACPI, CPU frequency/thermal and security features, modules and firmware loading where required, IPC, PTYs, futexes, epoll, inotify, and compatibility/security features needed by native AI terminal binaries. Keep the relevant namespace, cgroup, seccomp, user ID and random number support. Enable appropriate EFI, TPM, microcode and signed-module support without bypassing the existing trust chain. Select built-in root/storage drivers or use a verified minimal initramfs. Review kernel dependency resolution with olddefconfig; compare the resolved config and the audit, not just requested settings.

For AMD hardware, enable the appropriate detected CPU and GPU drivers; include only matching microcode and firmware. Do not bundle Mesa, Vulkan or desktop libraries in the console-only base; document how to add them later for gaming. Preserve 32-bit execution support when required by planned gaming use; install 32-bit userspace libraries only as a separate approved addition. Do not claim compatibility with particular games or anti-cheat without testing.

Create the real root directory tree, dynamic loader and dependent libraries, users/groups, non-root login, permissions, secure RNG, early mounts, device management, network/DNS, CA trust, persistent logging as needed, and Dinit service definitions. Verify ELF interpreter and library closure against the staged root, not host libraries. Make no claims of a bootable system until verified.

Produce a separate snapshot/rollback scheme covering the root and coordinated boot artifacts. Build and verify signed kernel/boot files for Secure Boot where applicable; if keys or authorization are unavailable, stop before physical deployment and explain.

### 3. Validate without touching the host

Boot the staged filesystem in a disposable QEMU/KVM virtual disk (no ISO required). Include VM-specific drivers only in a separate test kernel configuration, or explicitly track them if needed for recovery. Verify Dinit PID 1, login, filesystem persistence, reboot/shutdown, network/DNS, iproute2, chrony synchronization, HTTPS, archive extraction, native ELF binaries, libstdc++ linkage, PCI/USB detection, read-only EFI inspection and disk utility smoke tests, correct os-release/Fastfetch identity, snapshot and rollback. Test a failed update and recovery. Validate the hardware-specific kernel separately against the audit; a VM pass is not proof of physical GPU or network support.

Measure actual apparent and allocated disk size (including kernel, firmware, initramfs, and filesystem overhead separately), idle RAM, CPU, and boot time. Report test methodology and repeatability. Treat size and performance targets as goals, not facts. Preserve the kernel configuration, build manifest, logs, checksums and test results.

### 4. Deploy only after approval

Show the reviewed plan and wait for explicit approval for the physical target before writing to it or changing boot entries. Confirm the existing system remains bootable and backups are verified. Configure Limine with a distinct new entry and preserve the recovery entry. Verify boot, storage, network and detected hardware on the physical PC. If any critical requirement fails, use the recovery path and report the result rather than weakening protections.

### 5. Native software and updates

After boot, allow the user to install a preferred AI terminal using signed/verified native releases from its official source. Do not assume arbitrary Linux binaries are self-contained: inspect architecture, ABI, ELF loader, shared libraries and required syscalls; check licenses and resolve dependencies explicitly.

For optional software, keep a lightweight manifest of artifact versions, hashes, paths, owners and dependencies. Stage and validate changes before promotion. Keep third-party programs isolated when possible; avoid overwriting core system files. Snapshot before approved updates, coordinate boot artifacts with root snapshots, and provide a tested rollback. Require user authorization for privileged changes and review newly downloaded code. Keep the base free of a traditional package manager, not free of accountability.

## Deliverables

Return a concise report with hardware inventory, retained drivers and firmware, exact component versions, build commands and artifacts, kernel configuration, dependency manifest, measured resource use, VM results, native test status, unresolved blockers, and any approvals required. Distinguish proposed, built, tested and deployed states. Never invent measurements or assume deployment succeeded.
