# gork-mind — the proactive, never-forgetting brain (hosted)

This is the **hosted server** of gork-cloud: the same brain upstream gork
runs as a daemon on a VPS/Termux box, deployed as **Vercel serverless
functions** instead. No hardware of yours has to stay awake — Vercel runs
it, a Blob store remembers for it, and cron + a GitHub Actions heartbeat
give it its pulse.

It speaks the **entire gork daemon REST contract** (`/health`, `/tasks`,
`/run`, `/config`, `/skills`, `/v1/messages`, `/v1/jobs/*`,
`/v1/conversations/*`, `/v1/browser/*`, `/v1/vault`, `/v1/google/*`, ntfy
push, `X-Gork-Secret` / Bearer auth, `/health` open) — so the phone app
pairs with it exactly like it pairs with a VPS daemon:
**Cloud Computer → AgentVPS → this URL + the secret**.

On top of the contract it adds the mind layer:

## The subconscious (never forgets anything)

- **Append-only lifetime journal** — every chat turn, task run, tool call,
  browser op, proactive decision and self-invocation is journalled with a
  timestamp *before* anything else happens; compaction never deletes events.
- **Curated core** — facts (`remember`) and goals (`set_goal`) the agent
  keeps about the user and itself, capped and ranked, always injected.
- **Retrieval** — pure-JS TF-IDF-lite over the whole journal (no embedding
  API needed) + recency boost, injected into every single LLM call alongside
  the core facts, open goals and a recency window. The agent literally
  cannot "forget": its past is in its context.

## Self-invocation ("call himself at any time, with all the context")

- `spawn_self` tool (or `POST /api/spawn`): the agent queues a task for its
  future self with a context note. The wake-up turn loads the relevant
  journal slice as context, does the work with tools, reports via ntfy, and
  may spawn itself again (depth-capped, default 3; 3 pending max; 6/hour).

## Proactive (like a real human)

- The **tick** processes queued chat jobs, runs due scheduled tasks, processes
  spawns, then does a **proactive review**: a self-review of recent life that
  either says nothing (honest silence) or sends ONE short, memory-anchored
  message via ntfy, optionally spawning itself. Rate-limited by
  `GORK_PROACTIVE_MINUTES` (default 180) with `GORK_QUIET_HOURS` (default
  `23:00-08:00`).

## REST — mind layer

| Method | Path | What |
|---|---|---|
| POST | `/api/agent` `{text, mode?}` | one synchronous agent turn (full tool loop + subconscious) |
| POST | `/api/spawn` `{task, note?}` | wake the agent later with full context |
| POST/GET | `/api/tick` | the heartbeat (accepts `Bearer $CRON_SECRET` for Vercel cron / GitHub Actions) |
| GET | `/api/memory?q=&k=` | search the subconscious |
| POST | `/api/memory` `{fact?, goal?, status?, importance?}` | remember / set-goal |
| GET | `/api/journal?limit=` | read the raw lifetime log |
| GET | `/api/brain` | full diagnostics: backend, persistence, memory, jobs, spawns, config |

Heavyweight ops (real Chromium browser, shell) return an honest
`{ok:false, error: …}` on serverless — unless you point `GORK_REMOTE_URL`
at a box you own that runs the upstream daemon; the mind proxies to it.
Nothing pretends.

## Deploy — Vercel

See [docs/DEPLOY.md](../../docs/DEPLOY.md) in the repo root. Short version:

```bash
cd apps/mind
vercel link --project gork-cloud-mind
vercel env add GORK_SECRET            # shared secret the app pairs with
vercel env add GORK_API_KEY           # your LLM key (BYOK)
vercel env add GORK_BASE_URL          # OpenAI-compatible endpoint
vercel env add GORK_MODEL
vercel env add NTFY_TOPIC
vercel env add CRON_SECRET
vercel --prod
```

Storage: add a Vercel Blob store to the project (Storage tab → Blob →
connect) — `BLOB_READ_WRITE_TOKEN` is injected automatically and the brain
persists in `gork-mind/*`. Without it the mind runs but reports
`persistent:false` in `/health` (honest).

The pulse: `vercel.json` keeps a daily cron on `/api/tick` (Hobby floor);
the repo's `mind-heartbeat` GitHub Actions workflow ticks every 15 minutes
so jobs, spawns, due tasks and proactive reviews actually run around the
clock. The tick is idempotent — both can fire freely.

## Local development

```bash
npm start            # node server.js — same brain, long-running on localhost
GORK_STORE=file GORK_HOME=./data npm start
```

`server.js` exists for development and any long-running box; on Vercel the
`api/*` functions use the identical router. Config changes via `POST
/config` apply live (overlay beats env) — no restart needed.

## Notes

- `POST /v1/config` redacts `GORK_API_KEY` and `GORK_CONNECTOR_*`; values
  are never echoed back.
- Jobs are operational state (last 200); the journal is the permanent record.
- Secrets are sealed with AES-256-GCM (`GORK_SEAL_KEY` or `GORK_SECRET`),
  listed by label only, never returned by any endpoint.
- The data layout (`state.json`, `manifest.json`, `journal-*.json`) is the
  same as upstream gork's daemon — a brain can migrate between a Vercel
  Blob store and a folder by copying.
