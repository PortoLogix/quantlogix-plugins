---
description: Get the QuantLogix 5-factor signal for a stock or ETF and explain it
argument-hint: <TICKER> [day|swing|long]
---

Get the QuantLogix signal for: **$ARGUMENTS**

1. Parse the ticker and optional horizon from the arguments (default to **long-term** if no horizon is given).
2. Call the matching `quantlogix` MCP tool:
   - long → `get_signal`
   - day → `get_day_signal` (Pro+)
   - swing → `get_swing_signal` (Pro+)
3. Present: the label + composite score (0–100) with its gauge band, the per-factor breakdown (which factors drove the score), the macro/regime adjustment if present, and the pattern-prediction win rates if available.
4. Add one line on the live price + today's change.
5. If a Pro+ tool returns an upgrade message, relay it plainly and offer the free long-term `get_signal` instead.

Be specific about what's driving the score; never invent numbers. End with the one-line disclaimer that this is a quantitative model output, not personalized investment advice.
