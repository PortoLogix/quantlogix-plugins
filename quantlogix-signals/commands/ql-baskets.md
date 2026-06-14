---
description: Browse QuantLogix strategy baskets, or turn an investment theme into one
argument-hint: [theme name, e.g. "Quantum Computing" — or blank to list the catalog]
---

QuantLogix baskets for: **$ARGUMENTS**

- **If arguments are empty**: call `list_baskets` and present the curated catalog with each basket's constituents and live (hypothetical) track-record KPIs. Offer to open any one with `get_basket <slug>`.
- **If a theme name is given**:
  1. Optionally call `list_basket_themes` with the term as `search` to confirm the exact theme name.
  2. Call `resolve_theme_basket` with the theme. Present the basket: name, thesis, risk, equal-weight constituents, and the quota line it returns (used/cap for this month).
  3. **Theme resolution is tier-metered** (Free 5 / Starter 25 / Pro 100 / Institutional unlimited distinct themes per month). If it's refused for the cap, tell the user their plan's limit and that upgrading raises it — do NOT retry.

Always note: basket constituents are AI-selected and any trailing performance is a transparent backtest, not a live money-managed record. Not investment advice.
