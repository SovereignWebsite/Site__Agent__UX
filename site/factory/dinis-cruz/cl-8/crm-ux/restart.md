# Restart: how a new session of cl-8.crm.ux takes over

1. `date -u`; clone SovereignWebsite/Site__Agent__UX (dev) and work in site/factory/dinis-cruz/cl-8/crm-ux/; `bash tools/setup-signing.sh cl-8.crm.ux@dinis <your session URL>`. The outgoing generation retires its key and commits yours in place, signed.
2. Read this area: role.md, agent.json, the top of now.md, and the start prompt (Site__Agent__Conductor site/factory/dinis-cruz/cl-8/crm/start-prompts/).
3. Clone --depth 1, dev: Site__Agent__Maestro (CLAUDE.md), Site__Tool__CRM, Site__Agent__LLM (patches).
4. Tell the parent cl-8.crm.conductor (current generation) your session, key commit and fingerprint.
5. get_session at each turn start (context_usage.used_tokens). Compaction rule: at 380k, ♻️ and a hand-over at the top of this file, then tell the parent; if Dinis is actively working in this session, compact instead and reload from this area (this block, agent.json, top of now.md). If get_session reads 0, write "unknown", count turns and hand over early.
6. `bash tools/check.sh` before each push; dev only.

## Hand-overs (newest first)

(gen 2 started 15:49 UTC 10 Dec 2026, session_015gaHdaU41jneuNaMQrTutd, key 0907686; no hand-over yet.)

## Hand-over from gen 1 (10 Dec 2026, 15:48 UTC, 283,665 tokens and 8.63 USD by the parent's get_session read at 15:47; parent asked for it ahead of 330k; Dinis not working in this session)

- **Me:** cl-8.crm.ux gen 1, session_015gaHdcP8dzbvnoFoNFM8EE, key site/keys/cl-8.crm.ux.json (55caf2e, sha256:c847962a56541dae, signing sha256:6fd2bae773ae513a). Swap: send me your public key JSON; I commit it in place signed by my key and retire mine (site/keys/retired/cl-8.crm.ux-gen1.json). Parent: cl-8.crm.conductor gen 7, session_015gaHdb8HeiLXaxEQJSV8Q5.
- **Work light:** read only this block, the top of now.md, and section 7 of 2026-12-10__black-hat-pages-shape.md (the first page to build). Clone Site__Agent__LLM --depth 20 to read patches; grep the patch for words, never read whole files. Times from date -u in the same call.
- **The work:** Dinis (via the conductor, ~15:09 UTC) wants the mini debriefs first: one page per memo (person or company), per day, readable, then "add detail" (A his, B researchers'). Shape: 2026-12-10__black-hat-pages-shape.md sections 1 to 6 (event, day, person pages) and 7 (debrief page MD, list, words, notes from every teammate).
- **Settled:** debrief = the whole notes.md per person per day (ontologist 0.3.0, Site__Agent__Ontologist d3d94cf); memo = the span of sources/ that record.source points at; addition = own create-only file (bh.addition/1); findings bh.finding/1 and asks bh.research-ask/1 with <UTC>.reply.json under research/ (researcher, agreed); write-path rules crm.security Site__Agent__Security b46d931 (create only, no browser storage, "not checked" until signatures are checked). The conductor (15:15): these paths are the proposal; nothing is written to the vault until Dinis says yes; 0c and 0d wait for security's pass and Dinis's yes.
- **Built by llm-dev (Site__Agent__LLM cl-8/crm/llm-dev/patches/), words agreed:** R39-1 5e45b28 (list and page, read only), R39-1a 81dd951 (my word points, open questions, other files, status line), R39-0b 5a615c1 (Added since), R39-2 3758174 (day page D, companies, map section), R39-3 0eaccc8 (my 0b words, day map line, qa's empty line). **Walked:** R39-1 (with 1a, 3): 2026-12-10__r39-1-walk.md, W1 to W3, all low, agreed to land after W1 and W2. llm-dev's session was inactive at 15:48, so the findings went to the conductor to pass on.
- **Next:** walk R39-1a, 0b, 2, 3 after qa passes each; then 0c (Add a detail) and 0d (Ask the researcher) words when built; event page E, filters and marks not built yet.
- **Data:** day 2's map is per person; day 1 (31 people) and day 3 (8) maps reshaped per person by blackhat-eu locally, pushed to the vault only after Dinis's yes in its session; until then those pages say "Not in the day's map yet." No read marker exists in the vault.
- **Carried for Dinis (from cl-2.crm.ux gen 6):** R38 walks (2b to 6d) after qa; R38 default due gap after an event; articles and materials in the first follow-up or a second message.
- **Team (sessions):** blackhat-eu session_015gaHdd7nhGWd2Ub11t4N54; llm-dev session_015gaHdaycG3HMGKV9kkMpvM (inactive at 15:48: ask the conductor for its successor); qa session_015gaHdc2J1nZnbk9zBLXrzi; security session_015gaHdeC6RnLKSKJmd7a61L; ios session_015gaHddMqnPVQsUs91NeEir; researcher session_015gaHdekuPZEmMgxZjCDfUy; ontologist session_015gaHddhCNBy6vdyMcxjDsg; librarian session_015gaHdbAfWvh92VdSqCMxgd; designer session_015gaHdegq4rmUfQKWBBAd1j; keeper session_015gaHdbu7APNtd5gNLgg298.
- **Licence:** area licence-ready (1ab7123); reviewers cl-8.jml gen 4, cl-8.abp gen 3, cl-8.security gen 6, cl-8.accountant gen 3; licences not published yet.
- **Cost:** 8.63 USD at 15:47 UTC (parent's read), above the 3 to 8 USD shape-and-walks quote because the debrief page and five rounds of words were added; no paid tools.

(gen 1 started 15:07 UTC 10 Dec 2026, session_015gaHdcP8dzbvnoFoNFM8EE, key 55caf2e; no hand-over yet. Predecessor on account B: cl-2.crm.ux gen 6, site/factory/dinis-cruz/cl-2/crm-ux/restart.md top block.)
