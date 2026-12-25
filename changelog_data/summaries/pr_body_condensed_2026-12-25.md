# 📋 Weekly Changelog
**Period**: 2026-12-18 to 2026-12-25

## 📊 Quick Stats
- **Active Repositories**: 17/184
- 📦 **Commits**: 56 | 🔀 **Pull Requests**: 84 | ❗️ **Issues**: 3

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

### esmd-ext-fhir-client-python
- **Shared Utilities Package**: Created `esmd_shared` package to eliminate code duplication
- Enhanced `EsmdAuthClient` with token caching, better error handling, and type hints
- Improved `ConfigUtility` with environment variable support and validation
- Advanced `logger` module with file rotation and configurable formatting
- **Comprehensive Documentation**: Complete README.md with installation, usage, and API documentation
- *...and 19 more*

### libyears
- Run the automatic Python fresh resolution preview directly from a trusted
- A regular installation in a CPython 3.11 macOS arm64 virtual environment
- On the public metrics checkout, static Python coverage was 0/7. The cold
- Add an explicit extended SBOM metadata budget for larger local inventories,
- Measure a separate local CycloneDX JSON 1.5 SBOM inventory using supported exact
- *...and 13 more*

### outbounder
- **`outbounder check <folder> --tier <1–4>`** for a clone on your computer. It writes `tierN-checklist.md` (for example `tier2-checklist.md`) and `report.json` to the output folder and prints a short summary. While it runs, a terminal shows which step it's on; piped output and CI logs never contain that line. Exit codes: 0 clear, 1 blocked, 2 couldn't run.
- **Repository hygiene checks**, using each tier's rules and checklist from repo-scaffolder (`repo-scaffolder@172e445ce022`). Each required section must really be there and really be filled in: not missing, commented out, empty or still template text.
- **code.json checks:** valid against the CMS schema (codejson-core 0.3.0), required fields filled in, and agreeing with the repo on tier, license, repo URL, usage type and languages.
- **Commit history checks** over every branch, tag and fetched old pull request: secrets (gitleaks 8.30.1 with its built-in rules plus CMS's rules), PII numbers with format and checksum rules, internal URLs and IP addresses, credential files, data files and gitleaks suppressions. A secret that a built-in rule and a CMS rule both match is reported once.
- **Redacted lines for secrets:** each secret finding in `report.json` carries its line of code with every matched value replaced by `[redacted]`, so an agent can judge it without seeing the secret. It's left out for files that may hold real data.
- *...and 3 more*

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
- [fix: patch Ruby/JS dependencies for CVEs flagged by bundler-audit/npm audit](https://github.com/CMS-Enterprise/emmy-app/pull/270)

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

## 🔧 Changed
*Updates and modifications*

### batcave-workflow-engine
- Upgrade omnibus base image to v1.5.1
- Move existing CLI package to v0
- Task Run pattern
- refactored CLI for readability and maintenance
- upgraded to go 1.22.0
- *...and 19 more*

### emmy-app
- [FFS-5172: Update table header colors and highlighting in PDF reports](https://github.com/CMS-Enterprise/emmy-app/pull/269)

### esmd-ext-fhir-client-python
- **Type Hints**: Added comprehensive type annotations throughout shared utilities
- **Error Handling**: Standardized and improved error handling patterns
- **Logging**: Enhanced logging with structured output and rotation
- **Code Structure**: Better separation of concerns and modularity
- **Dependency Security**: Pinned versions to prevent security vulnerabilities
- *...and 7 more*

### libyears
- JSON consumers should accept **schema 4** for every scan. Python rows measured
- Keep ordinary directory reports focused on positively relevant ecosystems, with
- Document durable private storage for explicitly supplied approved CA bundles,
- Ordinary NuGet scans can date qualified selected versions against a disclosed
- Measure accepted NuGet project/lock snapshots with explicit package-specific
- *...and 2 more*

### power-platform-webres
- [Requester experience improvements](https://github.com/CMS-Enterprise/power-platform-webres/pull/70)

## 🗑️ Removed
*Deprecations and removals*

### power-platform-webres
- [PPE-178 Remove Required from Activity Logs](https://github.com/CMS-Enterprise/power-platform-webres/pull/69)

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

### power-platform-webres
- [Ppe 165/security approval consolidation](https://github.com/CMS-Enterprise/power-platform-webres/pull/71)

## 🚀 Active Repositories

- **[emmy-app](https://github.com/CMS-Enterprise/emmy-app)**: 28 commits, 32 pulls, 1 issues
- **[mint-app](https://github.com/CMS-Enterprise/mint-app)**: 7 commits, 20 pulls
- **[power-platform-webres](https://github.com/CMS-Enterprise/power-platform-webres)**: 8 commits, 7 pulls
- **[ospo-guide](https://github.com/DSACMS/ospo-guide)**: 6 commits, 3 pulls
- **[ztmf](https://github.com/CMS-Enterprise/ztmf)**: 1 commits, 7 pulls, 2 issues
- **[easi-app](https://github.com/CMS-Enterprise/easi-app)**: 1 commits, 6 pulls
- **[nist-decoder-ring-cisa](https://github.com/CMS-Enterprise/nist-decoder-ring-cisa)**: 1 commits, 3 pulls
- **[repodive-tools](https://github.com/DSACMS/repodive-tools)**: 2 pulls
- **[super-changelog](https://github.com/DSACMS/super-changelog)**: 2 pulls
- **[metrics-data](https://github.com/DSACMS/metrics-data)**: 2 commits
- *...and 7 more repositories*

---
*🤖 Generated automatically on 2026-12-25T04:39:55.976968+00:00*