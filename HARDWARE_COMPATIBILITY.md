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

## Q44 experimental physical baseline — 2026-12-27

| Component | Observation |
| --- | --- |
| UART | Original boot captured at 115200 8N1; serial console also observed with experimental Linux |
| Original firmware | Linux 4.4.55 and Android boot observed; HDMI output confirmed on original firmware |
| RAM | 1 GiB recognized; approximately 973.9 MiB available in experimental Linux |
| BootROM / FEL | RAM boot demonstrated |
| Experimental Linux | 4.9.170, Cortex-A7 CPU0, timer/GIC, initramfs, PID 1 and SELinux enforcing observed |
| NAND | Original boot logs show ECC/NFTL activity; Samsung K9GCGD8U0F is a candidate identification, not physically confirmed |
| Android 10 TV | Emulation demonstrated; physical boot inconclusive |
| Peripherals | HDMI, USB, Ethernet and XR819 remain unvalidated for the new stack |

Original firmware observations do not establish compatibility of the new stack. NAND installation remains blocked pending validation; no firmware is available for flashing.
