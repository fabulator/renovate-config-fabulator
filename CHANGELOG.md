# Change Log
All notable changes to this project will be documented in this file.

## v1.13.0 (2026-12-01)
### Added
- [87e66d7](https://github.com/fabulator/renovate-config-fabulator/commit/87e66d72bdc83c85472fd9efaab9b050774a1116) Support for private packages from GitHub Packages registry (#32)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v1.12.0 (2026-11-26)
### Changed
- [afeb51d](https://github.com/fabulator/renovate-config-fabulator/commit/afeb51d89e672494eff15006a8633e192b4f51b8) Run lock file maintenance monthly without minimum release age (#31)

Lock file maintenance has no release timestamp, so minimumReleaseAge kept
the renovate/stability-days check pending forever and the PR never merged.

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v1.11.0 (2026-11-24)
### Changed
- [7d02d3d](https://github.com/fabulator/renovate-config-fabulator/commit/7d02d3d3c89223d413752ae5b0e61a26a4924c6c) Prevent Renovate from updating TypeScript to version 7 (#30)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v1.10.1 (2026-11-24)
### Fixed
- [8be226a](https://github.com/fabulator/renovate-config-fabulator/commit/8be226a0f5d4fdd0eb84bb7894399b11f5eb9b98) Keep Renovate PR titles unchanged and publish via trusted publishing (#28)

- disable semanticCommits and commitMessageLowerCase so PR titles keep the
  "Changed: Update ... " format (Renovate auto-detected semantic
  commits and lowercased NO_RELEASE to no_release)
- config:base -> config:recommended, stabilityDays -> minimumReleaseAge
- renovate 44, semantic-release-config-fabulator 8 (npm trusted publishing via OIDC),
  commitlint-config-fabulator 6, eslint-config-fabulator 6 + ESLint 10 flat config
- tests run on node:test (renovate is ESM only), jest removed
- workflow: id-token: write, persist-credentials: false, checkout/setup-node v7,
  Node.js 26.13.1, release only on master, concurrency, timeout, full git history
- regenerate package-lock.json

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v1.10.0 (2022-04-02)
### Changed
- [4fa86aa](https://github.com/fabulator/renovate-config-fabulator/commit/4fa86aaa870b4574923f153037633b01af1312b9) Do not release changes in Github flow

## v1.9.0 (2022-04-02)
### Changed
- [66b07ee](https://github.com/fabulator/renovate-config-fabulator/commit/66b07eee84dd884cc10ac20b01b98472157532bb) Do not release lock file updated.

## v1.8.0 (2022-02-06)
### Changed
- [b61e606](https://github.com/fabulator/renovate-config-fabulator/commit/b61e606fd5e75236fc9d97947db3965c90e7af45) Disable renovate dashboard.

### Added
- [d375721](https://github.com/fabulator/renovate-config-fabulator/commit/d375721b0c04a7c8a3b99c3f404d0cd7fe88e846) Dependency dashboard

## v1.7.5 (2020-09-19)
### Fixed
- [533d0cf](https://github.com/fabulator/renovate-config-fabulator/commit/533d0cfc9f2bdc271ea74810c6a44e8f88b0863c) Automerge for lock

## v1.7.4 (2020-09-13)
### Fixed
- [0fc0d1c](https://github.com/fabulator/renovate-config-fabulator/commit/0fc0d1c3df83be8598acda7b50f92e458315b5e6) Update lock file also.

## v1.7.3 (2020-09-12)
### Fixed
- [d107eb5](https://github.com/fabulator/renovate-config-fabulator/commit/d107eb52c58b5ad89fc1aa115f6cd0edf3ba39ed) Do the lock maintenence only one a week

## v1.7.2 (2020-09-12)
### Fixed
- [bf8209f](https://github.com/fabulator/renovate-config-fabulator/commit/bf8209fd8fc027ee98224fcd677c2346afec9714) Set for automerge

## v1.7.1 (2020-09-12)
### Fixed
- [df50c4a](https://github.com/fabulator/renovate-config-fabulator/commit/df50c4a3250ea24b67d9b39bbe039fbf0be4f74e) Schedule for maintain

## v1.7.0 (2020-09-12)
### Changed
- [3a609c7](https://github.com/fabulator/renovate-config-fabulator/commit/3a609c7c2a349be078589a7d0e7b26b53c8a3355) Enable lock file maintain

## v1.6.0 (2020-07-25)
### Changed
- [446feb1](https://github.com/fabulator/renovate-config-fabulator/commit/446feb15d057e69ca26ba8a7b7db348f8fb03b1b) Update strategy

## [1.5.0] 2020-05-23
### Changed
- [ba1ff5a](https://github.com/fabulator/renovate-config-fabulator/commit/ba1ff5a0c80484f0f158a9949f02d364bb2a4536) Update packages

### Fixed
- [ba1ff5a](https://github.com/fabulator/renovate-config-fabulator/commit/ba1ff5a0c80484f0f158a9949f02d364bb2a4536) Linter
- [ba1ff5a](https://github.com/fabulator/renovate-config-fabulator/commit/ba1ff5a0c80484f0f158a9949f02d364bb2a4536) Updating patch releases

## [1.4.0] 2019-11-09
### Changed
- [248569e](https://github.com/fabulator/renovate-config-fabulator/commit/248569e61fa37b14541d27c0479ead6cc8ab8e6f) Stability days => 1
- [248569e](https://github.com/fabulator/renovate-config-fabulator/commit/248569e61fa37b14541d27c0479ead6cc8ab8e6f) Keep config in package.json
- [248569e](https://github.com/fabulator/renovate-config-fabulator/commit/248569e61fa37b14541d27c0479ead6cc8ab8e6f) Range strategy to update lock file.

## [1.3.0] 2019-10-24
### Fixed
- [6b8be69](https://github.com/fabulator/renovate-config-fabulator/commit/6b8be6905ced8569873e2566d343acef23a22a8e) Deploy on change of bulding packages.

### Changed
- [6a39eff](https://github.com/fabulator/renovate-config-fabulator/commit/6a39eff82f6ca43dd6fda7883afd1b91f4afd710) Update dev dependency @socifi/eslint-config to ^2.10.0 
- [f34cd6e](https://github.com/fabulator/renovate-config-fabulator/commit/f34cd6e51011bcfc3c72d86d0d183baab11305b9) Update dev dependency semantic-release-config-fabulator to ^1.3.2 

## [1.2.1] 2019-10-20
### Fixed
- [eefec2c](git+https://github.com/fabulator/renovate-config-fabulator/commit/eefec2c87ad4f70015e34ae85431fcf9820f3edc) Readme badge
- [eefec2c](git+https://github.com/fabulator/renovate-config-fabulator/commit/eefec2c87ad4f70015e34ae85431fcf9820f3edc) Remove travis ci

## [1.2.0] 2019-10-20
### Added
- [71ab7ee](git+https://github.com/fabulator/renovate-config-fabulator/commit/71ab7ee3c8a3022ced9e7ce68c37da2ca3e606b8) Automatic semantic releasing
- [2d616df](git+https://github.com/fabulator/renovate-config-fabulator/commit/2d616dfb42c6af0430841c6d8f40d7ec3b30f382) Commitlinter

### Changed
- [2d616df](git+https://github.com/fabulator/renovate-config-fabulator/commit/2d616dfb42c6af0430841c6d8f40d7ec3b30f382) Commit messages to enable automaticky packages publishing

### Other
- [8afe1b1](git+https://github.com/fabulator/renovate-config-fabulator/commit/8afe1b18e90b7169f8f780263d2eb891ce77c795) Update dependency renovate to v17 (#11)

* Update dependency renovate to v17

* Update test.js
- [f661670](git+https://github.com/fabulator/renovate-config-fabulator/commit/f661670fe4cc2e14fbcd8feb981c09f56fae5f27) Update dependency renovate to v16 (#10)
- [0d719c0](git+https://github.com/fabulator/renovate-config-fabulator/commit/0d719c04030e919074119059f6f24040cb6c432f) Update dependency renovate to v15 (#9)
- [9130549](git+https://github.com/fabulator/renovate-config-fabulator/commit/9130549489d3d6424cf6c565df982767fef4eb09) Update dependency renovate to v14 (#8)
- [476e430](git+https://github.com/fabulator/renovate-config-fabulator/commit/476e43050ed68703a80dd122324e5d27702dea4b) Update dependency jest to v24 (#7)

## [0.1.0] - 2019-10-19
Project start
