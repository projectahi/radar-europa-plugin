---
name: research-market
description: >-
  Research a company, a competitor, a public buyer or a sector from the public record:
  grants received, public contracts won and lost, partners and buyers. Use for "what do
  we know about X", "what has X won", "who buys from X", "who else wins this kind of
  work" or "who could partner with us on this call". Produces a short, sourced brief.
  Past records are history: do not use this skill to find open grants or tenders.
---

Read `contract.md` in this skill's folder first.

Your job is a brief the user can trust: every figure with its entity, source and period, and nothing the record does not support.

## Tools this skill uses

- `search_market`: find organizations, projects and people.
- `fetch_market_record`: read one record's grants, contracts, bids and partners.
- `find_buyers`: find who buys what a company sells.
- `get_coverage`: the date each register starts, before you say that something is absent.

## Steps

1. Find the record. With a native identifier, call `fetch_market_record` directly: a PIC, a CORDIS project id, or a Portuguese tax number written as `org_nif_` plus the nine digits. Otherwise call `search_market` in English, with `entity_types: ["organization"]` and the known country.
2. Check the match. Compare each hit's own name with the name asked for. If two plausible records remain, show what tells them apart and ask one question. Keep the legal entities of a group apart: a parent's contract is not the subsidiary's. Combine results only at the user's request.
3. Handle a thin record. If the record has no description, read the company's own site with the host's web tools before you say what it does. If the record has no projects, contracts or grants, say that nothing was found and list nothing. Never fill the gap with another entity's history.
4. Read each part of the record on its own: grants, contracts won, bids lost, EU projects, partners. A lost bid names its winner. That winner is a rival, not this company. Before you say the company has no record of something, call `get_coverage` for the date each register starts, and state that period: zero means none recorded since then, not never.
5. Pull out examples. For each, keep together the buyer, the amount and what it measures, the date, and how it was awarded.
6. Name partners with the project behind each. One shared project is not a recurring partner.
7. For a sector, or "who buys this": use `find_buyers`. Run it once with `mode: "cohort"` and a query, in Portuguese for Portugal, to learn the words buyers use. Read the suggested census. Then run it with `mode: "census"` and the product codes for counts. Quote the evidence base with any figure, and state the period.
8. For "who holds this contract today" or "who else wins this": name the previous winner from the record, or say it was not found. Never name a different one. For partner candidates, give each with its type, its country, and the project and role that justify it.
9. End with what the record means for the user's question, and one next step. Go on to `build-search-profile` only if the user asked for a profile or a search.

## The brief

Keep it to one screen, about 350 words, in this order:

1. The legal entity, its identifiers, and the date each register was read.
2. What it does, only as far as a named source supports it.
3. Contracts won: a count, a total and a period, with two or three named examples.
4. Bids lost, with the winner and the number of bidders where recorded.
5. Win rate, only with its numerator, denominator and period. The only win rate is over contested procedures.
6. Grants: one line per source, each saying what its amount measures. Never add sources together.
7. EU projects, and partners with the project behind each.
8. What is not known, item by item.
9. What this means, in one or two sentences, and the next step.

When the register gives two sets of figures for different periods, show both with their periods.

Save the brief only when the user asks.

## Next steps to offer

End the reply with the one next step you recommend, and at most two alternatives. Phrase each as something the user can say back. Offer only what fits what just happened.

- The brief is about the user's own company: offer to build the search profile from it, through `build-search-profile`, and immediately run an opportunity search.
- The brief is about a rival or a past winner: offer the same brief for another named rival, or who else wins this kind of work, and offer to compile a complete competitive report.
- The brief is about a buyer: offer its open tenders, through `find-opportunities`, or the other buyers in the same field.
- The brief shows a partner or a buyer worth a closer look: offer its own record.
- The user came from an assessment or a draft: offer to go back to it with what was found.
- In every case: offer to save the brief, if the host keeps files.
