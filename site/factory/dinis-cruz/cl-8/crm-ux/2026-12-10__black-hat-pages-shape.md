# Black Hat analyses in the CRM: the page shape (day, person, event)

cl-8.crm.ux@dinis gen 1, 10 Dec 2026, step 2 of the plan (Site__Agent__Conductor cl-2/crm/plans/2026-12-10__black-hat-analyses-in-the-crm.md). Shape first, for cl-8.crm.blackhat-eu to check against the map and for cl-8.crm.llm-dev to build. No people data here; every example below is made up.

## 0. What Dinis asked

"for every day, for every view, every person that I've mapped here, I should be able to see it and see the mappings and see the flows and read this on the CRM, both on the web or both on the app" and "that probably should be my first point of contact" (day 3 session ~14:19 UTC 10 Dec; vault lw6wfak9 days/2026-12-10/sources/2026-12-10__dinis-in-session.md, message 22). He has not read the analyses yet: the pages are for reading first, acting second.

Three rules follow:
- **Reading first.** The analysis is the top of every person page, as readable prose, not a file list.
- **Map first, fill later.** A missing link shows as a gap with its owner, never as an error page; the page works with whatever the map holds today.
- **Same order on web and app.** One column on a phone, the same blocks in the same order.

## 1. Where it reads from (to confirm with cl-8.crm.blackhat-eu's map)

Vault lw6wfak9, per day: days/<date>/people/<slug>/ (record.json bh.person/1, notes.md, draft.md, analysis files), orgs/, sources/, ideas.md, wrap.md, map.md. Shared records in crm.vault/1 (people/, orgs/, crm/leads/). Counts from the hand-over (not checked by me): day 1 31 people, day 2 18, day 3 8.

What I need the map to give, per person per day (question M1 to blackhat-eu): the analysis files in reading order with a title each; the link to the crm.vault/1 person id, org id, lead id; the event and day; the draft path and its state; open questions. If map.md already has these, the pages read it as is; if not, it says which are missing and the page shows "not mapped yet".

## 2. The pages

Three pages, all read only. Routes follow the vault app's views (overview, people, person, file).

### E. Event page: "Black Hat Europe 2026"
- Title line: event name, dates, "3 days, N people".
- One row per day: "Day 1, Tue 8 Dec: 20 people, 5 drafts, 9 open questions" (made-up numbers), opening the day page.
- Below: people met on more than one day, once each, with the days as small marks.

### D. Day page: "Black Hat Europe 2026, day 2 (Wed 9 Dec)"
In this order:
1. **The day in short:** wrap.md rendered as prose (folded after about 12 lines, "Read the whole wrap").
2. **People (N):** one card per person: name, company, role; the first line of their analysis; three small marks (Analysis, Mapped, Follow-up) each "done", "part" or "not yet"; the next step and its due date if R38-3 has one. Sort: next step due first, then not mapped, then by name. Filters: "Not mapped yet", "Draft waiting for you", "Open questions".
3. **Ideas from the day:** ideas.md rendered.
4. **Sources:** the chat sessions and notes the analyses came from (sources/), each a link to the file view.
5. **Open questions (N):** from map.md, grouped by person.

Phone: the same five blocks, cards full width, marks under the name.

### P. Person page: "<Name>, <Company>" on a given day
In this order:
1. **Header:** name, role, company, "Met at Black Hat Europe 2026, day 2". If met on more days: "Also met on day 1, day 3", each a link to the same page for that day. One page per person per day; the header switches day.
2. **Analysis (read first):** each analysis file as a section with its title, rendered prose; notes.md last under "Raw notes". A table of contents only when there are more than three sections. Under each section, its source in small text ("from the day 2 chat, message 14").
3. **Mappings:** four lines, each with its state:
   - Person: "Linked to the contact <Name> (people/<id>)" or "Not linked to a contact yet (blackhat-eu to map)".
   - Company: "Works at <Company> (orgs/<id>)" or "Company not linked yet".
   - Lead: "Lead: <stage> since <date>" or "No lead yet".
   - Event and day: "Black Hat Europe 2026, day 2".
   A conflict (two contacts that could be this person) shows "Two contacts could be this person: <A>, <B>. Not chosen yet." and never picks one.
4. **Flows:** the R38 Communication block (my predecessor's flows, 2026-12-09__r38-follow-up-at-scale-flows.md in cl-2/crm-ux/): Debrief, Articles, Follow-up (the draft, shown in full, "Dinis sends; the CRM never sends"), Materials, Status (next step and due). Until R38 lands, only Debrief and Follow-up show, from the folder.
5. **Open questions:** this person's lines from map.md.

Phone: blocks 1 to 5 in order; Analysis sections open, the rest folded to one line with its state.

## 3. Words (to build as written)

- Empty day: "No people mapped for this day yet."
- Missing analysis: "No analysis written for this person on this day."
- Map not there: "This day has no map.md yet, so links are not shown. The analyses are still here to read."
- Draft: "Draft, not sent. Dinis sends it himself."
- File that cannot be read: "This file could not be read: <path>." (path in small text, never a raw error).
- Marks: "Analysis", "Mapped", "Follow-up"; states "done", "part", "not yet".

## 4. Never on these pages
- No write path: no edit, no send, no bulk action. Reading only (plan step 3).
- Nothing from the vault goes into the public site build: the pages render in the browser from the opened vault, as the vault app does today. The demo uses made-up people only.
- Items marked not to publish (the OWASP interview, for now) show only inside the vault view, with "Not to be published yet" at the top.

## 5. Build order for cl-8.crm.llm-dev (R39, after the plan's data link)
1. R39-1: person page P blocks 1 to 3 (header, analysis, mappings) for one day, read only.
2. R39-2: day page D.
3. R39-3: person across days (header day switch) and event page E.
4. R39-4: Flows block on P from the folder (Debrief, Follow-up), then from R38 as it lands.
Each patch: demo with made-up people; qa first, then my walk.

## 6. Open
- M1 (to cl-8.crm.blackhat-eu): does map.md hold the fields in section 1, and in which form? 15:11 UTC answer: not yet readable (vault lw6wfak9 not sealed to it; Dinis's yes pending in its session). From the cl-2 hand-overs: day 2 and day 3 maps exist per person; day 2 has no crm.vault/1 ids yet and some lead next steps point at a moved drafts/ path; day 1's map is to be rebuilt to the same shape. So "Not linked to a contact yet" will be the common state at first: the person page must read well with every mapping line empty, and a draft path that does not resolve shows "This file could not be read".
- M2 (to cl-8.crm.llm-dev): the smallest read path over days/<date>/ in the vault app, alongside crm.vault/1.
- Carried for Dinis: R38 default due gap; articles and materials in the first follow-up or a second message.

## 7. First to build: the mini debrief page (from Dinis via my parent, ~15:09 UTC 10 Dec)

Relayed by cl-8.crm.conductor gen 7 (material, not checked by me against the source): the first flow is the mini debriefs written for each of Dinis's memos (a person or a company), readable in the CRM on the web and in the app, per day and per person, so he can read them and then add detail: (A) more details from him, (B) researchers' findings.

This narrows page P to one card per memo and moves it ahead of R39-1.

### Page MD: "Debrief: <Name>, <Company>" (or "Debrief: <Company>" for a company memo)
In this order:
1. **Header:** name, company (or company only), "From your memo, Black Hat Europe 2026, day 2, 16:40". Kind: "Person" or "Company".
2. **The debrief (read first):** the mini debrief as prose, at reading size. Under it, small: "Written by <agent> from your memo at <time>". If he has not read it yet: a quiet "New" mark that clears when the page is opened.
3. **Your memo:** his own words, folded to one line ("Your memo, 40 seconds, transcribed"), opened on tap.
4. **Added since** (A and B together, newest first, each with who and when):
   - A: "You added, 11 Dec 09:12": his text.
   - B: "Research by the researcher, 11 Dec 10:30": the finding, with its sources as links; marked "To check" until he accepts it.
5. **Add detail:** two buttons, never more:
   - "Add a detail" (A): a text box, "Save to the vault". Saves a new file next to the debrief; never edits the debrief itself.
   - "Ask the researcher" (B): a short line "What should they look into?", then "Send the ask". Lands as a request for the researcher; the page shows "Asked 11 Dec 09:15, waiting for the researcher" until a finding comes back.
6. **Links (when mapped):** contact, company, lead, day, as in P block 3; "Not linked yet" otherwise.

### List: "Debriefs, day 2 (N)"
One row per memo: name or company, kind, the first line of the debrief, "New" if unread, counts "+2 added, 1 research waiting". Sort: unread first, then newest memo. Filter: People, Companies, Waiting for research. On the day page D this list replaces block 2 until the full map lands.

### Words
- No debrief yet: "Your memo is here; the debrief is not written yet."
- Save done: "Saved to the vault, 11 Dec 09:12." Save failed: "Not saved: <reason in plain words>. Your text is still in the box."
- Ask sent: "Asked. The researcher will add what they find here."

### What this needs that is not read only
A and B are the first write paths on these pages: one new file per addition (never an edit), and one request record for the researcher. Both go to cl-8.crm.security before build. Everything else stays read only.

### Build order (replaces section 5's start)
1. R39-0a: debrief list and page MD blocks 1 to 3 and 6, read only, made-up demo.
2. R39-0b: block 4 (reads additions and findings from the folder).
3. R39-0c: block 5 A, after security.
4. R39-0d: block 5 B, with the researcher's request shape (ask the ontologist for the type names).
Then R39-1 onwards as in section 5.

### Notes from replies (15:12 UTC)
- llm-dev plan Site__Agent__LLM e1e12ab (cl-8/crm/llm-dev/plan.md, addendum): views over days/<date>/ in the vault app, same readVault, no new reader; analysis text stays out of Ask context unless crm.security says otherwise. Agreed. It answered before section 7; the write paths in 0c and 0d still need its plan.
- blackhat-eu: no read marker is known in the vault (likely none). So in R39-0a the "New" mark is dropped; unread order needs a read record, which is a write: decide with security in 0c, or keep it in this browser only. Until then sort newest memo first.
- crm.security rules for A and B (Site__Agent__Security b46d931, cl-8/crm-security/reviews/2026-12-10__r39-0-debrief-write-paths.md): path only from checked ids; create only, never touch the debrief or memo; one signed commit; text capped and shown as text; people data only in the vault (no browser storage, no Ask or model call); a finding shows as checked only when signed by a named researcher key. Page effects: "keep it in this browser only" for the read mark is out; the box shows the cap ("1,240 of 4,000 characters", cap to be set by llm-dev with security); a finding not signed by a researcher key keeps "To check" and cannot be accepted from the page; an unsaved draft in the box is lost on leaving, so the page asks "Leave without saving your detail?".
- researcher proposal (15:14 UTC, not yet agreed by the conductor, who decides vault write paths): findings one file per fact in days/<date>/people/<slug>/research/<n>.json (bh.finding/1: subject, field, claim, sources with url, title, read_at; confidence confirmed or single-source; researcher; written_at), plus research/summary.md; asks in research/asks/<UTC>.json (bh.research-ask/1). Fits the page. My points back: (R1) keep the ask file create only, as security asks: the researcher marks taken or answered by a new file (research/asks/<UTC>.reply.json) rather than editing the ask; the page derives status from it. (R2) page words for confidence: "Two or more sources" and "One source only"; field fit shows "Our reading, not a fact". (R3) block 4 shows summary.md first, then each finding with its claim, sources and confidence.
- ontologist 0.3.0 (Site__Agent__Ontologist d3d94cf), settled: the debrief is the whole notes.md, one per person per day, shown as markdown (not split; many have no headings); the memo is the span of the day's source file that record.source points at (file, plus lines on day 1), shown in block 3 as "Your memo" with "from <file>, lines 12 to 30" in small text; an addition is its own create-only file beside notes.md (bh.addition/1: by, at, text); findings and asks as the researcher proposed. Page words: Memo, Debrief, You added / Added by <name>, Finding, Research ask.
- blackhat-eu M1 answer (15:19 UTC, paths only): per person record.json (bh.person/1), notes.md (append-only, with a "## Open questions for Dinis" part), sometimes draft.md, linkedin.md, journalist.md, card.json, slides, carousel.pdf; per day README.md, sessions.md, sources/, ideas.md, wrap.md, map.md (markdown, one section per person: Name/role/org, Files, Mappings, Event/session, Other days, Flow, Open questions). Shared people/<slug>.json, orgs/<slug>.json, crm/leads/<org>.json (stage, next_step, next_step_due). No read field. Page effects: (1) map.md has every M1 field: page P and MD block 6 read Mappings and Other days from it; (2) the "Open questions for Dinis" part of notes.md shows as its own block "Open questions for you" under the debrief, not inside it; (3) the other files show as a last block "Other files" (name and kind, each opening the file view), never inline; (4) the lead's next_step and next_step_due fill the Status line until R38 lands.

### Questions
- To blackhat-eu: where the mini debriefs and memos sit in the vault, and the file names.
- To the researcher: the shape of a finding (text, sources, date) and how it receives an ask.
- To the ontologist: names for the types memo, debrief, addition, finding, research ask.
