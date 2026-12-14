---
description: Ranked likely buyers (strategic and sponsor) for a company, with the reasons and relevant precedents
argument-hint: <ticker, private-company slug or name>
---

Build a likely-buyer list for: **$ARGUMENTS**

1. `get_banker_suite` view=`pack` company=$ARGUMENTS — the company profile, sector and comps.
2. `get_banker_suite` view=`buyers` company=$ARGUMENTS limit=10 — ranked strategic acquirers and financial sponsors with the reasons behind each score.
3. `get_banker_suite` view=`deals` with the company's sector, sorted by value — the precedents that support the list; open the closest two with view=`deal`.
4. Present strategics and sponsors as two ranked tables (name, score, top reasons), then the supporting precedents.

Buyers are ranked on fit, not stated interest. Tool figures only. Not investment advice.
