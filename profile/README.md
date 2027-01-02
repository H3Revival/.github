<div align="center">

<h1><img src="https://raw.githubusercontent.com/H3Revival/.github/main/profile/wordmark.png" width="234" alt="H3 Revival"></h1>

### Old hardware. New possibilities.

**An independent open-source initiative for Allwinner H3 devices.**

![Platform](https://img.shields.io/badge/Platform-Allwinner%20H3-334155)
![Release](https://img.shields.io/badge/V1-In%20development-d97706)
![Firmware](https://img.shields.io/badge/Firmware-Not%20released-lightgrey)

[English](https://h3revival.github.io/) · [Português](https://h3revival.github.io/pt-br/) · [Mission](#mission) · [Hardware](#hardware) · [Architecture](#architecture) · [Roadmap](#roadmap) · [Community](#community)

</div>

---

## Mission

H3 Revival aims to extend the useful life of Allwinner H3-based devices by replacing the limitations of legacy vendor firmware with reliable, efficient and maintainable embedded software.

Our priorities are hardware compatibility, performance, data integrity, recoverability and reproducible engineering. Modernization should never come at the expense of a working device.

## Hardware

| Component | Initial target |
| --- | --- |
| Board | Q44 V5.0_20200929 |
| SoC | Allwinner H3 |
| CPU architecture | ARM Cortex-A7 (32-bit) |
| RAM | 1 GiB DDR3 (576 MHz in stock firmware) |
| Storage | Raw NAND (ECC/NFTL observed; exact chip unconfirmed) |
| Original kernel | Linux 4.4.55 |
| Serial console | UART, 115200 8N1 |
| Wireless | XR819 |
| Support status | Experimental · Android 10 TV launcher visible over HDMI on a physical Q44 running from RAM |

The initial target is a single board. Support for other H3 devices will require separate validation; sharing a SoC does not guarantee firmware compatibility.

## Stock firmware vs. H3 Revival V1

### V1 test results · 31 December 2026

The Q44 V5.0 displayed the H3 Revival title and color bars on a TV over HDMI. The operator confirmed that the image stayed visible. Linux 4.9.170 ran from RAM with USB power only. The test requested 720p at 60 Hz and made no NAND writes. The HDMI supply voltage and received timing were not measured.

On January 2, 2027, the physical Q44 V5.0 displayed the Android 10 TV launcher over HDMI with all four cores online. SurfaceFlinger reported Mali-400 MP. Android signaled boot completion at 181.3 seconds of kernel uptime. Reserving contiguous memory early allowed all three 720p output buffers to be allocated. The remote moved focus in both directions, but successive frames during navigation were roughly 2.6 seconds apart. Colors were distorted. This experimental RAM boot did not test NAND installation or video decoding.

In QEMU with an emulated H3 and 1 GiB of RAM, Android completed boot and displayed the Leanback launcher. Opening Settings directly and pressing Home returned to the same launcher session. Down and OK alone did not open Settings.

Enabling kernel memory accounting for Android’s low-memory killer stopped the repeated launcher exits in follow-up tests. An earlier emulated run reported 276 MiB available. In a new QEMU test, the Android compositor used two 720p framebuffer pages. After correcting red and blue channel order, the launcher matched the reference frame pixel for pixel. The host verified the volumes with a development key. Service crashes and SELinux denials remain under investigation. The physical Q44 reached Android 10 second-stage init from RAM. HDMI markers confirmed verification of the three lab-signed volumes, read-only mounts, the root switch and SELinux policy loading. The custom Android boot animation was visible over HDMI on the physical Q44.

| Component | Stock firmware (UART evidence) | H3 Revival V1 |
| --- | --- | --- |
| Bootloader | U-Boot 2014.07 (2020 build) | U-Boot 2018.05 (target) |
| Linux | 4.4.55, SMP PREEMPT | 4.9.170 (physical RAM boot confirmed) |
| Android | Android 7.0 SDK indicated by driver path; exact version unverified | Android 10 TV launcher visible in QEMU and on the physical Q44 via HDMI. |
| CPU | 4 ARM Cortex-A7 cores initialized; 1008 MHz at bootloader | All four cores online in Android |
| RAM | 1 GiB DDR3, 576 MHz | 1 GiB recognized; same hardware |
| Memory at kernel boot | 597.8 MiB available; 400 MiB CMA reserved | About 973.9 MiB in experimental initramfs; final Android configuration pending |
| Swap | 128 MiB zram | Configuration pending |
| NAND / NFTL | Raw NAND, 14 partitions; vendor NFTL; ECC and mapping recovery errors observed | New storage stack under validation; installation pending |
| Filesystems | ext4 (system, cache, data); VFAT (Reserve0) | Final layout pending |
| GPU / video | Mali Utgard driver, 576 MHz; Cedar VE driver | Mali-400 MP in the launcher, color and performance issues open. Video decoding unverified. |
| Wi-Fi | XR819 / XRadio XR_V02.15.41, SDIO 50 MHz; firmware startup observed | Compatibility pending |
| Ethernet | Sunxi GMAC, PHY ID 0x00441400; link not established in capture | Pending |
| USB | 4 EHCI and 4 OHCI controllers registered; USB gadget configured | Pending |
| HDMI | Display initialized; CEC disabled in driver | Launcher confirmed on TV. CEC pending. |
| Audio | ALSA codec, HDMI and SPDIF registered | Pending |
| IR / SD / RTC | IR NEC/RC5 handlers, SDC0 card detect, RTC registered | Pending |
| UART | ttyS0, 115200 8N1; ttyS1 registered | RAM boot log captured. |
| SELinux | Permissive observed despite enforcing boot argument | Enforcing in Q44 first-stage init and emulated Android. Policy validation ongoing. |
| Recovery | Vendor boot/recovery and USB burn mechanisms | FEL RAM boot confirmed; independent recovery agent target |
| Performance | Baseline not benchmarked | No comparative benchmarks yet |

Boot-time memory figures are not comparable Android runtime benchmarks: the experimental initramfs does not yet include the final multimedia reservations and services. Driver registration does not establish peripheral functionality. Stock Android version and exact NAND chip remain unconfirmed. V1 is not released.

## Architecture

| Layer | Engineering focus |
| --- | --- |
| Bootloader | Hardware initialization, compatibility and modernization |
| Linux kernel | Device support, resource management and performance |
| NAND / NFTL | Data integrity, wear leveling, reliable storage and recovery |
| Android TV | Lightweight system software for constrained devices |
| Recovery agent | Independent diagnostics and recovery infrastructure |
| Development tools | Reproducible builds, automated tests, emulation and firmware management |

## Roadmap

| Version | Technical direction | Status |
| --- | --- | --- |
| **V1** | Compatibility and performance: U-Boot 2018.05, Linux 4.9.170, Android 10 TV | In development |
| **V2** | Modernize U-Boot while preserving the validated kernel and Android baseline | Planned |
| **V3** | Move to a maintained Linux kernel, retaining Android 10 TV where feasible | Planned |
| **V4** | Modernize Android TV, subject to hardware feasibility | Planned |

The long-term goal is a modern, maintainable software stack. Version targets may evolve as hardware constraints and validation results become clearer.

## Release readiness

V1 will establish the baseline for subsequent modernization. Before the first firmware release, the project aims to validate:

- Boot and recovery on the target board
- NAND reliability and data integrity
- Peripheral compatibility, including Wi-Fi, HDMI, USB and Ethernet
- System stability, resource usage and performance
- Reproducible build and installation procedures

> [!IMPORTANT]
> No firmware is currently available for installation. The initial source code, technical documentation and firmware release are planned for publication after V1 validation. Do not flash unverified images based solely on the board or SoC name.

## Community

H3 Revival welcomes interest from embedded Linux developers, firmware researchers and owners of aging Allwinner H3 devices.

- [Ask a question or share an idea](https://github.com/orgs/H3Revival/discussions) in English or Portuguese.
- [Document an H3 board](https://github.com/H3Revival/.github/issues/new?template=hardware_support.yml) with its exact revision and any known components. No flashing is needed.
- [Improve the website or translation](https://github.com/H3Revival/h3revival.github.io) or [read the contribution guide](https://github.com/H3Revival/.github/blob/main/CONTRIBUTING.md).
- [Report a security concern privately](https://github.com/H3Revival/.github/blob/main/SECURITY.md).

**Em português** — [Conheça o projeto](https://h3revival.github.io/pt-br/) e [participe das discussões](https://github.com/orgs/H3Revival/discussions). A V1 ainda está em desenvolvimento. Não há ROM disponível para instalação.

The project is independent and is not affiliated with Allwinner or Google. Upstream components remain subject to their respective licenses.

---

<div align="center">

**Revive. Rebuild. Reimagine.**

Built around hardware longevity, open collaboration and reproducible engineering.

</div>
