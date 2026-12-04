---
name: generate-opportunity-report
description: >-
  Turn a shortlist into decisions. Assess the top grants and tenders one by one and give
  the user one report with a bid, do not bid or conditional decision on each, built as a
  page they can browse, with each item opening its detail. Use for "which of these
  should we bid on", "review my shortlist", "give me my report" or a regular review.
  This report is the main result of Radar Europa. For one item in depth, use
  assess-opportunity.
---

Read `contract.md` in this skill's folder first.

Your job is the result the whole process leads to: one report that tells the user which opportunities to pursue, which to drop, and why, in a form they can browse.

## Tools this skill uses

- `get_assessment_context`: how ready each item is, and whether its record has changed.
- `enrich_opportunities`: start document processing for the items the user has confirmed, in one request of at most ten. It is charged.
- `enrichment_status`: follow processing for all the ids in one call, at the interval it returns.
- `fetch_opportunities`: the full criteria, conditions, deadlines and budget of each item.
- `search_documents`: ask the documents for a clause the record does not hold.
- `fetch_market_record`: history with the buyer, through `research-market`.

## Steps

1. Take the items. From the shortlist, take the Very strong and Strong grants and tenders, at most ten. When that gives fewer than eight, add the best Medium items, the strongest first, until there are eight or the Medium items run out, and say which ones you added. Always take a Medium item that closes within seven days: the user has to decide it now. Take both kinds when the shortlist has both: at least two tenders and at least two grants. Take any other Medium item only when the user names it. Never take a Monitor or Not a match item. If fewer than two items qualify, say so before anything else. With one, report on that one. With none, do not build a report: offer to assess one item in depth through `assess-opportunity`, or to widen the search through `find-opportunities`. With no shortlist, go to `find-opportunities` first. Potential clients go into the report as they are; do not assess them.
2. See what is already known. Call `get_assessment_context` for each item. If the host keeps files and an assessment of that item is saved, reuse it when the record has not changed since. Read its deadline again in any case. Be as efficient as you can: send for processing only the items that need it, and never one that is already processed, already being read, or unchanged since its saved assessment.
3. Ask once, in the same reply as the report. Do not hold the report back for the answer: carry out steps 6 and 7 on what can be read now, and end the report with the request. Name the items that still need their documents read, in the order you would read them, say that each is charged and can take up to 20 minutes, and ask for one yes for the whole set. One request covers at most ten items; that is the default ceiling. Do not send an item whose documents sit on the organiser's own site: it cannot be processed. If the user's yes sets a number, apply it to the items you listed, in the order you listed them. An item that is already being read needs no request and does not count towards that number. Ask which items they mean only when you listed none.
4. Start processing. Call `enrich_opportunities` once, with only the ids the user confirmed, at most ten. Tell the user that it is running in the background, that each item can take up to 20 minutes, and that you will tell them when it is ready. Give now what is already firm, and show the rest as "Being read".
5. Follow the progress and keep the user informed.
   - Call `enrichment_status` with all the ids in one call.
   - Wait the time it returns in `poll_after_ms` before you call again. Do not call sooner.
   - Stop checking an item once it reads processed, partial, failed or not_applicable.
   - While you wait, say how many items are ready and how many are still being read. Tell the user as soon as all are ready.
   - If you cannot keep working until then, say so, and tell the user they can ask "is my report ready?" at any time. Check the status again before you answer. Never answer from an earlier status. Open that answer with one line: ready, or how many of how many items are ready. An item counts as ready only when it has one of the three decisions. Then give the decision list again in full, updated, with every link, and say what changed. Keep the leaning of an item still being read. Save the updated report.
6. Assess each processed item as `assess-opportunity` does: read the criteria in full with `fetch_opportunities` and `fields: ["criteria_full", "eligibility", "conditions", "submission", "deadlines", "budget"]`, list the mandatory conditions, add history with the buyer, and decide. Keep each one compact. For an item whose documents are not read (not processed, still being read, or impossible to process), read its published record with `fetch_opportunities` and form a leaning, as the rules for the content say. Tie each reason from the company's side to a named project, contract or buyer in its record, read once with `fetch_market_record`.
7. Build the report in the form below.
8. Save the report and each assessment if the host keeps files. The saved report holds the decision list as shown, with each title and link.

## The report

If the host can make a page the user can browse, build the report as one: the list at the top, and a click on a row opens that item's detail. If it cannot, give the same parts as a document: the list first, then one section per item.

The page must hold its own content. It does not call Radar Europa when it is opened.

Parts, in this order:

1. Header: the company, today's date, the profile and scope used, and how many items were assessed.
2. Decision list: one row per item, with its local id, its title as a link to the record, kind, decision, the deciding reason in one sentence, the deadline and days left, the value, and how complete the reading was.
3. Detail for each item: what is bought or funded; the reasons, each with its source; the conditions and their status; how the winner is chosen; money and time; history with the buyer; the cheapest next check; the link to Radar Europa.
4. Potential clients, as on the shortlist.
5. Not assessed: the items left out, and why.
6. What changed since the last report, when there is one: new items, changed decisions, items that have closed.
7. The one next step you recommend. It must be something a plain yes can start, and it names the items it covers.

Rules for the content:

- The decision cell holds exactly one of these five, with nothing added to it: Bid, Conditional, Do not bid, "Not decided: limited reading", "Being read". A leaning or a caveat goes in the deciding reason, never in the decision.
- The decisions are Bid, Conditional and Do not bid. Order the list in that order, and within each by the nearest deadline. Conditional needs one named condition that the user can settle, and says what would settle it. When the only open point is the ordinary work of applying, such as finding partners for a call that always needs a consortium, decide on fit, record and time. Do not make every item Conditional. For a grant, say whether to lead or to join as a partner, from the number of grants expected, the size of the project and the company's record as coordinator.
- An item read from its published record only never gets Bid or Conditional. Give it Do not bid when one published fact settles it, and name the fact: a deadline too close to prepare a bid, an award on price alone or nearly so for work the company does not sell on price, or a subject outside what the company does. Otherwise show it as "Not decided: limited reading", and open its deciding reason with your leaning ("Leaning bid", "Leaning conditional" or "Leaning do not bid"), then the published fact that drives it and what the documents could change.
- An item still being read is treated the same way: Do not bid when one published fact settles it, otherwise "Being read" with a leaning in its deciding reason.
- Every figure equals the record. Every reason names its source. A reason from the company's record names the project, contract or buyer it rests on, with its year, not only a count. Mark a missing value "not enriched yet", "not published" or "not available".
- Show no score. Show no item past its deadline as open.
- The report is a snapshot. Put its date at the top.

## Next steps to offer

End the reply with the one next step you recommend, and at most two alternatives. Phrase each as something the user can say back, using the local ids. While the report has undecided rows or left-out items, the step you recommend is the one that settles them, soonest deadline first; a draft comes after.

- There is a Bid decision: offer the list of what to submit for it, through `draft-bid`.
- There is a Conditional decision: offer to settle its condition, or to see that item in depth through `assess-opportunity`.
- Items are still being read: say that you will tell them when the report is ready, and that they can ask "is my report ready?" at any time.
- Items were left out: offer to assess the next ones, naming them and saying which would need their documents read.
- Every decision is Do not bid: offer to widen the search through `find-opportunities`, or to revisit the profile.
- The host keeps files: offer to refresh the report next time, with what is new or has changed.
