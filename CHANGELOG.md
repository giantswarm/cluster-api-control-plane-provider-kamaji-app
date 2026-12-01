# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is always rendered; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.

### Changed

- Update architect to v10.18.0 (giantswarm/cluster-api-control-plane-provider-kamaji-app#134)
- Update architect to v10.19.0 (giantswarm/cluster-api-control-plane-provider-kamaji-app#139)
- Move the `kyverno.io/v2` PolicyException from the `policy-exceptions` namespace to `kube-system`.

## [0.5.0] - 2026-11-09

### Changed

- Create the vendir update issue as the `giantswarm-project-automation` GitHub App instead of architectbot's `ISSUE_AUTOMATION` token, and take the board item when the board's auto-add adds it first (giantswarm/giantswarm#38800).
- Use the `giantswarm-release` GitHub App instead of the taylorbot personal access token to push sync commits.
- Update architect to v10.8.0 (giantswarm/cluster-api-control-plane-provider-kamaji-app#80)
- Update architect to v10.11.1 (giantswarm/cluster-api-control-plane-provider-kamaji-app#81)
- Update architect to v10.12.1 (giantswarm/cluster-api-control-plane-provider-kamaji-app#83)
- Update architect to v10.12.2 (giantswarm/cluster-api-control-plane-provider-kamaji-app#85)
- Add Github action to create an issue in `giantswarm/giantswarm` for Team Rocket on vendir updates.
- Update architect to v10.13.1 (giantswarm/cluster-api-control-plane-provider-kamaji-app#89)
- Update architect to v10.13.5 (giantswarm/cluster-api-control-plane-provider-kamaji-app#93)
- Update architect to v10.14.7 (giantswarm/cluster-api-control-plane-provider-kamaji-app#97)
- Update carvel-dev/vendir to v0.46.3 (giantswarm/cluster-api-control-plane-provider-kamaji-app#102)
- Update architect to v10.14.18 (giantswarm/cluster-api-control-plane-provider-kamaji-app#108)
- Improve changelog generation script.
- Update upstream cluster-api-control-plane-provider-kamaji chart to v0.21.0.
- Update architect to v10.15.1 (giantswarm/cluster-api-control-plane-provider-kamaji-app#109)
- Update architect to v10.16.3 (giantswarm/cluster-api-control-plane-provider-kamaji-app#110)
- Update architect to v10.16.6 (giantswarm/cluster-api-control-plane-provider-kamaji-app#112)
- Update architect to v10.16.7 (giantswarm/cluster-api-control-plane-provider-kamaji-app#114)
- Update architect to v10.17.0 (giantswarm/cluster-api-control-plane-provider-kamaji-app#119)
- Update architect to v10.17.4 (giantswarm/cluster-api-control-plane-provider-kamaji-app#123)
- Update mikefarah/yq to v4.54.3 (giantswarm/cluster-api-control-plane-provider-kamaji-app#121)
- Align vendir configuration and generate values.schema.json on changes.

### Added

- Run the sync script automatically on Renovate vendir branches and push the result for review.
- Add a check which fails a pull request if the sync script was not run.
- Add shared helpers file to sync dir.

### Fixed

- Fix changelog generation script.

## [0.4.3] - 2026-06-17

### Changed

- Update app icon to the v2 Giant Swarm kamaji icon.

## [0.4.2] - 2026-01-27

### Changed

- Raise pod memory limit from 128MB to 256MB.

### Fixed

- Fix pod selector in `ciliumNetworkPolicy`.

## [0.4.1] - 2026-01-27

### Fixed

- Fix Deployment manifest to remove erroneous variable substitutions.

## [0.4.0] - 2026-01-22

### Added

- Added PolicyException.

## [0.3.2] - 2026-01-22

### Fixed

- Fix quoting team annotation value.

## [0.3.1] - 2026-01-22

### Fixed

- Fix team annotation lookup key.

## [0.3.0] - 2026-01-22

### Changed

- Push chart to control-plane-catalog.

## [0.2.1] - 2026-01-20

### Fixed

- Correct app name in circleci config.

## [0.2.0] - 2026-01-16

### Added

- Add GitHub actions workflow to run `sync.sh` on PRs.
- Add additional metadata to `Chart.yaml`.
- Add README to sync dir.

### Changed

- Separate values patching into its own patch directory.
- Ensure team annotation is applied to all resources.

## [0.1.1] - 2026-01-08

### Fixed

- Remove unused labels which caused linting to fail.
- Configure linters to pass CI checks.

## [0.1.0] - 2026-01-08

### Changed

- Push to `kamaji-addons-app-collection`.

### Added

- Add initial chart at upstream v0.16.0

[Unreleased]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.4.3...v0.5.0
[0.4.3]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/cluster-api-control-plane-provider-kamaji-app/releases/tag/v0.1.0
