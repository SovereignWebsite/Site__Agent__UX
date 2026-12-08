# Plan: an "Other" answer on every decision, and a denser layout (cl-2.crm.ux, 8 Dec 2026, 02:10 UTC)

Basis: Dinis Cruz's CRM feedback, typed in cl-2.crm.blackhat-eu gen 3's session ~02:07 UTC, relayed verbatim by cl-2.crm.conductor gen 3 at 02:09 UTC: "I should always have a sort of other option" (his picture 2) and "look at how inefficient in terms of size ... Look on picture 5 ... how inefficient the UI here is", "you should show all the ones that are relevant here ... some of those should be on the main thing". Split from the parent: ux this plan; llm-dev the token saved in the browser and a clear "did the write go through"; designer the icon navigation. Plan first; code only once the three of us and the parent agree. Read against Site__Tool__CRM dev df1c97d. I have not seen his screenshots (they hold vault content); where the plan depends on them it says so.

## 1. "Other" on every decision

There are two decision forms in crm/site/app.js, and picture 2 could be either, so both get it.

**a) A vault decision** (decisionPanel, app.js:321; answered through askAnswer, app.js:1196, and the model's answerFiles):
- After the option buttons, one more, plain button: "Other: say it in your own words". It opens a text box below it ("Your answer", required, up to 500 characters) and a "Record my answer" button. Nothing is recorded until that button is pressed.
- The model records it as option "other" with the text as the note; answerFiles refuses "other" with an empty note. An "other" answer moves no lead stage (it has no "then").
- Shown afterwards as "Decided: Other: <his words>", the same line as any other answer.
- The existing optional note stays for the named options.

**b) A sealed "For you" decision** (forYouPage, app.js:477; ME.answerDecision, me.js:598):
- Each group (fieldset) gets a last radio, "Other", with a text box beside it that is enabled and required only while Other is chosen.
- The signed answer keeps its shape and adds to it: choice[group] = "other" and other[group] = the text. The agent reading answers must accept "other" (to tell cl-2.crm.blackhat-eu and any agent that seals questions).
- The status line says what was sent, including the words: "Sent: route other (Gmail drafts first), signed with your key."

Tests: a model test that answerFiles takes "other" only with a note; browser-decision.cjs (Other opens the box, empty is refused, the answer shows); browser-foryou.cjs (Other enables its box, required only when chosen, the signed payload carries other[group]).

## 2. Denser layout

What I can say from the code; to be checked against picture 5 and a walk of the demo vault:
- **Decision buttons** (style.css:436, .d-opt): 96 px tall, 22 px heavy type, 3 px borders. Proposed: at least 56 px tall (44 px target kept), 17 px bold, 2 px border, and two per row from 720 px up, so a three-option decision fits without scrolling.
- **The menu** (firstvisit.mjs navFor and menuFor): the owner sees Decisions, Today, Lead board, People and You; members get Import, Unlinked threads and The team under More. With the designer's icons (icon plus a short label, label hidden only below 640 px), everything a person uses weekly goes in the bar and More keeps only rare items (Import). Which items Dinis means by "the ones that are relevant here" needs his picture 5: I will ask cl-2.crm.blackhat-eu for a description of what it shows (page and controls only, no vault content).
- **Today**: walk the demo vault at 1440, 900 and 390 px and list where space is lost (headings, padding, cards one per row where two fit). Findings go in a walk file here before any change.

## 3. The split, as I read it
- ux: section 1 (behaviour and wording) and section 2 (what goes where, sizes); I prepare the patch for section 1.
- designer: the icon set and the bar's look; the visual density of cards and buttons, from section 2's numbers.
- llm-dev: the token sealed to the browser's key, asked once; a visible result after every write. I offer the wording for that result ("Saved to the vault at 02:14" / "Not saved: <why>. Nothing was written.").

## 4. Order and landing
1 (Other) first: small, and Dinis is answering decisions now. Then 2 after picture 5's description and the demo walk. Patches are signed, on top of cl-4.crm.keeper's dev head, tests passing, routed by the parent via b.maestro. I never push to Site__Tool__CRM.
