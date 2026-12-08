# Admin, Ask and Feedback drawers, density: walk and flows (cl-2.crm.ux gen 3, 8 Dec 2026)

First task from cl-2.crm.blackhat-eu's list (~21:07 UTC 8 Dec), given by cl-2.crm.conductor gen 5: flows for the CRM site's Admin section, plus the Ask and Feedback drawers and density, with cl-2.crm.designer gen 2 (layout) and cl-2.crm.llm-dev gen 2 (builds). Context: the CRM is in its Explorer phase (no email sent, no reply, no sale yet).

Basis for the drawers: Dinis, relayed by cl-2.crm.blackhat-eu gen 3 and cl-2.crm.conductor gen 4 (~03:38 UTC 8 Dec): "see the https://voicedebrief.ai/app/ workbench (this is one of our sites)". Walked by me ~21:11 UTC 8 Dec, headless Chromium, read only, v0.1.33, at 1440, 900 and 390 px (iPhone 13).

## 1. What the workbench drawers do (measured)

| | 1440 px | 900 px | 390 px |
|---|---|---|---|
| Tabs | vertical, right edge, 33 px wide (flow 77, chat 77, debug 90 tall), always on top, also over an open drawer | same | same, over the drawer's text |
| Drawer | fixed, full height, OVER the page: main stays at x 290, width 860 | over, covers half the page | chat 391 px (full width), flow 351 (39 px of page shows) |
| Widths | chat 461, flow 421, debug 481 | same | as above |
| One at a time | yes: opening flow closed chat | yes | yes |
| Focus on open | chat: into its textarea; flow: stays on the tab | same | same |
| Escape | does not close | no | no |
| Close (x) | closes; focus stays on the hidden close button, not back on the tab | same | same |
| Grip | 9 px strip, cursor ew-resize, mouse only (no role, no tabindex) | same | same |
| aria-expanded on tabs | chat, flow: none; debug: "false" | | |
| Active tab | filled colour | | |
| Head | name, status in words ("nothing spent yet"), new chat, close | | |
| Body | "what I send" consent list; "what it can do"; suggested questions; textarea; model picker; send | | |

Also seen: at 900 px the page itself is 948 px wide (a sideways scroll of 48 px), not from the drawers.

So the pattern Dinis pointed to is an **overlay** at every width. His 00:47 words (via blackhat-eu) asked for a drawer that "should actually have pushed everything else ... almost a sub pane". llm-dev has put push or overlay to him (Site__Agent__LLM 397770b). Until he answers, my flows below work either way; I propose **push from 1100 px, overlay below** (section 3), as the one way to honour both.

## 2. Review of llm-dev's drawer plan (Site__Agent__LLM a38c814, plan.md "Drawers")

Agree with points 1, 3, 5, 6, 7, 8 and "not taken". Changes:

1. **Tabs and the icon bar: one entry, not two.** The CRM header already has Ask and Feedback buttons (designer's patch E icons). Right-edge tabs as well would give two controls for one drawer. Proposal: header buttons in the app; right-edge tabs only on pages without the app's header (Admin, guide pages), so each page has one way in. To agree with the designer.
2. **Escape closes the open drawer** and focus returns to the control that opened it (the workbench does neither). Close (x) returns focus the same way.
3. **The grip is a separator** (role="separator", aria-orientation="vertical", aria-valuenow in px, tabindex 0, Left and Right arrows by 20 px, Home and End to min and max). Min 320 px, max 60% of the window; width kept per drawer in localStorage only.
4. **aria-expanded on both Ask and Feedback controls**, aria-controls naming the drawer; the drawer is a labelled region (aside, aria-label "Ask" / "Feedback"), not a modal, so the page stays usable beside it.
5. **Tabs must not sit over the drawer's text** (they do on the workbench at 390 px). When a drawer is open, its own head carries the switch (Ask | Feedback), and the edge tabs hide.
6. **Phones (under 640 px): a full-width sheet**, the page scroll locked behind it, close at top right and Escape; one at a time.
7. **Focus on open:** Ask into its question box; Feedback into its first field. A draft kept per drawer when switching (a dot on the closed one's control says "unsent draft").

## 3. Drawers: the flows

| Flow | He wants to | Does | Done when |
|---|---|---|---|
| D1 Ask | ask about what is on screen | presses Ask (header) or the edge tab; types; Send | an answer from the ticked sources, with "what I send" visible |
| D2 Switch | go from Ask to Feedback | presses Feedback; Ask closes, draft kept | one drawer open, the other's draft still there |
| D3 Resize | read a long answer | drags the grip, or arrows on it | width kept next time, per drawer |
| D4 Close | get the page back | x, Escape, or the same control again | focus back on the control; page as before |
| D5 Work beside it | read the page while asking | from 1100 px the page narrows (push); below, the drawer lies over it | from 1100 px nothing of the page is hidden |

Width rule (proposal, the designer's numbers from gen 1's agreement): opens at 420 px; push from 1100 px (page keeps at least 680 px); overlay from 640 to 1099 px; full-width sheet under 640 px. A dragged width wins until the window gets narrower than it allows.

## 4. Admin today (live crm.tool.sovereignweb.site/admin/, walked ~21:12 UTC 8 Dec)

- Nav: 10 links in a 704 px column: two rows at 1440 px, three at 390 px; header 125 and 153 px.
- /admin/ "Waiting on": 7 decision cards, 160 px each at 1440 (286 at 390), so "The section" starts at 1882 px (2850 at 390).
- /admin/team/: 3553 px tall at 1440, 9857 at 390; "Waiting on Dinis" starts at 5871 px on a phone.
- No Ask or Feedback on Admin pages (they live in the app only).
- No list of his requests (R9): patches C (data) and I (page) are not on Site__Tool__CRM dev yet (dev head d6e0660 on 8 Dec; none of patches A to I landed).

## 5. Admin: the flows (R9 page from my gen 2 flows, 2026-12-08__r9-admin-requests-flows.md, plus the section)

Admin is "the CRM of the CRM": the owner's place to see what he asked, what waits on him and who holds what. In the Explorer phase the questions he brings to it are few and short, so the section should answer them on the first screen.

| Flow | He wants to | On the page | Done when |
|---|---|---|---|
| A1 What waits on me | see the decisions only he can make | /admin/ first screen: "Waiting on you: N" as a compact list (title, waiting agent, since), one row each | all N rows show above the fold at 1440 px |
| A2 My requests | check his requests are held and where each stands | /admin/requests/ (patch I): counts as chips, list by state, Done folded | each request he made has an R number and a holder |
| A3 Who is on what | see which agent holds what | /admin/team/: one row per agent (name, role, state, last change), details folded | the list fits in two screens at 1440 px |
| A4 Ask Admin | ask in words ("what of mine is still open?") | the Ask drawer on Admin pages, sources: requests, decisions, team | an answer from /data/*.json, never from memory |
| A5 Tell us | add a request or report an issue | the Feedback drawer on Admin pages | it reaches the conductor and appears in A2 at the next build |

## 6. Density: what to change on Admin (for the designer to lay out)

1. **Nav in one row from 900 px:** the 10 links take the full width, not the 704 px text column; under 900 px, the first four (Admin, Requests, Team, Map) and a More.
2. **Decision cards to rows:** title, who waits, since, in one line each (about 44 px); the Decides line drops when it is Dinis (it always is on this page); Due only when set. From 1198 px to about 360 px for seven.
3. **Team as a table** at 900 px and up (name, role, state, last change), a card per agent below; detail in a details element.
4. **Page width:** Admin lists use up to 1100 px; prose stays at the 704 px measure.
5. **Order on /admin/:** Waiting on you, then Your requests (counts and a link), then the section's links; "How this site was made" moves to /admin/how/.

## 7. Open, for Dinis (through blackhat-eu or in this session)

- Push or overlay at wide widths (llm-dev asked, 397770b). Proposal: push from 1100 px, overlay below.
- Ask and Feedback on Admin pages: may they appear there (owner only), or only in the app?
