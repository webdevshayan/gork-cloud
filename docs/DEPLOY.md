# Deploy guide — mind on Vercel, APK from CI

One-time setup, in order. After this, every push to `main` deploys the mind
automatically and every `v*` tag ships an APK.

## 1. Deploy the mind to Vercel

```bash
cd apps/mind
vercel link --project gork-cloud-mind     # creates the project; prints org/project ids
vercel env add GORK_SECRET                # long random string — the app's pairing secret
vercel env add GORK_API_KEY               # your LLM API key (BYOK: OpenAI/OpenRouter/Gemini/…)
vercel env add GORK_BASE_URL              # OpenAI-compatible chat completions base URL
vercel env add GORK_MODEL                 # model id your endpoint serves
vercel env add NTFY_TOPIC                 # ntfy.sh topic for proactive notifications
vercel env add CRON_SECRET                # long random string — guards /api/tick
vercel --prod
```

Optional envs (sensible defaults exist): `GORK_PROACTIVE_MINUTES` (180),
`GORK_QUIET_HOURS` (`23:00-08:00`), `GORK_SEAL_KEY` (falls back to
`GORK_SECRET`), `GORK_SPAWN_DEPTH` (3), `GORK_SPAWN_HOURLY` (6),
`GORK_REMOTE_URL` + `GORK_REMOTE_SECRET` (proxy browser/shell to a box you
own).

**Persistence:** open the project in the Vercel dashboard → Storage tab →
Create Blob store → connect to this project. `BLOB_READ_WRITE_TOKEN` gets
injected automatically; the brain then persists in `gork-mind/*`. Without
it the mind runs but honestly reports `persistent:false` in `/health`.

Verify:

```bash
curl https://gork-cloud-mind.vercel.app/health         # open liveness endpoint
curl -H "Authorization: Bearer $CRON_SECRET" -X POST \
     https://gork-cloud-mind.vercel.app/api/tick
```

## 2. GitHub repo secrets

Repo → Settings → Secrets and variables → Actions:

| Secret | Value | Used by |
|---|---|---|
| `VERCEL_TOKEN` | Vercel account token (vercel.com → Account Settings → Tokens) | `deploy-server` |
| `VERCEL_ORG_ID` | your team/user id — `vercel whoami` / `vercel teams ls`, or from `apps/mind/.vercel/project.json` after `vercel link` | `deploy-server` |
| `VERCEL_PROJECT_ID` | the project id from the same `project.json` | `deploy-server` |
| `MIND_URL` | `https://gork-cloud-mind.vercel.app` (no trailing slash) | `mind-heartbeat` |
| `MIND_TICK_SECRET` | same value as `CRON_SECRET` | `mind-heartbeat` |

## 3. Pair the app

1. Install the APK (from Releases, or `scripts/release_apk.sh` locally).
2. App → **Cloud Computer → AgentVPS**.
3. URL: your mind URL. Secret: `GORK_SECRET` value. Save.
4. The status pill turns live; `/health`-backed errors surface verbatim.

## 4. The pulse, honestly

- `vercel.json` registers a **daily** cron on `/api/tick` — that is the
  Hobby-plan floor, by plan, not by choice.
- The `mind-heartbeat` GitHub Actions workflow ticks every **15 minutes**
  (GitHub scheduled workflows can start a few minutes late; the tick is
  idempotent, so late/dropped runs cost nothing).
- Want minute-level? Point a free external pinger (cron-job.org) at
  `POST /api/tick` with `Authorization: Bearer $CRON_SECRET` — the endpoint
  accepts GET and POST.

## 5. Build the APK locally

```bash
flutter pub get          # inside apps/app
flutter test             # full suite — the quality gate
scripts/release_apk.sh   # from repo root: version stamp + build + size gate
```

Release signing comes from outside the repo (upstream issue #51 contract):
untracked `apps/app/android/key.properties` or `GORK_KEYSTORE_*` env vars.
Without either, release builds fall back to DEBUG signing with a loud
warning — CI generates its own ephemeral keystore so its artifact is always
release-signed, but distribute it as a CI build, not the release identity.
