# Governance and review

H3 Revival is maintainer-led. The maintainer retains final authority over releases and compatibility claims.

## Review gates

- Documentation: accuracy, links and licensing.
- Tooling and application changes: relevant builds and targeted regression tests.
- Bootloader, kernel, NAND/NFTL, recovery and hardware-facing changes: review of failure modes, recovery procedures and physical validation before acceptance into a stable release.

Review the exact commit being merged. Revalidate affected checks after changes. Automated or AI review is advisory and does not replace maintainer approval for critical changes. Never execute untrusted contribution scripts with secrets or privileged access.

## Release integrity

Publish only validated artifacts, with board identifiers, source revision, build instructions, known limitations, recovery instructions and SHA-256 checksums. Checksums detect corruption but do not establish authenticity on their own. Do not claim support without evidence.

## Repository security

Recommended settings: protected default branches, required reviews and checks where available, least-privilege workflow tokens, immutable action revisions, and private vulnerability reporting. These are policy recommendations, not a claim that settings are enabled.
