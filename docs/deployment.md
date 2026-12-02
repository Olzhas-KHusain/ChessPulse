# Deployment runbook

This is the authoritative operational document for building, shipping and running
ChessPulse. It covers the local production-shaped stack, Render Free, the all-free
AWS path, CI/CD, migrations, verification and the incidents that actually happen.

Companion documents:

- [`README.md`](../README.md) — product overview and local development.
- [`docs/observability.md`](observability.md) — environments, OpenTelemetry,
  dashboard, alerts, AI on-call and the manual promotion workflow.
- [`infra/README.md`](../infra/README.md) — CloudFormation specifics.
- [`roles/devops-engineer.md`](../roles/devops-engineer.md) — ownership and hard rules.
- [`docs/release/RELEASE_CHECKLIST.md`](release/RELEASE_CHECKLIST.md) — checks executed
  for a specific release.
- [`docs/KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md) — what the product does not do.

When this document and a script disagree, the script is the truth. Fix the document in
the same pull request.

---

## 1. Rules

These are not recommendations. A deployment that breaks one of them is not finished,
even if the site happens to respond.

1. **Free tier only.** Do not enable a paid Render, Railway, AWS or GCP resource to make
   a check pass. If the free tier cannot support the requirement, say so and use another
   free path (`infra/cloudformation.yml`), not a paid one.
2. **No secrets in the repository, an issue, a chat message or a log.** That includes
   `RENDER_DEV_DEPLOY_HOOK`, `RENDER_API_KEY`, database URLs with passwords, `.env`,
   tokens and dumps.
3. **Evidence, not adjectives.** "Deployed" means: the commit SHA, the CI run conclusion
   for that SHA, a `/health` response from the public URL and one database-backed
   request. `/health` alone is not proof of a working database or a working deployment.
4. **Do not deploy a red build.** The deploy job must not be triggered manually to bypass
   backend, frontend or e2e failures.
5. **One migration runner.** `alembic upgrade head` runs once, in the `app` container
   entrypoint. The worker must not migrate. In Compose it waits for `app` to be healthy.
6. **Migrations are forward-only in production.** Do not run `alembic downgrade` against
   a live database. Ship expand → migrate → contract changes across releases.
7. **The database is never publicly exposed.** Compose binds PostgreSQL to `127.0.0.1`;
   Render's database is internal. Do not publish `5432` to `0.0.0.0`.
8. **The production bundle has no development URL.** `VITE_API_BASE_URL` must be empty in
   the image build; the SPA is served by FastAPI on the same origin.
9. **A cold, empty instance is neither a pass nor a failure.** Free instances sleep, and
   a fresh database needs a successful Chess.com refresh. State the data state whenever
   you report e2e results.
10. **Destructive commands need explicit approval.** `docker compose down -v`, deleting
    a Render database, replacing a volume and `DROP`/`TRUNCATE` destroy data. Take a dump
    first and say what will be lost.
11. **Do not commit build artifacts.** `frontend/dist/`, `frontend/test-results/`,
    `node_modules/`, `.env` and dumps stay out of git.
12. **Change the deployment shape in one PR.** If you change the Dockerfile, Compose,
    CI, `render.yaml` or the AWS template, update this runbook and the DevOps role in
    the same pull request.

---

## 2. What gets deployed

One multi-stage image serves both the UI and the API.

| Stage | Base | What it does |
|---|---|---|
| `frontend` | `node:22-bookworm-slim` | `npm ci`, `npm run build`; the Vite output is copied into the runtime image |
| `runtime` | `python:3.12-slim` | installs Stockfish from Debian, `pip install .`, copies `app/`, `migrations/`, `tests/`, and the built SPA to `/app/static` |

Runtime facts:

- FastAPI listens on `${PORT:-8000}`. Render injects `PORT`; Compose uses `8000`.
- `STATIC_DIR=/app/static` makes FastAPI serve the built SPA and the API from one origin.
- `alembic upgrade head` runs before uvicorn in the container command.
- `RUN_EMBEDDED_WORKER=1` starts `python -m app.worker` in the same container, in the
  background. Without it, analysis jobs stay `queued`.
- Stockfish is at `/usr/games/stockfish`. A missing binary produces a `503`
  `ENGINE_UNAVAILABLE`, not a crash.
- The Docker `HEALTHCHECK` calls `/health` on `$PORT`.

Topologies:

```
Compose (local / AWS EC2)          Render Free
┌──────────┐                       ┌─────────────────────────────┐
│   db     │  postgres:16.9        │  web service (Dockerfile)   │
│  :5432   │  (127.0.0.1 only)     │  uvicorn + embedded worker  │
└────┬─────┘                       │  Stockfish (Debian)         │
     │                             └──────────────┬──────────────┘
┌────┴─────┐   ┌──────────┐                      │
│   app    │   │  worker  │                      │ connectionString
│ :8000    │   │ stockfish│                      ▼
└──────────┘   └──────────┘               ┌──────────────┐
                                          │ free Postgres│
                                          │ 1 GB, 30 days│
                                          └──────────────┘
```

The `worker` service uses the same image as `app`; it does not rebuild it.

---

## 3. Environments

Two Compose environments and two hosted paths. They are never active-active.

| Environment | URL | Database | Worker | Persistence | Notes |
|---|---|---|---|---|---|
| Local development | `http://localhost:5173` | Compose `chesspulse-dev` volume | manual `python -m app.worker` | volume | Vite proxies `/api` and `/health` to `:8000` |
| Compose development | `http://127.0.0.1:8000` | `chesspulse-dev_pgdata` | Compose `worker` | volume | `--env-file .env.development`, `APP_ENV=development` |
| Compose production-shaped | `http://127.0.0.1:8000` | `chesspulse-prod_pgdata` | Compose `worker` | volume | `--env-file .env.production`, `APP_ENV=production` |
| CI e2e | `http://127.0.0.1:8000` | CI service + Compose | Compose `worker` | ephemeral | Live Chess.com data; not hermetic |
| Render Free (production) | `https://chesspulse-web.onrender.com` | Render free Postgres | embedded | Render disk | Sleeps after 15 idle minutes; DB expires after 30 days |
| AWS free tier | `http://<PublicIp>:8000` | Compose `db` on the instance | Compose `worker` | EBS volume | 750 h/month `t3.micro` for 12 months |

Development and production Compose stacks are isolated by
`COMPOSE_PROJECT_NAME` (which prefixes the containers and the PostgreSQL
volume) and by separate host ports. They can run at the same time:

```bash
docker compose --env-file .env.development up -d --build --wait
docker compose --env-file .env.production  up -d --build --wait
```

Render is the current public production deployment. AWS is the durable all-free
alternative. Promotion to Render production is manual (section 6.3): a push to
`main` never deploys it.

---

## 4. Local production-shaped stack

Use this before every merge that touches runtime behaviour. It exercises the same image
that Render builds.

### 4.1 Configure

```bash
cp .env.production.example .env.production
# Edit .env.production:
#   POSTGRES_PASSWORD=<a real local password>
#   Keep DATABASE_URL consistent if you use it outside Compose.
```

`docker compose` reads `POSTGRES_PASSWORD` and builds `DATABASE_URL` for `app` and
`worker` itself. The env file is git-ignored; never commit it. For day-to-day work
use `.env.development.example` (port 5432) instead; both can run together.

### 4.2 Start and verify

```bash
docker compose --env-file .env.production up -d --build --wait
docker compose --env-file .env.production ps
curl -fsS http://127.0.0.1:8000/health
curl -fsS "http://127.0.0.1:8000/api/v1/players/olzhaswlk/overview?time_class=rapid&days=30"
```

Expected `/health`:

```json
{"status":"ok","service":"chesspulse-backend","version":"0.1.0","environment":"production"}
```

The player request proves PostgreSQL and the ingestion path work. On a fresh database it
calls Chess.com and can take longer than `/health`; a `502`/`504` here is an upstream
problem, not proof that the container is broken.

### 4.3 E2E against the built image

```bash
cd frontend
npx playwright install --with-deps chromium   # once
npx playwright test
```

`E2E_BASE_URL` defaults to `http://127.0.0.1:8000`. The suite is **not hermetic**: search,
tabs, games, analysis and form specs need a populated database and a reachable Chess.com.
Board and theme specs do not. Never report the full suite as green on an empty database.

After a frontend change, rebuild before running Playwright. A stale image will make a
new button look absent.

### 4.4 Stop

```bash
docker compose --env-file .env.production down        # keeps the database volume
docker compose --env-file .env.production down -v     # DELETES the local database — explicit approval required
```

---

## 5. Configuration

### 5.1 Build time vs runtime

| Variable | When it is read | Where it matters |
|---|---|---|
| `VITE_API_BASE_URL` | **build time** (`npm run build`) | Must be empty for the single-origin image. Changing it requires rebuilding the image. |
| `VITE_DEV_PROXY_TARGET` | dev server only | Local Vite proxy; not in the production bundle. |
| `PORT` | runtime | Container listen port. Render injects it; Compose defaults to `8000`. |
| All backend variables | runtime, at startup | Settings are validated once; invalid values stop the process with a configuration error. |

Never put a secret in a `VITE_*` variable. Vite inlines those values into JavaScript
that every visitor downloads.

### 5.2 Backend variables

Full list with defaults: [`.env.example`](../.env.example). The ones that cause outages:

| Variable | Required | Default | Notes |
|---|---|---|---|
| `DATABASE_URL` | **yes** | — | `postgresql://` or `postgresql+psycopg://`; must include a database name. Render's `connectionString` property works unchanged with the pinned psycopg 3 driver. |
| `APP_ENV` | no | `development` | `development`, `test` or `production`. Compose and Render set `production`. |
| `LOG_LEVEL` | no | `INFO` | `DEBUG`…`CRITICAL`. Do not use `DEBUG` in production. |
| `CORS_ORIGINS` | no | `http://localhost:5173` | Comma-separated. Only needed when the UI is on a different origin; the image is same-origin. |
| `CHESS_COM_USER_AGENT` | strongly recommended | `ChessPulse/0.1.0` | Chess.com asks for a recognizable value with contact information. |
| `STATIC_DIR` | image sets it | empty | Empty means API-only. The image sets `/app/static`. |
| `RUN_EMBEDDED_WORKER` | Render only | unset | `1` starts the analysis worker in the web container. |
| `STOCKFISH_PATH` | image sets it | empty | Empty means search `PATH`. The image sets `/usr/games/stockfish`. |
| `DATASET_WINDOW_DAYS` | no | `90` | Days of all time classes stored per refresh (30–730). Larger = more Chess.com requests. |
| `CACHE_TTL_SECONDS` | no | `43200` | 12 h; Chess.com refreshes at most every 12 h. |
| `ANALYSIS_DEPTH` / `ANALYSIS_THREADS` / `ANALYSIS_HASH_MB` | no | `12` / `1` / `64` | Part of the analysis cache key. Changing them does not invalidate old rows but prevents reuse. |
| `OTEL_ENABLED` | no | `false` | Master switch for metrics, traces and logs. See [`docs/observability.md`](observability.md). |
| `OTEL_SERVICE_NAME` | no | `chesspulse-api` | Resource `service.name`; the worker appends `-worker`. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | no | empty | OTLP/HTTP base URL. Empty while enabled exports nothing and logs one warning. |
| `OTEL_EXPORTER_OTLP_HEADERS` | no | empty | `key=value,key2=value2`; this is a **secret** for Grafana Cloud. |
| `OTEL_TRACES_SAMPLER_ARG` | no | `1.0` | Root sampling ratio; production should use `0.1` or lower. |
| `OTEL_METRIC_EXPORT_INTERVAL_MS` | no | `15000` | Metric export interval (1000–300000 ms). |
| `OTEL_LOGS_ENABLED` | no | `true` | Export correlated logs over OTLP when telemetry is enabled. |

Database URL rules:

- The password must be URL-encoded if it contains `@`, `:`, `/`, `?`, `#` or `%`.
- `postgresql://` is accepted; with the pinned dependencies SQLAlchemy resolves it to the
  psycopg 3 driver (verified with `create_engine`). `postgresql+psycopg://` is the
  explicit form used by Compose.
- If you connect to a Render database from outside Render, use its **external** URL and
  keep the TLS parameters Render provides.

### 5.3 Secrets

| Secret | Where it lives | Who can see it |
|---|---|---|
| `POSTGRES_PASSWORD` | local `.env.development` / `.env.production`; Render injects the database URL | local machine / Render |
| `DATABASE_URL` | Render environment; Compose constructs it | Render / container |
| `RENDER_API_KEY` | GitHub Actions secret (`production` Environment scope) | GitHub Actions |
| `RENDER_SERVICE_ID` | GitHub Actions secret (not secret itself, but kept together) | GitHub Actions |
| `RENDER_DEV_DEPLOY_HOOK` | GitHub Actions secret | GitHub Actions |
| `ONCALL_TOKEN` | local env file; Compose writes it to a volume for Alertmanager | local machine / containers |
| `LLM_API_KEY` | local env file / deployment secret | on-call container |
| `OTEL_EXPORTER_OTLP_HEADERS` | deployment secret (Grafana Cloud token) | Render / container |
| `E2E_USERNAME` (optional) | GitHub Actions secret | GitHub Actions |
| `GITHUB_TOKEN` | provided by Actions | Actions only |

Rules:

- Add Actions secrets through the GitHub UI (Settings → Secrets and variables → Actions).
  Do not print a secret to verify it; verify by using it.
- Production promotion secrets belong to the `production` Environment, not the whole
  repository, so only the promotion job can read them.
- Rotating the database password is a coordinated change: update the database role,
  update every consumer, restart `app` and `worker`.
- The settings validator names invalid variables but never echoes their values. Do not
  add logging that prints `DATABASE_URL`, OTLP headers or LLM keys.

### 5.4 Render database compatibility

`render.yaml` maps `DATABASE_URL` from the database's `connectionString` property. No
manual rewrite is needed. Do not override `DATABASE_URL` in the dashboard with a
hand-copied URL unless you are deliberately pointing at another database; a stale copy
survives blueprint syncs and causes confusing failures.

---

## 6. CI/CD

Workflow: [`.github/workflows/ci.yml`](../.github/workflows/ci.yml).

### 6.1 Jobs

| Job | Trigger | What must pass |
|---|---|---|
| `backend` | push + PR | `ruff check`, `ruff format --check`, `mypy`, `pytest` against a PostgreSQL 16 service |
| `frontend` | push + PR | `npm ci`, `lint`, `typecheck`, `test`, `build` |
| `e2e` | push + PR, after backend + frontend | Compose stack builds and becomes healthy, then Playwright runs against `http://127.0.0.1:8000` |
| `observability` | push + PR | `scripts/check-observability-config.py` (YAML/JSON, metric and label names, alert runbooks) and the on-call service's `ruff`, `mypy`, `pytest` |
| `deploy` | **push only**, after e2e + observability | build and push `ghcr.io/<owner>/chesspulse:<sha>` and `:latest`; optionally call the **development** hook |

Pull requests never deploy. A failing `e2e` or `observability` job blocks `deploy`.
`deploy` never touches production: see 6.3.

### 6.2 What the deploy job does and does not do

- It pushes a portable image to GHCR. **Render does not run that image.** `render.yaml`
  uses `runtime: docker` and builds from the repository `Dockerfile`. GHCR is an
  artifact and a rollback source for hosts that pull images.
- If `RENDER_DEV_DEPLOY_HOOK` (or `RAILWAY_DEPLOY_HOOK`) exists, it `POST`s the hook.
  That hook must point at the **development** environment, never production.
- A successful hook call means "the platform accepted the request". It does **not** mean
  the new container is healthy. Verify the URL afterwards.
- It does not deploy production, no matter which branch was pushed.

### 6.3 Manual production promotion

Production deploys only through
[`.github/workflows/promote.yml`](../.github/workflows/promote.yml), started by hand.
`render.yaml` sets `autoDeploy: false`, so Render does not build on a push.

The workflow:

1. requires the full 40-character SHA and `confirm=promote`;
2. checks the commit is contained in `main` (`compare/main...<sha>`);
3. requires a successful `ci.yml` **push-to-main** run for that exact SHA;
4. pauses for approval on the `production` GitHub Environment (configure required
   reviewers);
5. calls `POST https://api.render.com/v1/services/<id>/deploys` with `commitId`;
6. polls the deploy and fails on `build_failed`, `canceled`, `deactivated`,
   `pre_deploy_failed` or a 30-minute timeout;
7. prints the deploy id and commit; public verification is still section 8.

Secrets: `RENDER_API_KEY` and `RENDER_SERVICE_ID` in the `production` Environment.
Without them the workflow fails before contacting Render; it never falls back to
deploying the branch head.

### 6.4 How to read a run

1. Open the Actions run for the **exact commit SHA** you intend to deploy. A green run on
   a different SHA proves nothing.
2. Confirm all five jobs for a `main` push: `backend`, `frontend`, `e2e`,
   `observability`, `deploy`.
3. If `e2e` failed, download the `playwright-traces` artifact before retrying.
4. If `deploy` failed, read whether the failure was the GHCR push or the development
   hook. A failing hook is not a code failure.
5. Record the run URL in the deployment report.

Optional, if the GitHub CLI is installed:

```bash
gh run list --branch main --limit 5
gh run view <run-id> --log-failed
```

### 6.5 Concurrency

The workflow cancels an in-progress run for the same ref when a new commit arrives. If
you need the result for an older SHA, read the old run; it may be cancelled by design.

---

## 7. Release procedure

Follow the order. Do not skip step 5.

1. **Scope the change.** Link the issue/PR and state whether it changes the schema,
   runtime configuration, the image or only the UI.
2. **Run the local checks** that match the change (section 9).
3. **Open a PR.** CI must be green; `deploy` is skipped on PRs by design.
4. **Merge to `main`.** The push triggers backend, frontend, e2e, observability and
   (if green) the GHCR image build plus an optional **development** redeploy. It does
   not deploy production.
5. **Promote manually.** Actions → *Promote to production* → run with the full merge
   SHA and `confirm=promote`. Approve the `production` Environment. The workflow
   verifies the green CI run for that SHA and deploys it on Render.
6. **Confirm the deployed commit.** In Render, open the service → Events/Deploys and check
   the commit SHA. Do not infer the SHA from `/health`; it returns the application
   version, not the commit.
7. **Run post-deploy verification** (section 8).
8. **Record evidence**: SHA, CI run URL, promotion run URL, `/health`, database-backed
   response, public URL.
9. If verification fails, **roll back or fix forward** (section 7.2) and say which.

### 7.1 Migrations

The container runs `alembic upgrade head` before uvicorn. Consequences:

- A broken migration prevents the container from starting; the platform health check
  fails and the previous version may keep serving or be replaced by a failing one,
  depending on the platform.
- On Compose, the worker waits for `app` health, so two processes never race to create
  `alembic_version`.
- The current head in this repository is `0004`. Check before release:

```bash
cd backend
.venv/Scripts/python.exe -m alembic current   # Windows
alembic current                               # Linux/macOS
```

Migration rules:

- Never edit a migration that has already run in an environment. Add a new revision.
- Additive first: add nullable columns/tables, deploy code that tolerates both shapes,
  backfill, then make columns required and remove old ones in a later release.
- Test the migration against a copy or a fresh database, not only against the dev DB.
- Run `alembic check` to catch model/migration drift:

```bash
cd backend
.venv/Scripts/python.exe -m alembic check
```

- Before a destructive migration on a hosted database, take a dump (section 10.4) and
  confirm it restores. The free plans do not guarantee managed backups.

### 7.2 Rollback

| Situation | Action |
|---|---|
| Bad frontend/backend code, schema compatible | Promote the previous known-good commit SHA through the manual workflow (or redeploy it from the Render dashboard). Verify again. |
| Broken migration, schema not yet destructive | Fix forward with a new migration; do not `downgrade` a live database. If the old code cannot run on the new schema, restore the dump into a new database and point `DATABASE_URL` at it. |
| Database expired / deleted | Recreate the free database, point `DATABASE_URL` at it, promote again; data is lost unless you have a dump. |
| Provider (Chess.com) outage | Do not redeploy. The app returns `502`/`504`/`UPSTREAM_*`; cached data may still serve with `data_status`. |

A rollback is not complete until the public URL passes section 8 again.

---

## 8. Post-deploy verification

Run these against the public URL. For a sleeping free instance, allow at least 90 seconds.

### 8.1 Liveness

```bash
for i in $(seq 1 12); do
  curl -fsS --max-time 10 https://chesspulse-web.onrender.com/health && break
  sleep 10
done
```

Expected: `{"status":"ok",...}`. This endpoint does **not** query PostgreSQL; it only
proves the process is up.

### 8.2 Database + ingestion

```bash
curl -fsS --max-time 120 \
  "https://chesspulse-web.onrender.com/api/v1/players/olzhaswlk/overview?time_class=rapid&days=30"
```

Check that the response contains `games_count`, `data_status` and a rating. On a fresh
database this triggers a Chess.com refresh. A `502`/`504` here is an upstream or timeout
problem; a `500` usually means the schema or database is broken.

### 8.3 Engine

```bash
curl -fsS --max-time 120 -X POST \
  https://chesspulse-web.onrender.com/api/v1/board/evaluate \
  -H 'Content-Type: application/json' \
  -d '{"fen":"rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1"}'
```

Check `best_move_uci` and `engine.name` / `engine.version`. A `503`
`ENGINE_UNAVAILABLE` means Stockfish is missing or not executable in the image.

### 8.4 SPA

```bash
curl -fsS https://chesspulse-web.onrender.com/ | grep -q 'id="root"'
```

This proves the static build is mounted and the catch-all route serves `index.html`.

### 8.5 Report template

```text
Deployed: <commit SHA>
CI run:   <URL> — <conclusion>
Promotion: <workflow run URL> — <approved by / deploy id>   (production only)
URL:      <public URL>
/health:  <response>
DB check: <endpoint> — <status, key fields>
Engine:   <name version, depth, best move>  (if changed)
E2E:      <specs run, base URL, database populated: yes/no>
Caveats:  <sleep/expiry/upstream, or "none">
```

Do not write "all tests pass" without naming what ran and where.

---

## 9. Local checks before a PR

Run what the change touches. The full gate:

```bash
# Backend (from backend/)
.venv/Scripts/python.exe -m ruff check app tests migrations
.venv/Scripts/python.exe -m ruff format --check .
.venv/Scripts/python.exe -m mypy .
.venv/Scripts/python.exe -m pytest -q

# Frontend (from frontend/)
npm run lint
npm run typecheck
npm run format:check
npm test
npm run build

# Observability configuration + AI on-call (from the repository root)
backend/.venv/Scripts/python.exe scripts/check-observability-config.py
cd observability/oncall
../../backend/.venv/Scripts/python.exe -m pytest -q
../../backend/.venv/Scripts/python.exe -m ruff check .
../../backend/.venv/Scripts/python.exe -m mypy app.py
```

The config checker needs PyYAML (`pip install "pyyaml==6.0.2"`); CI installs it in
the `observability` job.

Linux/macOS replaces `.venv/Scripts/python.exe` with `.venv/bin/python`.

Database tests need a reachable PostgreSQL with `CREATEDB`; without it they skip. A run
with skipped database tests is not a full backend run — say so.

The Vite build emits a chunk-size warning for the single large bundle. It is a warning,
not a failure. Do not "fix" it by adding a code-splitting change to an unrelated PR.

### 9.1 Observability stack

Full behaviour is documented in [`docs/observability.md`](observability.md). In short:

```bash
# Development app + telemetry
docker compose --env-file .env.development up -d --build --wait

# Collector, Prometheus, Alertmanager, Tempo, Loki, Grafana, on-call
docker compose --env-file .env.development \
  -f observability/docker-compose.observability.yml up -d --wait

curl -fsS http://127.0.0.1:8080/health          # on-call mode
curl -s  http://127.0.0.1:8889/metrics | grep '^chesspulse_'
```

The stack binds every port to `127.0.0.1`. It is not internet-facing and has no
authentication of its own.

---

## 10. Operations

### 10.1 Logs

```bash
docker compose --env-file .env.development logs -f --tail=200 app worker
docker compose --env-file .env.development ps
```

On Render: service → Logs. The platform log stream includes the entrypoint
(`alembic upgrade head`, uvicorn) and the embedded worker. If the worker is silent,
first confirm `RUN_EMBEDDED_WORKER=1`.

When OTel is enabled, the same log lines are also exported to Loki (or Grafana
Cloud) with `trace_id`/`span_id` correlation. The local plain-text log remains the
first place to look; telemetry is a second, queryable copy.

### 10.2 Restart

```bash
docker compose --env-file .env.development restart app worker
```

On Render: Manual Deploy → Restart service, or redeploy the same commit. A restart does
not run new migrations beyond the entrypoint's `alembic upgrade head`.

### 10.3 Database shell

```bash
docker compose exec db psql -U chesspulse -d chesspulse
```

Read-only queries are safe. Anything that writes needs a dump and explicit approval.

### 10.4 Backup and restore

Local Compose database:

```bash
# Backup (custom format)
docker compose exec -T db pg_dump -U chesspulse -d chesspulse -Fc > chesspulse.dump

# Restore into an empty database
docker compose exec -T db pg_restore -U chesspulse -d chesspulse --clean --if-exists < chesspulse.dump
```

Render free database:

```powershell
# Prompts for the external URL without putting it in shell history.
# Reads the server version first and uses a matching pg_dump image.
powershell -ExecutionPolicy Bypass -File scripts/render-db-backup.ps1

# Restores the newest *.dump from the repository root into a throw-away container
# of the same major version and checks alembic_version and the public table count.
powershell -ExecutionPolicy Bypass -File scripts/verify-db-backup.ps1

# A specific dump instead: pass its name, not the <timestamp> placeholder.
powershell -ExecutionPolicy Bypass -File scripts/verify-db-backup.ps1 `
  -DumpFile .\chesspulse-render-20261124-102550.dump
```

`pg_dump` refuses to dump a server newer than itself (`server version mismatch`).
The backup script therefore reads `server_version_num` first and picks
`postgres:<major>-alpine` on its own; `-PostgresImage` overrides it and must be the
server major version or newer. It also writes `<dump>.info` with the image tag, so the
verify script restores with the matching `pg_restore`. An older `pg_restore` cannot
read a newer archive (`unsupported version (1.16) in file header`), which is why the
check runs in a matching-version container instead of the local Compose database.

The restore check needs only Docker: it starts `chesspulse-restore-test`, restores,
prints `Restore OK: image=..., alembic=..., public tables=...` and removes the
container. On failure the container is kept for inspection. It does not read `.env`
and never touches the application database. Wait for a real `Restore OK`; a failure
right after the container starts (`server closed the connection unexpectedly`) means
the client attached to the image's init-time server, which is retired a moment later.


Rules:

- Treat the external URL as a secret: do not paste it into an issue, a document or a
  chat, and do not commit the dump or its `.info` file.
- Take the dump before any destructive operation, and test the restore. A backup that has
  never been restored is not a verified backup.
- The Render free plan is not a backup service. Expiry and deletion are real data-loss
  events.

### 10.5 Free-tier lifecycle

**The service is asleep, not down.** Render Free spins down after 15 idle minutes and
takes roughly 50 seconds to wake. Retry for at least 90 seconds before escalating.

**The database expires after 30 days.** The free PostgreSQL instance is 1 GB and expires
30 days after creation. Before expiry:

1. Take a dump and verify the restore (10.4).
2. Recreate the database from the blueprint, or create a new free database and update
   `DATABASE_URL`.
3. Restore the dump if the new database is empty.
4. Redeploy, then verify section 8.

The dump must be taken **before** the old database is deleted. Keep the old database and
the dump until the new one passes verification.

**Decision for `chesspulse-db` (2026-11-24).** The free database expires on 2026-12-04
and is not renewed. The dump taken on 2026-11-24 was restored and verified
(`Restore OK: image=postgres:18-alpine, alembic=0004, public tables=8`, 679 players,
1905 games), so the data survives the deletion outside git. No second free database is
created while the old one is alive. After 2026-12-04 production has no database and
database-backed endpoints return `500` until the cycle below is run again: dump (if any
data appeared) → recreate a free database → restore → update `DATABASE_URL` → redeploy
and verify section 8.

A `500` that appears "after a month" is usually an expired database, not a code
regression.

**Resource limits.** Free web: 0.1 CPU / 512 MB. Keep `ANALYSIS_THREADS=1` and avoid
parallel analysis requests; Stockfish is CPU-bound and the free instance has very little
CPU. If analysis latency is unacceptable, that is a capacity decision, not a reason to
upgrade silently.

### 10.6 Analysis queue

- Jobs are claimed by `python -m app.worker`; on Render it runs inside the web container.
- `ANALYSIS_JOBS` stuck in `queued`: check `RUN_EMBEDDED_WORKER`, worker logs and database
  connectivity.
- A job left `running` longer than `ANALYSIS_STALE_JOB_MINUTES` (30 by default) is
  recovered as stale.
- A repeatedly failing job becomes `failed` after `ANALYSIS_JOB_MAX_ATTEMPTS` (3) and
  stays failed until re-requested.
- Changing `ANALYSIS_DEPTH`, `ANALYSIS_THREADS` or `ANALYSIS_HASH_MB` changes
  `profile_hash`; old analyses remain but are not reused.

### 10.7 Provider behaviour

- Data is cached for `CACHE_TTL_SECONDS` (12 h by default).
- After a failed refresh, the app waits `REFRESH_FAILURE_COOLDOWN_SECONDS` (or the
  provider's `Retry-After`, if longer) before retrying.
- `UPSTREAM_RATE_LIMITED`, timeouts and `5xx` from Chess.com surface as gateway errors;
  they are not fixed by redeploying ChessPulse.
- `CHESS_COM_USER_AGENT` should identify the deployment and include contact information.
  Do not impersonate a browser.

### 10.8 Observability and alerting

- Metrics, traces and logs are optional and off by default. Enabling them never makes
  `/health` fail; a missing collector degrades telemetry, not the app.
- The local dashboard is provisioned from
  `observability/grafana/dashboards/chesspulse-overview.json`; UI edits are not
  persisted.
- Alert rules, the metric catalogue and the runbooks are in
  [`docs/observability.md`](observability.md). Each alert annotation points at a
  section there.
- The AI on-call responder always produces a deterministic runbook diagnosis. An LLM
  is optional and cannot block alert handling.
- Verify metric names with `curl -s http://127.0.0.1:8889/metrics | grep '^chesspulse_'`
  before trusting a dashboard or a silence.
- Render Free cannot host this stack. On Render, export OTLP to a free Grafana Cloud
  tier; alert rules then live in Grafana, not in this repository. Do not claim alerting
  works on Render until that is configured and verified.

---

## 11. Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| First request takes ~50 s | Free web service was asleep | Wait/retry; this is expected. Do not redeploy. |
| `/health` is 200 but data endpoints fail | Database missing, expired or unreachable | Check the database status; run the DB-backed request in 8.2; inspect logs. |
| `500` after weeks of uptime | Free PostgreSQL expired | Export/recreate as in 10.5. |
| `502` / `504` on player endpoints | Chess.com timeout or outage | Retry, check provider status, inspect `UPSTREAM_*` logs. Do not redeploy. |
| `503 ENGINE_UNAVAILABLE` | Stockfish missing/not executable | Check `STOCKFISH_PATH` and the image; rebuild. |
| Analyses stay `queued` | `RUN_EMBEDDED_WORKER` unset on Render, or worker down | Set it to `1`, restart, inspect worker logs. |
| Container exits at boot with a config error | Missing `DATABASE_URL`, wrong scheme, missing DB name | Read the error; it names the variable without printing the value. |
| `POSTGRES_PASSWORD` error from Compose | `.env` missing | Copy `.env.example` to `.env` and set the password. |
| Port 5432 already in use | Local PostgreSQL running | Set `POSTGRES_PORT` and keep `DATABASE_URL` consistent. |
| Changed the database password, auth fails | Volume still has the old role password | Update the role, or recreate the volume (data loss). |
| `alembic check` reports changes | Model changed without a migration | Generate a revision and review it. |
| Playwright cannot find a new control | Stale image | `docker compose --env-file .env.development up -d --build --wait`, then rerun. |
| Playwright passes locally, fails in CI | Different data state or live provider | Read the trace; state the DB state; do not call it flaky without evidence. |
| Local `analysis.spec.ts` times out on the accuracy check | The form report queues an analysis for every game in scope, so the shared worker is busy | Wait for `queued`/`running` rows in `analysis_jobs` to reach zero, then rerun; CI retries twice for this reason. |
| Production did not redeploy after a push | By design: `autoDeploy: false` | Run the manual promotion workflow (6.3). |
| Promotion run fails "no successful CI run" | The SHA has no green push-to-main run | Pick the merged SHA, wait for CI, or fix the failing job. |
| Grafana panels are empty | OTel disabled, wrong endpoint, renamed metric, or an app image older than the OTel dependency | Check `OTEL_ENABLED`, `curl :8889/metrics` and `docker exec <app> python -c "import opentelemetry.sdk"`; rebuild the image if that import fails. |
| On-call returns 401 | Token mismatch between Alertmanager and the service | Regenerate `ONCALL_TOKEN` in the env file and restart both. |
| On-call returns 503 | `ONCALL_TOKEN` is empty | Set it; the service fails closed on purpose. |
| Alerts never reach on-call | Alertmanager route, network, or an unreadable token file | Look for `Notify attempt failed` in the Alertmanager log. `unable to read authorization credentials ... permission denied` means the file is not owned by the Alertmanager user (uid `65534` in the official image); `oncall-token-init` chowns it. |
| Site works over HTTP on EC2 but not HTTPS | No TLS terminator in the template | Put a TLS reverse proxy in front, or use the Render path. |

---

## 12. Security

- **No application authentication.** The app exposes public Chess.com analytics and an
  engine endpoint. Do not put private data in the database or assume requests are
  trusted.
- **No inbound rate limiting.** The backend limits outbound provider retries, not inbound
  traffic. An exposed instance can be used to burn CPU with board analysis. Keep the
  deployment small, monitor it, and do not advertise an unbounded public endpoint.
- **Database isolation.** Compose publishes PostgreSQL only on `127.0.0.1`. Do not change
  that to `0.0.0.0` for convenience. On Render, use the internal connection string for
  the service.
- **TLS.** Render terminates TLS for `*.onrender.com`. The CloudFormation template serves
  plain HTTP on `:8000`; add a reverse proxy with a certificate before handling anything
  sensitive.
- **AWS exposure.** The template opens SSH (22) and the app (8000) to `0.0.0.0/0`.
  Restrict SSH to your own address in the security group and do not leave the instance
  running unused. `t3.micro` is free for 12 months, not forever.
- **Secrets.** The configuration layer validates `DATABASE_URL` with SQLAlchemy and
  reports invalid variables without echoing values. Keep it that way; never log full
  connection strings.
- **Dependencies.** CI runs the pinned installs. Dependabot/upgrades are separate changes;
  run the full gate after any dependency bump.
- **Images.** The runtime image runs as root by default in this Dockerfile. Do not add
  untrusted build steps; if you change the base image or add packages, review the
  resulting attack surface in the same PR.

---

## 13. Render Free runbook

Current blueprint: [`render.yaml`](../render.yaml). The existing public service is
`chesspulse-web`; the database is `chesspulse-db`.

### 13.1 First-time / recreation

1. Render Dashboard → **New** → **Blueprint** → connect the GitHub repository.
2. Render detects `render.yaml`. Confirm both resources use the **Free** plan.
3. Apply. The web service builds `./Dockerfile`; the database is created and its
   `connectionString` is injected as `DATABASE_URL`.
4. Wait for the first deploy. The entrypoint runs migrations, then uvicorn; with
   `RUN_EMBEDDED_WORKER=1` the worker starts too.
5. Configure production promotion: create `RENDER_API_KEY` and `RENDER_SERVICE_ID`
   as secrets in the `production` GitHub Environment, and add required reviewers to
   that Environment. `autoDeploy` stays `false`; a push does not deploy. The
   `production` Environment does not exist until you create it (GitHub also creates
   it lazily on the first run, without reviewers), and the promote job fails while
   the two secrets are missing. The development hook in CI is read from
   `RENDER_DEV_DEPLOY_HOOK` (or `RAILWAY_DEPLOY_HOOK`); a secret stored under another
   name, for example the older `RENDER_DEPLOY_HOOK`, is ignored and the dev redeploy
   step is skipped silently.
6. Optional telemetry: set `OTEL_ENABLED`, `OTEL_EXPORTER_OTLP_ENDPOINT` and
   `OTEL_EXPORTER_OTLP_HEADERS` in the Render dashboard (see section 10.8).
7. Verify section 8.

### 13.2 Changing configuration

- Blueprint-managed variables: edit `render.yaml`, commit, let the blueprint sync. Manual
  dashboard edits to managed variables can be overwritten.
- Secrets that must not live in the repository: set them in the Render dashboard.
- After changing `PORT`, `STATIC_DIR` or `RUN_EMBEDDED_WORKER`, redeploy and verify; these
  are runtime, not build-time.

### 13.3 Known limitations

- No free background worker; the embedded worker shares 0.1 CPU with the API.
- The service sleeps, so the first request is slow and scheduled work does not run while
  asleep.
- The free database expires; there is no always-free Render database.
- Render builds from the Dockerfile, not from GHCR. The image tag in CI is not what Render
  runs.
- Render Free cannot host Prometheus, Loki, Tempo, Grafana or Alertmanager. Production
  telemetry depends on an external OTLP destination (free Grafana Cloud or a VM).
- The free instance is not a production SLA. Use the AWS path when durability matters.

---

## 14. AWS free-tier runbook

Template: [`infra/cloudformation.yml`](../infra/cloudformation.yml). Details:
[`infra/README.md`](../infra/README.md).

### 14.1 Prerequisites

- An AWS account with a verified payment method (phone verification is required even for
  free tier).
- AWS CLI configured (`aws sts get-caller-identity`).
- An existing EC2 key pair in the target region.
- A region where `t3.micro` is free-tier eligible; otherwise use `t2.micro` and confirm
  the AMI.

### 14.2 Deploy

```bash
aws cloudformation deploy \
  --template-file infra/cloudformation.yml \
  --stack-name chesspulse \
  --parameter-overrides KeyName=<your-key-pair> \
  --capabilities CAPABILITY_IAM
```

If the default AMI is not valid in your region, pass `AmiId=<amazon-linux-2023-ami>`.

The instance installs Docker, clones the repository, writes `/opt/chesspulse/.env`, and
runs `docker compose up -d --build --wait`. It serves `http://<PublicIp>:8000`.

### 14.3 First-boot security fix

The template's user data contains `POSTGRES_PASSWORD=change-me-before-production`. That
value initializes the database, so changing only `.env` later does not change the role
password.

Before exposing the instance:

1. Restrict the security group's SSH ingress to your IP.
2. SSH in and change the password safely (interactive `psql`, not a command line that
   leaks into shell history):

```bash
cd /opt/chesspulse
sudo nano .env                 # set a strong POSTGRES_PASSWORD
docker compose exec db psql -U chesspulse -d chesspulse
# ALTER USER chesspulse WITH PASSWORD '<same strong password>';
# \q
docker compose up -d --force-recreate app worker
```

3. Verify `/health` and a database-backed request from the public IP.
4. If the old password was ever exposed, treat the database as compromised and recreate
   it after taking a dump.

### 14.4 Update

```bash
ssh ec2-user@<PublicIp>
cd /opt/chesspulse
git pull
docker compose up -d --build --wait
```

The app entrypoint runs new migrations. The worker waits for app health.

### 14.5 Free-tier guardrails

- One `t3.micro` instance, 750 h/month for 12 months after signup.
- 30 GB gp3 root volume.
- No load balancer, NAT gateway, RDS or paid add-ons.
- CloudFormation stack deletion removes the instance and its volume
  (`DeleteOnTermination: true`). Export data first.
- The instance is a single point of failure. There is no HA and no managed backup.

---

## 15. Change checklist

Use this when you touch deployment-related files.

| If you change… | Also update / check |
|---|---|
| `Dockerfile` | `docker compose --env-file .env.production up --build`, Render build, `/health`, board engine check |
| `docker-compose.yml` | local stack, CI e2e, worker ordering, volumes, OTel env |
| `.github/workflows/ci.yml` | required checks, deploy gate, secrets documented here |
| `.github/workflows/promote.yml` | `production` Environment reviewers, Render secrets, section 6.3 |
| `render.yaml` | this runbook, `infra/README.md`, `roles/devops-engineer.md`; confirm no paid plan and `autoDeploy: false` |
| `infra/cloudformation.yml` | `infra/README.md`, this runbook, free-tier resources |
| `.env.example` / settings | configuration table in section 5, Compose/Render env |
| `.env.development.example` / `.env.production.example` | environment table in section 3, `docs/observability.md` section 1 |
| `observability/` | `scripts/check-observability-config.py`, `docs/observability.md`, section 10.8 |
| `backend/app/observability/` | metric table in `docs/observability.md`, alert rules, dashboard JSON |
| A migration | `alembic check`, fresh-database upgrade, release order in 7.1 |
| The public URL | README, role doc, this runbook, verification commands |

---

## 16. Quick reference

```bash
# Local stack
docker compose --env-file .env.development up -d --build --wait
curl -fsS http://127.0.0.1:8000/health
docker compose --env-file .env.development logs -f --tail=200 app worker
docker compose --env-file .env.development down          # keep data
docker compose --env-file .env.development down -v       # DESTROYS data

# Observability
python scripts/check-observability-config.py
docker compose --env-file .env.development -f observability/docker-compose.observability.yml up -d --wait
curl -fsS http://127.0.0.1:8080/health
curl -s  http://127.0.0.1:8889/metrics | grep '^chesspulse_'

# Migrations
cd backend
alembic current
alembic upgrade head
alembic check

# Full local gate
.venv/Scripts/python.exe -m ruff check app tests migrations
.venv/Scripts/python.exe -m ruff format --check .
.venv/Scripts/python.exe -m mypy .
.venv/Scripts/python.exe -m pytest -q
cd ../frontend
npm run lint && npm run typecheck && npm run format:check && npm test && npm run build
npx playwright test

# Public verification
curl -fsS --max-time 10 https://chesspulse-web.onrender.com/health
curl -fsS --max-time 120 "https://chesspulse-web.onrender.com/api/v1/players/olzhaswlk/overview?time_class=rapid&days=30"
curl -fsS https://chesspulse-web.onrender.com/ | grep -q 'id="root"'
```
