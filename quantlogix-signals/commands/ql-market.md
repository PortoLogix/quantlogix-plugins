---
description: QuantLogix market + macro snapshot (indices, VIX, FRED macro score)
---

Give a QuantLogix market & macro snapshot.

1. Call `get_market_overview` (S&P 500, Nasdaq, Dow, Russell 2000, VIX — levels + intraday change).
2. Call `get_macro` (the 24 FRED indicators + the composite 0–100 macro sentiment score the signal engine uses for its ±5 macro adjustment).
3. Summarize: how the major indices are doing today, where the VIX sits, and what the macro score implies for the signal engine's environment (risk-on vs risk-off). Keep it tight — a desk-style read, not an essay.

Use only the tool figures; don't invent levels.
