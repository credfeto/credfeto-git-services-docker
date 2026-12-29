# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
### Added
- Docker compose stack for workflow-mcp and github-api-proxy, with a watchtower scoped to it (#1)
- install, update and reset scripts, the update timer and the ingress firewall for ports 3000 and 8091
### Fixed
### Changed
- Replaced Watchtower with git-services-update.timer, an hourly ./update at UPDATE_MINUTE (#4)
### Deprecated
### Removed
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created