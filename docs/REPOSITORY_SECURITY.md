# Repository security baseline

Recommended settings (not a statement of current configuration):

- Require MFA for organization members and minimize administrator access.
- Protect main and release tags against deletion and force pushes.
- Require pull requests and passing relevant checks; enable independent review when a second maintainer is available. Avoid locking out a sole maintainer.
- Restrict deployment environments to trusted branches.
- Default Actions permissions to read-only; grant write access only to jobs that need it.
- Pin external actions to verified full commit SHAs and review updates.
- Never run untrusted pull request code with privileged tokens or secrets.
- Enable private vulnerability reporting and available dependency/security alerts.
- Review access and release provenance periodically.

For the website, keep the build and deployment jobs separate and preserve the Google verification file, robots.txt and sitemap.xml. Test deployment after workflow changes.

For firmware repositories, require hardware evidence for critical changes and maintainer approval before stable releases. No public V1 firmware before initial validation.

Apply administrative settings only after confirming available GitHub features and maintainer access. Record exceptions and their rationale.
