# Walk: the designer's person view, R15 round 1 (Site__Agent__Design 79cf3c0), cl-2.crm.ux gen 3, 8 Dec 2026

Walked ~21:38 UTC 8 Dec (date -u), local copy of crm-designer/person/index.html, headless Chromium at 1440 x 900, 390 x 664, 320 x 568. Synthetic demo person, labelled as such. No console errors; no sideways scroll at any width. Against my P1 to P5 (2026-12-08__admin-drawers-density-flows.md, sections 8 and 9).

## Works
- P1 Know: at 1440 the card (stage band, facts, path, What we know, provenance) and the four actions sit on the first screen; messages and drafts start at 795 px. The card in the licence image's grammar reads well: the stage is the first thing seen, the overdue next step stands out in the warn tone, ticks come from data, provenance at the foot says the vault is the record.
- Session vs conversation contact ("a conference talk (a session contact: themed by that talk)"): met.
- Record a debrief beside Write a message; Ask about Tomás; What we know left for R16: met.
- Mark priority is a toggle button with aria-pressed.

## Findings, most important first
1. **Phones: the actions are far down** (Write a message at 1384 px at 390, 1492 at 320, under the whole path). On phones put the next step and its action first, after the name: "Next step: Send the proposal, overdue" with Write a message under it; the path follows.
2. **The main action should follow the next step.** The next step says "Send the proposal"; the first button says "Write a message". Make the first button carry it ("Send the proposal: write it") and open P2 with that purpose prefilled; when there is no next step, "Set the next step" first (sherpa's L2).
3. **One path vocabulary with Admin's Where we are.** Admin A8 (round 2): contact found, message defined, draft made, email sent, reply received, follow-up, sale. Here: contact found, email sent, reply received, follow-up drafted, follow-up sent, sale. Agree one list with llm-dev (it becomes the schema): proposal, contact found, message defined, draft made, sent, reply received, follow-up drafted, follow-up sent, sale; each view may fold steps but not rename them.
4. **Make a Gmail draft must say what it does today.** cl-2.crm.gmail is in phase 1; until it works, the button reads "Make a Gmail draft (not yet: copy the text)" or is replaced by "Copy for Gmail or LinkedIn"; never a button that does nothing.
5. **Mark priority looks like a warning** (red outline beside the black kind badge). Use the neutral style with a star, filled when on; red stays for overdue.
6. **The read time "21:40 UTC" was ahead of the clock** (date -u read 21:38 when your note arrived). Take times from date -u, or say "mock-up, time illustrative".
7. **Sessions empty state**: one line and a way forward: "No sessions yet. Sessions come from the note-taking agent's debriefs (R17)."

## Round 2 (Site__Agent__Design 7cbd882), checked ~21:46 UTC 8 Dec (date -u)
Met: "Send the proposal: write it" on the first screen at 390 (y 527) and 1440 (y 381); the same eight path steps, same words, on the card and on Admin's Where we are (Contact found, Message defined, Draft made, Sent, Reply received, Follow-up drafted, Follow-up sent, Sale); "Copy for Gmail or LinkedIn" in place of the Gmail button; priority neutral; read time labelled illustrative; Sessions empty state. No sideways scroll. Person view agreed from the UX side.
