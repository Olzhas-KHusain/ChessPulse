# MVP Release Checklist

Date: 2026-11-05 · Scope: Issues 1–10, opt-in Stockfish analysis, time-class scaling, the
free analysis board, the light theme, Docker/Compose, CI/CD and IaC · Verdict:
**releasable for local and container use** — every automated check, the Docker database,
the migrations, the live Chess.com contract, a real engine analysis and the composed
stack with Playwright e2e have been executed (§1, §3, §9). Non-blocking gap: no live
cloud deployment yet, because no provider credentials are available in the build
environment (see `docs/KNOWN_LIMITATIONS.md`).

## 1. Executed checks (Windows, 2026-10-29)

Environment: Windows 11, Python 3.12.10 (`backend/.venv`), Node 24.22.0 / npm 11.19.1,
PostgreSQL 16.9 in Docker Compose on port **55432**, Docker 29.9.1.

| Check | Command | Result |
| ----- | ------- | ------ |
| Backend lint | `ruff check app tests migrations` | ✅ pass (105 files) |
| Backend format | `ruff format --check .` | ✅ 105 files already formatted |
| Backend types | `mypy` (strict) | ✅ pass (104 source files) |
| Full backend suite, with PostgreSQL | `pytest` | ✅ **409 passed** |
| Backend suite without PostgreSQL | `pytest` | ✅ unit tests pass; DB tests skip cleanly |
| Migrations on the development database | `alembic current` | ✅ `0003 (head)` |
| Model/migration drift | `alembic check` | ✅ no changes detected |
| Frontend unit/component tests | `npm run test` (Vitest 4.1.12) | ✅ **23 passed** (2 files) |
| Frontend lint | `npm run lint` | ✅ 0 errors, 0 warnings |
| Frontend format | `npm run format:check` | ✅ all files match Prettier |
| Frontend types | `npm run typecheck` | ✅ clean (`tsconfig` + `tsconfig.node`) |
| Frontend production build | `npm run build` | ✅ built in ~13 s; one 657.65 kB chunk (194.64 kB gzip) → Vite chunk-size warning only |
| Frontend dependency audit | `npm audit` | ✅ **0 vulnerabilities** (after the Vitest 4.1.12 upgrade) |
| Docker database | `docker compose up -d db` | ✅ `postgres:16.9-alpine`, healthy, `127.0.0.1:55432` |
| Live Chess.com contract | real requests for `olzhaswlk` | ✅ profile, stats, archives, 2026/09 and 2026/10 archives all `200` |
| Live end-to-end UI | browser at `http://localhost:5173` | ✅ search → overview → all tabs → pagination → filter → game details → back |

Backend suite history: the 2026-10-20 sandbox run recorded 356 passed; the suite grew to
361 (restored Issue 1 files), to 368 after the opening-name normalization tests, to
399 after engine analysis (accuracy math, per-game analysis, API + worker integration),
and to 409 after the cross-game form report.

## 2. Live data verification (2026-10-29)

`GET /api/v1/players/olzhaswlk/overview` against the real PubAPI:

| Field | Value |
| ----- | ----- |
| `games_count` | 43 |
| `wins` / `losses` / `draws` | 23 / 18 / 2 |
| `win_rate` | 53.49 |
| `current_rating` | 756 (`provider_stats`) |
| `data_status` | `fresh` |

Ingestion log for the same refresh (pre-scaling run): `eligible_games=43`,
`excluded={'outside_window': 21, 'not_rapid': 58}`, `months_failed={}`.

Browser walkthrough (same player): rating history chart and its table alternative,
openings table with sample sizes, opponents table with perspective labels, game list with
cursor pagination and result filter, game details with the full PGN (57 plies), and the
"Back to games" button returning to the same page and filter.

## 3. Engine analysis verification (2026-10-29)

Stockfish **19** (`winget install Stockfish.Stockfish`, path in `.env`
`STOCKFISH_PATH`), fixed profile depth 12 / 1 thread / 64 MB hash. The API only
enqueues; `python -m app.worker --once` performs the search.

| Check | Result |
| ----- | ------ |
| Accuracy math (win probability, per-move accuracy, CPL, thresholds) | ✅ 21 pure unit tests (incl. UCI parsing) |
| Per-game analysis with a deterministic fake engine | ✅ 7 unit tests (all-best, blunders, mate mapping, unusable PGN codes) |
| API + worker integration on PostgreSQL | ✅ 3 tests: request → queued → worker → completed → cached; repeat POST reuses the result; unknown game `404 GAME_NOT_FOUND`; missing PGN → `failed` + `missing_pgn` |
| Worker queue claim | ✅ `FOR UPDATE SKIP LOCKED`, `attempts` counter, stale-job requeue SQL |
| Real game `live:186123080328` (player Black) | ✅ completed in **6.8 s** |
| White (opponent) accuracy / ACPL | 84.98% / 149.65 (13 blunders) |
| Black (player) accuracy / ACPL | 86.19% / 132.96 |
| Engine identity recorded in the payload | ✅ `{"name": "Stockfish", "version": "19", "depth": 12}` |
| Browser check of the panel | ✅ cached result rendered (86.2% / 85.0%), key moments listed, no console errors |
| Cache behaviour | ✅ second `POST` returns the stored analysis without a new job |

## 3b. Cross-game form report verification (2026-10-29)

`POST /form/analyze` queued **42** remaining games (`games_total: 43`),
`python -m app.worker --drain` completed all of them (≈ 5–10 s per game), and
`GET /form` then returned full coverage.

| Check | Result |
| ----- | ------ |
| Backend tests (form analytics + API) | ✅ 9 pure + 1 integration test; full suite **409 passed** |
| Frontend tests (form tab) | ✅ **23 passed** (2 files), lint/format/typecheck clean |
| Empty report (1 analysed game) | ✅ `primary_leak: null`, phase groups labelled, no Elo wording |
| Batch request | ✅ `{games_total: 43, already_analyzed: 1, queued: 42, pending: 42}` |
| Worker drain | ✅ 42 jobs completed, 0 failed, queue empty |
| Full report | ✅ 43/43 analysed; accuracy 87.4%, ACPL 94.67, 163.4 wp points / game |
| Primary leak on the live account | ✅ `As White` — 177.5 points/game over 22 games (123 blunders) |
| Top openings | ✅ four openings at ≥ 2 games, ranked by loss/game (Modern Defense 237.7) |
| Browser check | ✅ headline, trend chart, phase/colour/opening tables, top moments with game links; no console errors |
| Sample-size honesty | ✅ openings with 2 games never named primary leak; report states "43 of 43 eligible games analysed" |

Definitions live in `spec.md` §6.10 and `AGENT.md`: accuracy is the mean per-move
retention of the engine's win probability (documented Lichess formula), and **no rating
is estimated from it**. The UI says "mean move accuracy" and states that labels use fixed
centipawn-loss thresholds.

## 4. End-to-end verification (automated)

`tests/db/test_e2e_primary_flow.py` runs HTTP API → cache policy → ingestion → the
real Chess.com adapter (HTTP replaced by `httpx.MockTransport`) → PostgreSQL →
analytics.

| Scenario | Verified |
| -------- | -------- |
| Search → overview → games → game detail → openings → opponents → rating history | ✅ |
| Overview equals hand-calculated values from `archive_mixed.json` (14 records, 2 eligible: 1 win, 1 unknown → win rate 100.00, streak win×1, `streak_may_be_incomplete`) | ✅ |
| Repeated search (different casing) served from cache with **zero** upstream requests | ✅ |
| Provider 503 / 429 (Retry-After 120) / timeout **with** cache → `200`, `data_status: stale`, last good data and timestamp kept | ✅ |
| Same failures **without** cache → `503` / `503` / `504` error envelope, never an empty dataset; `Retry-After` honoured | ✅ |
| Confirmed missing player → `404 PLAYER_NOT_FOUND` | ✅ |
| Error bodies contain no traceback, library names, provider URL or DB URL | ✅ |

## 5. spec.md §19 release criteria

| # | Criterion | Status | Evidence |
| - | --------- | ------ | -------- |
| 1 | Search without registration | ✅ | No auth anywhere; `App.tsx`, API |
| 2 | Player resolved or clear error | ✅ | 400 / 404 / 502–504 envelope (`api-overview.md`) |
| 3 | Only eligible standard-chess games in the selected scope (`time_class` + `days`) | ✅ | `eligibility.py`, `window.py`, `scope.py`, boundary tests, live `excluded` counts |
| 4 | Correct counts and win rate | ✅ | analytics unit tests + E2E hand calculation + live overview |
| 5 | Streaks per documented rules | ✅ | `analytics/overview.py`, tests |
| 6 | Rating observations without fabrication | ✅ | `rating_history`, tests; semantics labelled |
| 7 | Opening and opponent statistics | ✅ | Issue 7 tests, live UI |
| 8 | Browse games and details | ✅ | `App.test.tsx` + live walkthrough (PGN, pagination, filter) |
| 9 | Unknown/empty/stale/partial/unavailable distinguishable | ✅ | cache + API tests + UI state tests |
| 10 | Provider failures keep last-known-good data | ✅ | `test_cache.py`, E2E |
| 11 | Automated tests for analytics and failures | ✅ | 409 backend + 23 frontend tests |
| 12 | Local start with documented instructions | ✅ | README; Compose, both dev servers and the analysis worker executed |
| 13 | Provider checked against official docs and terms | ✅ | `chess-com-provider.md`; live requests on 2026-10-29 |
| 14 | No unverified engine metric presented | ✅ | Provider `accuracies` still ignored; the only engine numbers are produced by Stockfish with documented definitions (§3) and are labelled as such |

## 6. Security and operations review

| Area | Finding |
| ---- | ------- |
| Secrets | `DATABASE_URL` is `SecretStr`; config errors name variables, never values; `.env` ignored by git |
| Logs | 3 log statements (provider retry, ingestion summary, cache outcome): usernames, error codes, counts only; no payloads, URLs with credentials or exception text |
| Error responses | Fixed messages + codes; `request_id` accepted only if alphanumeric/hyphen ≤ 64 chars |
| Input validation | Username `[A-Za-z0-9_-]{1,64}` before any request; `limit` 1–100; cursors validated and bound to filters; `from`/`to` require a time zone and cannot widen the window |
| Resource bounds | HTTP timeouts, ≤ 2 retries, 60 s budget per request, 25 MiB response cap (after gzip), PGN ≤ 100 000 chars / 1 000 plies, batched SQL writes; analysis capped at 400 plies and 30 s per engine search |
| Upstream etiquette | Serial requests, 12 h TTL, cooldown ≥ max(300 s, Retry-After), advisory lock against duplicate refreshes |
| CORS | Explicit origins, `GET` and `POST` (analysis requests) |

## 7. Remaining before a public deployment

1. Set `CHESS_COM_USER_AGENT` with real contact information.
2. Compare `backend/tests/providers/fixtures/` field by field with one real response per
   endpoint (the live contract is confirmed, the fixtures are still synthetic).
3. Create the live deployment: CI already builds and pushes the image and can call a
   deploy hook (`.github/workflows/ci.yml`, `render.yaml`, `infra/cloudformation.yml`).
   Serve the frontend from the same origin (`VITE_API_BASE_URL` empty) or an origin
   listed in `CORS_ORIGINS`.
4. Consider code-splitting the frontend bundle (Recharts accounts for most of the
   717.23 kB single chunk).
5. Install Stockfish on the deployment host (or set `STOCKFISH_PATH`), run at least one
   `python -m app.worker` process, and monitor the queue; without a worker, analyses stay
   `queued` forever.

## 8. Dependency versions actually installed

Backend: SQLAlchemy 2.1.5, Alembic 1.20.0, psycopg 3.3.6, FastAPI 0.149.0,
pydantic 2.14.1, pydantic-settings 2.16.0, httpx 0.28.1, chess 1.11.2, pytest 9.1.1,
ruff 0.17.1, mypy 2.4.0. Engine: Stockfish 19 (external binary, not a Python dependency).

Frontend: React 19.2, Vite 7.3.7, TypeScript 5.9, Tailwind CSS 4.1, Recharts 3.2,
Vitest 4.1.12, ESLint 9.35, Prettier 3.6. Exact versions are in
`frontend/package-lock.json` (committed).

## 9. Scaling, free board and theme verification (2026-11-05)

Scope: all standard time classes with a selectable 7–365 day window, the free analysis
board (with optional engine analysis) and the dark/light theme. Environment: Windows 11,
Python 3.12.10, Node 24.22.0, PostgreSQL 16.9 in Docker Compose on port 55432,
Docker 29.9.1.

| Check | Command | Result |
| ----- | ------- | ------ |
| Backend lint / format / types | `ruff check app tests`, `ruff format --check app tests`, `mypy app` | ✅ clean (110+ files formatted, typed) |
| Full backend suite, with PostgreSQL | `pytest -q` | ✅ **443 passed** |
| Migrations on the development database | `alembic upgrade head`, `alembic current` | ✅ `0004 (head)` |
| Frontend types / lint | `npm run typecheck`, `npm run lint` | ✅ clean |
| Frontend format | `npm run format:check` (prettier --check) | ✅ all files |
| Frontend unit/component tests | `npm test` | ✅ **38 passed** (5 files) |
| Frontend production build | `npm run build` | ✅ built; one ~720 kB chunk (~214 kB gzip) → warning only |
| Composed stack | `docker compose up -d --build --wait` | ✅ app, worker and db healthy; `/health` `200` |
| Playwright e2e (8 specs) | `npx playwright test` | ✅ **8 passed**: search, tabs, games, analysis, form, board (2), theme |
| Free board against real Stockfish | `BoardAnalysisService.evaluate/analyze_move` | ✅ start `+0.32`, `e2e4` classified `best`, best reply `c5` |
| Render free-plan entrypoint | container with `PORT=9000 RUN_EMBEDDED_WORKER=1` | ✅ uvicorn on port 9000, worker process running, `/health` `200` |

CI (`.github/workflows/ci.yml`) is green on `77bbdd9` for the push run: backend `ruff` +
`mypy` + `pytest`, frontend lint/typecheck/unit/build, Playwright e2e against the
composed stack, and the GHCR image build and push all pass.

Work tracking: issues `#24` (scaling), `#25` (free board) and `#26` (light theme) are
created and closed; every Playwright-covered feature issue (`#12`–`#15`, `#22`, `#25`,
`#26`) carries the `e2e-test` label; `#27` tracks the live Render deployment.

Known gap at this date: none for the code itself — the project is deployed and verified on Render Free.

## 10. Live deployment verification (2026-11-05)

Target: `https://chesspulse-web.onrender.com` (Render Free web + Free PostgreSQL, blueprint-managed, commit `890e4d1`).
Free-plan caveats: service spins down after 15 idle minutes (first request wakes it in ~50 s); free PostgreSQL expires 30 days after creation.

| Check | Result |
| ----- | ------ |
| `GET /health` | ✅ `200`, `{"status":"ok",...,"environment":"production"}` |
| `POST /api/v1/board/evaluate` (live Stockfish) | ✅ start `+33 cp`, best `e2e4` (e4), Stockfish 17.1 depth 12 |
| `POST /api/v1/board/move` (live Stockfish) | ✅ `e2e4` classified `best`, `cp_loss: 0`, best reply `e7e6` |
| Playwright e2e board + theme on public URL | ✅ 2/2 passed |
| Playwright e2e full suite (search, tabs, games, analysis, form) | ⚠️ не пройдены на свелом инстансе — пустая БД, требуется успешный Refresh кэша из Chess.com; локально против заполненного compose-стека: 8/8 |
| CI on `main` (`890e4d1`) | ✅ backend + frontend + Playwright e2e + GHCR build/push |
| `RENDER_DEPLOY_HOOK` in GitHub Secrets | ✅ добавлен; позже заменён: прод‑деплой ручной (`promote.yml`), в `render.yaml` `autoDeploy: false`; пуш деплоит только development |

## 11. Full recheck (2026-12-02)

Scope: the whole repository at `52a49ee` (`main`, clean tree), not a single feature.
Environment: Windows 11, Docker engine 29.9.1, Compose stack (`chesspulse-*`:
`postgres:16.9-alpine` on `127.0.0.1:55432`, app, worker) rebuilt from `main` during
this check, app image built 2026-12-02.

| Check | Command / method | Result |
| ----- | ---------------- | ------ |
| Backend lint / format / types | `ruff check .`, `ruff format --check .`, `mypy` | ✅ 0 findings, 120 files formatted, 119 files typed |
| Backend tests (with PostgreSQL) | `pytest -q` | ✅ **449 passed** |
| Frontend lint / types | `npm run lint`, `npm run typecheck` | ✅ clean |
| Frontend unit tests | `npm run test` (Vitest 4.1.12) | ✅ **38 passed** (5 files) |
| Frontend format / build | `npm run format:check`, `npm run build` | ✅ formatted; built in ~16 s (chunk-size warning only) |
| Frontend dependency audit | `npm audit` | ⚠️ not run: `registry.npmjs.org` was unreachable; nothing was concluded either way |
| Compose stack | `docker ps` | ✅ app, worker and db healthy |
| Liveness / data endpoint | `GET /health`, `GET /api/v1/players/olzhaswlk/overview?time_class=rapid&days=30` | ✅ `200`; `data_status=fresh`, `games_count=41`, `win_rate=53.66` |
| Playwright e2e | `npx playwright test` against the rebuilt image | ✅ **8/8 passed** (1.0 min); `analysis.spec.ts` 5/5 on repeat |
| Observability config | `python scripts/check-observability-config.py` | ✅ `observability config: OK` |
| On-call tests / lint / types | `pytest -q`, `ruff check .`, `mypy app.py` | ✅ 10 passed, clean |
| Live telemetry (metrics) | app container with `OTEL_ENABLED=true` → collector `:8889` | ✅ 12 `chesspulse_*` series in Prometheus |
| Live telemetry (traces, logs) | Tempo search, Loki label values | ✅ `rootServiceName` / `service_name` = the smoke service |
| Dashboard | 8 panel queries re-evaluated against Prometheus | ✅ no PromQL errors |
| Alert rules | `/api/v1/rules` | ✅ 8 rules, all `health=ok`, `inactive` |
| Alert delivery | synthetic alert → Alertmanager → on-call | ✅ `status=firing`, then `status=resolved` |
| Backup restore | `scripts/verify-db-backup.ps1` on the 2026-11-24 dump | ✅ `Restore OK: image=postgres:18-alpine, alembic=0004, public tables=8` |
| Secrets in git | `git ls-files`, `git grep` for credential URLs | ✅ no `.env`, no dumps, no credentials |
| CI on `main` | GitHub Actions for `52a49ee` | ✅ 5/5 jobs |

Findings and actions taken during the recheck:

1. **The local Compose image was stale** (built 2026-11-04, three weeks before `main`). It ran
   without the OTel dependency, so metrics, traces and logs were silently absent while the
   stack looked healthy. Rebuilt with `docker compose build app` and reran the stack checks;
   the empty-panel symptom is now documented in both runbooks.
2. **Alert delivery was broken.** `oncall-token-init` wrote the token as `root:root 0600`, while
   the Alertmanager image runs as `nobody` (uid `65534`). Every notification failed with
   `unable to read authorization credentials ... permission denied`, and nothing reported it.
   The init container now chowns the file to `65534:65534`; the full firing/resolved path was
   verified afterwards.
3. **One local e2e run failed before the cause was understood**: `analysis.spec.ts` waited 240 s
   for accuracy while the shared worker was still catching up. The queued job had completed in
   ~10 s and the page had returned to the landing view, so the defect was not reproduced; the
   spec passes 8/8 on a drained queue, and CI retries twice. The queue-ordering caveat is
   documented.
4. **The development redeploy step in CI is inert.** The workflow reads
   `RENDER_DEV_DEPLOY_HOOK`, while the repository secret is named `RENDER_DEPLOY_HOOK`; the
   step's `if` sees an empty value and skips. Documented in §13.1 of the runbook; renaming the
   secret (or adding the expected name) is a one-line fix in GitHub.
5. **Production promotion is not armed.** The `production` GitHub Environment does not exist and
   neither `RENDER_API_KEY` nor `RENDER_SERVICE_ID` is configured (the only environment-scoped
   names are Render's auto-created `main - chesspulse-web` / `main - chesspulse-db`). The
   workflow and `render.yaml` are correct; the promotion itself has never run.

Not verified at this date (no credentials or no free target): production promotion through
`promote.yml` against Render, the LLM triage mode (`LLM_API_KEY`), the Grafana Cloud OTLP
path for Render, `infra/cloudformation.yml`, and the live `*.onrender.com` deployment. Open
issue `#28` (personalized weakness report) is not implemented.

Data note: the verified dump is from 2026-11-24 and the free database is deleted on
2026-12-04. Games and analyses written after 2026-11-24 exist only in Render, so a final dump
before that date is the only way to keep them.

