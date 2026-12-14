---
name: quantlogix-banker
description: How to do deal-team work with the QuantLogix Banker Suite — precedent transactions, trading and private comps, likely buyers and an implied valuation range, each figure with its basis and source. Use for M&A, precedents, "who would buy X", comps, sell-side prep, pitch-book prep and valuation-range questions.
---

# QuantLogix Banker — deal work with its sources attached

One MCP tool, `get_banker_suite`, carries the QuantLogix Banker Suite (Institutional subscription). Pick the view by the question:

| Question | Call |
|---|---|
| Precedent transactions, recent deals in a sector, a buyer's history | `get_banker_suite` view=`deals` (filter: `query`, `kind` ma / acquisition / financing, `sector`, `status`, `min_value_usd`, `from`, `to`; `sort` date / value / premium) |
| One deal's terms, timeline, comparables, the buyer's record | view=`deal` with `deal_id` from a deals search |
| Tearsheet, trading comps with medians, private comps, funding history | view=`pack` with `company` (a ticker, a private-company slug or a name) |
| Who would buy this company | view=`buyers` with `company`: ranked strategic acquirers and financial sponsors, each with the reasons behind its score |
| What is it worth | view=`valuation` with `company`: implied valuation rows from comps and precedents plus numbered source facts `[S1]…` |

## Method

1. **Resolve the company once**, then reuse it: `pack` first for the profile and comps, `buyers` for the buyer universe, `valuation` for the range.
2. **Precedents come from the deals database**, not memory. Search by sector and kind, sort by value or premium, and open the two or three closest deals with view=`deal` before citing them.
3. **Write from the numbered facts.** When the user wants a memo or brief, cite `[S#]` from the `valuation` view's facts; never add a figure that is not in a tool result.

## Honesty

- **Buyers are fit, not interest.** A ranked buyer is a company or sponsor whose profile fits; it is not a statement that they are looking.
- **Valuation rows are arithmetic on comparables, not a price target.** Say so whenever you show a range.
- **Every figure names its basis.** EV / revenue on M&A rows uses the target's current trailing revenue; private revenue is an estimate; missing figures are null — print "n/a", never fill them in.
- **Coverage is QuantLogix's tracked deals**, not the whole market.
- Not investment advice.

## Access

`get_banker_suite` needs the **Institutional subscription**; pay-as-you-go access does not include it. The same data is on the web at <https://quantlogix.ai/banker> (with PowerPoint / Excel exports, data-room Q&A and section drafts) and at `GET https://quantlogix.ai/api/v1/banker` with an Institutional `ql_…` key.
