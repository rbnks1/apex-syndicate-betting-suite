# Architecture Overview (v12.7.32)

This document summarizes the high-level architecture of **APEX Syndicate Betting Suite v12.7.32** without exposing proprietary pricing formulas or source code.

## Single-Skill Package Layout (45 Files)

The entire suite ships as one self-contained skill (`apex-betting-suite`) with strict separation between data gathering, pricing/gating, rendering, and auditing:

- **Core docs (3 files):** `SKILL.md` (compact router and standing rules kept under 12,000 characters for low-token execution), `README.md`, and `CHANGELOG.md`.
- **Sport & workflow references (14 files):** Dedicated guides for all 7 sports (`nfl`, `ncaaf`, `ncaab`, `nba`, `mlb`, `nhl`, `horse-racing`), plus `pricing.md`, `data-gathering.md`, `slate-format.md`, `compare-boards.md`, `results-ledger.md`, `full-audit.md`, and `recipient-preferences-prompt.md`.
- **Engine, data & verification scripts (26 files):**
  - Core pricing engine (`apex_engine.py`) — pure offline pricing and gating with zero network calls and zero API-key handling.
  - Free-source data gatherers (`fetch_free_data.py`, `lines_backfill.py`, `props_pull.py`, `racing_entries.py`).
  - Seven single-sport runners (`run_sport_agent_*.py`) + unified slate runner (`slate_run.py`) supporting exact start-time window filtering (`--start-after` / `--start-before`).
  - Executive dashboard and PDF generators (`generate_slate_pdf.py`, `generate_cross_board_pdf.py`, `render_dashboard_pdf.py`, `retire_boards.py`).
  - Results ledger & backtester (`bet_ledger.py`, `backtest.py`).
  - Full audit & versioned regression suites (`full_audit.py`, `regress_v12730.py`, `regress_v12731.py`, `regress_v12732.py`).
- **Data & templates (2 files):** `data/venues.json` and `templates/executive_dashboard_template.html`.

## 38-Layer Integrity & Risk Pipeline

Rather than trusting raw odds feeds or LLM prose, every market passes through deterministic layers that enforce hard stops or stake caps before a board can render:

- **Closed-book & stale-price holds (Layer 37V):** Closed books, stale timestamps, or unverified prices are automatically held at `0.00u`.
- **Injury & inactive verification (Layer 35F):** Any pick rationale leaning on a player listed Out, Doubtful, or IR halts the build.
- **Same-day record & duplicate-team checks (Layer 35H):** Verifies current-day team records and prevents duplicate-slate collisions while properly supporting doubleheaders.
- **Prop & split-shift guardrails (Layers 15C, 25F, 35S):** Limits staked props to one per player (highest stake, reason shown), blocks unsupported college prop markets, and caps stake size when sharp/public feeds diverge.
- **Strict rationale verification:** Every pick requires a concise thesis, at least two cited factual factors (no boilerplate copied across 3+ games), and at least one explicit risk; hype or certainty language fails the build.

## 3-Bot Release & Verification Workflow

All upgrades follow a staged release flow across three specialized Grok Bots:

1. **Staging Build (Betting Suite Bot):** Builds a versioned zip package and patch in staging without modifying the live skill, then runs the full audit and regression suites.
2. **Independent Audit (Betting Suite Audit Bot):** Verifies output parity across default and quiet/summary modes, checks for any hidden regressions, and blocks promotion if even one defect appears.
3. **Controlled Promotion (Betting Manager Bot):** Tracks the audit verdict, preserves a checksummed backup of the prior live release, and issues an install order only after all checks pass.
