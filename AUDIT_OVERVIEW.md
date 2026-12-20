# Automated Audit & Verification Overview (v12.7.32)

Every APEX Syndicate build is verified by an automated audit harness (`full_audit.py`) and versioned regression suites before it is eligible for installation.

## Latest Verified Staging Build Results (`v12.7.32-rev6`)

| Suite / Check | Result | What It Verifies |
|---|---:|---|
| Full test suite | **2,591 / 2,591 PASS** | End-to-end pricing, gating, formatting, ledger, backtest, and static integrity checks |
| `regress_v12732` | **141 / 141 PASS** | Version-specific regression suite (includes offline mock checks across NFL, NCAAB, and NHL plus summary/default parity checks) |
| Legacy regression sets | **35 / 35** & **17 / 17 PASS** | Backward compatibility on historical edge cases |
| Negative controls (`neg34`) | **14 / 14 PASS** | Ensures malformed inputs, missing rationales, and bad feeds fail loudly instead of passing silently |
| Saved board parity (`--boards`) | **63 / 63 PASS** | Identical verdicts on saved slates across both default and `--quiet` execution modes |

## Key Enforced Audit Gates

The automated audit fails a build immediately if any of the following occur:

- **Zero Secrets / Zero Hardcoded Keys:** Scans every file in the 45-file package to confirm no API keys, tokens, or key-like strings exist anywhere in code, docs, or templates.
- **No Network Calls in the Engine:** Confirms `apex_engine.py` remains strictly deterministic and offline (all live pulls are isolated to `fetch_free_data.py` and companion pull scripts).
- **No Invented Defaults:** Fails if any dashboard or script synthesizes missing feeds, defaults weather (e.g., 70°F / 0 mph), invents fallback probabilities, or attaches unverified source links.
- **Whole-Word Side & Team Parsing:** Prevents substring false positives on player/team names (e.g., names containing "Over"/"Under" or overlapping team codes like `SC` vs `USC`).
- **Single-Sport Dashboard Integrity:** Verifies filled dashboard templates contain no leftover placeholder tokens, no cross-sport switcher leaks, and no stale slate dates.
