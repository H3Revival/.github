# Release policy

V1 is under development. No firmware is approved for installation yet.

## Versioning

Use vMAJOR.MINOR.PATCH tags for firmware releases. The roadmap stages V1–V4 describe engineering milestones, not a promise of API compatibility. The proposed first stable release is v1.0.0, subject to maintainer approval. Use -alpha.N, -beta.N and -rc.N suffixes for prereleases. Never overwrite a published artifact; publish a new version and document withdrawals.

## Release channels

- Alpha: developer testing only, with explicit risks.
- Beta: limited hardware testing with documented scope and recovery requirements.
- Release candidate: feature-complete candidate awaiting final validation.
- Stable: all applicable release gates passed and maintainer approval recorded.

Prerelease distribution is subject to maintainer authorization. No public firmware or implementation source publication before completion of the initial V1 validation.

## Release gates

Record the exact board revision, source commits, build environment, artifact hashes, boot and recovery results, NAND integrity, peripheral checks, stability and performance evidence. Record known limitations and untested scenarios. Stable releases require physical validation of the advertised configuration. A successful build alone is insufficient.

## Distribution

Publish GitHub Releases with immutable versioned filenames, SHA256SUMS, release notes, installation and recovery instructions, source references, and applicable license notices. Verify hashes before flashing. Checksums alone do not prove authenticity; signed manifests are a future enhancement. Never distribute credentials, personal data or unauthorized proprietary components.

Suggested filename: h3revival-q44-v1.0.0.img (illustrative only; final format depends on validated installation tooling).

## Withdrawal

Mark unsafe releases clearly, explain affected versions and remediation, and provide recovery guidance. Do not silently replace binaries under the same version.
