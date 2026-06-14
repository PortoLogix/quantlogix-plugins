---
description: Screen the QuantLogix universe by signal + fundamentals (natural language)
argument-hint: <criteria, e.g. "Strong Buy tech under $50B, score >= 70">
---

Screen the QuantLogix universe for: **$ARGUMENTS**

1. Translate the natural-language criteria into `screener` (Pro+) MCP arguments:
   - `signal` (CSV of Strong Buy/Buy/Neutral/Sell/Strong Sell), `min_score`/`max_score`,
   - `sector` (CSV GICS), `cap` (mega/large/mid/small/micro),
   - `min_price`/`max_price`, `min_market_cap`/`max_market_cap` (raw USD), `min_change`/`max_change`,
   - `sort` (score|change|market_cap|price), `order`, `limit`.
2. Call `screener`. If it returns an upgrade message (free/under-tier), fall back to `get_signal_rankings` (free) for a quick top-N by signal and tell the user the full screener is Pro+.
3. Present the matches as a compact table: ticker · name · sector · signal · composite score · price · change% · market cap. Note `total_matched` vs the count returned.

Don't invent tickers or numbers — only show what the tool returns.
