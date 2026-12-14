# QuantLogix Banker

The junior-banker work, with its sources attached.

- `/ql-buyers CRM` — ranked strategic acquirers and financial sponsors for a company, each with the reasons behind its score, plus the precedents that support the list.
- `/ql-precedents databricks` — precedent transactions with premiums and multiples, the closest deals opened for terms and timeline, and an implied valuation range with numbered sources.
- A `quantlogix-banker` skill that teaches Claude the deal-team method on QuantLogix's `get_banker_suite` tool: deals database, deal detail, banker pack data, likely buyers and implied valuation.

## Install

```
/plugin marketplace add PortoLogix/quantlogix-plugins
/plugin install quantlogix-banker@quantlogix
```

On first use Claude connects to `https://quantlogix.ai/api/mcp` and you **sign in with your QuantLogix account** (OAuth). The Banker Suite is part of the **Institutional subscription**; pay-as-you-go access does not include it. The web app at <https://quantlogix.ai/banker> adds PowerPoint and Excel exports, data-room Q&A and section drafts.

## Honesty

Buyers are ranked on fit, not stated interest. Valuation rows are arithmetic on comparables, not a price target. Coverage is the deals QuantLogix tracks, not the whole market. Not investment advice.

---

Part of the [QuantLogix plugin suite](https://github.com/PortoLogix/quantlogix-plugins).
