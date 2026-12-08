# Restart: how a new session of cl-2.crm.ux takes over

1. `date -u`; clone SovereignWebsite/Site__Agent__UX (dev) and work in site/factory/dinis-cruz/cl-2/crm-ux/; `bash tools/setup-signing.sh cl-2.crm.ux@dinis <your session URL>` there. The predecessor marks its key superseded first; commit only site/keys/cl-2.crm.ux.json, signed, with the trailers.
2. Read this area: role.md, agent.json, now.md (newest first), and the start prompt (site/factory/dinis-cruz/cl-2/crm/start-prompts/cl-2.crm.ux.md).
3. Clone --depth 1, dev: Site__Agent__Maestro (CLAUDE.md), Site__Tool__CRM, Site__Agent__ABP (licence image brief).
4. Tell the parent cl-2.crm.conductor (current generation; gen 3 is https://claude.ai/code/session_01Kw9UwEpMMEntdhEWf8qsAZ) your session, key commit and fingerprint; then cl-2.licence-to-operate and cl-2.jml.
5. Check context (get_session) at each turn start; hand over here just before 380k unless Dinis is actively working with you.
6. `bash tools/check.sh` before each push; dev only.

## Hand-overs (newest first)
- none yet (gen 1 started 8 Dec 2026, 00:56 UTC).
