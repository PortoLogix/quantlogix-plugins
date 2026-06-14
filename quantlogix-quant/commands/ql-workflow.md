---
description: Run the QuantLogix screen -> enrich -> verify pipeline on your criteria
argument-hint: <criteria, e.g. "oversold healthcare with smart-money buying">
---

Run the QuantLogix quant pipeline for: **$ARGUMENTS**

Use the `quant-workflow` subagent to:
1. **Screen** the universe into a shortlist matching the criteria (via `screener`, or `get_signal_rankings` if screener is tier-gated).
2. **Enrich** the shortlist — `batch_signals` for all, then the dimension the criteria imply (microstructure / 13F / options flow / earnings setup) for the top names.
3. **Verify** against `get_track_record` so the result is grounded in the engine's audited historical performance.

Return a ranked, evidence-backed candidate table + the track-record context. Tool outputs only — no invented tickers or numbers. Quantitative model outputs, not personalized investment advice.
