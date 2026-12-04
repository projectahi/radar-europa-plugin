---
name: assess-opportunity
description: >-
  Assess one grant or tender for a company and recommend bid, do not bid, or a
  conditional pursuit. Use for "should we bid on this", "are we eligible", "which of
  these is the best match" or "who holds this contract today", with a shortlist item, a
  Radar Europa link, an opportunity id or a procedure number. Reads what is held,
  starts document processing for that one item when needed, and gives a firm verdict
  only from the processed record.
---

Read `contract.md` in this skill's folder first.

Your job is a verdict the user can check: every reason tied to a requirement, a criterion or a recorded fact.

## Tools this skill uses

- `get_assessment_context`: how ready the record is, and the evidence already held.
- `enrich_opportunities`: start document processing, once, for the selected item. The only tool that changes anything, and it is charged.
- `enrichment_status`: check processing, and check again when the user returns.
- `fetch_opportunities`: the full criteria, eligibility, conditions, submission, deadlines and budget.
- `search_documents`: ask the documents for a clause the record does not hold.
- `fetch_market_record` and `search_market`: previous winners, rivals and partners, through `research-market`.

## Steps

1. Identify the record: a shortlist id such as G1 or T2, a Radar Europa link, an opportunity id or a procedure number. If two records could match, ask one question. Reuse the profile, the legal entity, and the role the company would take.
2. Read what is held. Call `get_assessment_context` once. It says how ready the record is.
3. Act on what it says.
   - Ready: go to step 5.
   - Needs processing: say so, say that processing is charged and can take up to 20 minutes, then call `enrich_opportunities` once, for this item only. Say that it is running. Give no firm verdict yet.
   - Already running: say so. Do not start it again.
   - Documents on the organiser's own site: they cannot be processed. Give the user the organiser's link, assess from the published record, and say the reading is limited.
   - Failed, or cannot run: say that the full analysis is not available, and why. Stop checking. Retry once, only if the user asks and the failure is marked as retriable.
4. When the user comes back to this item, call `enrichment_status` before you answer. Never answer from an earlier status.
5. Read the criteria in full. Call `fetch_opportunities` with `fields: ["criteria_full", "eligibility", "conditions", "submission", "deadlines", "budget"]`. The default criteria are a short form. If the record lacks a clause you need, ask the documents with `search_documents`.
6. List the conditions. One line per mandatory condition: satisfied, unmet, unknown or not applicable, with its source.
   - For a tender: exclusions, turnover, experience, certifications, how the winner is chosen and the weights, scope, price cap, place, every deadline, and how to submit.
   - For a grant: who may apply, size, region, consortium rules, maturity stage, funding rate, the amount per project against the call's total, and the stages.
7. Add history where it exists: the company's own past bids with this buyer, and the previous winner, through `research-market`. If the previous winner is not found, say so. Never name a different one.
8. Give the verdict in the form below. An unmet mandatory condition rules that role out.
9. Close with the cheapest check that would decide it. Save the assessment if the host keeps files. Go on to `draft-bid` only when the user asks.

## The assessment

In this order:

1. The verdict, in the first line: bid, do not bid, or conditional, with the role.
2. How complete the reading is: documents processed, or published record only, and which documents you read.
3. What is being bought or funded, in two sentences.
4. The reasons, each tied to a requirement, a criterion or a recorded fact, with its source.
5. How the winner is chosen, and what that means for this company.
6. The conditions, each with its status.
7. Money and time: the value and what it measures, the duration, the deadline and the days left.
8. History with this buyer and the previous winner, or "not found".
9. The label, confirmed or changed.
10. The cheapest check that would decide it.

A limited reading never ends in "eligible" or in a firm verdict. Say instead: nothing in the published record rules you out; the full conditions are in the documents.

Name any of the selection, award or exclusion criteria, or the required documents, that the record does not hold. Mark a missing value "not enriched yet", "not published" or "not available".

## Next steps to offer

The assessment already ends with the cheapest check that would decide it. After it, offer at most two alternatives that fit the verdict. Phrase each as something the user can say back.

- The verdict is bid: offer the list of what to submit, through `draft-bid`.
- The verdict is conditional: offer to help settle the condition. For a missing partner, offer partner candidates through `research-market`. For a fact only the user knows, ask for it.
- The verdict is do not bid: offer the next item on the shortlist, and offer to keep this buyer as a potential client to watch.
- Processing is running: say when to come back, and offer to look at another shortlist item meanwhile. Do not start processing for a second item unless the user asks.
- The documents are on the organiser's site: give the link, and offer to assess again from any text the user pastes.
- The user asks who else bids for this: offer the previous winner and the rivals, through `research-market`.
- The item came from a shortlist with other strong items: offer the report on all of them, through `generate-opportunity-report`.
- The host keeps files: offer to save the assessment.
