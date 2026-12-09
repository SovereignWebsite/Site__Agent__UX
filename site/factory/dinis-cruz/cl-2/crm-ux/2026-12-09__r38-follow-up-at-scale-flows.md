# R38: follow-up at scale, the whole communication flow per contact

cl-2.crm.ux@dinis gen 4, 9 Dec 2026, from the brief Site__Agent__CRM c99f574 (site/factory/dinis-cruz/cl-2/blackhat-eu-day2/briefs/2026-12-09__follow-up-at-scale.md, Dinis's words ~14:08 UTC via cl-2.crm.blackhat-eu.day2), asked by cl-2.crm.conductor gen 9 (Site__Agent__Conductor 2c02f26). No people data here. Light pass: flows and screens, then what the CRM has and lacks. llm-dev builds after.

Dinis: "This is all about communication flow now." Not one follow-up per contact: five things, each with a state, until the next step is the person's.

## 1. The per-contact flow (five strands, one card)

One person view (R15, P1 to P5 in 2026-12-08__admin-drawers-density-flows.md section 8) gains a **Communication** block with five strands. Each strand has a state: none yet, being made, waiting for you, ready, sent. The card's top line is always the one next step and its due date.

| Strand | What it holds | Who makes it | Who decides | Done when |
|---|---|---|---|---|
| C1 Debrief | what we collected about and with them: record, raw notes with every agent comment, photos, Dinis's words | the event agent (already, in days/<date>/people/<slug>/) | nobody: it is a record | the folder exists; "Record a debrief" (section 9) adds to it |
| C2 Articles | articles on the talks they were in or cared about, and the topics discussed; each with a one-line why | newsroom agents (have or will write) | Dinis ticks which go | each linked article is marked send or skip |
| C3 Follow-up | the specific message (draft.md) | the event agent or outreach | Dinis approves; he sends himself | the path's Sent step holds (section 12) |
| C4 Materials | infographic, short deck, a page made for them | designer and media agents, on request | Dinis ticks which go | each is marked send or skip |
| C5 Status | next step, due date, who waits on whom | derived from C1 to C4 and the path | Dinis can override the next step | always shown |

Rules:
- Nothing goes out without Dinis: C2 to C4 are proposals until he ticks them; C3 stays drafts only (Add to Gmail when it lands).
- The follow-up carries what was ticked: when he approves C3, the ticked articles and materials are listed in it as links, in the order he set; he sees the full message before approving.
- One next step at a time, worked out in this order: a debrief with no draft yet, then a draft waiting for him, then ticks waiting for him, then "sent, wait for reply until <date>", then the follow-up.
- Due dates: proposed from the event date (follow-up within 2 working days is the default to confirm with Dinis, not a fact); he can change any.
- Everything per strand shows its source (which agent, when), as the person card does today.

## 2. Screens

S1. **Event batch view** (new; e.g. "Black Hat Europe 2026, day 2: 15 people"). One row per contact: name, company, the five strand states as five small marks, next step, due. Sort by due; filters: waiting for me, overdue, not started. Bulk actions only for ticks Dinis makes himself (for example "skip this article for everyone"), never bulk send. Phones: a list of cards, next step first.

S2. **Per-contact view** = the person card plus the Communication block, strands in the order above, each folded to one line with its state; open one to act. The follow-up strand shows the draft with the ticked links under it and Approve beside it.

S3. **Article to contacts** (new, from Admin A7 articles): for one article, who it goes to and why (the line each contact shows in C2); tick or skip per person. This is "link articles to contacts" from both ends.

S4. **Materials request**: from C4, "Ask for an infographic / deck / page" opens a short form (what, for whom, why) that lands as a request for the designer or media queue; state shows in C4 until delivered. Quoted and approved before any paid generation, as the media queue already requires.

S5. **CRM of CRMs** (plan only, not to build now): each event is a graph of contacts; the batch view rolls up into Dinis's wider contacts with an "events met at" list per person, de-duplicated by person. Needs his LinkedIn CRM's shape before any flow.

## 3. What the CRM has and what it lacks (from the team's patches reviewed 8 Dec; to confirm against Site__Tool__CRM dev when built)

Has, or agreed and in the stack:
- One person view (R15) with the path steps and their dates from data only (patch S, section 12); priority per person (S, bdc695b).
- Drafts approved by Dinis; "Draft made" reads a placed sidecar (U, V); no silent overwrite (M, T).
- Contacts list with find and Priority only (P0, bdc695b); People straight to Contacts (82126aa).
- Ask and Feedback drawers, on Admin too (Y, Z).
- Vault layout per event day: days/<date>/people/<slug>/ with record.json, notes.md, draft.md (the brief).

Lacks:
- L1 An event as a thing: an event record (name, dates) and the batch view S1 over its people.
- L2 Strand states C1 to C5 on a person, with the next-step rule above.
- L3 Article links: article to person with a why, and a send or skip tick (S3); articles are not yet records the CRM reads (Admin A7 is planned).
- L4 Materials: a request record and its state (S4); delivery links back to the person.
- L5 The follow-up assembling ticked links into the draft before approval.
- L6 Due dates per next step, and "overdue" in Today and the batch view.
- L7 Add to Gmail (paused): until then C3 ends at an approved draft Dinis copies.
- L8 The CRM of CRMs join (S5): plan only.

## 4. Order I propose for llm-dev

1. L1 and L2 with S1 and S2 read only (states from data, no new writes): Dinis sees all fifteen at once.
2. L6 due dates and the next-step rule.
3. L5 then L3 (articles), since the follow-up is what goes out first.
4. L4 materials requests.
5. S5 only as a written plan, with Dinis.

Open for Dinis (through the parent): the default due date for a follow-up after an event; whether articles and materials go inside the first follow-up or as a second message.

## 5. Built: R38-1 and R38-2, read only (llm-dev gen 6, Site__Agent__LLM f9bca88), agreed 14:27 UTC 9 Dec

From llm-dev's note (walk after qa): an event with no record is named from its day folders ("Event on 9 Dec 2026 (no event record yet)"); marks D A F M S with "Strand: state" words and a one-line legend, states by border not colour alone; sort waits on you, then an agent, then them, then name; Due "not set yet" until R38-3; files found in the folder show as "Found in the folder, waiting for you"; #/event/<id>/<slug> links "Open their card" to the person view, which shows "Met at <event>" back; once strands take writes the block moves into the person view so one person has one page; Today line "Events: <name> (N met, M waiting for you)"; menu entry only where the manifest lists it.
