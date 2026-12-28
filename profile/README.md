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
| Storage | Raw NAND |
| Wireless | XR819 |
| Support status | Experimental; first physical Linux boot confirmed |

The initial target is a single board. Support for other H3 devices will require separate validation; sharing a SoC does not guarantee firmware compatibility.

## Development milestone — 27 December 2026

The Q44 original firmware boot was captured over UART, reaching Linux 4.4.55 and Android. The project subsequently booted Linux 4.9.170 from RAM on the physical board via FEL, reaching its own initramfs and PID 1 with SELinux enforcing. DDR initialization, 1 GiB RAM, CPU0, serial console, timer and interrupt controller were confirmed in this test.

Android 10 TV has run in emulation, but its physical boot remains unconfirmed. NAND installation, multicore operation and peripheral compatibility remain pending. This is an experimental milestone, not a firmware release or board certification.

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
