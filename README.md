# APEX Syndicate Betting Suite (v12.7.32)

> **Public Showcase Repository** — High-level overview, architecture, and automated audit summary of Robert Broccoli's self-built sports betting suite. The proprietary 38-layer pricing engine source code and live data scripts remain private.

Built with **Grok Bot** using a three-bot build, release management, and independent audit pipeline.

## What It Is

**APEX Syndicate Betting Suite v12.7.32** is a 38-layer sports betting pricing engine, executive dashboard generator, and automated verification suite packaged as a single reusable skill (`apex-betting-suite`, **45 files**).

It runs **seven single-sport agents** on one shared pricing engine and one shared executive dashboard template:
- **NFL**
- **NCAAF** (College Football)
- **NCAAB** (College Basketball)
- **NBA**
- **MLB**
- **NHL**
- **Horse Racing**

## Core Capabilities

- **Zero Paid API Keys Required:** Pulls live odds, openers, ticket/handle splits, sharp anchors from Pinnacle's public guest feed, prediction-market pricing from **Kalshi**, **Polymarket**, and **Gemini**, plus weather, injury reports, and game logs from free public sources.
- **Executive Slate Dashboards & PDFs:** Generates single-sport executive HTML dashboards and printable slate PDFs with per-pick rationale cards (thesis, cited factual factors, and explicit risks).
- **Cross-Board PDF Comparison:** Compares generated boards against external boards (PDF, HTML, JSON, CSV, or screenshot) to highlight matches, splits, and weather/injury holds.
- **Results & CLV Ledger:** Logs boards, grades completed bets, tracks Closing Line Value (CLV) and ROI (including prediction-market contract payouts), and supports calibration and refits.
- **Backtesting:** Tests sport-specific constants (such as NFL hook and weather adjustments) across multi-season historical slates.
- **Full Automated Audit (`full audit`):** Runs **2,591 automated tests** and integrity gates before any build is eligible for installation.

## Built With a 3-Bot Grok Bot Pipeline

1. **Betting Suite Bot** — Builds, upgrades, and runs the 45-file suite and regression suites in isolated staging packages.
2. **Betting Manager Bot** — Coordinates release handoffs, staging verification, and install orders.
3. **Betting Suite Audit Bot** — Independently audits every staged build for parity, regression safety, and integrity compliance before any release can be promoted to live.

## Documentation in This Showcase

- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — High-level package layout, 38-layer safety design, and 3-bot release workflow.
- [`AUDIT_OVERVIEW.md`](./AUDIT_OVERVIEW.md) — Automated test suite breakdown (2,591 passing tests) and enforced integrity gates.

---

*Built by Robert Broccoli ([@KNNOBBERR](https://x.com/KNNOBBERR) · [github.com/rbnks1](https://github.com/rbnks1)).*
