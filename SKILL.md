---
name: my-linux-setup
description: Build, audit, validate, or update a hardware-specific, disk-installed Linux From AI x86_64 system from scratch using a hardware-pruned mainline tinyconfig kernel with optional CachyOS-inspired performance tuning, Dinit, Limine, Btrfs, a minimal BusyBox/GNU userspace, and native binaries without a traditional package manager. Use for hardware audits, staged builds, VM testing, deployment plans, and safe upgrades of this setup.
---

# My Linux Setup

Build an independent, minimal Linux system from verified upstream sources. The installed identity is Linux From AI; the repository is my-linux-setup. Do not generate an ISO. Do not deploy to RAM or derive the target root filesystem from a full existing distribution. Use the host only as a build environment.

## Non-negotiable target

- x86_64, optimized for the detected CPU within the selected portability policy. Use a verified kernel-supported CPU/ISA target only; offer optional specialization and retain compatibility with required native binaries.
- Latest upstream Linux mainline release (including release candidates) verified at kernel.org at build time. Select the latest published mainline tag rather than linux-next, a stable/LTS branch, or an arbitrary moving development commit. Pin and verify the exact source tag and signature; record the kernel release and commit in the build manifest. Begin with `make tinyconfig` and explicitly enable necessary features. Do not assume tinyconfig is a usable boot or desktop configuration. Mainline release candidates can have regressions: require the VM and native pre-deployment checks described below, preserve the last known-good signed boot entry, and stop for review if a candidate fails. Do not silently switch to a stable kernel.

For every fresh build and explicit kernel upgrade, fetch https://www.kernel.org/releases.json anew over HTTPS and select the non-EOL `mainline` entry, including RCs. Do not reuse a previous manifest's version as the target or hardcode 7.4.0-rc7. Compare upstream versions with release-aware ordering (final follows its RCs); never downgrade the running kernel automatically. If the feed or source verification fails, stop rather than silently using stale sources. Derive the actual installed release from `make -s kernelrelease` with the existing `-lfs-x86_64` local version, and report the running release using `uname -r` after reboot. For upgrades, stage the new kernel and matching modules separately, preserve the old signed Limine entry, and require the existing validation and deployment approval before switching. No package manager or persistent update daemon is required.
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

For the user's reference PC, consult [the reference profile](docs/reference-pc.md) when available. Treat it as a dated planning aid and verify its observations against the actual target. If the skill was copied without the profile, obtain a fresh target audit. Never apply this profile to a different PC or treat proposed settings as validated. Use the profile's driver candidates and recovery notes to guide the audit, including the Realtek Ethernet driver choice and Secure Boot checks.

Collect available read-only evidence: `uname -a`, `lscpu`, `lspci -nnk`, `lsusb`, `lsmod`, `lsblk -f`, `findmnt`, `ip link`, `/sys` modaliases, current kernel config if available, firmware requirements, and firmware/boot mode. Identify CPU/microcode, GPU, chipset, storage/controller, filesystem, Ethernet/Wi-Fi, audio, HID, USB, TPM and boot requirements. Exclude serial numbers and credentials from shared reports.

Map every retained device to a Kconfig option and firmware, if needed. Use actual detection, not a fixed driver list. Loaded modules alone are insufficient: account for boot-critical drivers, hotplug, suspend/resume, recovery, and optional peripherals that are required but not active. Report unsupported or uncertain hardware. Ask only for blocking choices. Generate a component/version manifest, build plan, estimated sizes, and a rollback plan.

#### Hardware-driver and firmware allowlist (mandatory)

1. Enumerate the actual physical target's PCI/USB vendor, device and subsystem IDs, sysfs modaliases, bound drivers, platform devices and storage topology. Capture the current driver bindings and hardware capabilities; if building remotely, require a hardware inventory from the physical PC instead of auditing the remote host.
2. Match IDs against the selected mainline kernel's device ID tables, module aliases, Kconfig and Makefiles. Use the existing host driver and `modinfo` as evidence, but resolve names and options against the selected kernel version. Follow each required driver's transitive module, transport, bus, filesystem, firmware-loader and Kconfig dependencies; include necessary built-in features as well as loadable modules. Keep an explicit machine-readable allowlist with device ID, driver, Kconfig symbol, dependencies, firmware paths and justification for every retained hardware driver. Never use a broad distribution config or install all modules to simplify the audit.
3. Resolve firmware from verified upstream linux-firmware and CPU microcode sources for the exact detected devices. Cross-check kernel driver firmware declarations, device variants, firmware logs and known optional fallback paths; a driver's full firmware list can cover many models, so do not blindly include everything returned by `modinfo -F firmware`. Include required firmware files and symlink targets with license notices. If a required firmware variant cannot be verified, retain the smallest defensible compatible subset, flag it, and request targeted hardware validation rather than guessing or silently omitting it.
4. Start from tinyconfig, enable only the allowlist and its dependency closure plus explicitly justified base, boot, recovery and security features. Keep required root-device/Btrfs drivers built in or in the minimal initramfs. Exclude unrelated GPU vendors, unrelated network/storage/audio controllers, unused architectures and legacy peripheral drivers. Preserve USB/HID and hotplug classes needed for current peripherals or explicitly agreed recovery scenarios.
5. Audit the resolved Kconfig, installed module tree, built-in module metadata, firmware files and initramfs against the allowlist. Generate module dependencies for the target kernel; check that every detected required device has a matching driver and firmware, verify module signatures as appropriate, and report both retained and removed components with sizes. Any unexplained driver, missing required device, unresolved dependency, firmware error or broken boot path blocks physical deployment. Do not treat a VM's devices as the PC's hardware or a VM pass as proof of native driver compatibility.

#### Optional CachyOS-inspired kernel performance menu

Keep the hardware-specific tinyconfig baseline mandatory; performance tuning is independent and opt-in. After the actual CPU/device inventory, recommend a minimal, balanced, low-latency/gaming, throughput, power-sensitive or individually customized setup. Present the exact feature choices, dependencies, estimated size/build/power costs, portability and stability trade-offs before adding them. A preset is a recommendation, not permission to enable every feature. Unselected features remain at the minimal functional baseline. Do not add unnecessary drivers, firmware, services or gaming software simply to use a performance patch. Do not change the chosen latest mainline release silently.

| Option | Resolve against the actual target and pinned kernel |
| :--- | :--- |
| CPU architecture | Generic x86_64, x86-64-v2/v3/v4, znver2/znver3/znver4/znver5 or supported Intel-specific target, if available through the kernel's architecture configuration or compatible patch. |
| Fair scheduling | Native EEVDF on supported mainline kernels, optional BORE fair-scheduler patch, or another explicitly requested compatible patch. |
| sched_ext | CONFIG_SCHED_CLASS_EXT with required BPF/JIT/BTF configuration; optional compatible scx_lavd, scx_bpfland or another userspace scheduler. |
| Timer frequency | Available HZ choices, e.g. CONFIG_HZ_100, CONFIG_HZ_250, CONFIG_HZ_300 or CONFIG_HZ_1000; recommend based on workload. |
| Preemption and tickless idle | Supported default, voluntary/full/dynamic preemption, RT only if requested, and supported NO_HZ settings. |
| Compiler and link-time optimization | GCC or Clang, supported ThinLTO (e.g. CONFIG_LTO_CLANG_THIN), full LTO or LTO off. |
| Profile-guided optimization | Supported PGO, AutoFDO (e.g. CONFIG_AUTOFDO_CLANG), Propeller (e.g. CONFIG_PROPELLER_CLANG), compatible combination or off. |
| TCP congestion control | Upstream default, CUBIC, BBR (CONFIG_TCP_CONG_BBR), or a verified version-matched BBRv3 implementation; optional FQ qdisc (CONFIG_NET_SCH_FQ). |
| Storage I/O | Per-device none, mq-deadline, Kyber (CONFIG_MQ_IOSCHED_KYBER) or BFQ when supported. |
| Gaming and virtualization subsystems | CONFIG_NTSYNC for compatible Wine/Proton, KVM with the appropriate vendor driver, and vhost only if requested. |
| Performance patches | Selected, verified CachyOS, BORE, BBRv3, Clear Linux-derived improvements or user-requested changes compatible with the exact kernel revision. |

#### Preferred Zen 2 / Polaris gaming and low-latency preset

For the detected Ryzen 5 3600 and RX 590 reference PC, recommend this preset by default for performance-oriented builds, subject to the existing approval, compatibility and hardware-minimization gates:

- Retain latest verified upstream mainline (including RCs), supported Zen 2 native tuning, Clang ThinLTO, 1000 Hz, dynamic full preemption and tickless idle.
- Prefer version-matched BORE when available; enable sched_ext with required BPF, JIT and BTF dependencies. Offer scx_lavd as an optional Dinit-managed scheduler, with safe detachment and fallback to the native fair scheduler (BORE only if compatible and present). Never run competing schedulers simultaneously.
- Prefer AutoFDO and Propeller with compatible representative profiles; defer profile-guided optimization until valid profiles exist. Do not stack incompatible PGO modes.
- Enable NTSYNC for compatible Wine/Proton. Prefer AMD P-State and CPPC only if firmware and hardware support them; otherwise retain a functional CPU frequency driver.
- Enable MGLRU where supported, transparent huge pages with madvise policy, and tickless idle. Offer ZRAM only when justified by memory pressure; avoid unnecessary swap services or simultaneous redundant compression policies.
- Retain automatic AMDGPU runtime power management where supported; do not force unsupported Polaris power states. Prefer verified compatible BBRv3 only if available, otherwise retain upstream BBR; do not claim UDP gaming latency gains.
- Preserve Waydroid, EROFS, BinderFS, Btrfs, security mitigations, signing and recovery. Resolve all Kconfig dependencies and record actual runtime activation, size overhead and deferred features. Never downgrade mainline or apply incompatible patches to satisfy the preset.

#### Selective CachyOS patch allowlist for the reference PC

For the verified Ryzen 5 3600 / RX 590 reference hardware, evaluate only relevant, version-matched patches from CachyOS: POC idle CPU selection, wakeup CPU affinity, preempt-IPI/SMP latency improvements, applicable Cachy Sauce scheduler and memory changes, vmalloc improvements, MGLRU working-set/reclaim and compaction improvements, and shmem/tmpfs hugepage advice. Select AMD P-State changes only for capabilities actually exposed by this Zen 2 CPU and firmware. Consider DRM fairness changes only if the Polaris amdgpu driver actually uses the affected paths. Evaluate improved mq-deadline and BFQ for detected SATA devices; ADIOS is optional only if it improves the measured device workload, and retain none on NVMe unless testing supports a change.

Pin and review individual patches and dependencies, skip upstream duplicates, check scheduler interactions with BORE and sched_ext, compile and validate against the exact selected mainline tag. Do not import CONFIG_CACHY or a whole patch bundle blindly. Exclude unrelated NVIDIA, Intel hybrid, Zen 4 ISA, multi-CCD-only, handheld, laptop, ZFS and unsupported GPU/display features; omit experimental idle governors, VRAM controllers and unrelated server tweaks unless separately justified. Defer any patch with unverified hardware applicability, unavailable matching source, conflicts or regressions. Preserve all existing Waydroid, security, minimalism and recovery requirements.

#### Reference-PC custom kernel patch development (beyond CachyOS)

For the Ryzen 5 3600 (Zen 2, two CCX cache domains, six cores/twelve threads), RX 590 (Polaris), 24 GiB RAM, detected Btrfs/NVMe/SATA and RTL8169-compatible Ethernet, implement the following research backlog during a requested performance build. These are development objectives, not existing patches or guaranteed improvements. Verify topology and device IDs on the target. Inspect upstream and selected CachyOS changes first; do not duplicate existing mechanisms.

| Candidate | Implementation and acceptance focus |
|---|---|
| CCX-aware scheduling | Prefer shared-L3 locality for communicating tasks, balance across CCXs under saturation; prototype in sched_ext before changing fair scheduler internals. |
| SMT-aware scheduling | Prefer idle physical cores for latency-sensitive tasks when beneficial; retain SMT throughput and fairness. |
| Adaptive migration | Use measured locality, load and migration cost; avoid ping-pong, starvation and hard pinning. |
| Wakeup selection | Improve latency-sensitive wakeups without relying on process names or breaking affinity/cpuset constraints. |
| Polaris DMA fences | Profile waits and contention; optimize only verified hot paths while preserving ordering, lifetime and synchronization semantics. |
| AMDGPU interrupts | Investigate IRQ affinity and handler overhead; preserve interrupt delivery and recovery. |
| Polaris TTM | Profile VRAM/GTT eviction, placement and transfer stalls; preserve memory accounting and correctness. |
| Btrfs latency | Investigate allocation, writeback and transaction stalls; preserve crash consistency, checksums and fsync semantics. |
| Adaptive reclaim | Evaluate MGLRU and reclaim stalls under actual memory pressure; preserve OOM and cgroup behavior. |
| CPU frequency response | Evaluate supported Zen 2 frequency driver and boost response; preserve thermal, voltage and firmware limits. |
| Boot optimization | Profile initcalls and device probe dependencies; remove only demonstrably unnecessary work; preserve recovery and Waydroid. |
| RTL8169 networking | Profile IRQ/NAPI and queue overhead on the detected controller; preserve link stability and protocol correctness. |
| Workload-specific compiler profiles | Collect valid representative profiles with supported hardware/toolchain; use AutoFDO/Propeller only when verified. |

Create actual reviewable, individually revertible source patches against the pinned mainline revision, with rationale, provenance, dependencies, tests and baseline comparison. Prefer existing upstream fixes or runtime policies when they achieve the same result. Keep speculative changes in an experimental staging series; only promote changes after clean application, compilation, relevant regression tests and repeated native A/B comparison against the same-version CachyOS baseline with identical userspace, firmware, thermal conditions and workloads. Check frame times, tail latency, throughput, power, boot and kernel footprint; reject regressions or inconclusive gains rather than claiming superiority. Preserve scheduler fallback, GPU reset, filesystem integrity, networking, Waydroid, signing, security mitigations and known-good boot entry. Never deploy untested custom patches automatically. Record each candidate as proposed, implemented, validated, rejected or deferred, with actual patch paths and evidence. If the source or physical test environment is unavailable, report the blocker instead of fabricating patches or results.

**CPU:** Verify CPUID, required instruction subsets and extended CPU state where relevant on the physical target, including any CPUs on which the image must run. For example, select znver2 for an appropriate Zen 2 CPU if supported; never choose znver4 or v4 just because they are newer. For kernel builds use the pinned source's supported Kconfig/build mechanisms; do not inject arbitrary application CFLAGS, raw global -march flags, -march=native on a different build host, unsafe SIMD/FPU usage or -Ofast. Select a generic compatible target when evidence is incomplete or portability is required. CPU-targeted userspace binaries are a separate optional choice with their own ISA/ABI constraints.

**Scheduling:** Validate exact patch and Kconfig support, including whether BORE and sched_ext coexist on the selected release. A sched_ext-enabled kernel does not activate a scheduler on its own. Build/install only the chosen compatible scheduler and necessary runtime dependencies if approved; give it a Dinit service with safe startup, shutdown and native fair-scheduler fallback. Support hot-swapping by stopping/detaching the active scheduler before starting another if the selected implementations support it. Never run competing scheduler daemons simultaneously. Verify runtime BPF API compatibility and distinguish enabled capability from active policy. 1000 Hz and preemption can improve responsiveness in some workloads at the cost of overhead and energy; do not assume a guaranteed win or default to real-time.

**Network and storage:** Enabling upstream BBR alone does not prove BBRv3 support. Check the implementation and supporting qdiscs, then separately review runtime settings; TCP congestion control is not a universal UDP game-latency optimization. Select the I/O scheduler per detected device (NVMe may benefit from none rather than Kyber; rotational media and workloads vary). After boot, inspect available scheduler names and apply approved persistent device rules or a Dinit-managed setting. Do not force unsupported schedulers or indiscriminately change DNS and mirrors.

**Compiler and profiles:** Check architecture, compiler, linker, objtool, build memory, external module compatibility and signing before enabling LTO. Profile-guided optimization requires a trustworthy representative profile compatible with the source, CPU and toolchain. Record its workload, method, version and SHA-256. If no valid profile exists, defer PGO/AutoFDO/Propeller optimization until approved representative profiling of the installed system; a profiling-capable unprofiled kernel is not a profile-optimized kernel. VM measurements do not establish physical workload performance.

**Gaming and system tuning:** Proton-CachyOS, Vulkan/Mesa, Steam and native Wayland, NVIDIA HDR, FSR/DLSS, graphics overlays, GPU VRAM priority, power policies and optimized userspace tools are separate optional software/runtime choices, not kernel compilation switches. Check the actual GPU, application, drivers, runtime/ISA, licenses and compatibility if the user requests them. Do not install a desktop, GPU userspace, gaming stack or background agent in the minimal console base for these purposes. Include NTSYNC only if supported by the pinned kernel and desired runtime, with safe device permissions; KVM only if needed and supported.

**Patch provenance and application:** Consult the selected [upstream Linux release](https://kernel.org/), [CachyOS kernel recipes](https://github.com/CachyOS/linux-cachyos), [versioned patches](https://github.com/CachyOS/kernel-patches) and [CachyOS Linux source branches](https://github.com/CachyOS/linux) where relevant. Use only exact compatible base revisions, pinned commits, verified inputs and reviewed license/provenance. Evaluate each patch and prerequisite, check clean application and conflicts, and avoid duplicates of functionality already merged upstream. Never copy a full distro config, pull an unpinned patch branch, or apply a patch intended for an incompatible release. If the latest mainline tag lacks a requested patch or symbol, explain the blocker and ask whether to keep upstream mainline without it or explicitly approve a different compatible kernel. Do not silently downgrade or substitute a patched release.

**Resolve and record:** Build the baseline from tinyconfig and the hardware allowlist; apply only approved compatible features and their transitive Kconfig dependencies, then normalize with olddefconfig. Verify the actual resolved symbols, compiler flags, .config diff and SHA-256, ordered patch source revisions/hashes, toolchain, profile-input hashes, userspace runtime dependencies and planned runtime policy. Re-audit drivers, installed modules, firmware, initramfs, boot, security, recovery and native application compatibility after tuning changes. Track requested/approved/resolved/deferred/rejected choices with reasons in the manifest. Preserve Secure Boot, kernel mitigations, TPM, signing and the last known-good boot entry. Stop for unresolved critical dependencies or unsupported combinations. Do not fabricate performance claims.

Primary references: [CachyOS kernel overview](https://wiki.cachyos.org/features/kernel/), [sched_ext](https://docs.kernel.org/scheduler/sched-ext.html), [AutoFDO](https://docs.kernel.org/dev-tools/autofdo.html), [Propeller](https://docs.kernel.org/dev-tools/propeller.html), [block I/O scheduler selection](https://docs.kernel.org/block/switching-sched.html). Inspiration: [video](https://www.youtube.com/watch?v=0hMot4ZoEOQ). All examples require validation against the actual source and hardware, not blind copying.

### 2. Build and stage

Compile on the host or in an isolated build environment. Pin versions, source URLs, checksums, configure/build flags, and licenses in a reproducible manifest. Use staged installation and strip debug symbols only where safe. Do not remove required symlinks, license files, runtime libraries, locales needed by applications, or ABI features. Prefer size optimization where it does not harm required capabilities.

From tinyconfig, enable x86_64, ELF execution, process and memory management, console/TTY, devtmpfs, procfs, sysfs, tmpfs, Btrfs, required compression and storage drivers, networking (including Unix sockets, IPv4, IPv6 if needed), PCI/USB, ACPI, CPU frequency/thermal and security features, modules and firmware loading where required, IPC, PTYs, futexes, epoll, inotify, and compatibility/security features needed by native AI terminal binaries. Keep the relevant namespace, cgroup, seccomp, user ID and random number support. Enable appropriate EFI, TPM, microcode and signed-module support without bypassing the existing trust chain. Select built-in root/storage drivers or use a verified minimal initramfs. Review kernel dependency resolution with olddefconfig; compare the resolved config and the audit, not just requested settings. Apply the reviewed optional performance choices only after verifying compatibility and repeat the hardware-driver allowlist audit. Do not restore unrelated drivers to enable an optional feature.

### EROFS and loop devices

Include the following built-in kernel settings in the baseline, alongside the existing Btrfs root support:

```text
CONFIG_EROFS_FS=y
CONFIG_EROFS_FS_XATTR=y
CONFIG_EROFS_FS_POSIX_ACL=y
CONFIG_EROFS_FS_SECURITY=y
CONFIG_EROFS_FS_ZIP=y
CONFIG_BLK_DEV_LOOP=y
```

Retain EROFS and loop devices for Waydroid. Enable supported EROFS compression formats required by the actual Android system/vendor images (including LZ4, LZMA, DEFLATE or Zstd where required). Disable EROFS debugging and leave experimental features off unless required by the images or explicitly approved. Keep integer settings at their Kconfig defaults unless justified. Resolve symbols and dependencies against the pinned kernel; do not treat a wildcard as a literal Kconfig symbol.

For Waydroid compatibility, retain `CONFIG_ANDROID_BINDER_IPC=y`, `CONFIG_ANDROID_BINDERFS=y` and `CONFIG_MEMFD_CREATE=y` where supported, plus required namespaces, cgroups, networking and device access. Verify resolved configuration, BinderFS mounting, loop-backed EROFS image mounting and Waydroid startup on the target. Do not weaken security or install Waydroid itself without approval.

After `make olddefconfig`, verify the resolved built-in settings and supported Boolean options against the pinned source. Record any unavailable symbols or unmet dependencies and their reasons. Preserve Btrfs as the root filesystem. These settings add filesystem and loop capabilities without requiring an EROFS root image.

For AMD hardware, enable the appropriate detected CPU and GPU drivers; include only matching microcode and firmware. Do not bundle Mesa, Vulkan or desktop libraries in the console-only base; document how to add them later for gaming. Preserve 32-bit execution support when required by planned gaming use; install 32-bit userspace libraries only as a separate approved addition. Do not claim compatibility with particular games or anti-cheat without testing.

Create the real root directory tree, dynamic loader and dependent libraries, users/groups, non-root login, permissions, secure RNG, early mounts, device management, network/DNS, CA trust, persistent logging as needed, and Dinit service definitions. Verify ELF interpreter and library closure against the staged root, not host libraries. Make no claims of a bootable system until verified.

Produce a separate snapshot/rollback scheme covering the root and coordinated boot artifacts. Build and verify signed kernel/boot files for Secure Boot where applicable; if keys or authorization are unavailable, stop before physical deployment and explain.

### 3. Validate without touching the host

Boot the staged filesystem in a disposable QEMU/KVM virtual disk (no ISO required). Include VM-specific drivers only in a separate test kernel configuration, or explicitly track them if needed for recovery. Verify Dinit PID 1, login, filesystem persistence, reboot/shutdown, network/DNS, iproute2, chrony synchronization, HTTPS, archive extraction, native ELF binaries, libstdc++ linkage, PCI/USB detection, read-only EFI inspection and disk utility smoke tests, correct os-release/Fastfetch identity, snapshot and rollback. Test a failed update and recovery. Validate the hardware-specific kernel separately against the audit; a VM pass is not proof of physical GPU or network support. For a CPU-specialized kernel, ensure the test CPU exposes the required ISA or clearly test a separate generic configuration. Exercise chosen kernel features and runtime settings where safe and applicable; distinguish VM results from physical performance and record untested options. Preserve a known-good boot entry when updating the tuned kernel.

Measure actual apparent and allocated disk size (including kernel, firmware, initramfs, and filesystem overhead separately), idle RAM, CPU, and boot time. Report test methodology and repeatability. Treat size and performance targets as goals, not facts. Preserve the kernel configuration, build manifest, logs, checksums and test results.

### 4. Deploy only after approval

Show the reviewed plan and wait for explicit approval for the physical target before writing to it or changing boot entries. Confirm the existing system remains bootable and backups are verified. Configure Limine with a distinct new entry and preserve the recovery entry. Verify boot, storage, network and detected hardware on the physical PC. If any critical requirement fails, use the recovery path and report the result rather than weakening protections.

### 5. Native software and updates

After boot, allow the user to install a preferred AI terminal using signed/verified native releases from its official source. Do not assume arbitrary Linux binaries are self-contained: inspect architecture, ABI, ELF loader, shared libraries and required syscalls; check licenses and resolve dependencies explicitly.

For optional software, keep a lightweight manifest of artifact versions, hashes, paths, owners and dependencies. Stage and validate changes before promotion. Keep third-party programs isolated when possible; avoid overwriting core system files. Snapshot before approved updates, coordinate boot artifacts with root snapshots, and provide a tested rollback. Require user authorization for privileged changes and review newly downloaded code. Keep the base free of a traditional package manager, not free of accountability.

## Deliverables

Return a concise report with hardware inventory, retained drivers and firmware, exact component versions, build commands and artifacts, kernel configuration, requested and resolved optimization choices, patch/toolchain/profile records, dependency manifest, measured resource use, VM results, native test status, unresolved blockers, and any approvals required. Distinguish proposed, built, tested and deployed states. Never invent measurements or assume deployment succeeded.
