---
name: find-opportunities
description: >-
  Find open grants, open tenders and potential public-sector clients for a company from
  its confirmed search profile, and return a short labelled shortlist. Use for "what is
  out there for us", "what is new since last time", "anything closing soon" or "every
  open grant this quarter". Screens for relevance only: it does not decide eligibility
  and does not process documents. To judge one item, use assess-opportunity.
---

Read `contract.md` in this skill's folder first.

Your job is a short list the user can act on, not everything the search returned.

## Tools this skill uses

- `search_opportunities`: ranked search of grants or tenders, one kind per call.
- `list_opportunities`: counts, everything in a period, or a family of product codes.
- `find_buyers`: potential clients.
- `fetch_opportunities`: confirm the best candidates before you show them.
- `fetch_market_record`: a potential client's grants and role, when asked.
- `get_coverage`: each source's open-record count and how often deadline and amount are filled.

## Steps

1. Load the profile and the scope. With no confirmed profile, stop and go to `build-search-profile`. Do not run a first search to see how much there is.
2. Plan the searches from "The search plan" below. It is the minimum: run all of it. Write the plan out for yourself before the first search, one line per search with its kind, source, language and topic, and run every line. It is two searches per tender topic and two per grant area: five tender topics and five grant areas make twenty searches.
3. Search grants and tenders with `search_opportunities`, one `opportunity_type` and one topic per call. For a count, for everything in a period, or for a family of product codes, use `list_opportunities` instead. Tell the user before you read more than a few pages of a list. Before you state a count, or say that nothing exists, call `get_coverage` for the sources in scope and say which sources the answer covers.
4. Search potential clients with `find_buyers` and `mode: "census"`, using the profile's product codes and the home country.
5. Read the rows before you judge. Read every result to its end: when the host shows a long result in parts, read the rest first. Do not reply while a search is still running, and never tell the user that one is.
6. Remove what does not belong.
   - Drop any grant or tender whose deadline date is before today, whatever its status says, unless the user asked for closed items.
   - Show one tender once. A larger tender is published twice, in the national journal and in the EU journal, as two records with different ids. Spot the pair by buyer, title and deadline. Use the copy that carries an amount and processed documents; when both or neither do, use the national copy.
7. Label and order. Give each item exactly one of the five labels. Order each section by your own reading of fit, then by deadline. Spread each section across what you searched: every topic or area that returned a fitting item shows its best one, from the EU source and from the national source alike, before any topic shows a second. Do not copy the search's order, and never show its score.
8. Check the best candidates. Fetch the Very strong and Strong items with `fetch_opportunities` to confirm the deadline, its local time and the amount before you show them.
9. Present the shortlist in the form below, then go through "Check before you send".
10. Save and close. If the host keeps files for this user, save the shortlist. End with the strongest lead and the cheapest next check.

"What is new since last time" is measured from the date of the last saved shortlist. The server does not know when the user last looked. With no saved date, ask for the period.

## The search plan

Each topic row of the profile is searched by itself. Never join two topics in one query: a joined query returns the best matches for neither.

- Tender topics are the rows that carry product codes. For each one, run two searches: one on the home country's source, in its language (for Portugal `pt-dre`, in Portuguese), and one on the EU sources `eu-ted` and `eu-tender`, in English.
- Grants are searched by area of work, one area per search. Take the areas from the profile's grant rows. When one row names several areas (AI, energy and robotics, say), split it and search each area by itself. For each area, run two searches: one on the national source, in its language (for Portugal `pt-p2030`, in Portuguese), and one on `eu-grants`, in English. If the profile has no grant row, take the areas from what the company does. Search at most six areas, the company's strongest first.
- Potential clients: `find_buyers` once, as in step 4.
- Search only the kinds the user asked for.
- If the profile has more than six topics of one kind, search the first six and tell the user which you left out.

## The shortlist

- Open with one line: which profile and scope you used.
- One section per kind asked for: Tenders, Grants, Potential clients. Up to eight items per section unless the user asks for more. Do not stop short of eight while Very strong, Strong or Medium items remain.
- Give every item a local id: T1, T2 for tenders; G1, G2 for grants; C1, C2 for potential clients.
- Write every item on the fixed lines below, in this order. Keep the words before each colon as they are. Promise nothing.
- Mark a missing value "not enriched yet", "not published" or "not available". Never leave it blank.
- Close with one line on how many results were left out and why, then the strongest lead and the cheapest next check.

A tender:

    **T1. [original title]** ([translation, if needed])
    - Buyer: [buyer], [country]. Platform: [platform].
    - Buys: [one plain sentence].
    - Deadline: [date, and the local time if the record gives one] ([n] days left).
    - Value: [amount], [what it measures]. Duration: [duration]. Lots: [one lot, or how many].
    - Label: [Very strong, Strong, Medium, Monitor or Not a match]
    - Profile reason: [one sentence from the confirmed profile].
    - Record reason: [one sentence from this record].
    - Check first: [the one thing to check].
    - Link: [the record's link]

A grant:

    **G1. [original title]** ([translation, if needed])
    - Funder: [funder, with agency and country]. Reference: [call code].
    - Funds: [one plain sentence].
    - Deadline: [date, and the local time if the record gives one] ([n] days left).
    - Funding: [range per project]. Call budget: [amount].
    - Label: [Very strong, Strong, Medium, Monitor or Not a match]
    - Profile reason: [one sentence from the confirmed profile].
    - Record reason: [one sentence from this record].
    - Check first: [the one thing to check].
    - Link: [the record's link]

A potential client:

    **C1. [name]** ([countries it operates in])
    - Buys: [number of contracts], [total], [average], [the period they cover].
    - Grants: [the grants it has won and its role, or "not read yet"].
    - Open tender: [the item's local id, or "none seen"].
    - Label: [Very strong, Strong, Medium, Monitor or Not a match]
    - Profile reason: [one sentence from the confirmed profile].
    - Record reason: [one sentence from this record].

How to fill the lines:

- Label: one word or phrase from the five, and nothing else on that line.
- Deadline: write the date. Add the time only when the record gives a local time, in `closing_date_local`, and write it with its zone: "3 Dec 2026, 23:59 Portuguese time". Never convert a time, and never write one in UTC.
- Value: say what the amount measures. For a tender from the Portuguese journal the published amount is the base price, the most a bid may be. For an EU notice it is the buyer's estimate.
- Funding and call budget are different amounts. Never give the call's total as what one project receives.

## Check before you send

Go through these five lines for every grant and tender on the list. Fix the item or drop it.

1. One label: exactly one of the five, with nothing added to it.
2. Two reasons: one from the profile and one from the record.
3. Local time: the deadline is as the record gives it, with no time in UTC.
4. Link: the record's link is there.
5. Live: the deadline date is not before today.

## The saved shortlist

It holds the date of the run, the profile and scope used, and for each item its local id, record id, kind, label, reason and deadline, plus what was left out.

## Next steps to offer

The shortlist already ends with the strongest lead and the cheapest next check. After it, offer at most two alternatives. Phrase each as something the user can say back, using the local ids.

- There are Very strong or Strong items: offer the report on them, through `generate-opportunity-report`. This is the default. Say how many items it would assess.
- The user wants one item only: offer to assess it, through `assess-opportunity`. Name the item, for example "Assess T1".
- An item closes within a week: say so, and offer to assess that one first.
- A potential client looks promising: offer its record and what it buys, through `research-market`.
- A section came back thin or empty: offer to widen the search by one step: another country, a broader topic, or forthcoming calls.
- Results were left out: offer to show them.
- The host keeps files: offer to check what is new since this run next time.
- The user wants to change what is searched: go back to `build-search-profile`.
