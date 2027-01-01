# Hardware compatibility

The initial target is Q44 V5.0_20200929, Allwinner H3, raw NAND and XR819. V1 is under development; no board is currently certified for installation.

## Status definitions

- Reported: community identification only.
- Investigating: evidence is being reviewed.
- Experimental: explicit test scope and limitations documented.
- Validated: required physical tests passed for a specific board revision and firmware version.

A matching SoC is not sufficient to establish compatibility.

## Evidence requested

Board revision and photographs, SoC, RAM, storage type and chip markings, Wi-Fi chipset, original firmware version, sanitized boot logs and peripheral inventory. Unknown values are acceptable. Remove serial numbers, MAC addresses, credentials and other personal information.

Do not flash firmware or modify storage to submit a report. Hardware inspection must be safe and non-destructive. Reports do not imply a commitment to support a device.

## Q44 — Stock firmware vs. H3 Revival V1

### V1 test results · 31 December 2026

The Q44 V5.0 displayed the H3 Revival title and color bars on a TV over HDMI. The operator confirmed that the image stayed visible. Linux 4.9.170 ran from RAM with USB power only. The test requested 720p at 60 Hz and made no NAND writes. The HDMI supply voltage and received timing were not measured.

On January 1, 2027, the operator confirmed that the Android 10 TV launcher was visible over HDMI on a physical Q44 V5.0 running from RAM. The screen was first observed after an unattended interval. Boot time, the effect of the cache change and remote control navigation remain unverified.

In QEMU with an emulated H3 and 1 GiB of RAM, Android completed boot and displayed the Leanback launcher. Opening Settings directly and pressing Home returned to the same launcher session. Down and OK alone did not open Settings.

Enabling kernel memory accounting for Android’s low-memory killer stopped the repeated launcher exits in follow-up tests. An earlier emulated run reported 276 MiB available. In a new QEMU test, the Android compositor used two 720p framebuffer pages. After correcting red and blue channel order, the launcher matched the reference frame pixel for pixel. The host verified the volumes with a development key. Service crashes and SELinux denials remain under investigation. The physical Q44 reached Android 10 second-stage init from RAM. HDMI markers confirmed verification of the three lab-signed volumes, read-only mounts, the root switch and SELinux policy loading. The custom Android boot animation was visible over HDMI on the physical Q44.

| Component | Stock firmware (UART evidence) | H3 Revival V1 |
| --- | --- | --- |
| Bootloader | U-Boot 2014.07 (2020 build) | U-Boot 2018.05 (target) |
| Linux | 4.4.55, SMP PREEMPT | 4.9.170 (physical RAM boot confirmed) |
| Android | Android 7.0 SDK indicated by driver path; exact version unverified | Android 10 TV launcher visible in QEMU and on the physical Q44 via HDMI. |
| CPU | 4 ARM Cortex-A7 cores initialized; 1008 MHz at bootloader | CPU0 confirmed; SMP pending |
| RAM | 1 GiB DDR3, 576 MHz | 1 GiB recognized; same hardware |
| Memory at kernel boot | 597.8 MiB available; 400 MiB CMA reserved | About 973.9 MiB in experimental initramfs; final Android configuration pending |
| Swap | 128 MiB zram | Configuration pending |
| NAND / NFTL | Raw NAND, 14 partitions; vendor NFTL; ECC and mapping recovery errors observed | New storage stack under validation; installation pending |
| Filesystems | ext4 (system, cache, data); VFAT (Reserve0) | Final layout pending |
| GPU / video | Mali Utgard driver, 576 MHz; Cedar VE driver | Acceleration pending validation |
| Wi-Fi | XR819 / XRadio XR_V02.15.41, SDIO 50 MHz; firmware startup observed | Compatibility pending |
| Ethernet | Sunxi GMAC, PHY ID 0x00441400; link not established in capture | Pending |
| USB | 4 EHCI and 4 OHCI controllers registered; USB gadget configured | Pending |
| HDMI | Display initialized; CEC disabled in driver | Launcher confirmed on TV. CEC pending. |
| Audio | ALSA codec, HDMI and SPDIF registered | Pending |
| IR / SD / RTC | IR NEC/RC5 handlers, SDC0 card detect, RTC registered | Pending |
| UART | ttyS0, 115200 8N1; ttyS1 registered | Worked in earlier tests. The HDMI test produced no serial log. |
| SELinux | Permissive observed despite enforcing boot argument | Enforcing in Q44 first-stage init and emulated Android. Policy validation ongoing. |
| Recovery | Vendor boot/recovery and USB burn mechanisms | FEL RAM boot confirmed; independent recovery agent target |
| Performance | Baseline not benchmarked | No comparative benchmarks yet |

Boot-time memory figures are not comparable Android runtime benchmarks: the experimental initramfs does not yet include the final multimedia reservations and services. Driver registration does not establish peripheral functionality. Stock Android version and exact NAND chip remain unconfirmed. V1 is not released.

