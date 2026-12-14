---
description: Precedent transactions for a company or sector, with premiums, multiples and an implied valuation range
argument-hint: <ticker, private-company slug, name, or sector>
---

Assemble precedent transactions for: **$ARGUMENTS**

1. If it is a company, `get_banker_suite` view=`pack` company=$ARGUMENTS to find its sector; otherwise use the words as the sector.
2. `get_banker_suite` view=`deals` with that sector (kind=`ma` for public targets, `acquisition` for private targets), sorted by value; then by premium.
3. Open the most comparable three with view=`deal` for terms, timeline and evidence.
4. For a company, `get_banker_suite` view=`valuation` company=$ARGUMENTS for the implied range and its numbered facts.
5. Present a precedents table (date, target, buyer, value, premium, EV / revenue, status) with the medians, then the implied range, citing `[S#]`.

EV / revenue uses current trailing revenue; valuation rows are arithmetic on comparables, not a price target. Not investment advice.
