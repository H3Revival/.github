# Contributing to H3 Revival

Thank you for your interest in extending the life of Allwinner H3 devices.

## Current development phase

V1 is under development. Firmware and implementation sources are planned for publication after hardware validation. Until then, please do not assume that any device is supported or that an installable image exists.

## Contribution guidelines

- English and Brazilian Portuguese are welcome. Perguntas e contribuições em português são bem-vindas.
- [Ask questions](https://github.com/orgs/H3Revival/discussions), [share board details](https://github.com/H3Revival/.github/issues/new?template=hardware_support.yml) or [report a website problem](https://github.com/H3Revival/h3revival.github.io/issues/new/choose).
- Check existing discussions and issues before opening a new one. A photo of the board markings is useful if you already have one. No device modifications are required.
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
