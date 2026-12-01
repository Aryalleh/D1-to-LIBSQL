# D1 → libSQL

A Cloudflare Worker that serves a [D1](https://developers.cloudflare.com/d1/) database over the
[libSQL remote protocol](https://github.com/tursodatabase/libsql/blob/main/docs/HRANA_3_SPEC.md)
(Hrana over HTTP, JSON). Anything that talks to Turso/sqld over HTTP — `@libsql/client`,
Drizzle's `libsql` driver, Prisma's libSQL adapter, the libSQL SDKs in other languages — can use a
D1 database through it.

```ts
import { createClient } from "@libsql/client";

const db = createClient({
  url: "https://d1-to-libsql.<your-subdomain>.workers.dev", // or libsql://…
  authToken: process.env.D1_LIBSQL_TOKEN,
});

await db.execute({ sql: "SELECT * FROM users WHERE id = :id", args: { id: 1 } });
await db.batch(["INSERT INTO users (name) VALUES ('a')", "UPDATE stats SET n = n + 1"], "write");
```

## Deploy (one command)

```sh
npm install
npm run setup
```

`npm run setup` does everything:

1. logs in to Cloudflare if needed (or uses `CLOUDFLARE_API_TOKEN`),
2. creates the D1 database (or reuses it if it already exists),
3. saves its name and id into `wrangler.jsonc`,
4. deploys the Worker,
5. generates a random `AUTH_TOKEN` and stores it as a Worker secret,
6. writes the URL and token to `.libsql.env` (git-ignored) and checks `/health`.

Options:

```sh
npm run setup -- --db my-db           # database name (default: d1-to-libsql-db)
npm run setup -- --location weur      # location hint for a new database
npm run setup -- --schema schema.sql  # also create tables from a SQL file
npm run setup -- --token <token>      # use your own token
npm run setup -- --new-token          # rotate the token
```

Running it again is safe: it reuses the database and the saved token and just redeploys.

Manual setup: put your database in `wrangler.jsonc`, then `npx wrangler deploy` and
`npx wrangler secret put AUTH_TOKEN`. Without `AUTH_TOKEN` every request is refused. For local
development you can put `ALLOW_ANONYMOUS=true` (or `AUTH_TOKEN=…`) in `.dev.vars` and run `npm run dev`.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/v2`, `/v3` | Version probe |
| `POST` | `/v2/pipeline`, `/v3/pipeline` | Hrana pipeline: `execute`, `batch`, `sequence`, `describe`, `store_sql`, `close_sql`, `get_autocommit`, `close` |
| `POST` | `/v3/cursor` | Hrana cursor (batch results streamed as NDJSON) |
| `POST` | `/` | Legacy libSQL HTTP API v1 (`{"statements": [...]}`, run in one transaction) |
| `GET` | `/health` | Health check (no auth) |

`/v3-protobuf` is deliberately absent; clients fall back to the JSON encoding.

## How it maps onto D1

- **Parameters**: D1 only understands positional `?`/`?NNN`, so `:name`, `@name` and `$name`
  placeholders are rewritten to `?NNN` with SQLite's own numbering rules (placeholders inside
  strings, quoted identifiers and comments are left alone).
- **Batches / transactions**: statements between `BEGIN` and `COMMIT` in one batch (which is what
  `client.batch()` sends) are run with `D1Database.batch()`, which D1 executes atomically. If any of
  them fails, the whole transaction is rolled back and the client gets a batch error.
- **Streams**: Workers are stateless, so stream state (SQL texts stored with `store_sql`) is
  carried inside the baton returned to the client.
- **Reads** use `raw({ columnNames: true })`, so column order and duplicate column names are kept.
  **Writes** use `run()` to get `rowsAffected` and `lastInsertRowid`.

## Limitations

- **No interactive transactions** (`client.transaction()`): D1 cannot keep a transaction open
  across requests. Use `client.batch()`; a `BEGIN` without a matching `COMMIT` in the same batch is
  rejected with `TRANSACTION_UNSUPPORTED`. `ROLLBACK` inside a batch is not supported either.
- When a transactional batch fails, D1 does not report which statement failed, so the error is
  attributed to the first statement of the transaction.
- D1 returns numbers as JS doubles: integers beyond ±2^53 lose precision on the way out, and whole
  `REAL` values come back as integers. Integer arguments beyond 2^53 are bound as text, which
  columns with `INTEGER` affinity convert back exactly.
- `decltype` is always `null`; `describe` reports parameters and read-only status, but no columns.
- Statements that return rows inside a transactional batch (and `RETURNING` clauses) go through
  D1's object-shaped results, so duplicate column names collapse there.
- `rows_read`/`rows_written` are not available for read statements outside a batch.
- D1's own restrictions apply (e.g. `PRAGMA foreign_keys=off` is ignored; use `PRAGMA defer_foreign_keys`).

## Development

```sh
npm test          # unit tests + end-to-end tests with @libsql/client against a local D1
npm run typecheck
```

## License

This project is **source-available**, not open source.

Licensed under the [PolyForm Noncommercial License 1.0.0](./LICENSE).

### You may
- Read, study, and modify the code
- Use it for personal projects, learning, and hobby use
- Use it for non-commercial research and education

### You may NOT (without a commercial license)
- Use it in or for a business, company, startup, or any for-profit activity
- Use it in a product or service that is sold, subscribed to, or monetized
- Use it internally at a company, even if you don't sell it
- Offer it as a hosted service (SaaS) or resell/redistribute it commercially

This applies to companies, organizations, contractors, and universities
when the use is commercial or part of a paid or sponsored commercial project.

### Commercial licensing
Need to use this commercially? Contact me for a commercial license via my
GitHub profile: https://github.com/Aryalleh

Unlicensed commercial use is a copyright violation, and I reserve the right
to enforce my rights.

Copyright (c) 2026 Aryalleh. All rights reserved except as granted above.
