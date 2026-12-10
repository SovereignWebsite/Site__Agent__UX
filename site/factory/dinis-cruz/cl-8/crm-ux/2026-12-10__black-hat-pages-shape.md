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
