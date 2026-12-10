# Restart: how a new session of cl-8.crm.ux takes over

1. `date -u`; clone SovereignWebsite/Site__Agent__UX (dev) and work in site/factory/dinis-cruz/cl-8/crm-ux/; `bash tools/setup-signing.sh cl-8.crm.ux@dinis <your session URL>`. The outgoing generation retires its key and commits yours in place, signed.
2. Read this area: role.md, agent.json, the top of now.md, and the start prompt (Site__Agent__Conductor site/factory/dinis-cruz/cl-8/crm/start-prompts/).
3. Clone --depth 1, dev: Site__Agent__Maestro (CLAUDE.md), Site__Tool__CRM, Site__Agent__LLM (patches).
4. Tell the parent cl-8.crm.conductor (current generation) your session, key commit and fingerprint.
5. get_session at each turn start; hand over here at 380k unless Dinis is actively working with you.
6. `bash tools/check.sh` before each push; dev only.

## Hand-overs (newest first)

(gen 1 started 15:07 UTC 10 Dec 2026, session_015gaHdcP8dzbvnoFoNFM8EE, key 55caf2e; no hand-over yet. Predecessor on account B: cl-2.crm.ux gen 6, site/factory/dinis-cruz/cl-2/crm-ux/restart.md top block.)
