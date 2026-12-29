# SHIP_STATUS — Mission Board

_Last updated: 2026-12-29, late evening (Asia/Karachi). This file lives in `download/` so it is always user-visible. A copy ships in the repo at `repos/gork-cloud/SHIP_STATUS.md`._

## Latest mission — gork-cloud monorepo: BUILT + FULLY VERIFIED, one step from GitHub

> "Remove the termux part, just use the app and the hosted vercel server.
> Create a new repo, monorepo architecture, ship both server and the APK,
> with the exact same design used in Gork."

**Answer: YES — built and verified.** The mind already speaks the entire gork
daemon REST contract over HTTP, so the Termux daemon was never required — the
Vercel deployment serves the identical contract.

### What happened this session (sandbox was recycled — recovered everything)

1. `repos/gork-cloud/` and `repos/gork-ref/` came back **empty** (the recycle
   wiped their working trees). The full tree survived in
   `download/gork-cloud-monorepo.tar.gz` → **extracted and restored** (222 files).
2. Git history rebuilt: `0a911f7` (monorepo) + `eb0b25d` (test fixes) on `main`,
   remote already pointed at `github.com/webdevshayan/gork-cloud`.
3. **Mind server re-verified live** (`node server.js`):
   `/health` → ok, persistent:true · `/api/tick` idempotent (ran:0, review honest
   "no provider") · `/api/memory` fact write → TF-IDF retrieve hit · bad secret
   → `bad or missing X-Gork-Secret`.
4. **Flutter SDK 3.50.4 reinstalled** (the previous session's SDK was recycled
   before the suite ever ran) and **the full test suite ran for the first time:
   452/452 green** — after fixing 4 stale tests the recycle had been masking:
   - 3 script-guard tests read `scripts/*.sh` + `docs/BUILD-ENV.md` with upstream
     CWD assumptions → now resolve the monorepo root (`apps/app/pubspec.yaml`)
     and are CWD-independent;
   - `cloud_computer_test` still expected the Termux `curl -fsSL` installer card
     → now expects the `npx vercel` mind-deploy card (the Termux removal, proven
     by a test).
5. Tarball regenerated; `gork-ref/` empty dir removed.

### Delivered (all committed locally at `repos/gork-cloud`, 2 commits on `main`)

| Piece | What |
| --- | --- |
| `apps/app` | upstream gork Flutter app **verbatim** — glass UI, ambient sky, design tokens, 452 tests green — except 3 help strings that no longer mention Termux + version 1.27.0+36 |
| `apps/mind` | Vercel serverless brain: full daemon REST contract + subconscious (journal, TF-IDF retrieval), spawns, proactive tick, ntfy push, sealed vault. `node server.js` kept for local dev |
| Termux removal | `daemon/`, `termux-install.sh`, Python sidecar `server/` not carried over; onboarding + Cloud Computer strings point at your mind URL |
| CI ×3 | `deploy-server` (main → Vercel, prebuilt), `mind-heartbeat` (15-min tick — Hobby cron compensation), `build-apk` (flutter test → ephemeral-keystore signed APK → size gate → artifact/Release) |
| Docs | `README.md` (hosted edition + upstream diff table), `docs/DEPLOY.md` (all envs, 5 GitHub secrets, pairing steps), rewritten `apps/mind/README.md` |
| Scripts | `scripts/release_apk.sh` (version stamp + slim build + gate), `scripts/check_release_apk.sh` (bloat gate), `scripts/patch_flutter_tools_repos.sh` (build-box repair) |

### The ONE blocker: tokens (the sandbox recycled `.secrets/agent-m/` again)

Push, repo creation, Vercel deploy, secrets and the CI APK build all need the
GitHub/Vercel tokens back. Either:

1. Drop the PAT at `/home/z/my-project/.secrets/agent-m/gh_token`
   (+ `vercel_token`), `chmod 600`, then say **"ship gork-cloud"** — I create
   the repo, push everything below, set the 5 secrets, deploy and trigger the
   APK build; or
2. Run it yourself (exact commands in `repos/gork-cloud/SHIP_STATUS.md` and
   `docs/DEPLOY.md`).

What is staged for the moment the token lands:

| Repo | State | Action |
| --- | --- | --- |
| `gork-cloud` | 2 commits on `main`, no remote side yet | create repo → push → 5 secrets (`VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`, `MIND_URL`, `MIND_TICK_SECRET`) → first deploy + APK build |
| `flowlock` | 5 commits ahead incl. `0894a89` (visual editor) | push `main` (deploy workflow fires automatically) |
| `webdevshayan` (profile) | 2 commits ahead: flowlock bullet + **gork-cloud bullet** | push `main` |

## Older board (carried forward)

| # | Mission | Status |
| --- | --- | --- |
| M1 | 50-agent Hark review swarm | DONE (`download/flowlock-hark-blueprint.md`) |
| M2 | Blueprint | DONE |
| M3–M5 | flowlock P0/P1, run-only enforcement | CODE DONE, push blocked on token (above) |
| M6 | "agents db" removal | profile entry dropped (live on GitHub); repo + Vercel deletion needs the token — deletion is confirmed against the exact repo name before running |
| M7 | Theo-style profile README | gork-cloud bullet committed locally (ahead 2); pushes with the token |
| M8 | Projects 5, 9, 10 | original numbered list lost in compaction — not fabricating it; re-list them and they ship |
| M9 | Vercel auto-deploy pipeline | shipped as part of gork-cloud (`deploy-server.yml`); flowlock's is already in its repo |

## Ground rules still in force

- No questions; ship till 100%.
- Clean-room: zero code copied from n8n or Hark; upstream gork is the user's
  own MIT code and is carried over, not rewritten.
- Secrets stay in `.secrets/`, mode 600, never printed or committed.
- Signing material never enters git (upstream issue #51 contract preserved).
