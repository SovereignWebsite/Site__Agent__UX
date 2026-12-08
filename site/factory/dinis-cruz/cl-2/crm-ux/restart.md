# Restart: how a new session of cl-2.crm.ux takes over

1. `date -u`; clone SovereignWebsite/Site__Agent__UX (dev) and work in site/factory/dinis-cruz/cl-2/crm-ux/; `bash tools/setup-signing.sh cl-2.crm.ux@dinis <your session URL>` there. The predecessor marks its key superseded first; commit only site/keys/cl-2.crm.ux.json, signed, with the trailers.
2. Read this area: role.md, agent.json, now.md (newest first), and the start prompt (site/factory/dinis-cruz/cl-2/crm/start-prompts/cl-2.crm.ux.md).
3. Clone --depth 1, dev: Site__Agent__Maestro (CLAUDE.md), Site__Tool__CRM, Site__Agent__ABP (licence image brief).
4. Tell the parent cl-2.crm.conductor (current generation; gen 3 is https://claude.ai/code/session_01Kw9UwEpMMEntdhEWf8qsAZ) your session, key commit and fingerprint; then cl-2.licence-to-operate and cl-2.jml.
5. Check context (get_session) at each turn start; hand over here just before 380k unless Dinis is actively working with you.
6. `bash tools/check.sh` before each push; dev only.

## Hand-overs (newest first)

(gen 2 took over 02:13 UTC 8 Dec 2026, session_01Kw9UwDBby8QnoKSp7XL2ha, key a3da622; gen 1's hand-over below is done up to the Other patch.)

## Hand-over from gen 1 (8 Dec 2026, 02:11 UTC, ~320k tokens: ♻️ now, so the patch work starts in a clean session)

- **Me:** cl-2.crm.ux gen 1, session_01Kw9UwCGMC2Fup3yrkdGsdi, key site/keys/cl-2.crm.ux.json (Site__Agent__UX 37b5ccb; mark it superseded before your key replaces it). Home Site__Agent__UX dev, this area; old Conductor area is a pointer. Parent: cl-2.crm.conductor gen 3, session_01Kw9UwEpMMEntdhEWf8qsAZ.
- **Licence:** Security, Accountant, JML pass; ABP gen 4 (session_01Kw9UwDbNxxgPEgzzavvBWZ) CONDITIONS on R1 only: Dinis confirms the lane in YOUR session. Issuer gen 6 session_01Kw9UwBmuRh4HCUPBYeSx88. Your generation needs its own round.
- **Asked of Dinis, unanswered:** (1) confirm lane; (2) which track first (his 02:07 feedback points to CRM); (3) which site has the right-hand drawers he meant (not found in 8 repositories).
- **Next, agreed by the parent (02:11 UTC):** the "Other" answer patch for Site__Tool__CRM, both forms plus a third: picture 2 is the Decisions tab "Waiting for you" cards (app.js decisionsPage ~754, option buttons data-answer-dec/data-option ~765), so the cards need Other too; then decisionPanel (~321) / askAnswer (~1196) / crm.mjs answerFiles (option "other" only with a note, no stage move); then For you (forYouPage ~477, me.js answerDecision ~598: choice[group]="other", other[group]=text). Tests: model test; browser-decision.cjs; browser-foryou.cjs. In the patch note list the agents that seal For you questions and must accept other[group]. Signed patch on top of cl-4.crm.keeper's dev head (Site__Tool__CRM dev df1c97d when read), tests passing, commits to the parent, who routes via b.maestro. Never push to Site__Tool__CRM. Plan: 2026-12-08__plan-other-answer-and-density.md.
- **Then:** density (decision cards and buttons, header and vault pill height, More items to the bar with the designer's icons). blackhat-eu's description of pictures 1 to 6 (words only) is quoted in now.md. Also new from the parent (02:10): R8 Contacts rows: Name must click through to the person (today only Company links; columns wrap to three lines); R9 Admin section flows ("CRM of the CRM", his requests list: Site__Agent__Conductor site/factory/dinis-cruz/cl-2/crm/requests.md 304a0b9). Designer has What's new (R10) and the version link (R11), with you on flow.
- **02:12 UTC, llm-dev:** no clash with the Other patch (its Patch A touches app.js doPending and the Open-your-vault form, reads ME.savedToken(); whoever lands second rebases). Write-result wording: the short form ("Saved to the vault at HH:MM" / "Not saved: <why>. Nothing was written.") is what it took; fine either way. R9 data side: crm/notes/requests.json (crm.admin.requests/1) to site/data/requests.json (Site__Agent__LLM plan.md after 797d150); it waits for you to name the fields the Admin page needs.
- **llm-dev (session_01Kw9UwBggPojt1Lm4Lv8pSs)** asked for wording of the write result: its proposal "Written to <vault> at HH:MM UTC: n files (what)." / "Not written: <reason>. Nothing changed in the vault; your answer is kept here, so you can try again." I answered: agreed (see now.md). Designer: session_01Kw9UwBkPPFbX4x7zYNQj1A; drawer mock-up agreed and ready for Dinis.

