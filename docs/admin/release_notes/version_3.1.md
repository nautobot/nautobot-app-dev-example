# v3.1 Release Notes

This document describes all new features and changes in the release. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Release Overview

- Major features or milestones
- Changes to compatibility with Nautobot and/or other apps, libraries etc.

<!-- towncrier release notes start -->

## [v3.1.3 (2026-12-11)](https://github.com/nautobot/nautobot-app-dev-example/releases/tag/v3.1.3)

### Added

- [#180](https://github.com/nautobot/nautobot-app-dev-example/issues/180) - Added opt-in ephemeral Docker host ports for the development environment via the `ephemeral_ports` invoke setting.

### Changed

- [#180](https://github.com/nautobot/nautobot-app-dev-example/issues/180) - Aligned the `docs` container to serve and publish on port 8001, matching `mkdocs.yml` and Nautobot core.

### Dependencies

- [#183](https://github.com/nautobot/nautobot-app-dev-example/issues/183) - Updated pinned `ruff` version from `~0.8.6` to `0.16.4`.
- [#189](https://github.com/nautobot/nautobot-app-dev-example/issues/189) - Updated dependency `gitpython` to `3.1.62`.
- [#190](https://github.com/nautobot/nautobot-app-dev-example/issues/190) - Updated dependency `django` to `5.2.17`.
- [#191](https://github.com/nautobot/nautobot-app-dev-example/issues/191) - Updated dependency `pyjwt` to `2.15.0`.
- [#192](https://github.com/nautobot/nautobot-app-dev-example/issues/192) - Updated dependency `urllib3` to `2.8.0`.
- [#194](https://github.com/nautobot/nautobot-app-dev-example/issues/194) - Updated dependency `oauthlib` to `4.0.0`.
- [#200](https://github.com/nautobot/nautobot-app-dev-example/issues/200) - Updated dependency `certifi` to `2026.10.18`.
- [#201](https://github.com/nautobot/nautobot-app-dev-example/issues/201) - Updated dependency `oauthlib` to `4.0.1`.

### Documentation

- [#186](https://github.com/nautobot/nautobot-app-dev-example/issues/186) - Updated "Contributing" documentation about changelog fragment best practices.

### Housekeeping

- [#185](https://github.com/nautobot/nautobot-app-dev-example/issues/185) - Added a `NAUTOBOT_SHOW_DJDT_TOOLBAR` environment variable to the development configuration that turns django-debug-toolbar off for the whole development server, alongside the existing per-request `X-Disable-Debug-Toolbar` header, and documented both in the development environment guide.
- [#186](https://github.com/nautobot/nautobot-app-dev-example/issues/186) - Updated `invoke markdownlint` to also cover changelog fragments not yet added to the docs.
- [#186](https://github.com/nautobot/nautobot-app-dev-example/issues/186) - Updated dependency `towncrier` to `~26.9.0`.
- [#187](https://github.com/nautobot/nautobot-app-dev-example/issues/187) - Added a GitHub Actions workflow to automatically merge Dependabot PRs that only update the lockfile for transitive dependencies.
- [#188](https://github.com/nautobot/nautobot-app-dev-example/issues/188) - Fixed dependabot automerge using poetry show --with playwright.
- [#188](https://github.com/nautobot/nautobot-app-dev-example/issues/188) - Fixed the dependabot automerge unittest so that it will fail when trying to use a group that is not declared in pyproject.toml.
- [#202](https://github.com/nautobot/nautobot-app-dev-example/issues/202) - Removed the GH_NAUTOBOT_BOT_TOKEN from the prepare_release.yml workflow.
- Rebaked from the cookie `nautobot-app-v3.1.4`.
- Updates GHA pinned version for 3rd party actions that we use in all NTC repos. This gets rid of all the node 20 deprecation notices in our action runs.

## [v3.1.2 (2026-07-01)](https://github.com/nautobot/nautobot-app-dev-example/releases/tag/v3.1.2)

### Housekeeping

- [#175](https://github.com/nautobot/nautobot-app-dev-example/issues/175) - Changed the release workflow to define the Python and Poetry versions as workflow-level environment variables.
- [#176](https://github.com/nautobot/nautobot-app-dev-example/issues/176) - Fixed djlint CI failure for apps with no Django templates, caused by djlint 1.39.5 returning a non-zero exit code when no files match the lint run.

## [v3.1.1 (2026-06-26)](https://github.com/nautobot/nautobot-app-dev-example/releases/tag/v3.1.1)

### Housekeeping

- [#172](https://github.com/nautobot/nautobot-app-dev-example/issues/172) - Added a release workflow job that opens a pull request from `main` into `next` after a release is published from `main`.

## [v3.1.0 (2026-05-15)](https://github.com/nautobot/nautobot-app-dev-example/releases/tag/v3.1.0)

### Added

- [#158](https://github.com/nautobot/nautobot-app-dev-example/issues/158) - Added a starting point for generating test data.

### Fixed

- [#162](https://github.com/nautobot/nautobot-app-dev-example/issues/162) - Updates the CI pipeline so that we auto increment post-release versions when creating a release from main, develop, next, and ltm- branches.

### Housekeeping

- [#149](https://github.com/nautobot/nautobot-app-dev-example/issues/149) - Fixed the sizing of the logo in the footer as well as adjusted it to be inline with the text.
- [#159](https://github.com/nautobot/nautobot-app-dev-example/issues/159) - Housekeeping update Prepare-Release workflow to use a token when creating a PR so that GitHub Actions run.
- [#160](https://github.com/nautobot/nautobot-app-dev-example/issues/160) - Fixed the prepare release workflow bumping the version on prereleases resulting in a version number that is 2 ahead of the last release.
- [#161](https://github.com/nautobot/nautobot-app-dev-example/issues/161) - Added previous_version prompt to prepare-release workflow.
- [#164](https://github.com/nautobot/nautobot-app-dev-example/issues/164) - Added a release workflow job to sync release notes from `ltm` branches back to `develop` via an automated pull request.
- [#166](https://github.com/nautobot/nautobot-app-dev-example/issues/166) - Changed the github token for the post-release PR creation in the release workflow.
- Rebaked from the cookie `nautobot-app-v3.1.3`.
