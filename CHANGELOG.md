# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] - 2026-12-03

### Added
- `domain-inventory-dashboard`: builds a domain inventory page that tags every sending domain
  by brand, purpose and status and shows its health in one table. Ships a no key DNS and
  blocklist check, sending tool connectors, a Next.js and Supabase starter app, a Google Sheet
  version, sample data, tests and a template image. Catalog version stays 2.1.0.

## [1.0.0] - 2026-06-30

### Added
- Initial public release of 4 skills: icp-definition-builder, cold-email-structure-checker, domain-health-precheck, hiring-signal-spotter.
- MIT license for the repository and each skill.
- Plugin marketplace manifest at `.claude-plugin/marketplace.json` listing all 4 skills.
