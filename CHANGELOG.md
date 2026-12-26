# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-26

### Changed

- **Breaking:** API requests go to https://www.elvesora.com. Remove any override with the old address.
- **Breaking:** `limit`, `used` and `remaining` on `CreditMetadata` and `message` on `EnrichmentResult` are nullable. The API no longer returns balances. `consumedByRequest` is still required on success.

## [1.0.0] - 2026-08-03

### Added

- Initial framework-independent Company Enrichment client.
- Immutable enrichment results and credit metadata.
- Typed authentication, validation, usage-limit, idempotency-conflict, API, transport, and invalid-response exceptions.
- Idempotency-key support, configurable timeouts, and mocked contract tests.
