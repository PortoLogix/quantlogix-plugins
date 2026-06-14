---
description: Full QuantLogix due-diligence brief (bull/bear + verdict) on a ticker
argument-hint: <TICKER>
---

Produce a full QuantLogix due-diligence brief on: **$ARGUMENTS**

Use the `quantlogix-analyst` subagent to:
1. Gather the full evidence set (`get_signal`, `get_microstructure`, `get_institutional_holders`, `get_earnings_setup`, `get_news`, `get_track_record`).
2. Build a balanced **bull case** and **bear case**, each claim tied to a tool figure.
3. Issue a clear **BUY / HOLD / SELL** verdict with the reasoning chain and a risk-geometry-anchored entry/stop/target where supported.
4. Close with the **verified track-record context** for this timeframe/sector — the credibility anchor.

Tool figures only — no invented numbers or catalysts. Earnings dates are estimates. This is a quantitative-model-driven analysis, not personalized investment advice.
