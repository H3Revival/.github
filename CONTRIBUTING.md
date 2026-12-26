# Contributing to H3 Revival

Thank you for your interest in extending the life of Allwinner H3 devices.

## Current development phase

V1 is under development. Firmware and implementation sources are planned for publication after hardware validation. Until then, please do not assume that any device is supported or that an installable image exists.

## Contribution guidelines

- Use English for technical discussions where possible.
- Keep changes focused and explain the problem, rationale and scope.
- Identify affected boards, peripherals and software versions.
- Follow the repository's architecture, specifications and upstream licensing requirements.
- Include reproducible tests and clearly distinguish verified results from assumptions.
- Never include credentials, personal data or proprietary material without permission.

## Validation

Documentation changes require review. Software changes require relevant builds and regression tests. Bootloader, NAND/NFTL, kernel, recovery and hardware-facing changes require appropriate physical validation before release. Do not flash unverified images onto devices containing important data.

Prefer targeted tests and reuse valid evidence; reserve extended stress testing for changes and milestones that justify it.

## Review

Maintainers may request changes or additional evidence. Passing automated checks alone does not establish hardware compatibility. Final acceptance remains subject to maintainer review.

Detailed build and submission instructions will be published with the relevant source repositories.
