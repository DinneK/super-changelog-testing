# 📋 Weekly Changelog
**Period**: 2026-12-04 to 2026-12-11

## 📊 Quick Stats
- **Active Repositories**: 20/184
- 📦 **Commits**: 151 | 🔀 **Pull Requests**: 159 | ❗️ **Issues**: 35

## ✅ Added
*New features and additions*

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

### emmy-app
- [FFS-5319 Removing a saved document also removes a newly uploaded document from the form](https://github.com/CMS-Enterprise/emmy-app/pull/208)
- [FFS-5261: Add common questions section to job screener page (Employment-focused)](https://github.com/CMS-Enterprise/emmy-app/pull/204)
- [Add archive-repo DSACMS GH action](https://github.com/CMS-Enterprise/emmy-app/pull/203)

### esmd-ext-fhir-client-python
- **Shared Utilities Package**: Created `esmd_shared` package to eliminate code duplication
- Enhanced `EsmdAuthClient` with token caching, better error handling, and type hints
- Improved `ConfigUtility` with environment variable support and validation
- Advanced `logger` module with file rotation and configurable formatting
- **Comprehensive Documentation**: Complete README.md with installation, usage, and API documentation
- *...and 19 more*

### iv-cbv-payroll
- [FFS-4272: Add PDF gross pay line items](https://github.com/DSACMS/iv-cbv-payroll/pull/1746)

### libyears
- Add an explicit extended SBOM metadata budget for larger local inventories,
- Measure a separate local CycloneDX JSON 1.5 SBOM inventory using supported exact
- Accept explicitly supplied, byte-bound Maven parent/BOM documents through
- Automatically report independent Maven Declared / Observed dependency-age views
- Automatically select qualified current NuGet repository project/lock snapshots
- *...and 12 more*

### mint-app
- [[MINT-3972] Add CR and TDL task card](https://github.com/CMS-Enterprise/mint-app/pull/2711)

### ospo-guide
- [Add new event link for digital independence session](https://github.com/DSACMS/ospo-guide/pull/158)

### super-changelog
- Initial release of super-changelog
- Weekly pipeline (`run_weekly.py`) producing full and condensed summary PRs
- Historical reporting with a custom date range
- Org-agnostic design &mdash; works with any public GitHub organization
- JSON data output for downstream dashboards and reporting
- *...and 1 more*

### year-in-review
- [Frontend: Change h1 copy and add repository links](https://github.com/DSACMS/year-in-review/pull/11)
- [Add GSA-SHARE-IT organization and filter out excluded non-OSPO repositories](https://github.com/DSACMS/year-in-review/pull/10)

### ztmf-ui
- [fix(misc#501): stop adding stray spaces to questionnaire function names](https://github.com/CMS-Enterprise/ztmf-ui/pull/790)

## 🪲 Fixed
*Bug fixes and corrections*

### batcave-workflow-engine
- Viper config key names
- Specified CLI command parameters for custom input and output for easier unit testing in the future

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
- [fix(misc#444): show an error or empty message instead of an endless spinner in Compare datacalls](https://github.com/CMS-Enterprise/ztmf-ui/pull/791)

## 🔧 Changed
*Updates and modifications*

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

### libyears
- Keep ordinary directory reports focused on positively relevant ecosystems, with
- Document durable private storage for explicitly supplied approved CA bundles,
- Ordinary NuGet scans can date qualified selected versions against a disclosed
- Measure accepted NuGet project/lock snapshots with explicit package-specific
- Ordinary directory scans automatically attempt bounded NuGet project sources.
- *...and 2 more*

### ospo-guide
- [Outbound: Update mentions of AI with SI](https://github.com/DSACMS/ospo-guide/pull/159)
- [Inbound: Update repodive guide to include intake questionaire template](https://github.com/DSACMS/ospo-guide/pull/157)

### power-platform-webres
- [NOREF: Various M Script Tooling Changes](https://github.com/CMS-Enterprise/power-platform-webres/pull/63)

### super-changelog
- [Weekly Changelog Summary: 2026-11-27 to 2026-12-04](https://github.com/DSACMS/super-changelog/pull/196)
- [📋 Changelog Summary: 2026-11-27 to 2026-12-04](https://github.com/DSACMS/super-changelog/pull/195)
- [Update code.json](https://github.com/DSACMS/super-changelog/pull/194)

### ztmf
- [chore(ci): bump the github-actions group across 1 directory with 2 updates](https://github.com/CMS-Enterprise/ztmf/pull/663)

## 🗑️ Removed
*Deprecations and removals*

### easi-app
- [[NOREF] Remove unused dev-easi-poc-cluster EKS PR-environment workflows](https://github.com/CMS-Enterprise/easi-app/pull/3612)

### year-in-review
- [Frontend: Remove old text](https://github.com/DSACMS/year-in-review/pull/12)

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

- **[emmy-app](https://github.com/CMS-Enterprise/emmy-app)**: 33 commits, 53 pulls, 1 issues
- **[fast-facts-2.0](https://github.com/DSACMS/fast-facts-2.0)**: 53 commits, 5 pulls, 5 issues
- **[iv-cbv-payroll](https://github.com/DSACMS/iv-cbv-payroll)**: 1 commits, 29 pulls, 25 issues
- **[mint-app](https://github.com/CMS-Enterprise/mint-app)**: 7 commits, 20 pulls
- **[year-in-review](https://github.com/DSACMS/year-in-review)**: 20 commits, 6 pulls
- **[super-changelog](https://github.com/DSACMS/super-changelog)**: 11 commits, 10 pulls
- **[ospo-guide](https://github.com/DSACMS/ospo-guide)**: 7 commits, 5 pulls
- **[easi-app](https://github.com/CMS-Enterprise/easi-app)**: 3 commits, 9 pulls
- **[ztmf-ui](https://github.com/CMS-Enterprise/ztmf-ui)**: 4 commits, 7 pulls, 2 issues
- **[ztmf](https://github.com/CMS-Enterprise/ztmf)**: 2 commits, 8 pulls, 2 issues
- *...and 10 more repositories*

---
*🤖 Generated automatically on 2026-12-11T13:41:53.829295+00:00*