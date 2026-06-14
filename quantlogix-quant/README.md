# QuantLogix Quant

The **Pro+ quant surface** for building markets/trading workflows and agents on QuantLogix.

- `/ql-workflow "oversold healthcare with smart-money buying"` — runs the **screen → enrich → verify** pipeline via the `quant-workflow` subagent and returns an evidence-backed candidate list grounded in the verified track record.
- A `quantlogix-quant` skill that teaches Claude the screener filter grammar, `batch_signals`, microstructure, 13F flow, options flow, FX, and the canonical workflow pattern — so it composes tools correctly without being told each step.

Built for quant developers and anyone building a trading/research agent: every QuantLogix Pro+ tool, reachable inline in your Claude workflows.

## Install

```
/plugin marketplace add PortoLogix/quantlogix-plugins
/plugin install quantlogix-quant@quantlogix
```

On first use, Claude connects to `https://quantlogix.ai/api/mcp` and you **sign in with your QuantLogix account** (OAuth). The Pro+ tools (`screener`, `batch_signals`, `get_microstructure`, `get_day_signal`, `get_swing_signal`, 13F, options flow, FX, earnings setup) require a **Pro or Institutional** subscription; free-tier accounts can still use the long-term signal, rankings, track record, and basket catalog. Theme-basket resolution is metered per tier (Free 5 / Starter 25 / Pro 100 / Institutional unlimited per month).

Prefer an API key? The same surface is at `https://quantlogix.ai/api/mcp/v1` with a `ql_…` key (generate one on your [profile](https://quantlogix.ai/profile)). Docs: <https://quantlogix.ai/api-docs>.

## Honesty

All outputs are quantitative model outputs / backtests — **not guarantees and not personalized investment advice**. Past performance does not indicate future results.

---

Part of the [QuantLogix plugin suite](https://github.com/PortoLogix/quantlogix-plugins).
