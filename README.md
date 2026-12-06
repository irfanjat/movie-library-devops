# Movie Library — DevOps Demo

A small containerized Node.js application for browsing a curated movie catalog and keeping a personal watchlist, used to demonstrate Docker packaging, health checks and a GitHub Actions image pipeline.

## Overview and status

- **Status:** working demo with a seeded 15-movie catalog, JSON-file watchlist and Docker/Compose support
- **Scope:** one process, one JSON data file, no authentication and no database
- **CI/CD:** GitHub Actions checks JavaScript syntax, builds the Docker image, runs a health check and publishes to Docker Hub on `main`

## Architecture

```mermaid
flowchart LR
  browser[Web browser] --> express[Express + EJS app<br/>port 3001]
  express -->|GET /| catalog[In-memory movie catalog<br/>15 entries in app.js]
  express -->|GET/POST /watchlist| json[(movies.json<br/>watchlist data)]
  express -->|GET /health| health[Health JSON]
  express -->|GET /metrics| metrics[Prometheus text metrics]
  compose[Docker Compose] --> express
  compose --> volume[(watchlist_data volume)]
  volume --> json

  gh[GitHub Actions] -->|build + health check| image[Docker image]
  image -->|push on main| hub[Docker Hub]
```

The catalog is hard-coded in `app.js`. Only the watchlist is persisted, as JSON. In Docker, `DATA_DIR=/app/data` is backed by the `watchlist_data` named volume so container rebuilds do not erase the watchlist.

## Tech stack

| Layer | Technology |
| --- | --- |
| App | Node.js 20, Express, EJS |
| Data | JSON file (`movies.json`) |
| Packaging | Docker, Docker Compose |
| Observability | `/health` endpoint and `/metrics` text endpoint |
| CI/CD | GitHub Actions |

Prometheus-format metrics are exposed, but this repository does not include a Prometheus or Grafana deployment.

## Prerequisites

- Node.js 20 or newer
- npm
- Docker with Compose (optional)
- Docker Hub credentials only for the publish step in CI

## Quick start

```bash
npm ci
npm start
```

Open <http://localhost:3001>.

For live reload during development:

```bash
npm run dev
```

The server listens on `PORT` (default `3001`). The watchlist is stored in `movies.json` unless `DATA_DIR` points somewhere else.

## Run with Docker

```bash
docker build -t movie-library .
docker run -d -p 3001:3001 --name movie-library \
  -v movie-library-data:/app/data movie-library
```

Open <http://localhost:3001>.

### Run with Docker Compose

```bash
docker compose up -d --build
```

Open <http://localhost:3001>. The Compose file mounts the `watchlist_data` volume at `/app/data`, sets `DATA_DIR`, and defines a health check against `/health`.

Useful commands:

```bash
docker compose ps
docker compose logs -f app
docker compose down          # add -v to delete the watchlist volume
```

## Usage

- Browse the catalog at `/` and filter by genre or search by title with query parameters.
- Open a movie at `/movie/:id`.
- Add a movie to the watchlist with `/watchlist/add/:id`.
- Toggle watched/unwatched with `/watchlist/toggle/:id` or remove it with `/watchlist/remove/:id`.
- View the watchlist at `/watchlist`.

## Routes

| Route | Method | Description |
| --- | --- | --- |
| `/` | GET | Movie catalog with genre filter and title search |
| `/movie/:id` | GET | Movie detail page |
| `/watchlist/add/:id` | POST | Add a movie to the watchlist |
| `/watchlist/toggle/:id` | POST | Toggle watched status |
| `/watchlist/remove/:id` | POST | Remove a movie from the watchlist |
| `/watchlist` | GET | View the watchlist |
| `/health` | GET | Health check with timestamp |
| `/metrics` | GET | Watchlist counts and uptime in Prometheus text format |

## Project structure

```text
app.js                    Express server, catalog and watchlist logic
views/
  index.ejs               Catalog with filters
  movie.ejs               Movie detail page
  watchlist.ejs           Watchlist page
movies.json               Persisted watchlist data (local default)
Dockerfile                Node 20 image with non-root user and health check
docker-compose.yml        App service plus named watchlist volume
.github/workflows/
  ci-cd.yml               Syntax check, Docker build, health check, image push
```

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3001` | HTTP port |
| `DATA_DIR` | application directory | Directory containing `movies.json` |
| `NODE_ENV` | unset | Set to `production` in the container |

No secrets are required to run the application. The CI publish step expects `DOCKER_USERNAME` and `DOCKER_PASSWORD` repository secrets.

## Verification

There is no automated unit-test suite. Practical checks:

```bash
node --check app.js
npm ci
npm start
curl http://localhost:3001/health
curl http://localhost:3001/metrics
```

Then exercise the catalog, detail page and watchlist actions in a browser. The GitHub Actions workflow performs the same syntax check, builds the image and curls `/health` from a running container before publishing.

## Limitations

- Single-user demo: no accounts, sessions or authorization.
- JSON-file storage is not safe for concurrent writers or multi-replica deployments.
- The movie catalog is static and edited in source; only the watchlist is mutable.
- No database, no automated tests and no bundled monitoring stack.
- Docker Hub publishing only runs on `main` and needs repository secrets.
