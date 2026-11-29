# Changelog

All notable changes to `n8n-saas-license-seat-utilization-sprawl-auditor` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-29

### Added
- Daily `07:00 UTC` schedule trigger and authenticated `POST` webhook (`/webhook/saas-seat-sprawl-auditor`) with optional `fixture_seat_records` support.
- Configuration validator (`Load & Validate Seat Sprawl Config`) enforcing `SANDBOX_MODE=true` by default and normalizing multi-tool seat costs, renewal dates, and inactivity thresholds (`>30` days default).
- Multi-platform seat and login extractor (`Fetch Seats & Logins Across SaaS Stack`) covering HubSpot, Smartlead, Clay, Slack, and Gong with retry and backoff.
- Utilization analyzer (`Audit Seat Utilization & Flag >30d Inactive`) computing `days_since_login`, downgrade candidates, renewal proximity, and monthly/annual savings.
- Sandbox-safe downgrade review dispatcher (`Prepare Downgrade Review & Guarded Dispatch`), guarded Slack digest (`Post Slack Sprawl Audit Digest`), and final report node (`Finalize Seat Sprawl Audit Report`).
- Complete repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).