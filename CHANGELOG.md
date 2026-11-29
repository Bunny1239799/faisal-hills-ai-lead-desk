# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[semantic versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-11-23

Repository presentation release. No application behaviour changed.

### Added

- `LICENSE` — all rights reserved; published for portfolio and evaluation.
- `SECURITY.md` — private reporting, and the three promises a report is
  measured against: no untraceable figure, no unattended send, no dealer data
  exposure.
- `CONTRIBUTING.md` — development setup and the five guarantees that must
  survive any change.
- Issue forms for bug reports and questions, with security routed away from
  public issues; a pull-request template with a guarantee checklist.

### Changed

- `README.md`: status badges, clone-based quick start, accurate certification
  status, author and license sections; release badge now tracks the latest
  release.

## [1.0.0] - 2026-11-22

First certified release.

### Added

- Turn pipeline: normalise, qualify across three turns (size, budget, timeline),
  policy route, price resolution, draft composition.
- Approved-master-only pricing with a served fingerprint (row count and
  observation-date range) shown on every page.
- Fact guard, claim guard and traceability check on every reply; untraceable
  numbers are detached and the turn escalates to a human.
- Surface-completeness test: every API route is walked and proven guarded.
- Versioned inventory workspace: upload, validate, review, activate, rollback.
- Lead pipeline with stages, scores and site-visit requests; unmet demand log;
  pilot feedback capture; follow-up queue (drafts only); weekly owner report.
- Offline location map with bundled Leaflet and local tiles.
- Live `System status` view and `/api/system-status` with per-component
  verified labels and counts computed at request time.
- Exact transcript replay, including the verified options of each turn.

### Verified

- 1,189 offline tests passing, 0 failed; clean repository tree; no paid API,
  no cloud call, no API key required.

[1.0.1]: https://github.com/Bunny1239799/faisal-hills-ai-lead-desk/releases/tag/v1.0.1
[1.0.0]: https://github.com/Bunny1239799/faisal-hills-ai-lead-desk/releases/tag/v1.0.0
