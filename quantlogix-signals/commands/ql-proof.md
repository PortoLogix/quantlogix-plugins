---
description: Show QuantLogix's verified, outcome-resolved signal track record
argument-hint: [sp500|all]
---

Show the QuantLogix **verified track record** — the audited proof the engine works.

1. Call the `quantlogix` MCP tool `get_track_record` (pass `universe` = `$ARGUMENTS` if the user specified `sp500` or `all`; default `sp500`).
2. Present the headline KPIs: win rate, average return, Sharpe, and open vs resolved signal counts.
3. Break it down by timeframe (DAY / SWING / LONG) and by sector where available.
4. Emphasize what makes this credible: every signal is logged immutably at issuance and resolved against live price — this is an audited record, not self-reported.

State plainly that past performance does not guarantee future results.
