<!-- SPDX-FileCopyrightText: 2025 Milos Vasic -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-03-06

### Added
- Initial release extracted from Yole monolith
- `StorageConfig` - Sealed class hierarchy with 8 protocol-specific configuration variants (WebDAV, FTP, SFTP, SMB, Google Drive, Dropbox, OneDrive, Git)
- `StorageType` - Enum with display names, default ports, and capability flags
- `StorageInfo`, `QuotaInfo`, `FileInfo` - Data classes for storage metadata
- Immutable configuration modification via `withEnabled()`, `withPriority()`, `withMetadata()`
- Full kotlinx-serialization support for all config types
- Kotlin Multiplatform support (Android, Desktop/JVM, iOS, Wasm/JS)
- Comprehensive test suite
- CI/CD via GitHub Actions

### Infrastructure
- Gradle build with version catalog
- Kover code coverage
- SPDX license headers (Apache-2.0)
