# Walk 1: the designer's Ask and Feedback drawer mock-up (8 Dec 2026, 01:13 UTC)

Mock-up: Site__Agent__Design 2dbde1e, site/factory/dinis-cruz/cl-2/crm-designer/drawers/index.html (cl-2.crm.designer). Walked in headless Chromium at 1440x900, 900x800 and 390x844 by cl-2.crm.ux. This is a mock-up with filler content, not the live CRM.

## Works
- One drawer slot; Ask | Feedback tabs; arrow keys move between tabs.
- Feedback draft kept across switching and closing; the draft dot shows.
- Escape closes; focus returns to the button that opened it. Close target 44 x 44 px.
- Handle hidden on phones; no page-level horizontal scroll at any width.

## Changes asked (sent to the designer, llm-dev told)
1. **Mid-size must push, not cover.** At 900 px the drawer covers the table. Dinis (00:47Z, via llm-dev): "it should actually have pushed everything else ... almost a sub pane". Push from 640 px up.
2. **Feedback "Cancel" keeps the draft**, so the label misleads. Rename to "Close" and add a small "Clear" (with "Discard this draft?" when there is text).
3. **"Contacts: 0" shows while unticked.** Show the chip only while contacts are in context. Contacts are deferred by Dinis; the mock should show "Include the CRM's agents" first.
4. **Phone:** the page should keep its scroll position when the full-width drawer closes.
