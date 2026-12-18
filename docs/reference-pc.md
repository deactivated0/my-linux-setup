# Reference PC profile

This profile records the user's read-only audit of the Artix build host. Use it for planning Linux From AI on this PC. Recheck the physical hardware and current kernel before every build. Other machines must use their own inventory. Values below are observations from the supplied audit, not test results for Linux From AI.

## Hardware and boot

| Component | Audit result |
|---|---|
| CPU | AMD Ryzen 5 3600, Zen 2 (Matisse), 6 cores / 12 threads, SMT |
| ISA | x86-64-v3 supported, v4 and AVX-512 unavailable; `znver2` accepted by the host compilers |
| Board | Gigabyte B450M DS3H, AMI F68a |
| Memory | 24 GiB reported online; DIMM details unverified |
| GPU | AMD Radeon RX 590 8 GB, PCI `1002:67df`, subsystem `1682:9587` |
| Storage | NVMe controller `126f:2263`, SATA AHCI `1022:43c8`; root on NVMe Btrfs |
| Ethernet | Realtek `10ec:8168`, currently out-of-tree `r8168` |
| Wi-Fi | USB Realtek `0bda:c811`, `rtw88_8821cu` |
| Bluetooth | USB `0a12:0001`, `btusb` |
| Audio | AMD HD audio `1022:1487`, Realtek ALC887-VD; GPU HDMI audio `1002:aaf0`; USB HyperX and FIFINE |
| Input | USB keyboard `258a:0016`, Logitech G502 `046d:c08b` |
| USB | xHCI controllers `1022:43d5` and `1022:149c` |
| Platform | TPM 2.0, UEFI 64-bit, Secure Boot enabled, AMD IOMMU and CCP |
| Current OS | Artix Linux, Dinit PID 1, Limine 12.11.3 |
| Current kernel | CachyOS 7.3.4-1, Clang ThinLTO; LTS package 6.18.60-2 installed, boot entry unverified |
| Filesystems | Btrfs root with Zstd level 3; existing EFI FAT partition; additional SATA NTFS and ext4 data volumes |
| Recovery | Snapper configured; snapshot listing and boot files were inaccessible to the audit |

## Proposed kernel and driver choices

Start from the pinned upstream mainline's tinyconfig and resolve its Kconfig dependencies. The following are candidates to verify against that revision. They are not a ready-to-boot .config.

| Area | Candidate configuration and validation |
|---|---|
| CPU | Prefer a supported Zen 2 kernel target if available, otherwise x86-64-v3. Verify userspace ISA separately. Include AMD microcode and verify early loading. |
| Root boot | Enable NVMe, PCI, Btrfs and its Zstd dependencies built in or in the minimal initramfs. Include EFI/FAT support and preserve the existing ESP. |
| SATA and USB | Retain AHCI, xHCI, USB HID, evdev and required hub support for attached disks, input and recovery. |
| GPU | Use `amdgpu` with Polaris 10 firmware. Resolve exact files from the selected kernel and firmware revision, including symlink targets. Verify display output on the physical PC. |
| Ethernet | Evaluate in-tree `r8169` for `10ec:8168` with matching Realtek firmware. Current `r8168` is DKMS. If needed, rebuild and sign it for the new kernel using an authorized trust chain. Verify link and DHCP before relying on it for recovery. |
| Wi-Fi | Resolve `rtw88_8821cu`, `rtw88_8821c`, USB transport, mac80211 and cfg80211. Check `rtw88/rtw8821c_fw.bin` against the selected source. |
| Bluetooth | Resolve `btusb` and Bluetooth core, and check the actual dongle's firmware requirements. |
| Audio | Resolve `snd_hda_intel`, Realtek codec support and `snd_usb_audio` for the attached devices. Verify HDMI and USB audio separately. |
| Platform | Retain AMD IOMMU, CCP, temperature sensing, CPU frequency/idle, ACPI, TPM and boot security support as required. |

Generate a machine-readable device, modalias, driver, Kconfig, dependency and firmware allowlist from the actual target and pinned kernel. Audit the resolved configuration, built-in drivers, installed modules and firmware. A firmware package being installed does not prove every file is required. Preserve boot, recovery, hotplug and suspend support.

## Optional tuning

| Feature | Audit evidence and proposed handling |
|---|---|
| Scheduling | EEVDF baseline. sched_ext is built in but disabled; BORE was not found. Verify patch compatibility before offering BORE or an scx scheduler. |
| Timer and preemption | Current config has HZ 1000 and dynamic preemption. Runtime preemption mode was unreadable. Evaluate these choices on the pinned kernel. |
| Compiler | GCC 16.2.1 and Clang/LLD 23.1.5 reported on host. Evaluate Clang ThinLTO with the selected kernel and toolchain. |
| Gaming | NTSYNC configured as a module on the host but not loaded. Offer it if supported and wanted. Keep graphics userspace and gaming packages separate from the console base. |
| Networking | CUBIC active; BBR and BBR3 modules reported present. Verify the implementation and availability on upstream before offering either. |
| Storage | NVMe uses mq-deadline; SATA disks use BFQ. Check available schedulers on the target before applying per-device settings. |
| Virtualization | KVM AMD loaded with nested virtualization enabled on host. Include KVM only if requested. |
| CPU policy | Host reports amd-pstate-epp with performance governor and boost enabled. Treat these as current settings, not mandatory defaults. |
| Profiling | Compiler profiling tools present. Defer PGO, AutoFDO and Propeller until a compatible representative profile exists. |

No performance gains have been measured for Linux From AI on this PC. Offer compatible choices and record what the user approves.

## Deployment and recovery

Preserve the existing Artix installation, Limine entries, Windows Boot Manager entry, data volumes and Secure Boot trust chain. The audit reports an EFI partition on NVMe and a Btrfs root subvolume. Do not select a destination from this profile or assume free space is safe to overwrite. Review current mounts, available space, backups and the proposed target before any physical writes.

The audit could not inspect /boot, the signing chain, initramfs contents, snapshot list or LTS boot entry. Verify these before deployment and prepare a tested recovery path covering boot artifacts and root. The current command line reportedly includes `audit=0` and `clearcpuid=umip`; do not carry these security-reducing options into the new configuration by default.

## Validation status

Only a read-only host audit has been supplied. Loaded firmware versions, early microcode loading, exact Btrfs feature flags and physical recovery remain unverified. Validate in a disposable VM with appropriate CPU support, then review native hardware tests and obtain approval before installation. Record results and unresolved issues.
