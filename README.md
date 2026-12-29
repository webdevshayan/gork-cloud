<div align="center">

# gork-cloud

**The hosted edition of [gork](https://github.com/webdevshayan/gork) —
the same glass app, with the 24/7 mind on Vercel.**

One monorepo, two deployables: the Flutter phone app (APK) and `mind`,
the proactive brain running as Vercel serverless functions. No daemon
install, no hardware that has to stay awake — the app pairs with your
hosted mind URL + shared secret, and the mind stays up around the clock.

[Deploy the mind](docs/DEPLOY.md) ·
[Build the APK](#build-the-apk) ·
[Upstream (self-hosted edition)](https://github.com/webdevshayan/gork)

</div>

---

## What changed from upstream gork

| | gork (upstream) | gork-cloud (this repo) |
|---|---|---|
| 24/7 brain | daemon installed on your VPS / Termux | `apps/mind` on Vercel — serverless + cron, nothing to keep alive |
| The app | Flutter glass UI | **identical** — same screens, same design tokens, same reference design |
| Heavyweight ops | daemon browser/shell | honest `{ok:false}` on serverless, or proxy to a box you own via `GORK_REMOTE_URL` |
| Storage | `$GORK_HOME` files | Vercel Blob (`BLOB_READ_WRITE_TOKEN`) |
| Termux | a supported install target | **removed** — that entire hosting story is gone |

The app code differs from upstream in exactly three help strings that no
longer advertise a Termux daemon. Everything else — chat, agent, memory,
projects, tasks, panels, integrations, vault, the ambient backdrop — is the
upstream code, unchanged.

## Repo layout

```
apps/app    Flutter app (lib, android, test) — the exact upstream design
apps/mind   Vercel serverless brain (api/* functions + src/) + local dev runner
scripts     the release ritual: version stamp, APK build, size gate
docs        deploy guide, build env, Google Console setup
```

## Deploy the mind

Full guide: [docs/DEPLOY.md](docs/DEPLOY.md). Short version:

```bash
cd apps/mind
vercel link --project gork-cloud-mind
vercel env add GORK_SECRET          # shared secret the app pairs with
vercel env add GORK_API_KEY         # your LLM key (BYOK)
vercel env add GORK_BASE_URL        # OpenAI-compatible endpoint
vercel env add GORK_MODEL
vercel env add NTFY_TOPIC
vercel env add CRON_SECRET
vercel --prod
```

Add a Vercel Blob store (Storage tab → Blob → connect) so the brain
persists; without it the mind runs but reports `persistent:false` in
`/health`. Push to `main` after linking and the `deploy-server` workflow
deploys every change automatically.

## Build the APK

```bash
git clone https://github.com/webdevshayan/gork-cloud.git
cd gork-cloud
scripts/release_apk.sh     # stamps the pubspec version, builds, runs the size gate
# APK: apps/app/build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```

Or let CI do it: the `build-apk` workflow runs the full Flutter test suite,
builds a release APK, checks the bloat gate, and uploads it as an artifact
(attaching it to the GitHub Release when built from a `v*` tag).

## Pair the app with your mind

In the app: **Cloud Computer → AgentVPS** → paste your mind URL (e.g.
`https://gork-cloud-mind.vercel.app`) + the `GORK_SECRET` value. One
connection carries everything server-side: chat handoff, scheduled-task
handoff, the browser agent, the sealed vault, memory rooms and the
credentials upload.

## CI (GitHub Actions)

| Workflow | Trigger | What it does |
|---|---|---|
| `deploy-server` | push to `main` touching `apps/mind/**` | `vercel build` + `vercel deploy --prebuilt --prod` |
| `mind-heartbeat` | every 15 minutes | POSTs `$MIND_URL/api/tick` — Vercel Hobby cron is daily, this is the real pulse |
| `build-apk` | `v*` tags + manual | flutter test → signed release APK → size gate → artifact / release |

Secrets the workflows expect: `VERCEL_TOKEN`, `VERCEL_ORG_ID`,
`VERCEL_PROJECT_ID`, `MIND_URL`, `MIND_TICK_SECRET`. Setup order is in
[docs/DEPLOY.md](docs/DEPLOY.md).

## License

[MIT](LICENSE) — © Shayan Ali Jalbani. Do anything; attribution appreciated.
