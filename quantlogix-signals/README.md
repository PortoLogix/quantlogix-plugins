# QuantLogix Signals

Live **5-factor stock signals**, a **verified track record**, screeners, **theme baskets**, market overview, macro & news — QuantLogix's markets-intelligence engine, inside Claude.

What you can do right away (free tier):

- `/ql-signal NVDA` — the 5-factor long-term signal, explained factor-by-factor
- `/ql-proof` — QuantLogix's **audited** signal track record (every call logged at issuance, resolved against live price)
- `/ql-baskets` — curated strategy baskets + theme baskets ("Quantum Computing" → a live basket)
- `/ql-market` — indices, VIX, and the FRED macro score
- `/ql-screen "Strong Buy tech under $50B"` — find candidates (full multi-criteria screener is Pro+)

Or just ask naturally — *"is AAPL a buy?"*, *"does QuantLogix actually work?"*, *"what's the macro setup today?"* — and Claude routes to the right tool.

## Install

```
/plugin marketplace add PortoLogix/quantlogix-plugins
/plugin install quantlogix-signals@quantlogix
```

On first use Claude connects to the QuantLogix MCP server at `https://quantlogix.ai/api/mcp` and opens a browser to **sign in with your QuantLogix account** (OAuth). The tools you can call are then gated by your subscription tier:

| Tier | Unlocks |
|---|---|
| **Free** | Long-term 5-factor signal, verified track record, news & sentiment, market overview, macro, signal rankings, IPO calendar, crypto, quotes, basket catalog, and 5 theme baskets/month |
| **Starter** | 25 theme baskets/month |
| **Pro** | + day & swing signals, microstructure, the multi-criteria `screener`, 13F holders, earnings setup, corporate events, FX, options flow, and 100 theme baskets/month |
| **Institutional** | + unlimited theme baskets and higher rate limits |

No QuantLogix account yet? Create one (free) at <https://quantlogix.ai>.

### Prefer an API key over sign-in?

The same tools are available via QuantLogix's `ql_…` API keys at `https://quantlogix.ai/api/mcp/v1`. Generate a key on your [profile](https://quantlogix.ai/profile), then point an MCP client at that URL with `Authorization: Bearer ql_…`. See <https://quantlogix.ai/mcp-docs>.

## Honesty

Signals and basket performance are **quantitative model outputs / backtests — not guarantees and not personalized investment advice**. Basket constituents are AI-selected; trailing performance shown is a transparent backtest, not a live money-managed record. Past performance does not indicate future results.

---

Part of the [QuantLogix plugin suite](https://github.com/PortoLogix/quantlogix-plugins). Docs: <https://quantlogix.ai/mcp-docs>
