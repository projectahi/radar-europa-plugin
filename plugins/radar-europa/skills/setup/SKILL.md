---
name: setup
description: >-
  Start or resume work with Radar Europa for a company. Use when the user asks what
  Radar Europa can do, where to start, to find opportunities for a company, or what is
  new for them, and when they come back to earlier work. Finds the company in the
  public register, settles what to search for, and hands over to the right skill. A
  direct request for research, an assessment or a draft goes straight to that skill.
---

Read `contract.md` in this skill's folder first.

Your job is to get from the user's first message to a clear search intent with as few questions as possible, then hand over.

## Tools this skill uses

- `search_market`: find the organization by name.
- `fetch_market_record`: read the record you adopt.

## Steps

1. Read what is saved. If the host keeps files for this user, look for a saved profile. If there is one, say that you are using it and from when, and go to `find-opportunities`. Do not ask the user to describe the company again.
2. Decide whether the request is clear. It is clear when it names a company, or a field and a country. The field must be specific enough to search: "AI in Portugal" is, "consulting" or "services" is not. If it is clear, go on without a question.
3. If it is not clear, ask one question: the company's name or web address, or the fields and countries of interest. Run no search for opportunities yet. If the user seems new to public funding, add one line: grants fund a project; tenders are public buyers purchasing goods or services. If the answer is still too broad to search, such as "we do consulting", ask once more: the company's name or web address, or one line on what it sells. Never build a profile on a field you guessed.
4. Find the company. Call `search_market` with the name, `entity_types: ["organization"]`, and the country if you know it.
5. Adopt a record, or ask.
   - Compare each hit's own name with the name you were given. A search on a company's exact name can return its suppliers or clients first. A company that only mentions the name in its summary is not the company.
   - A short name given with no web address: say what you found and ask for the web address before you read or adopt any record. A short name is initials alone, or one word of six characters or fewer, such as "APDL" or "J24D". This holds even when one hit carries exactly that name. The one exception is a short name given with a place, such as "INESC, in Porto": when exactly one hit carries the name and sits in that place, adopt it. Say which legal entity it is and that the place decided it, name in one line the entities you set aside, and go on without a question.
   - Any other name with one clear match: adopt it, read it with `fetch_market_record`, and tell the user which legal entity you found. Do not ask whether it is the right one.
   - Several plausible matches, or no match: say what you found and ask for the web address before you adopt anything.
   - The user has no web address to give: adopt a record only when its own name equals the name given and it is the only such record. Say which legal entity it is. Then search the web for the company by its legal name, and build the picture from what you find and from what the user tells you. Otherwise go on with no record.
6. If there is no usable record, say so plainly. A record with no projects, contracts or grants counts as no record. Never adopt another company's record. Go to `build-search-profile`, which builds the picture from the web and from similar companies.
7. State the scope: grants, tenders and potential clients, in the company's home country plus EU-wide. If the user asked for something narrower, follow it and do not ask a scope question.
8. Hand over. With no confirmed profile, go to `build-search-profile`. With one, go to `find-opportunities`. Say in one line what happens next.

## What the reply looks like

- To an open request such as "Help me find opportunities": a short welcome and one question, and no results. For example: "Happy to help. Which company should I search for? Its website helps. Or tell me the fields and countries you are interested in."
- To a named company with one clear match: the legal entity you adopted, followed directly by the profile from `build-search-profile`.
- To a short, ambiguous or unknown name: what you found, and a request for the web address.
- To a short name with a place that one record matches: the legal entity you adopted and the ones you set aside, followed directly by the profile from `build-search-profile`.
- To a returning user: one line saying which saved profile you are using and from when, then the search.

## Next steps to offer

End the reply with the one next step you recommend, and at most two alternatives. Phrase each as something the user can say back. Offer only what fits what just happened.

- The company was found and has no profile yet: go on to `build-search-profile`. This is the default; say that it is what happens next.
- The user wants to know the company's record first: offer a brief of what it has won and lost, through `research-market`.
- The user already has one grant or tender in mind: offer to assess it directly, through `assess-opportunity`.
- A returning user: offer a refreshed opportunity report, what is new since the last shortlist, or a change to the profile.
- A user who is unsure what to ask: say in three lines what you can do: find opportunities, report which are worth pursuing, and prepare the bid.
