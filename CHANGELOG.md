# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1](https://github.com/deboa-client/deboa-ws/compare/v0.2.0...v0.2.1) - 2026-12-15

### Fixed

- *(deps)* bumped deboa version

### Other

- ignore some files by workflows
- installed cargo-nextest correctly
- install newer version of cargo-nextest
- additional workflow fixes
- added security related workflows, pinned existing ones to version commit tag
- fix feature selection for cargo-semver-check

## [0.2.0](https://github.com/deboa-client/deboa-ws/compare/v0.1.0...v0.2.0) - 2026-12-06

### Other

- fix semver check features
- do not publish all features
- fix wrong bump
- updated pre-commit hooks
- bump deps versions
- make use of async-lock Mutex
- added releaze-plz workflow
- *(deps)* update rust crate hyper to v1.13.0
- *(deps)* update rust crate pin-project-lite to v0.2.18
- fix default feature  flag
