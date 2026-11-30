# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-30

### Added
- Monthly schedule trigger (`0 3 1 * *`) and manual execution trigger for HubSpot CRM schema profiling.
- Custom property discovery and filtering across `contacts`, `companies`, and `deals`, excluding system, read-only, and calculated properties.
- Batched CRM record sampling (`75` properties per search batch) with synthetic `zzz_TEST_` record filtering.
- Fill-rate calculation (`DEAD_FIELD`, `LOW_FILL`, `HEALTHY`) and Jaccard token similarity scoring for duplicate property deprecation candidates.
- Dry-run safety gate (`DRY_RUN=true` default), structured Markdown telemetry report generator, and optional Slack summary notification gate.