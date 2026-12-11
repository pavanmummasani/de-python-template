# Changelog

All notable changes to this template are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Generated projects receive these changes with `uvx copier update`.

## [Unreleased]

## [0.2.6] - 2026-12-11

### Security

- Generated pytest no longer runs with `--showlocals`. A failing test could
  print local variables, such as API tokens, into public CI logs. Pass `-l`
  locally when you need locals.

### Fixed

- `APP_ENV` is case-insensitive, like `LOG_LEVEL`: `APP_ENV=PROD` loads as
  `prod` instead of raising `ConfigError`.
- The settings test fixture removes env variables in any case. On Linux a
  lowercase `app_env` in the shell leaked into `test_defaults`.

### Changed

- Generated projects and this repo: TruffleHog v3.100.1, `astral-sh/setup-uv`
  v10.4.2, ruff-pre-commit v0.17.6, check-jsonschema 0.40.0, zizmor v1.33.1.
  Dependabot still bumps only the TruffleHog action tag, so after each new
  TruffleHog release set `version:` to match by hand.
- Generated pytest leaves out `--showlocals` (decision record 0011).

## [0.2.5] - 2026-12-01

### Added

- The secret scan fails when the TruffleHog action tag and the scanner
  `version:` differ, so a Dependabot pull request that bumps only the tag
  goes red.

### Changed

- Generated CI uses `astral-sh/setup-uv` v10.4.0 and TruffleHog v3.99.9.
- Pre-commit hooks in generated projects (shipped in 0.2.4, not listed
  there): ruff-pre-commit v0.17.5, pymarkdown v0.9.42.
- This repo only: no Dependabot version updates; pins are refreshed by hand
  at release. Generated projects keep their own Dependabot. See decision
  record 0010.

### Fixed

- This repo only: the secret scan ran the TruffleHog v3.99.9 action with
  scanner `version: 3.99.8`. Both are now 3.99.9.

## [0.2.4] - 2026-12-01

### Fixed

- CI in generated projects and the template self-test no longer cancel a
  started run on `main` when a newer push arrives, so merged commits get a
  result. Only superseded pull request runs are cancelled.
- The pre-commit cache step has `restore-keys`, so a hook bump reuses the
  cached environments of the hooks that did not change.

## [0.2.3] - 2026-11-12

### Changed

- Pre-commit hooks in generated projects: validate-pyproject v0.27,
  check-jsonschema 0.39.0, zizmor v1.32.0.
- Generated CI uses `astral-sh/setup-uv` v10.3.3.

### Fixed

- The Vale hook runs in one process. On a fresh hook environment, parallel
  batches raced to download the Vale binary and failed with "Text file busy".

## [0.2.2] - 2026-11-12

### Changed

- The TruffleHog scan moved from `ci.yml` to its own workflow,
  `secrets.yml`. Each push scan has its own concurrency group, so it is
  never cancelled; a newer commit on a pull request cancels the older PR
  scan. The tag/version guard step from 0.2.1 is removed; the `version:`
  input is bumped by hand with the action.

### Fixed

- A newer push could still cancel a pending scan in 0.2.1, leaving that
  push's commits unscanned. Scans are no longer cancelled.
- The 0.2.1 guard step could read the wrong `version:` line and break the
  scan job.
- Earlier entries overstated the scan: keys confirmed live, or whose live
  check errored, fail the build; keys that fail the live check are not
  reported. Decision record 0009 says so.

## [0.2.1] - 2026-11-12

### Fixed

- Push runs on `main` are no longer cancelled by a newer push, so every
  pushed commit gets its secret scan. Only superseded pull request runs are
  cancelled.
- CI fails when the TruffleHog action tag and scanner `version:` differ.
- Generated README has a repository setup section: security features and
  branch protection.
- Decision record 0009 states what fails the secret scan: keys confirmed
  live, or whose live check errored. Keys confirmed dead are not reported.

## [0.2.0] - 2026-11-12

### Added

- TruffleHog secret scan as a separate CI job in generated projects and in
  this repo. Verified or unverifiable secrets fail the build. See decision
  record 0009.
- README setup step: turn on GitHub secret scanning and push protection.

## [0.1.2] - 2026-11-12

### Fixed

- `.gitattributes` (`* text=auto eol=lf`) in the template repo and in
  generated projects. On Windows with `core.autocrlf=true`, `copier update`
  produced CRLF files, and the mixed-line-ending hook failed after local edits.
  See decision record 0008.

### Upgrade notes

Only for projects generated on Windows before 0.1.2. From a clean working
tree (commit first), before running `copier update`:

```bash
git config --global core.autocrlf input      # once per Windows machine
git rm --cached -r -q . && git reset --hard  # rewrite working files with LF
uvx copier update --defaults
```

`git reset --hard` discards uncommitted changes, so commit everything first.

## [0.1.1] - 2026-11-11

### Added

- Generated README explains where decision records go.

### Changed

- `.env.example` shows the copy command on its first line.
- pymarkdown allows repeated headings under different parents, so a
  Keep a Changelog file passes.

## [0.1.0] - 2026-11-11

### Added

- Copier template built from scientific-python/cookie, with questions for
  project name, package name, GitHub owner and Python version (3.12 or 3.13).
- Starter package: typed settings from `.env` (pydantic-settings), a
  project exception hierarchy and standard-library logging setup, with tests.
- uv environment with a committed lock file and `.python-version`.
- poe tasks `lint`, `types`, `test`, `review` and `check`; CI runs `check`.
- Pre-commit hooks: Ruff, mypy strict, detect-secrets, pymarkdown, Vale,
  codespell, schema validation and zizmor.
- Coverage gate at 80% and sp-repo-review in CI.
- `integration` pytest marker: such tests are skipped by `poe test` and CI
  and run with `poe test-integration`.
- Dependabot for GitHub Actions, pre-commit hooks and uv.
- Template self-test workflow for each Python version.
- Decision records 0001 to 0007.

[Unreleased]: https://github.com/pavanmummasani/de-python-template/compare/v0.2.6...HEAD
[0.2.6]: https://github.com/pavanmummasani/de-python-template/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/pavanmummasani/de-python-template/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/pavanmummasani/de-python-template/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/pavanmummasani/de-python-template/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/pavanmummasani/de-python-template/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/pavanmummasani/de-python-template/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/pavanmummasani/de-python-template/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/pavanmummasani/de-python-template/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/pavanmummasani/de-python-template/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/pavanmummasani/de-python-template/releases/tag/v0.1.0
