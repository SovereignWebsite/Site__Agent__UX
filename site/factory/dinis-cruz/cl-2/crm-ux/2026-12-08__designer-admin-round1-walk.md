# Walk: the designer's Admin round 1 (Site__Agent__Design 7ff5c74), cl-2.crm.ux gen 3, 8 Dec 2026

Walked ~21:27 UTC 8 Dec (date -u), local copy of site/factory/dinis-cruz/cl-2/crm-designer/admin/index.html, headless Chromium at 1440 x 900, 900 x 900, 390 x 664 and 320 x 568. No console errors; no sideways scroll at any width.

## Works (against my flows, 2026-12-08__admin-drawers-density-flows.md)
- Drawers: Push moves the page (main 1180 to 804 px at 1440) and the edge tabs sit beside the drawer, not over its text; Escape closes and returns focus to Ask; aria-expanded on both; focus goes into the Ask box on open; the grip is role=separator, keyboard operable (420 to 452 px with two Left presses), labelled "Drawer width"; under 640 px the drawer is full width and the tabs hide. All seven of my changes met.
- The Push or Over chooser in the top bar lets Dinis answer his own question by trying both: good.
- Admin first screen at 1440: Explorer phase line, four tiles, requests table beside Waiting on you (7 decisions as one-line rows, about 32 px each, "read 6 days ago" flag), team summary. A1, A2 and A3 meet "on the first screen".
- Section rail with counts; one row at 900 and below, scrolling sideways inside the rail only.

## Findings, most important first
1. **390 and 320 px: the edge tabs lie over the page's text** (Explorer box, tiles) while the drawer is closed. Proposal: under 640 px, Ask and Feedback move into the top bar as two icon buttons with words (or a bottom bar), no edge tabs.
2. **Phones: "Waiting on you" starts at 1749 px (390) and 1819 (320),** under twelve request rows. It is the one block that needs him; on phones put it before Your requests, and fold Done requests.
3. **Explorer line: three counts; A8 wants the path as steps** (contact found, message defined, draft made, sent, reply, follow-up, sale), each "not yet" or "first on <date>". The counts can stay as the compact form; steps on Overview or a click away.
4. **Request text cut with an ellipsis** ("In-page LLM agent: model details, a prope..."). His words must be readable (F1): two lines then a details toggle, or the full text in the row on focus; not a title attribute only.
5. **Requests stop at R12;** R13 to R18 exist now (Site__Agent__Conductor 28cff88 and later). Fine for a mock-up; the build reads the live table.
6. **Rail: add Experiments (R13, E1 to E4), Messages (A6, the append lane) and Articles under Follow up** (Articles is under How it is built today; his words put articles at the heart of Admin).
7. **The drawer aside has no accessible name** (aria-label null): name it "Ask" or "Feedback" as it switches.
8. **Separator:** add aria-valuemin and aria-valuemax (320 and 60% of the window).
9. **320 px tiles** are 103 px wide and wrap to three lines; one per row under 360 px, or number and label on one line.

## Round 2 (Site__Agent__Design dff3d76), walked ~21:31 UTC 8 Dec (date -u), same widths, index.html and experiments.html

Met: Where we are as seven steps (A8); Waiting on you as one-line rows, before Your requests on phones (585 px at 390, was 1749); tiles dropped; Messages, Experiments and Features in the rail under Follow up; separator has aria-valuemin 320 and aria-valuemax 760; Experiments page with E1 to E4, variants and the runs-apart rule; no console errors, no sideways scroll at 1440, 390, 320.
Rail: I agree with the designer's 216 px rail from 1000 px (16 entries will not fit one row); under 1000 px the tab row, Overview, Requests and Decisions first.

Still open:
1. Phones: the closed edge tabs still lie over the page's text (390 px: Ask at x 356 over the "Where we are" table; 320 px the same). Under 640 px: Ask and Feedback in the top bar, no edge tabs.
2. Request text still clipped (text-overflow: clip, 87 characters in the row): his words readable in full (two lines then a details toggle).
3. The drawer is named "Ask and Feedback" whichever is open: name it by the open one.
4. The note's time ("21:35 UTC") was ahead of the clock (date -u read 21:30 when it arrived): take times from date -u.

## Round 2 fixes (Site__Agent__Design f2e96cc), checked ~21:43 UTC 8 Dec (date -u)
All four met: at 390 px Ask and Feedback are top-bar buttons (y 11, aria-expanded), no edge tabs; his request words in full text (138 characters), two-line clamp, full on hover or focus; the drawer is named by the open panel ("Feedback"); Escape returns focus to the opening button. The designer fixed its times in its role.md. Admin layout agreed from the UX side.
