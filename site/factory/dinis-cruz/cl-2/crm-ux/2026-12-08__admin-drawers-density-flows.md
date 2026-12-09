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

- Push or overlay at wide widths (llm-dev asked, 397770b). Proposal: push from 1100 px, overlay below. **Answered 23:51 UTC: push (section 15).**
- Ask and Feedback on Admin pages: may they appear there (owner only), or only in the app? **Answered 23:51 UTC: yes, owner only (section 15).**

## 8. Folded in: Dinis's brain dump, R13, R15, R17 (relayed by blackhat-eu ~21:19 UTC 8 Dec; Site__Agent__Conductor 28cff88)

Words as relayed in requests.md; flows are mine, to agree with llm-dev and the designer.

### R13 Experiments: POCs and MVPs as feature toggles, on and off; good ones promoted to the main UI
A page under Admin: **/admin/experiments/**, owner only.

| Flow | He wants to | On the page | Done when |
|---|---|---|---|
| E1 See | know what experiments exist | one row each: name, what it does in one line, state (off, on for me, promoted), since, who builds it | every toggle in the code has a row (a test checks it) |
| E2 Try | turn one on for himself | a switch (button, aria-pressed); kept in this browser only; the app shows a small "Experiment" tag where it appears | the feature appears at once, without a rebuild |
| E3 Stop | turn it off | the same switch, or "Turn off" on the tag | the app is as before; nothing in the vault changed |
| E4 Promote | make a good one part of the main UI | "Ask to promote" sends a Feedback item naming it | it shows in his requests (A2), then the keeper merges it as default on |

Rules: an experiment never writes to a vault unless the same write exists outside it; toggles are a JSON list (id, title, line, owner, default) the build reads, so llm-dev's code and this page share one source.

### R15 One person view: everything about a person, then the message, then a draft, send, monitor replies
Builds on the R8 person page (#/person/<id>, patch H, not landed). "We're in the phase of sending. Then next ... receiving."

| Flow | He wants to | Does | Done when |
|---|---|---|---|
| P1 Know | see everything about one person | opens a contact: card (company, role, met, last contact), threads, notes, sessions they were in, proposed actions | one screen at 1440 px; nothing needs another tab |
| P2 Define | decide what to say | "Write a message": purpose (follow up, intro, ask), the points; Ask drawer can draft from the card | a draft he has read, in the vault |
| P3 Draft | put it where it is sent | "Make a Gmail draft" (or "Copy for LinkedIn"); with cl-2.crm.gmail's lane | the draft is in Gmail, the card says "Draft in Gmail, HH:MM UTC" |
| P4 Send | send it | sends from Gmail himself (the CRM never sends on its own in this phase) | the card says "Sent HH:MM UTC" once seen |
| P5 Watch | see replies | the card lists replies on the thread; Hot list surfaces a reply | a reply shows on the card and in Hot list |

Sessions as aggregators (people, topic, images, notes, proposed actions), distinct from one-to-one conversations: on P1 a "Sessions" block lists the sessions the person was in, each opening a session page (people, topic, notes, actions); a session's proposed actions link back to each person's P2.

### R17 Two users of the same data: Dinis in the UI, the note-taking agent in the vault
| Flow | Who | Needs | Done when |
|---|---|---|---|
| S1 Read what the agent wrote | Dinis | each note says who wrote it (agent or him) and when | the UI shows "by <agent>, HH:MM UTC" on agent notes |
| S2 Correct it | Dinis | edit a note; the edit is a new version, the agent's stays readable | the agent sees his edit at its next read |
| S3 Write for him | agent | the vault's files in the shape the UI reads (one schema, versioned) | what the agent writes appears in the UI without a conversion |
| S4 Not overwrite | both | a write that would replace a newer version says so and keeps both | no silent loss; the UI shows "changed by <agent> since you opened it" |

For llm-dev and blackhat-eu: S3 and S4 are the data side; I hold the words and where they show.

## 9. Checked against Dinis's words verbatim (Site__Agent__CRM 763af0a, blackhat-eu memos/2026-12-08__dinis-brain-dump.md, events at 21:05:06 and 21:18:23 UTC)

Section 8 holds. What it missed, now added:

### Admin: three more flows (his 21:05 words)
- "the admin section is basically a visual way to access a lot of the content that we have here" and "where we track ... the management of the CRM ... where we see the features".
- "I should have also an append lane to communicate with you from there ... maybe we add an append lane as messaging ... I could also run agents on the client".
- "an area in there where we write articles": debriefs in his voice, and articles on new features with screenshots, the screenshots in vaults (public read key), not in the repository.
- "a good sense of where we are in terms of the application ... We have not sent one email ... not received a reply ... not had a successful contact, a successful sale".

| Flow | He wants to | On the page | Done when |
|---|---|---|---|
| A6 Message the team | talk to the CRM agents from Admin | /admin/messages/: an append lane (a vault used as messaging): his message, who it is for, replies under it; Ask can run an in-browser agent on it | a message he writes is read by the named agent and its reply shows under it |
| A7 Articles | read the story and what is new | /admin/articles/ (exists in the nav today as Articles): two kinds, Debrief (his words, written up) and Feature (what landed, with screenshots from a vault); newest first | each landed batch has a Feature article; images load from the vault, none in the repository |
| A8 Where we are | see the Explorer phase at a glance | the top of /admin/: the end-to-end path as steps (contact found, message defined, draft made, sent, reply received, follow-up, sale), each "not yet" or "first on <date>" | today every step after "draft made" reads "not yet", from data, not by hand |
| A9 Features | see what exists, what is experimental, what is promoted | joins E1: one list of features with their state | each feature in the app has one row |

### Person view: more from his 21:18 words
- "for each of these contacts ... the same way that we did for the license to operate, that kind of infographic style": P1 gets a **contact card** drawn from a CRM schema (what we capture, what is relevant), rendered like the Licence to Operate image.
- "contacts and the priority contacts": the contact list gets a Priority filter and mark.
- Two kinds of contact: from a session ("a presentation that I saw, which should be themed also by that presentation") and from a conversation. P1 shows which, and the session's theme.
- Sessions show "the people who were involved ... the topic ... the images, the screenshots ... the notes being taken ... the proposed actions", in "a kind of nice UI". Images from vaults.
- "that is the moment where I can do a voice memo ... a debrief ... thinking in a loop": P2 gets **Record a debrief** next to Write a message (voice note into the vault; the note-taking agent picks it up, R17).
- "either work with the CRM directly or the agent": P2 offers both, the page and the Ask drawer.
- Graph and research (his ontologist, graph agent, research per contact or company, R16) are new agent types with b.maestro; P1 leaves room for a "What we know" block they fill later.

### Experiments: two more rules
- "we have to create the MVP, we have to create 2 or 3 views of this, and then once I experiment ... we go, yeah, this makes sense": an experiment may hold two or three variants; E2 lets him pick one.
- "you could even put code sometimes that can start on a Vault and that ends up on the main UI": an experiment's code may load from a vault (allow-listed, our domains only), and moves into the repository when promoted.

### Experiments: security rule (cl-2.security addendum, Site__Agent__Security 8cbaaab, F-B1 high, relayed by the parent ~21:23 UTC)
Code that starts from a vault never runs on the origin that holds vault keys and tokens. Folded into the flows:
- **E2 Try (vault-loaded code and variants):** such an experiment opens in a sandboxed frame with an opaque origin (sandbox without allow-same-origin) or on another origin; it gets only the data the page passes to it by message, never a token or key. The page says so in one line on the tag: "Experiment, runs apart from your vault keys".
- **E4 Promote:** only as signed, versioned files in the repository (the /latest/ and /vN/ folders, R14), reviewed like any other change; never by copying vault code onto the main origin.
- Experiments that are plain repository code (no vault code) keep E2 as written in section 8.
- Three details from cl-2.security (Site__Agent__Security 78dfc1c, ~21:30 UTC): the page accepts frame messages only when event.source === frame.contentWindow, and treats them as data (any write goes through the shown-first confirm panel, never straight from a message); the frame's sandbox is allow-scripts only; srcdoc and blob frames inherit script-src 'self', so experiment code is served from its own path or origin with its own CSP, and the main CSP is never loosened for it.

## 10. Folded in: cl-2.crm.sherpa's walk 01 (Site__Agent__Sherpa ea61144, R18; relayed by the parent ~21:24 UTC)

Sherpa walked v0.1.306 at 390 and 320 px on the demo vault. S2 is my R8 (patch H) and S5 my R4 (patch D), both not live. The rest, as flows:

### Find a person (S1, S3), before P1
| Flow | He wants to | Does | Done when |
|---|---|---|---|
| P0 Find | reach one person fast on his phone | Contacts: a search box at the top, filtering name, company and email as he types (input type search, label "Find a contact"); rows one line from 641 px (R8), compact cards below; Priority filter (section 9) beside it | one name found in two taps; 22 contacts no longer a 5,661 px scroll |
| | from Today's "N people" tile | the tile and the People tab open Contacts directly; the People stub goes | no stub page |

### Decide and move on (S4, S5, S6)
| Flow | He wants to | Does | Done when |
|---|---|---|---|
| X1 Choose | answer a decision | picks an option, or Other with text (R4) | one tap or a short text |
| X2 Note | add why | the note field sits inside the "Record this decision?" confirm (also above, kept in sync) | choosing first and noting after works without Cancel |
| X3 Next step | have the answer change the record | the confirm shows "Next step" prefilled from the option (its consequence, owner, due date), editable, and "Move stage to <stage>" when the option says so | after Write, the company's next step and stage match the answer; nothing stays "Find the right person" by mistake |

### Log a follow-up and set the next one (S7, S8)
| Flow | He wants to | Does | Done when |
|---|---|---|---|
| L1 Log | record what happened | "What happened" focused; What has no preselected kind (or the kind of the button tapped: "Log a call" sets call); the confirm says the kind in words | a call is never written as email |
| L2 Next | leave the overdue list | in the same confirm: "What is the next step, and when?" prefilled with the current one, date empty when overdue | after Write the lead leaves Today's overdue list, in one flow |

### Open an invitation (S9, S10, S11), for the designer on S9's layout
| Flow | Invitee wants to | On /app/#/me | Done when |
|---|---|---|---|
| I1 Start | make a key | the name box and "Make my key" on the first screen at 320 x 568 px; the passkey paragraph folded under "How this works" | both above the fold on an iPhone SE |
| I2 Know where | not be confused by a vault picker | no "Vault: Demo" picker until a vault is open; "No vault yet" in its place | the bar matches the page |
| I3 Only the steps | finish the three steps | owner settings (How it looks, Built-in for owners, Design, Theme, Requests, Keep your vaults, Log out) move under Menu for owners; the invitation page shows the three steps only | an invitee sees three steps and nothing else |

## 11. Folded in: cl-2.crm.sherpa's walk 02 (Site__Agent__Sherpa 1a128ba, 2968b59; R22, Site__Agent__Conductor 8e4550e; relayed ~21:27 UTC)

### Ask (S12 to S14), with llm-dev gen 3
| Flow | He wants to | In the Ask drawer | Done when |
|---|---|---|---|
| D1a Know what Ask can do here | not be offered what cannot work | the head says in one line what answers here: "Answers by searching the site's data" when no built-in model exists (Safari, his iPhone); the "Download the browser's model" button shows only where the browser offers one | on iPhone Safari no download button, and the line says search |
| D1b Ask from where he is | get an answer about the page or vault he is in | sources ticked by context: in the demo, the demo first; site and team records only when ticked, and answered in a separate labelled part ("From the site's team records, read <date>") | "Which decisions are waiting on me?" in the demo names the demo's own decision first |
| D1c Send the question | ask without hunting for a button | Enter sends, Shift+Enter makes a new line; a Send button beside the box (not 600 px below) | on iPhone 13 the box and Send share the first screen of the drawer |

Stale data (S13 showed cl-1 decisions due 2 to 4 Dec): every answer built from a data file says its read time, as the designer's "read 6 days ago" flag does on Admin.

### Invitation, step 2 (S15 to S17)
| Flow | Invitee wants to | On /app/#/me | Done when |
|---|---|---|---|
| I4 Send the key to the right person | know where it goes | "Send by email" fills the inviter's address from the invitation; if none, the page says "Send this to <inviter's name>, who invited you" | no mail opens with an empty To |
| I5 Send something short | not paste a wall of code | the message is two lines and a short link or code; the full key is reached from it; the QR stays for in person | the WhatsApp message fits one phone screen |
| I6 Try it in the demo safely | try the invitation without changing the demo | in the demo, making a key does not replace the walkthrough user; if it must, Today says "The demo now shows you, <name>, as a new team member" with "Back to Owner A" | Today in the demo is as before, or says why not |

## 12. The path steps: one list, each from data (agreed with llm-dev gen 3, ~21:55 UTC 8 Dec)
The person card and Admin's Where we are read one ordered list (pathSteps in the model). A step's date is the first time its rule held; where the data cannot tell, it reads "not yet", never guessed; views may fold steps, never rename them.

| Step | Holds when |
|---|---|
| Contact found | a person record exists (its created or met date) |
| Message defined | a draft for that person in drafts/ that he has approved (approved_at set); an agent's unapproved draft does not count |
| Draft made | that approved text placed where it is sent: a Gmail draft id recorded, or "copied for LinkedIn or other" recorded with when |
| Sent | an outgoing message to that person on a thread (mail record, or a logged action of kind email or linkedin with sent_at) |
| Reply received | an incoming message from that person on a thread after the first sent |
| Follow-up drafted | an approved draft dated after the reply, or after sent when there is no reply and the next step is a follow-up |
| Follow-up sent | an outgoing message after the first sent |
| Sale | the lead's stage is won, or a sale record exists |

Also agreed: priority { on, by, at } on crm.person/1 (additive); a lead's write conflict names "<company>'s record".

## 13. I1 to I3 built by the designer (Site__Tool__CRM bd1c002 as cee8245 here; Site__Agent__Design c01a5c5), checked ~21:57 UTC 8 Dec
Applied with git am on a fresh dev d6e0660, built (node crm/scripts/build-site.mjs), served locally, walked at 320 x 568, 390 x 664, 1440 x 900. "Make my key" bottom at 517 px (320), 463 (390), 407 (1440): on the first screen everywhere; "How this works" folds the passkey text; no "Vault: Demo" anywhere on You before a vault; "No vault yet" shows in the bar at 1440 (hidden under 400 px, the heading says it); from=invitation shows the steps only (no How it looks, no Requests). A plain #/me keeps How it looks and Requests for a first-time explorer: agreed, I3 is about the invitation path. No sideways scroll.

## 14. P0 built by the designer (Site__Tool__CRM d99e41c on bd1c002; Site__Agent__Design b471cdb), checked ~22:04 UTC 8 Dec
Applied on I1 to I3 on a fresh d6e0660, built, walked at 390 and 1440 on the demo's 22 contacts. Search box labelled "Find a contact" (type search) on the first screen (y 475 at 390, 380 at 1440); filters as typed; status line in a live region; Contacts page 2,988 px at 390 (was 5,661); no sideways scroll. Two word points: with no match the live status says "0 contacts match", while the visible line says "No contact matches. Clear the box to see everyone." (say the same in both); and "1 contact matches" in the singular. Left: Priority filter (waits on llm-dev's priority field) and the People stub and tile (flow P0, for llm-dev or a small patch).

## 15. Dinis's answers on the drawers (8 Dec 2026, 23:51:15 UTC)

Dinis Cruz, verbatim, in cl-2.crm.blackhat-eu gen 3's session (event be805884), relayed and checked by cl-2.crm.conductor gen 7 (Site__Agent__CRM de7c5a5): "1 push, yes; 2 myself; 3 yes; 4 yes". Item 1 on blackhat-eu's list held my two questions (section 7):

- **Push:** on wide screens the Ask and Feedback drawers push the page aside rather than lie over it. The width rule in section 3 stands as written: push from 1100 px (the page keeps at least 680 px), overlay from 640 to 1099 px, full-width sheet under 640 px. D5 (work beside it) now holds from 1100 px.
- **Admin:** Ask and Feedback may appear on Admin pages too, for the owner only (Admin pages are owner only already). Same drawers, same rules (one at a time, Escape closes, focus returns to the tab); the consent list "what I send" names the Admin page it came from.

Items 2 to 4 of that list are not mine. The designer and llm-dev have the answers from the parent. Still open in this session: lane R1 (ABP), which needs Dinis's words here.

Built (llm-dev gen 4): Y follows this rule (Site__Agent__LLM ced73d9, commit 5d2183c), walked once qa has run it. Z, agreed with llm-dev gen 4 at 00:06 UTC 9 Dec: the Admin pages show Ask and Feedback only when this browser holds the owner flag (crm.owner-here, set when an owner opens the vault, cleared on lock, on leaving it and on a switch to demo or visitor; it decides what is shown, it protects nothing). Feedback on Admin opens the same drawer and form on the page, loaded on the first press ("Loading the feedback form..."); if it cannot load: "Feedback could not load here. Open it in the app", a link to /app/ naming the Admin page. "Sent with it" and "what I send" name the Admin page by title and path.
