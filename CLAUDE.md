# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Layout

`apps/web/` (Vite + React + TS + Tailwind 4, Biome, Vitest), `server/` (FastAPI + SQLite, uv),
`infra/` (CDK: S3 + CloudFront, DNS, buckets; the dev box itself is `../korist-infra`'s), and
`scripts/` (`provision.sh`, `deploy-server.sh`, `deploy-web.sh`, `push-env.sh`). The app ran on
Next.js + Vercel + Supabase until 2026-11-13; `docs/migration-2026-11.md` is how it moved.

**Push continuity is the constraint** for anything touching hosting or push: same origin, same
VAPID pair, `/sw.js` at scope `/`, and the same route paths (`/dashboard`, `/rides/<id>/forecast`
are in notifications and the installed app's `start_url`). Never rotate the VAPID keys.

## Commands

```bash
# Web
cd apps/web && npm install
npm run dev                  # Vite; proxies /api to the server on :8004
npm run check                # tsc + Biome
npm run fix                  # Biome autofix/format
npm test                     # Vitest (src/**/*.test.ts)
npx vitest run src/lib/format-days.test.ts

# Server
cd server && uv sync
uv run uvicorn bike_my_day.main:app --port 8004 --reload
uv run pytest                                   # all tests
uv run pytest tests/test_api.py::test_nightly_run
uv run pytest --live -k live                    # also hit real Photon and Open-Meteo
uv run ruff check . && uv run ruff format . && uv run pyright
uv run python -m bike_my_day.notify --dry-run   # what tonight's run would send
```

Signing in locally needs no mail: `BMD_MAIL_MODE` defaults to `log`, so the code is printed in
the server log. All server config is `BMD_*` env vars (`server/src/bike_my_day/config.py`).

## Architecture

**Nightly run** (`notify.py`, systemd timer `bike-my-day-forecast` at 04:00 Europe/Stockholm):
`schedule.select_due` picks active rides departing in the next 24 h (0 = Sunday, like the old
schema), `verdict.run_verdict` fetches Open-Meteo at the start (and at the destination for the
return hour) and asks Claude Haiku 5.5 (low effort) for a `SCORE: n` line plus text in the rider's
`profiles.locale`, then `push.send_to_all` pushes and prunes 404/410 subscriptions. Network work
runs in a pool of 5; database writes stay on the main thread. `notifications.unique(ride_id,
scheduled_for)` plus `sent_at` make reruns idempotent.

**Faithful port**: `verdict.py` and `push.py` reproduce the TypeScript output exactly, including
JS rounding (`geo.js_round`, `js_num`). `tests/test_golden.py` checks against
`tests/golden/typescript.json`, generated from the old app's `src/lib` (in git history before
the 2026-12-06 cleanup). Change prompt text deliberately and regenerate the golden file.

**API** (`main.py`, `auth.py`): bearer JWT in the client's localStorage, emailed six-digit codes
(from snicksnack), SES as `noreply@korist.se` with Reply-To support@. `GET /api/me` re-issues
the token (sliding expiry). The preview endpoint costs one Claude call per request.

**Web**: one route per old Next.js page, under `src/views/`. `lib/session.tsx` loads `/api/me` and
then re-sends the device's push subscription (`lib/push.ts`) on every open, so a lost
subscription heals itself. One device per rider (unique index): turning notifications on (`take_over`)
replaces any other, a replaced device drops its subscription on open, and sign-out releases it.
`lib/i18n/` holds both dictionaries (sv default). Language is
localStorage, then the old `lang` cookie, then the browser; switching also saves
`profiles.locale` for the nightly run. API errors map to dictionary strings in `lib/errors.ts`.

**Hosting** (`infra/app.py`): CloudFront serves the bucket and proxies `/api/*` to
`api.bike-my-day.korist.se` (Caddy → uvicorn :8004 on the KoristDev box). A viewer-request
function, not error responses, rewrites SPA paths, so the API's 404s stay 404s. `/sw.js` has its
own behaviour: no edge caching and `Cache-Control: no-cache`. The stack owns the
`bike-my-day.korist.se` alias record.

## Deployment

Box rules are in `../korist-infra/CLAUDE.md`; requests for box-level work go in
`~/repos/INFRA-INBOX.md`. Small, tested changes may be deployed and pushed to `main`; ask first
for big or hard-to-reverse ones (DNS, keys, dropping data). `cdk diff` before any infra deploy.
Always run `scripts/deploy-server.sh --enable-forecast`: it only turns the nightly run on, never
off, but the flag keeps that explicit.
