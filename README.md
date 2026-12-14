# QuantLogix Plugins for Claude

QuantLogix's markets-intelligence engine — **live 5-factor stock signals, a verified track record, screeners, theme baskets, and multi-agent research** — packaged as Claude Code plugins. Add one marketplace, install the plugin that fits you.

```
/plugin marketplace add PortoLogix/quantlogix-plugins
/plugin install quantlogix-signals@quantlogix      # traders
/plugin install quantlogix-quant@quantlogix        # quant devs / agent builders (Pro+)
/plugin install quantlogix-research@quantlogix     # analysts — full bull/bear DD
/plugin install quantlogix-banker@quantlogix       # deal teams — precedents, buyers, valuation (Institutional)
```

| Plugin | For | Highlights |
|---|---|---|
| **[quantlogix-signals](./quantlogix-signals)** | Traders | `/ql-signal`, `/ql-proof`, `/ql-screen`, `/ql-baskets`, `/ql-market` + a signal-interpretation skill. Free tier works out of the box. |
| **[quantlogix-quant](./quantlogix-quant)** | Agent builders (Pro+) | A `quant-workflow` subagent (screen → enrich → verify) + the full Pro+ tool grammar. |
| **[quantlogix-research](./quantlogix-research)** | Analysts | A `quantlogix-analyst` due-diligence subagent + `/ql-dd`, anchored in the verified record. |
| **[quantlogix-banker](./quantlogix-banker)** | Deal teams | Precedents, likely buyers, banker pack data and an implied valuation range with sources, via `get_banker_suite` + `/ql-buyers`, `/ql-precedents`. Institutional. |

## How it works

Each plugin connects to the QuantLogix MCP server at `https://quantlogix.ai/api/mcp`. On first use Claude opens a browser to **sign in with your QuantLogix account** (OAuth) — then every tool is gated by your subscription tier:

- **Free** — long-term 5-factor signal, the verified track record, news & sentiment, market overview, macro, signal rankings, IPO calendar, crypto, quotes, the basket catalog, and 5 theme baskets/month.
- **Pro / Institutional** — day & swing signals, microstructure, the multi-criteria screener, batch signals, 13F holders, earnings setup, corporate events, FX, options flow, and more theme baskets.

No QuantLogix account? Create one (free) at <https://quantlogix.ai>. Prefer an API key over sign-in? The same tools are at `https://quantlogix.ai/api/mcp/v1` with a `ql_…` key from your [profile](https://quantlogix.ai/profile). Full docs: <https://quantlogix.ai/mcp-docs>.

## Honesty

All signal, basket, and research output is **quantitative-model-driven / backtested — not guarantees and not personalized investment advice**. Basket constituents are AI-selected; trailing performance shown is a transparent backtest, not a live money-managed record. Past performance does not indicate future results.

## License

These plugins are clients to the QuantLogix service. Use is governed by the [QuantLogix Terms](https://quantlogix.ai/terms). See [LICENSE](./LICENSE).
