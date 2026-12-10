# Changelog

All notable changes to `framework-appium` (`vn.ots.qc.mobile:appium-framework` and modules) are documented in this file.
Adheres to [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.3.1] - 2026-12-10

### Changed
- **Updated AI Rules & Skills**:
  - `ai-coding-standard.md` & `run-and-triage/SKILL.md`: Synced **Sequential Cross-Layer Execution & Worker Isolation** rule (never run API and UI suites concurrently on the same shared environment).
  - `ui-testing-standards.md`: Synced **Export / Download Content Verification** rule requiring content parsing and zero-secret-leak assertions.

## [3.3.0] - 2026-12-02

### Added
- `template-consumer-appium` adds `allure-testng` (test scope); surefire JUnit XML is already produced.
### Added
- **Failure breakdown in CI notifications (`scripts/notify_telegram.py`)**: GitLab failure messages now separate root causes (security gate, source standards, build/dependency, test-environment config, test cases, runner/target infra) per job, including downstream child pipelines, plus test totals and links to the GitLab Test report and job artifacts. Best-effort: any API error falls back to the plain message.

## [3.2.0] - 2026-12-02

### Security
- **Replaced Non-Blocking `dependency-audit` with Mandatory CI Secret Scanning (`ci/security.gitlab-ci.yml` + `.gitleaks.toml`)**:
  - Removed noisy `dependency-audit` (`npm audit` with `allow_failure: true`) and added blocking `secret-scan` (`zricethezav/gitleaks:v8.24.0`, `allow_failure: false`, `--redact`) scanning MR/push commit diffs.
  - Consumer Appium repositories inherit the exact versioned gate via `include: project: 'qc-quality-control/framework-appium'`, `ref: 'v3.2.0'`, `file: '/ci/security.gitlab-ci.yml'`.
  - Updated `.githooks/pre-commit` with optional early local `gitleaks` staged check.

### Consumer Upgrade Notes
- Update `<appium.framework.version>3.2.0</appium.framework.version>` in `pom.xml` and `ref: 'v3.2.0'` in `.gitlab-ci.yml` `include:`.

## [3.1.1] - 2026-12-02

### Added
- **GitLab Maven Package Registry Publishing (`publish` stage on Git tags)**: Pushing an annotated `v*` tag to GitLab automatically deploys all `vn.ots.qc.mobile` Maven modules to the project's GitLab Maven Package Registry via `ci_settings.xml` and `CI_JOB_TOKEN`.
- **`CHANGELOG.md` & SemVer Governance**: Added `CHANGELOG.md` and synchronized the shared `Semantic Versioning, CHANGELOG.md & Release Tag Notes` rule across root and `template-consumer-appium`.

### Consumer Upgrade Notes
- Set `<appium.framework.version>3.1.1</appium.framework.version>` in consumer `pom.xml`.

## [3.1.0] - 2026-12-02

### Added
- **`BaseScreen.step()`**: Structured Vietnamese step execution wrapper (`<ScreenClass>: <hành động tiếng Việt>`) for `Runnable` and `Supplier<T>` mobile screen actions.
- **Unified AI Rules, Skills & 4-Layer Anti-Leak Guard**: Renamed `ui-mobile-testing-standards.md` to `ui-testing-standards.md`, synced English rules and skills (preserving Vietnamese step narratives and 6-dimension Cross-Screen `A <-> B` mapping), and enforced `scripts/check_hygiene.py` + `.githooks` across root and `template-consumer-appium`.

## [3.0.1] - 2026-11-29

### Added
- Appium 3 + Java 17 + TestNG / Cucumber mobile automation framework (`framework-core`, `framework-testng`, `framework-cucumber-testng`) and `template-consumer-appium`.
