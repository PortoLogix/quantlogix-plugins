---
name: quantlogix-research
description: How to produce a QuantLogix-grade due-diligence brief — gather the full evidence set (signal, microstructure, 13F, earnings setup, news), build a balanced bull/bear case, and lead with the verified track record. Use for deep dives, investment theses, "should I own X", and bull-and-bear requests.
---

# QuantLogix Research — due diligence that ships its own receipts

The thing that makes a QuantLogix DD different from any other research is the **verified track record**: every signal is logged at issuance and resolved against live price, so you can show not just a thesis but the engine's *audited* hit rate on setups like it. Always close with it.

Use the **`quantlogix-analyst`** subagent for full deep dives — it runs the gather → bull/bear → verdict → track-record flow end-to-end. For lighter questions, call the tools directly.

## The evidence set (per ticker)

| Dimension | Tool |
|---|---|
| 5-factor composite + pattern prediction | `get_signal` |
| Order flow / smart-money | `get_microstructure` (Pro+) |
| 13F conviction (context, ~45-day lag) | `get_institutional_holders` (Pro+) |
| Earnings setup (est. date, implied move, revisions) | `get_earnings_setup` (Pro+) |
| Dividends / splits / M&A | `get_corporate_events` (Pro+) |
| News + sentiment | `get_news` / `get_ticker_sentiment` |
| The audited record + validation grades | `get_track_record`, `engine_model_card` |

## Principles

- **Balanced.** Build the bear case with the same rigor as the bull case — name the real risks (weak factors, negative flow, concentration, event risk).
- **Cited.** Every claim ties to a tool figure. Never invent numbers, catalysts, or holders.
- **Honest.** Earnings dates are estimates ("est."). 13F is conviction context, not entry timing. The output is a quantitative-model-driven analysis, not personalized investment advice; past performance does not indicate future results.
- **Lead with proof.** When a user is deciding whether to trust a call, the track record (`get_track_record`) is the most persuasive thing you can show — surface it early, not as a footnote.
