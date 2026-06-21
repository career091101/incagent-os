# PROJECT KNOWLEDGE BASE

**Generated:** 2026-06-21
**Commit:** none; this folder is not a git repository
**Branch:** none

## OVERVIEW

INCAGENT is an autonomous company operating system: goal, budget, approval, then market actions and reporting. This checkout is a mixed artifact workspace, not a standard single app.

## STRUCTURE

```
incagent-os-main/
├── README.md                  # product intent and operating loop
├── HANDOFF.md                 # current state; contains sensitive-looking legacy context
├── refactor-instructions.md   # safety-first implementation plan
├── docs/                      # architecture, onboarding, company strategy
├── apps/console/              # static approval/ringi HTML
├── apps/web/public/           # static landing page; form endpoint is TODO
├── apps/engine/               # Node Slack engine and Supabase edge/migration notes
├── orchestrator/              # Python model pipeline
├── packages/                  # funnel, persona, ringi SQL, skill cache
├── products/                  # offer/listing/fulfillment materials
└── scripts/                   # standalone automation scripts
```

## WHERE TO LOOK

| Task | Location | Notes |
| --- | --- | --- |
| Understand product intent | `README.md`, `docs/ARCHITECTURE.md` | Approval-before-spend is core. |
| Continue current project state | `HANDOFF.md`, `refactor-instructions.md` | Do not copy secrets from HANDOFF into new docs. |
| Slack engine changes | `apps/engine/src/` | `index.js` switches real/mock by `OPENAI_API_KEY`. |
| Static approval UI | `apps/console/` | Plain HTML surfaces. |
| Python development pipeline | `orchestrator/pipeline.py` | Human confirmation before Codex by default. |
| SQL/ringi reconstruction | `packages/ringi/migrations/` | Some files are records/stubs, not full source of truth. |
| Skill acquisition | `packages/skills/`, `scripts/skill_acquire.py` | Security scan gate before adoption. |
| Sales/offers | `products/` | Treat as business copy, not runtime code. |

## CODE MAP

LSP/codegraph tools were not available in this session, so reference centrality is unmeasured.

| Symbol/File | Type | Location | Refs | Role |
| --- | --- | --- | --- | --- |
| `src/index.js` | Node entry | `apps/engine/src/index.js` | unmeasured | Starts Slack app, real or mock. |
| `slack-bot.js` | Slack app | `apps/engine/src/slack-bot.js` | unmeasured | `/incagent`, `/business-select`, approval actions. |
| `reception-leads-cli.js` | CLI | `apps/engine/src/reception-leads-cli.js` | unmeasured | Builds reception lead CSV/JSON and optional DB insert. |
| `loop.ts` | stub | `apps/engine/src/loop.ts` | unmeasured | Loop sketch only; DB function is current real loop. |
| `pipeline.py` | CLI | `orchestrator/pipeline.py` | unmeasured | PM -> architect -> pipe -> Codex workflow. |
| `freelancer_worker.py` | script | `scripts/freelancer_worker.py` | unmeasured | Freelancer search/proposal workflow. |
| `post_to_x.py` | script | `scripts/post_to_x.py` | unmeasured | X posting; use dry-run first. |

## CONVENTIONS

- Japanese is the default working language for user-facing notes in this workspace.
- Money, external posting, bids, purchases, production DB changes, and real Slack/API sends require human approval.
- Every paid action needs expected return, risk, and a stop condition.
- Secrets must not be added to code, docs, logs, or chat. Rotate anything that was pasted historically.
- The Supabase schema name `"loop"` must be quoted in SQL and PL/pgSQL.
- Root has no CI, no root package manager config, and no common test runner.
- This folder is not a git repository; skip commit, push, PR, and merge reporting unless moved into a real clone.

## ANTI-PATTERNS

- Do not run destructive SQL against production Supabase.
- Do not decide whether `loop.ts` or `jiso_loop_tick()` is the source of truth without asking.
- Do not stop or redefine production cron without explicit approval.
- Do not treat migration comments as verified live DB definitions.
- Do not perform real Freelancer/X/Slack/OpenAI actions when a dry-run or draft exists.
- Do not create broad cleanups, renames, or formatting-only changes while working on safety debt.

## COMMANDS

```bash
cd apps/engine && npm install
cd apps/engine && npm start
cd apps/engine && npm run dev
cd apps/engine && npm run leads:reception -- --input sample.html --json
python3 -m py_compile scripts/*.py orchestrator/pipeline.py
python3 scripts/post_to_x.py --dry-run
python3 scripts/freelancer_worker.py --dry-run
python3 scripts/skill_acquire.py "プレゼン スライド 作成"
python3 orchestrator/pipeline.py --task-file refactor-instructions.md --dry-run
```

## NOTES

- `HANDOFF.md` includes operational history and sensitive-looking values. Use it for context, not for copying credentials.
- Tests, lint, build, GitHub Actions, Docker, and Makefile are absent.
- `apps/web/public/index.html` has a TODO form endpoint and is not production-complete.
- `__pycache__` files exist in the workspace; avoid expanding that noise.
