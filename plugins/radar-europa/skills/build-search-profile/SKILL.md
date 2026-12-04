---
name: build-search-profile
description: >-
  Create, confirm or change the search profile for a company: what it does, its record,
  the topics to search with their product codes, and the scope. Use once the company
  has been identified, for a company with no public record, and for "update our
  profile", "add a product line", "we now sell Y" or "we do not do Z". Shows the
  profile once and waits for the user to confirm before any search for opportunities.
---

Read `contract.md` in this skill's folder first.

The profile is what every later search rests on, so the user sees it and confirms it once. Do not search for opportunities until they have. A reply that asks for what comes next is the confirmation: "yes", "go ahead", or a request for the results or for the report once the profile has been shown. Say in one line that you took it as the go-ahead, then search. Ask again only when the reply changes the profile or questions it.

## Tools this skill uses

- `fetch_market_record`: read the company's own record: wins, clients, product codes.
- `search_market`: find similar companies, when there is no record.
- `find_buyers`: see the words buyers use, once, when the vocabulary is thin.
- The host's web tools: read the company's own website. These are not Radar Europa tools.

## Steps

1. Gather what exists. Read the company's record with `fetch_market_record`: what it has won, for whom, and under which product codes (CPV). Read the company's own website with the host's web tools. With no web address, search the web for the company by its legal name. Take what the user has told you. Keep where each fact came from.
2. If the company has no record, say so, and fill the gap. Search the register with `search_market` for similar companies by what this company does. Read their product codes and contract subjects, and propose search terms from them. Their vocabulary is borrowed. Their history is not this company's.
3. Choose the search topics. One row per topic: a plain summary, the text you will search in the source's language, and the matching product codes. Lead with what the company has demonstrably won. For grants, write one row per area of work the company could be funded in, at most six, each with its own search text. Never put several areas in one grant row. If the vocabulary is thin, run `find_buyers` once with `mode: "cohort"` to see the words buyers use.
4. Set the scope. By default: grants, tenders and potential clients, in the home country plus EU-wide. Use what the user said if they said otherwise.
5. Show the profile in the form below and ask for a yes or a change. If the host keeps files for this user, add one line under the profile: that you will keep the profile, the shortlist and the report there as you go, unless they say not to. The yes then covers saving. Then stop and wait. One exception: when the request already said what to search and where, show the topics and the scope and go on without waiting.
6. Take corrections. Change the profile and show only the changed part. Ask at most one further question at a time.
7. Save it. If the host keeps files for this user, save the confirmed profile with today's date and the ids of the records it was built from. The profile said you would, so do not ask again; say in one line what you saved. If nothing can be kept, offer the profile as text to paste next time.
8. Go on to `find-opportunities`.

## The profile

Always these five parts, in this order:

    Here is what we found about [company]:
    - [A couple of sentences on what it does, with the source.]
    - [One sentence on its record of tenders and grants won, or that none were found.]

    These are the topics for the search:

    | Topic | Text to search | Product codes |
    | --- | --- | --- |
    | [plain summary] | [search text, in the source's language] | [CPV codes] |

    We will look across grants, tenders and potential clients, in [country] and EU-wide.

    Please confirm to proceed, or tell me what to change.

## Rules for the content

- Every statement comes from the user, the register, or a web page you name.
- Never add a sector the company does not work in.
- A saved profile is not shown for confirmation again. Say that you are using it and from when.

## Next steps to offer

Run profile building optimistically, defaulting to offering to search live opportunities straight away. The profile itself ends with its request to confirm. Once the user has confirmed, end the reply with the one next step you recommend, and at most two alternatives. Phrase each as something the user can say back.

- The profile is confirmed: run the search, through `find-opportunities`. This is the default; say that it is what happens next.
- The user is unsure about the scope: offer to narrow it to one kind of record, or to add or drop a country.
- The company had no record: offer to check the proposed topics against one or two similar companies before searching.
- The user wants to know the company's record in more detail: offer a brief, through `research-market`.
- Nothing can be kept between conversations: offer the profile as text to paste next time.
