# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- changelog.md and the template for the project.
- .clang-tidy and .clang-format configuration files.
- [cmake] added function to set compiler warnings for targets.
- [cmake] added option to enable compiler warnings as errors.

### Changed

- [cmake] switched to C++20 standard in the project configuration.
- [ci] update vcpkg to 2026.07.27
- [cmake] raised minimum required CMake version to 3.24
- [cmake] switched to using FetchContent_MakeAvailable for spdlog instead of manual population.

### Deprecated

- Features that will be removed in upcoming releases.

### Removed

- Features removed in this release.

### Fixed

- Bug fixes in progress.

### Security

- Vulnerability fixes in progress.

## v2025.09.17 - Initial release 17/09/2025

### Added

- first skeleton of the project with working CI and CMake configuration, and testing
