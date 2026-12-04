# 📋 Weekly Changelog
**Period**: 2026-11-27 to 2026-12-04

## 📊 Quick Stats
- **Active Repositories**: 65/184
- 📦 **Commits**: 89 | 🔀 **Pull Requests**: 167 | ❗️ **Issues**: 4

## ✅ Added
*New features and additions*

### archival-identifier
- [Tests: Add tests + docs](https://github.com/DSACMS/archival-identifier/pull/29)

### batcave-tf-gatus
- Changelog
- pre-commit

### batcave-workflow-engine
- GitHub action auth support
- settings package for config and metaconfig values
- settings package marshalling / unmarshalling
- Grype Image Scan Task
- Task pattern instead of pipeline pattern for simplicity Note: currently the new experimental is behind a build flag
- *...and 50 more*

### easi-shared
- [[MINT-4010] Build the ClamAV layer from official ClamAV 1.4.7 and add freshclam.conf](https://github.com/CMS-Enterprise/easi-shared/pull/45)

### esmd-ext-fhir-client-python
- **Shared Utilities Package**: Created `esmd_shared` package to eliminate code duplication
- Enhanced `EsmdAuthClient` with token caching, better error handling, and type hints
- Improved `ConfigUtility` with environment variable support and validation
- Advanced `logger` module with file rotation and configurable formatting
- **Comprehensive Documentation**: Complete README.md with installation, usage, and API documentation
- *...and 19 more*

### libyears
- Add an explicit extended SBOM metadata budget for larger local inventories,
- Measure a separate local CycloneDX JSON 1.5 SBOM inventory using supported exact
- Accept explicitly supplied, byte-bound Maven parent/BOM documents through
- Automatically report independent Maven Declared / Observed dependency-age views
- Automatically select qualified current NuGet repository project/lock snapshots
- *...and 12 more*

### super-changelog
- Initial release of super-changelog
- Weekly pipeline (`run_weekly.py`) producing full and condensed summary PRs
- Historical reporting with a custom date range
- Org-agnostic design &mdash; works with any public GitHub organization
- JSON data output for downstream dashboards and reporting
- *...and 1 more*

## 🪲 Fixed
*Bug fixes and corrections*

### batcave-workflow-engine
- Viper config key names
- Specified CLI command parameters for custom input and output for easier unit testing in the future

### emmy-app
- [No ticket: fix PR environment deployment & cleanup jobs](https://github.com/CMS-Enterprise/emmy-app/pull/171)
- [No ticket: Fix reviewer lottery job](https://github.com/CMS-Enterprise/emmy-app/pull/168)

### esmd-ext-fhir-client-python
- **Code Duplication**: Eliminated duplicate files across modules
- **Import Issues**: Fixed circular imports and dependency issues
- **Configuration Loading**: Improved config file discovery and error handling
- **Token Refresh**: Fixed token expiration and refresh logic
- **Package Structure**: Proper Python package hierarchy
- *...and 5 more*

### libyears
- Keep every retained unmeasurable Maven Declared occurrence individually visible
- Align ordinary Maven Declared measurements in a module-qualified table with
- Align human-readable dependency tables using the displayed headers and values,

### ztmf-ui
- [fix(misc#492): show unconfirmed carry-forwards on FY26+ data calls](https://github.com/CMS-Enterprise/ztmf-ui/pull/784)

## 🔧 Changed
*Updates and modifications*

### archival-identifier
- [Update code.json](https://github.com/DSACMS/archival-identifier/pull/28)

### batcave-workflow-engine
- Upgrade omnibus base image to v1.5.1
- Move existing CLI package to v0
- Task Run pattern
- refactored CLI for readability and maintenance
- upgraded to go 1.22.0
- *...and 19 more*

### esmd-ext-fhir-client-python
- **Type Hints**: Added comprehensive type annotations throughout shared utilities
- **Error Handling**: Standardized and improved error handling patterns
- **Logging**: Enhanced logging with structured output and rotation
- **Code Structure**: Better separation of concerns and modularity
- **Dependency Security**: Pinned versions to prevent security vulnerabilities
- *...and 7 more*

### fast-facts-2.0
- [Dev notes update](https://github.com/DSACMS/fast-facts-2.0/pull/73)
- [Update code.json](https://github.com/DSACMS/fast-facts-2.0/pull/72)

### libyears
- Keep ordinary directory reports focused on positively relevant ecosystems, with
- Document durable private storage for explicitly supplied approved CA bundles,
- Ordinary NuGet scans can date qualified selected versions against a disclosed
- Measure accepted NuGet project/lock snapshots with explicit package-specific
- Ordinary directory scans automatically attempt bounded NuGet project sources.
- *...and 2 more*

### power-platform-webres
- [NOREF Multiple Pre-UAT Front End Changes](https://github.com/CMS-Enterprise/power-platform-webres/pull/60)
- [Updates for field requirements with Business Case steps](https://github.com/CMS-Enterprise/power-platform-webres/pull/59)

## 🗑️ Removed
*Deprecations and removals*

### ztmf
- [chore(misc#324): remove the impl deploy workflows and config](https://github.com/CMS-Enterprise/ztmf/pull/661)

## 🔒 Security
*Security improvements*

### esmd-ext-fhir-client-python
- **Dependency Pinning**: All dependencies are pinned to specific versions
- **Environment Variables**: Sensitive configuration moved to environment variables
- **Token Security**: Improved token handling and storage
- **Input Validation**: Better validation of configuration and input data
- **Token Caching**: Reduced authentication overhead with intelligent caching
- *...and 13 more*

### libyears
- Prevent pathological backtracking when classifying npm registry versions,

## 🚀 Active Repositories

- **[emmy-app](https://github.com/CMS-Enterprise/emmy-app)**: 28 commits, 38 pulls
- **[mint-app](https://github.com/CMS-Enterprise/mint-app)**: 11 commits, 26 pulls
- **[ztmf-ui](https://github.com/CMS-Enterprise/ztmf-ui)**: 5 commits, 10 pulls, 1 issues
- **[ztmf](https://github.com/CMS-Enterprise/ztmf)**: 5 commits, 9 pulls, 2 issues
- **[easi-app](https://github.com/CMS-Enterprise/easi-app)**: 4 commits, 9 pulls
- **[power-platform-webres](https://github.com/CMS-Enterprise/power-platform-webres)**: 5 commits, 6 pulls
- **[fast-facts-2.0](https://github.com/DSACMS/fast-facts-2.0)**: 7 commits, 2 pulls
- **[archival-identifier](https://github.com/DSACMS/archival-identifier)**: 5 commits, 3 pulls, 1 issues
- **[codejson-action-e2e](https://github.com/DSACMS/codejson-action-e2e)**: 2 commits, 3 pulls
- **[outbounder](https://github.com/DSACMS/outbounder)**: 5 commits
- *...and 55 more repositories*

---
*🤖 Generated automatically on 2026-12-04T12:57:23.672363+00:00*