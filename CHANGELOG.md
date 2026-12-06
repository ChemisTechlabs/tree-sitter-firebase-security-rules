# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/) and
versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- CI workflow (`.github/workflows/ci.yml`) running `just check` on pushes to main, `v*` tags and pull requests
- Release workflow (`.github/workflows/release.yml`) that gates on `just check`, builds `tree-sitter-firebase-rules.wasm`, and creates the GitHub release from `CHANGELOG.md` on `v*` tag pushes
- Pre-push release gate (`scripts/check-release.sh`, invoked by `just push`) validating tag-at-HEAD, CHANGELOG section, manifest versions and `just check` before pushing `v*` tags
- `scripts/generate-bindings.sh` to regenerate the parser and wasm binding before a release (`just bindings`)
- `queries/` as the canonical query source (brackets, highlights, indents, outline), synced to the Zed extension via `just sync-queries`
- `examples/` with sample `.rules` files and `test/corpus/` corpus tests
- `test/bench/bench.sh` parse-rate benchmark over `examples/` (zero ERROR/MISSING percentage plus bytes/ms)
- `oxlint` and `oxfmt` devDependencies backing the AGENTS.md lint/format gates

### Changed

- Bump dependencies and pin `tree-sitter-cli` to `^0.25.10` (ABI 15 line, aligned with the sibling grammars), with the `tree-sitter` peer dependency aligned to `^0.25.0`
- Sync the version and license manifests to `0.2.0` / `BSD-3-Clause` across `tree-sitter.json`, `package.json`, `Cargo.toml`, `Makefile` and `CMakeLists.txt`

### Fixed

- Grammar: allow multiple comma-separated arguments in function definitions (`function f(a, b)` previously failed to parse)
- Grammar: allow string keys throughout map literals (not just the first key)

## [0.2.0] - 2025-05-13

### Added

- Rebuild the grammar based on the official Firebase Security Rules docs (`feat: reestruct gramar based on oficial docs`)
- Generated parser and binding files (`feat: generate new grammar files`)
- `README.md` (`feat: create README.md`)
- Prettier formatter setup for the Zed editor (`chore: setup prettier formatter for zed editor`)

### Fixed

- Rule conflicts, precedences and paths in function calls (`fix: rule conflicts, precedences and path on function calls`)
- Precedence errors and missing syntax capture (`fix: precedence errors and missing syntax capture`)

### Changed

- Refactor the full `grammar.js` and re-initialize the project (`wip: refactor full grammar.js`, `refactor: re-initialize project`)
- Convert the license from BSD-2 to BSD-3-Clause and bump the version (`docs: convert LICENSE from BSD-2 to BSD-3 clause`, `chore: bump version and update from BSD-2 to BSD-3 version`)
- Update dependencies, including a `tar-fs` dev-dependency bump from 2.1.1 to 2.1.2 (`chore: update dependencies`, `build: update dependencies`, `chore(deps-dev): bump tar-fs from 2.1.1 to 2.1.2`)
- Add license documentation (`docs: add license`)

## [0.0.1] - 2024-10-18

### Added

- Initial grammar implementation (`chore: initial commit`) with rule definitions, a working parse tree, if-else statements and variable attribution statements (`feat: update definitions`, `feat: implement working tree`, `feat: add if-else statement`, `feat: add variable attibution statement`)
- Missing project files (`fix: add missing files`)
