<div align="center">

# gcal-utilities

**A small, opinionated toolkit for doing useful things with Google Calendar — from the command line and from Claude Code.**

![language](https://img.shields.io/badge/Python-3.9%2B-blue)
![api](https://img.shields.io/badge/Google%20Calendar-API%20v3-green)
![skill](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)
![status](https://img.shields.io/badge/status-actively%20maintained-brightgreen)

</div>

---

## What it does

Google Calendar is great at showing you your schedule and terrible at letting you *analyze* it. `gcal-utilities` is a set of Python CLIs and a Claude Code skill that fill that gap — batch-editing visibility, copying events between accounts, and (the headline feature) counting days.

## The utilities

- **`count-days`** — a Claude Code skill built on top of a day-tagging convention (`MCOUNT-Work-IT`, `BCOUNT-Other`, etc.). It validates tiling (no gaps, no overlaps), counts days by country and work-type, enumerates trips, flags stray tags, and produces a structured Markdown report. Originally built for personal Italy-residency day tracking — generalizable to any "where was I when" workflow.
- **Visibility manager** — find every event in a date range and bulk-change it between public, private, or default.
- **Event search & CSV export** — query events with coverage statistics (unique days, overlap detection) and export to CSV.
- **Cross-account event copy** — sync events between two Google accounts with timezone-aware date handling.
- **Markdown reporting** — turn JSON day-count data into tiled reports with trip inference, monthly/quarterly breakdowns, and data-quality flags.

## Stack

| Layer       | Tech                                              |
| ----------- | ------------------------------------------------- |
| Language    | Python 3.9+ (`zoneinfo`)                          |
| API         | Google Calendar API v3, OAuth 2.0                 |
| Libraries   | `google-auth`, `google-auth-oauthlib`, `google-api-python-client` |
| CLI         | `argparse` with interactive fallbacks             |
| Reports     | JSON → Markdown, CSV exports                      |
| Integration | Claude Code skill (`count-days`)                  |

## Architecture

A collection of standalone scripts, deliberately. Each one handles its own OAuth flow, its own argument parsing, and its own output. No shared framework, no build system — just focused tools.

Day-counting is split into a two-step pipeline (extract → report) so the extracted data is reproducible and the report format can evolve without re-hitting the API.

## Status

**Actively maintained.** Recent work unified the report format, renamed `MCOUNT` tagging conventions, and added event-by-event detail sections. All reports in the `reports/` directory use an `_as_of_<date>` naming convention so past snapshots stay immutable.

## Why the source is private

This repo is a public-facing description of tools that do things like enumerate personal calendar events and cross-account event copies. The source lives in a private repository because the OAuth and per-calendar logic is entangled with specific personal accounts. Reach out below if you'd like to adapt these patterns for your own workflow.

## Coming soon to this repo

- [ ] Sample redacted report output
- [ ] Architecture diagram of the extract → report pipeline
- [ ] Write-up: "counting residency days so a government will believe you"
- [ ] Claude Code skill installation instructions (if generalized)

## Contact

**Mark Porter** — [@marklovestech](https://github.com/marklovestech) · <mark@bonnieandmark.com>
