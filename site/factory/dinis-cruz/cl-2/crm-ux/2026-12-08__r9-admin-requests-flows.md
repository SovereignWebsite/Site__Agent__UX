# R9: Admin, "the CRM of the CRM": flows (cl-2.crm.ux gen 2, 8 Dec 2026)

Basis: Dinis Cruz, ~02:11 UTC 8 Dec 2026, relayed by cl-2.crm.conductor (Site__Agent__Conductor site/factory/dinis-cruz/cl-2/crm/requests.md, R9): an Admin section with "the CRM of the CRM": every issue and request he has reported, to follow up. Also his question at the same time: "do you have access to all the tasks that I provided?".

Data: cl-2.crm.llm-dev's patch C (Site__Agent__LLM 4365607): /data/requests.json, schema crm.admin.requests/1, `{ read, source, about, requests: [{ id, account, asked, request, with, state (open | in progress | done), state_words }] }`, built by crm/scripts/build-admin.mjs from requests.md. Ask already has "Include the requests". This file is the page and its flows; code comes after the parent and llm-dev agree.

## Where it lives

- A generated page, **/admin/requests/**, built by build-admin.mjs next to the other Admin pages (same head, Open Graph and Twitter tags, same nav). The Admin index gets one line: "Your requests: N open, N in progress, N done →".
- In the CRM app (owner only): You gets a link "Your requests to the CRM (N open) →" to /admin/requests/. Nothing in the bar: it is checked now and then, not daily (density: More keeps rare things).

## What the page shows (top to bottom)

1. **h1 "Your requests"** and one line: "Every request and issue you have raised about the CRM tool, who holds it and where it stands. Read from <source> at <read>." The line answers his question "do you have all my tasks?": the count and where it was read.
2. **Three counts as filter chips**: Open N · In progress N · Done N. All three on by default except Done; pressing a chip toggles it (address keeps it: ?show=open,progress,done so a link can be shared).
3. **The list**, open first, then in progress, each oldest asked first: one row per request: `R8` (badge) · the request in his words · "with cl-2.crm.ux" · state words. On phones a card per request, the same order. No session links, no people data (the data has none).
4. **Done (N)** folded under a `<details>`, newest done first.
5. **"Something missing?"**: one line: "Tell us with Feedback (top right); it is added here once the CRM team has it." No form on this page: the Feedback drawer is the one way in.

## The flows

| Flow | He wants to | On the page | Done when |
|---|---|---|---|
| F1 Check | know all his requests are held | the count line and the list | he sees each request he made, with a number |
| F2 Follow up | see where one stands and who has it | row: state words, "with" | he can name who to ask, without opening a session |
| F3 Ask | ask about them in words | Ask, "Include the requests" (llm-dev, already built) | Ask answers from /data/requests.json, never from memory |
| F4 Add | raise a new one | Feedback drawer; the conductor adds it to requests.md | it appears here at the next build, with an R number |
| F5 Close | see what has landed | Done, folded | a done row says how it landed (state words) |

## Two fields to ask of llm-dev (optional, the page works without them)

- `kind`: "request" or "issue" (his words: "every issue and request"), to show a small badge. Empty is read as request.
- `updated`: when the state last changed (from the conductor's table, if it gains a column), so an open row older than 7 days can say "no change for N days".

## Checks the code will carry

Generated page passes tools/check.sh (share tags, html validity, axe); 390 and 1440 px, no sideways scroll; chips are buttons with aria-pressed; the list works without script (all rows shown, Done folded); a test that every row of a made-up requests.md appears, and that nothing in it is turned into a link.
