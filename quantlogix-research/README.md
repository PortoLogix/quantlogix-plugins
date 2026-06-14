# QuantLogix Research

Due diligence that ships its own receipts.

- `/ql-dd NVDA` — a full bull/bear due-diligence brief with a BUY/HOLD/SELL verdict, produced by the `quantlogix-analyst` subagent from QuantLogix's full evidence set (signal, microstructure, 13F, earnings setup, news) and **anchored in the verified engine track record**.
- A `quantlogix-research` skill that teaches Claude the DD method: gather → balanced bull/bear → verdict → lead with proof.

The differentiator: every QuantLogix signal is logged at issuance and resolved against live price, so a DD here closes with the engine's *audited* hit rate on setups like the one in question — not just a thesis.

## Install

```
/plugin marketplace add PortoLogix/quantlogix-plugins
/plugin install quantlogix-research@quantlogix
```

On first use Claude connects to `https://quantlogix.ai/api/mcp` and you **sign in with your QuantLogix account** (OAuth). The deepest dimensions (microstructure, 13F, earnings setup, corporate events) require **Pro or Institutional**; the analyst degrades gracefully on free tier using the long-term signal, news, and the track record. See <https://quantlogix.ai/proof>.

## Honesty

A QuantLogix DD is a quantitative-model-driven analysis, **not personalized investment advice**. Earnings dates are estimates. 13F data is conviction context, not entry timing. Past performance does not indicate future results.

---

Part of the [QuantLogix plugin suite](https://github.com/PortoLogix/quantlogix-plugins).
