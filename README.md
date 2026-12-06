# bike-my-day

Let an agent check if tomorrow is a good bike day.

You define your recurring bike routes (start and end address, departure and return time, days of
the week). Every night the app fetches the weather forecast for each ride starting within the next
24 hours, works out the wind along your route (head, tail or cross), and asks Claude to turn the
numbers into a short verdict with a 1–5 score in your language (Swedish or English). It arrives as
a web push notification on your phone: on iPhone, add the app to the home screen (Safari → Share →
Add to Home Screen) and turn on notifications in Settings. One device per account gets them, the
one where you turned them on most recently.

## Stack

- `apps/web/`: Vite + React + TypeScript + Tailwind 4 (Biome, Vitest), a PWA served as static
  files from S3 + CloudFront at <https://bike-my-day.korist.se>
- `server/`: FastAPI + SQLite (uv, ruff, pyright, pytest) on the shared korist dev box, behind
  Caddy at `api.bike-my-day.korist.se`; CloudFront proxies `/api/*` to it
- Login: a six-digit code by email, sent through Amazon SES from `noreply@korist.se`
- Nightly run: a systemd timer at 04:00 Europe/Stockholm; the database is backed up to S3 daily
- Open-Meteo for forecasts and Photon (OpenStreetMap) for addresses, both keyless
- Claude Haiku 5.5 for the verdicts; Web Push (VAPID) for the notifications
- `infra/`: CDK in Python (certificate, buckets, CloudFront, DNS)

## Development

```bash
cd server && uv sync && uv run uvicorn bike_my_day.main:app --port 8004 --reload
cd apps/web && npm install && npm run dev       # proxies /api to :8004
```

Sign in locally with any email address: the code is printed in the server log. Checks:
`npm run check && npm test` in `apps/web`, and `uv run ruff check . && uv run pyright && uv run
pytest` in `server`. CI runs both on every push and pull request.

## Deployment

```bash
scripts/push-env.sh                        # secrets from .env.local to SSM (when one changes)
scripts/deploy-server.sh --enable-forecast # API and nightly run on the dev box
scripts/deploy-web.sh                      # build, upload, and any infra change via CDK
```

The dev box itself belongs to the `korist-infra` repo. History: the app ran on Next.js, Vercel and
Supabase until 2026-11-13; [docs/migration-2026-11.md](docs/migration-2026-11.md) is how it moved.
