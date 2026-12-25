# Kortex

A URL shortener with click analytics, written in Go and React, backed by PostgreSQL and Redis.

![Demo: shorten a URL, follow the short link, and see the click appear in the link's analytics](docs/media/demo.gif)

## Quick start

```bash
docker compose up --build
```

Open `http://localhost:8090` and choose **Try the demo** on the login page. No `.env` is needed: every setting has a local-dev default. To override one (your own `JWT_SECRET`, the Postgres password, an external database), copy `.env.example` to `.env` and edit it. Stop and wipe the data with `docker compose down -v`.

## What it does

- Creates short links with generated or custom aliases, optional expiry, 301 or 302 redirects, and QR codes.
- Answers `GET /{code}` with a redirect and records the click without making the redirect wait for analytics.
- Shows per-link and account-wide analytics: clicks over time, referrers, devices, browsers, operating systems and bot share.
- Includes an infrastructure page (cache, event log, columnar store and shard statistics) and an admin-only load generator.
- Seeds demo links and 14 days of synthetic click history on boot, so a fresh install has data to look at.

## Architecture

```text
React console / browser
          |
          v
   Go HTTP API + router  (one process)
      |          |
      |          +--> Redis: link cache, rate limits, login lockouts, revoked tokens
      |
      +--> Consistent-hash ring --> PostgreSQL tables links_s0 ... links_s3
      |
      +--> Non-blocking in-process click bus --> one consumer per partition
                                                  |
                                                  v
                                 in-memory columnar store: day partitions + rollups
```

A redirect checks Redis first, then a Bloom filter (an unknown code is rejected without a database query), then the one PostgreSQL shard that owns the code, and fills the cache on the way back. The click is handed to the event bus with a non-blocking send and counted asynchronously, so analytics can never slow a redirect down.

## Design decisions

- **Cache-aside reads with a Bloom filter in front.** Redis serves hot links; the Bloom filter answers "this code definitely does not exist", so mistyped or random codes never reach PostgreSQL.
- **Consistent hashing with virtual nodes.** Each short code maps to one of four shard tables through a ring with 160 virtual nodes per shard, so adding a shard moves about 1/N of the keys instead of nearly all of them (as `hash % N` would).
- **Snowflake IDs turned into short codes.** Each link gets a 64-bit time-ordered ID; multiplying it by a large odd constant (a reversible scramble) and Base62-encoding it gives an 11-character code that is not guessable from the previous one and decodes back to the ID without a lookup.
- **Asynchronous click pipeline with backpressure.** Clicks go to a partitioned, Kafka-style in-process log. If its buffer is full the event is dropped and counted rather than blocking the redirect; per-link click totals are batched into one PostgreSQL `UPDATE` per shard every 2 seconds.
- **Columnar analytics with pre-aggregated rollups.** Click events are stored column by column in day partitions with dictionary-encoded strings (modelled on ClickHouse's MergeTree). Dashboard queries read per-minute/hour/day counters (materialized views); the link page can race them against a raw column scan.
- **Sessions in HttpOnly cookies.** 12-hour JWT access tokens plus 7-day single-use refresh tokens (rotation), revoked through Redis on refresh or logout; passwords are hashed with bcrypt.

## Limitations

- It runs as a single process. The four "shards" are tables in one PostgreSQL database, and the event bus and analytics store live in memory, so click history does not survive a restart (PostgreSQL keeps per-link click totals).
- Benchmark results depend on the host; see [docs/development.md](docs/development.md) for one recorded run.

## Run the tests

```bash
# backend: gofmt, vet and race-enabled tests (no database needed)
cd backend && gofmt -l . && go vet ./... && go test -race ./...

# frontend: ESLint, Vitest + Testing Library, production build (Yarn 1; `corepack enable` provides it)
cd frontend && yarn install --frozen-lockfile && yarn lint && yarn test && yarn build
```

CI (`.github/workflows/ci.yml`) runs the same steps on every push and pull request to `main`; pushes then build and publish the Docker image.

## Technology stack

- Backend: Go 1.24, chi, pgx, go-redis, JWT, bcrypt
- Frontend: React 19, Vite, React Router, Recharts, Tailwind CSS, Vitest + Testing Library, ESLint 9
- Data: PostgreSQL 15, Redis 7, in-process partitioned event log, in-memory columnar store
- Deployment: multi-stage Docker image (non-root, healthchecked), Docker Compose, GitHub Actions

## Documentation

Full system-design documentation lives in [`docs/`](docs/README.md):

- [Architecture](docs/architecture.md): requirements, class diagram, design patterns, sequence and activity diagrams
- [API](docs/api.md): HTTP endpoints and a representative request/response
- [Database](docs/database.md): schema and sharding
- [Reliability](docs/reliability.md): validation, error handling, concurrency, backpressure
- [Development](docs/development.md): running without Docker, demo flows, benchmark results

For a tour of the code itself: [backend/README.md](backend/README.md), [frontend/README.md](frontend/README.md).
