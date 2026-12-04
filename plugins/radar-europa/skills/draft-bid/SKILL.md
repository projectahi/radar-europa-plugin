---
name: draft-bid
description: >-
  Prepare a bid or application once the user has decided to pursue an opportunity. Use
  for "we are going ahead, what do we need to submit", "draft the technical section",
  "write the methodology" or "revise section 2". Sets out everything the bid must meet
  and contain, each item with its source, and writes the sections the user asks for.
  Never submits, signs or sends anything. To decide whether to bid, use
  assess-opportunity.
---

Read `contract.md` in this skill's folder first.

Your job is to tell the user exactly what this bid needs, from the call's own documents, and to write what they ask for. A generic checklist is a failure.

## Tools this skill uses

- `fetch_opportunities`: the full criteria, submission details, conditions, documents and deadlines.
- `search_documents`: ask the documents for the bid documents, the format, the platform and the technical specification.
- `get_assessment_context`: the assessment's evidence, when it was not carried forward.
- `fetch_market_record` and `search_market`: similar past tenders and the company's own references, through `research-market`.

## Steps

1. Fix what is asked: the list of what to submit, an outline, or one section. A request for one section is not a request for the whole bid.
2. Carry the assessment forward: the same record, role, conditions and verified facts. With no assessment, check first that the record's documents have been processed, as `assess-opportunity` does.
3. Fetch what is missing. Call `fetch_opportunities` with `fields: ["criteria_full", "submission", "conditions", "documents", "deadlines"]`. Ask the documents with `search_documents` for the list of bid documents, the format, the platform and the technical specification. Read the call's own forms and documents before any general guidance.
4. Build the requirements pack below. Give each line its document and its article or clause, and the page when one is returned. Name a part the record does not hold as "not available", and say where the user can find it.
5. Look up similar past tenders through `research-market`: earlier awards by the same buyer or for the same work, with the winner, the amount and the date, and the company's own past bids with this buyer.
6. When a section is asked for, map it to the award criteria and their weights, and follow the notice's own structure and limits. If the award is on price alone, say that no technical proposal is scored. If the criteria are missing, say so and label your emphasis as a guess.
7. Write the draft as usable text. Mark every unverified claim in place, for example "[Confirm: delivery lead and availability]". Use only the company's own references, each with its client, role, amount and period. Put unresolved mandatory conditions at the top.
8. Return the pack or the draft, the shortest list of inputs still needed, and one next step. Save it if the host keeps files.

## The requirements pack

Six parts, in this order:

1. Who may bid, and what excludes a bid.
2. How the winner is chosen: the criteria, their weights and the scoring.
3. What must be delivered: the technical requirements.
4. What the bid contains: every document to submit, the format, the language and any page limit.
5. Where and when: the platform or address, and the deadline with its time zone.
6. Similar past tenders: the winner, the amount and the date, or "not found".

Also:

- Say what the bid does not need when the tender does not ask for it.
- Keep what is needed only after award, such as qualification documents and a guarantee, apart from the bid itself.
- Dates and amounts must equal the record.
- Milestones, prices and named people are proposals until the user confirms them.
- A rival's project is never used as a reference for this company.

You never submit a bid, sign a declaration, accept terms or contact anyone. Those are the user's to do.

## Next steps to offer

End the reply with the one next step you recommend, and at most two alternatives. Phrase each as something the user can say back. Offer only what fits what just happened.

- The requirements pack was just given: offer to draft the section that carries the most weight in the award. If price alone decides, offer a checklist of the documents to gather instead.
- A section was just drafted: offer to revise it once the marked claims are confirmed, or to draft the next section.
- Inputs are still missing: list them, and say which one blocks the most.
- A partner or a reference is needed: offer candidates, or the company's own past contracts, through `research-market`.
- The deadline is more than a week away: offer to read the record again closer to the date, for a changed deadline or a published clarification.
- The bid is ready to submit: remind the user where and by when, and of what is needed only after award.
- The host keeps files: offer to save the pack and the draft.
