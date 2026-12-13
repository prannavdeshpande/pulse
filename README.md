# Pulse

Pulse is an early-stage API reliability and incident-management project. The repository contains a Next.js dashboard, a Go API, a Temporal worker, and a Docker Compose stack for local infrastructure.

**Current implementation:** the dashboard is primarily a static demo. The API provides health and development-token endpoints, plus JWT-protected `/me` and `/incidents` routes; the incidents response is currently empty. The Temporal worker can run a one-time HTTP ping workflow, but the API does not start workflows and the workflow does not repeat on its configured interval. MongoDB and Redis are checked by `/health`, but application data is not yet persisted. Ollama and Mailpit are included in configuration and local infrastructure, but are not yet integrated into application flows.

## Repository layout

| Path | Purpose |
| --- | --- |
| `.env.example` | Example environment variables for local development. |
| `.github/workflows/ci.yml` | GitHub Actions build, format, test, lint, and frontend-build pipeline. |
| `.gitignore` | Excludes local dependencies, build output, environment files, and logs. |
| `LICENSE` | MIT License. |
| `Makefile` | Shortcuts for infrastructure, app development, builds, tests, and cleanup. |
| `docker-compose.yml` | Local MongoDB, Redis, Temporal, PostgreSQL, Ollama, and Mailpit services. |
| `apps/backend/` | Go API and Temporal worker. See `apps/backend/README.md`. |
| `apps/web/` | Next.js dashboard. See `apps/web/README.md`. |

The subdirectory READMEs describe each folder’s files.

## Architecture

```mermaid
flowchart LR
    Browser[Browser]
    Web[Next.js dashboard]
    API[Go API<br/>Gin]
    Auth[JWT and team-scope middleware]
    Mongo[(MongoDB)]
    Redis[(Redis)]
    Temporal[Temporal server]
    Worker[Go Temporal worker]
    Ping[HTTP ping activity]
    Target[Monitored HTTP target]
    Postgres[(PostgreSQL<br/>Temporal persistence)]
    Ollama[Ollama service]
    Mailpit[Mailpit service]

    Browser --> Web
    Web -->|Dev-token button: GET /api/v1/auth/dev-token| API
    Browser -->|API requests| API
    API -->|Protected routes| Auth
    Auth -->|/me and placeholder /incidents| API
    API -->|/health checks| Mongo
    API -->|/health checks| Redis
    Worker -->|Polls pulse-monitoring-queue| Temporal
    Temporal -->|Schedules workflow activity| Worker
    Worker --> Ping
    Ping -->|One HTTP GET| Target
    Temporal --> Postgres
    Ollama -. configured, not called by application .-> API
    Mailpit -. configured, no mail flow implemented .-> API
```

The API and Temporal worker are separate processes. Compose starts their supporting services, but does not build or launch the Go or Next.js applications. The web page includes illustrative metrics and endpoint rows; they are not currently fetched from the API.

## Local development

Requirements: Go 1.22 or newer, Node.js 20, npm, Docker, and Docker Compose.

1. Copy `.env.example` to `.env` and adjust values for your setup. The Go config reads process environment variables directly; it does not load `.env` itself. Export the variables or use a tool that loads the file.
2. Start local dependencies:

   ```sh
   docker compose up -d
   ```

   Or run `make infra-up`. The Compose stack exposes MongoDB on `27017`, Redis on `6379`, Temporal on `7233`, Temporal UI on `8233`, Ollama on `11434`, and Mailpit SMTP/UI on `1025`/`8025`.

3. Start the API in another terminal:

   ```sh
   make backend-api
   ```

   The API listens on port `8080` by default. Check `http://localhost:8080/health`.

4. Start the Temporal worker in another terminal:

   ```sh
   make backend-worker
   ```

5. Start the dashboard in another terminal:

   ```sh
   make web-dev
   ```

   Open `http://localhost:3000`.

Development credentials and secret values in the example/config defaults are not suitable for production. Configure a strong `API_SECRET_KEY` and secure the exposed services before using this stack outside a trusted local environment.

## API routes

| Method | Path | Access | Behavior |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Checks MongoDB and Redis connectivity and returns dependency status. |
| `GET` | `/api/v1/auth/dev-token` | Public | Generates a fixed sample development JWT. Do not expose as a production token-issuance endpoint. |
| `GET` | `/api/v1/me` | JWT and team scope required | Returns identity claims and the active team. |
| `GET` | `/api/v1/incidents` | JWT and team scope required | Returns an empty incident list for the active team. |

The protected routes expect `Authorization: Bearer <token>`. `X-Team-ID` can override the team ID read from the token; the current middleware checks that a team is present, but does not verify that an overridden team belongs to the token’s `teams` claim.

## Temporal monitoring

The worker registers `APIHealthMonitorWorkflow` and `PingActivities.ExecutePing` on the configured Temporal task queue. The workflow performs one HTTP GET and logs the result. Although workflow parameters include an interval, the current workflow does not schedule repeated checks. No API route currently starts this workflow.

## Build and checks

```sh
cd apps/backend
go test ./...
go build ./cmd/api ./cmd/worker
```

```sh
cd apps/web
npm ci
npm run lint
npm run build
```

GitHub Actions runs backend formatting, builds, and tests, then frontend lint and build. The Makefile’s `make test` target invokes `npm test`, but `apps/web/package.json` does not currently define a `test` script.

## Main technologies

- **Backend:** Go, Gin, JWT, MongoDB driver, Redis client, Temporal SDK.
- **Frontend:** Next.js 14, React 18, TypeScript, Tailwind CSS, Lucide icons.
- **Local services:** MongoDB, Redis, PostgreSQL for Temporal, Temporal server/UI, Ollama, Mailpit.
- **License:** MIT. See `LICENSE`.