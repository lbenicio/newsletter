# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]


## [2.1.0] - 2026-12-06

### Added

- Expose lightweight `/health`, `/health/ping`, and `/health/version` endpoints.
- Keep the version endpoint synchronized when preparing semantic releases.

### Changed

- Use theme `v0.7.1`, including the production Google Ads tag integration.

## [2.0.10] - 2026-11-11

### Changed

- Upgrade the shared Hugo theme to `v0.6.0` and install Dart Sass in GitHub Actions and Docker builds.

## [2.0.9] - 2026-10-31

### Changed

- Pin production image obfuscation to AboutMe theme `v0.4.4`, avoiding repeated scans of each built asset for every replacement token.

## [2.0.8] - 2026-10-31

### Fixed

- Fixed GHCR image handoff: preserve all generated tags in the Docker archive, push each tag from its artifact, and fail the export step when Docker save fails.

## [2.0.7] - 2026-10-31

### Fixed

- Push each newline-separated GHCR image tag directly from the tags artifact instead of passing multiline tags through a single-line GitHub output.

## [2.0.6] - 2026-10-31

### Fixed

- Run the checksum-verified Hugo binary in a glibc-compatible builder and support both amd64 and arm64 image builds.

## [2.0.5] - 2026-10-31

### Fixed

- Pinned the GHCR Docker build to the same checksum-verified Hugo Extended release used by the AWS deployment workflow, fixing unsupported template methods.

## [2.0.4] - 2026-10-31

### Changed

- Bumped the project patch version to `2.0.4`.
- Routed AWS deployment through GitHub’s `production` environment, restricted to the `main` branch.
- Updated the Docker release workflow to use `docker/login-action` 4.7.0.

## [2.0.3] - 2026-10-16

### Added

- **Server error page** — publish `/500.html` for CloudFront 5xx fallbacks.

### Changed

- **Theme** — update to `aboutme-theme` `0.4.2`.
- **Deployment** — migrate the GitHub Actions workflow from GitHub Pages to the existing AWS S3 and CloudFront stack.
- **CI dependencies** — retry transient Go module proxy failures before deployment.

## 1.0.1

### Changed

- Initial Release
