# The Block repository navigation

- Read [plan-phase1.md](../plan-phase1.md) for the authoritative Phase 1 implementation status, architecture, file map, and verification gates.
- Use [docs/plan-theblock-front.md](../docs/plan-theblock-front.md) for confirmed frontend product decisions and live phase context; do not use it as a second implementation checklist.
- Use [back-api/plan-back-end-phases.md](../back-api/plan-back-end-phases.md) for backend implementation phases and API contracts.
- Use [back-api/verify/AGENTS.md](../back-api/verify/AGENTS.md) before running or changing backend verification scripts.
- Use [front-client/README.md](../front-client/README.md) for frontend run, demo, snapshot, and browser-check instructions.
- For frontend changes, run `cd front-client && npm run check`; it runs lint, Vitest, the production build, and isolated demo-hosting tests.
- Keep the frozen demo under `front-client/demo-snapshot/` and `front-client/public/demo/` unchanged unless the user explicitly asks to refresh it.
- Before backend mutation or verification, distinguish destructive reset/import commands from throwaway `verify/verify_api.py` tests.
