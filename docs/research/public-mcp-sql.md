# Public MCP read-only SQL

Question: How should a public MCP Query door expose read-only SQL against `catalog.sqlite` without a slow origin?

Locked inputs: SQL over REST. Same Snapshot bytes as GitHub `snapshots/era/catalog.sqlite`. D1 later for Observed counters only.

This note does not implement a server.

## Recommendation

Host a **stateless Streamable HTTP** MCP process that queries a **local copy** of the GitHub Snapshot.

Publish path (not on the request path):

1. Distill writes `snapshots/era/catalog.sqlite` plus `manifest.json` (content-hash).
2. CI copies the **same bytes** to object storage (Cloudflare R2 or equal).
3. The MCP host downloads that object to local disk when the hash changes. It then reopens SQLite.

Query path:

- Open the file with `SQLITE_OPEN_READONLY` and URI `mode=ro&immutable=1`.
- Expose one MCP tool (`query`) that runs a single `SELECT` / `WITH … SELECT`.
- Enforce hard limits below. Return rows as tool result text or JSON.

Do not fetch GitHub on `tools/call`. GitHub is the Catalog publish door. It is not a query origin.

Do not import the Catalog into D1. D1 is reserved for Observed later. A D1 copy is a second file, not the GitHub Snapshot.

## Hosting pattern

### Use: long-lived process + local file

SQLite is a disk file with random reads. The engine expects a normal filesystem, not an HTTP GET per page.

Open flags and URI parameters:

- `sqlite3_open_v2` with `SQLITE_OPEN_READONLY` (and `SQLITE_OPEN_URI`). If the file is missing, open fails. Writes are not possible on that connection. ([SQLite open](https://www.sqlite.org/c3ref/open.html))
- URI `mode=ro` matches read-only. URI `immutable=1` skips locking and change detection because the Snapshot does not change in place. If the file does change under that flag, SQLite may return wrong results or `SQLITE_CORRUPT`. ([URI filenames](https://www.sqlite.org/uri.html), [open URI](https://www.sqlite.org/c3ref/open.html))

Replace a Snapshot with write-to-temp, fsync, rename, then **reopen** connections. Do not keep `immutable=1` connections across a replace.

R2 holds the warm replica. R2 is object storage with no egress fees to the public internet on Cloudflare’s product terms. Workers and S3-compatible clients can read it. ([R2 get started](https://developers.cloudflare.com/r2/get-started/))

A Cloudflare **Container** may host the process. Copy the object to **local disk** at start (or on hash change). Do not query SQLite through a FUSE mount of R2. Container disk is ephemeral. FUSE is not POSIX SSD. ([Containers FAQ](https://developers.cloudflare.com/containers/faq/), [R2 FUSE example](https://developers.cloudflare.com/containers/examples/r2-fuse-mount/))

Keep at least one warm instance so each query does not download the Snapshot.

A small VM (same pattern: R2 → local file → native SQLite) is equal. Pick one host. Do not add a Worker proxy in front unless you need TLS/rate-limit only.

### Reject: Worker isolate as the SQL engine

A Worker isolate has **128 MB** memory. Individual static assets max **25 MiB**. Paid CPU default is **30 s** (max 5 min). ([Workers limits](https://developers.cloudflare.com/workers/platform/limits/))

A Catalog SQLite file will not fit those asset limits. Loading it into isolate memory fights the 128 MB cap. sqlite.wasm inside a Worker is not the GitHub file on disk.

SQLite-backed Durable Object storage is a **different** database (10 GB per object), not `catalog.sqlite`. ([Durable Objects limits](https://developers.cloudflare.com/durable-objects/platform/limits/))

### MCP transport

Public Query door = remote HTTP, not a local subprocess.

- **stdio**: the client launches the server as a child process. That is for desktop installs, not a public URL. ([MCP transports 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports))
- **Streamable HTTP**: one MCP endpoint. Clients POST JSON-RPC. Revision **2026-07-28** removes protocol sessions and the GET stream. Each request is independent. Any replica can answer. Gateways may route on `Mcp-Method` / `Mcp-Name`. ([Streamable HTTP 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http), [SEP-2567](https://modelcontextprotocol.io/seps/2567-sessionless-mcp.md))

Implement Streamable HTTP. Prefer protocol `2026-07-28` (stateless). Keep JSON-RPC `application/json` replies for `query` (no long SSE). Validate `Origin` when present; reject bad Origin with HTTP 403. ([same Streamable HTTP page](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http))

Authorization is **optional** in MCP. A public Catalog does not need OAuth for v1. Rate-limit `tools/call` at the gateway using `Mcp-Name`. ([Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization))

Surface SQL as a **tool** (`tools/list` / `tools/call`), not a REST resource map. ([Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools))

## No writes

Do not rely on `PRAGMA query_only` alone. It blocks CREATE/DELETE/DROP/INSERT/UPDATE, but SQLite says the database is **not truly read-only**. Checkpoint and COMMIT may still run. `sqlite3_db_readonly()` does not change. A caller can compile `PRAGMA query_only=OFF`. ([PRAGMA query_only](https://www.sqlite.org/pragma.html#pragma_query_only))

Stack:

1. **File**: `SQLITE_OPEN_READONLY` + `mode=ro&immutable=1`.
2. **Authorizer**: `sqlite3_set_authorizer` while preparing untrusted SQL. Allow `SELECT` / `READ` / needed `FUNCTION`. Deny `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ATTACH`, `PRAGMA`, and related write action codes. SQLite documents this pattern for user-entered SQL. ([set_authorizer](https://www.sqlite.org/c3ref/set_authorizer.html))
3. **Parse**: one statement only (`sqlite3_prepare_v2` tail empty). First token `SELECT` or `WITH`.
4. **Limits**: `sqlite3_limit` on the connection (SQL length, compound select, attached DBs = 0). SQLite documents run-time limits for untrusted SQL together with the authorizer. ([sqlite3_limit](https://www.sqlite.org/c3ref/limit.html))

## Hard limits

These are product limits for the public door. They sit inside host CPU caps (Workers default 30 s CPU is a backstop, not the user SLA).

| Limit | Value | How |
| --- | --- | --- |
| Statement timeout | **2000 ms** wall | `sqlite3_progress_handler`: if elapsed ≥ 2000 ms, return non-zero (cancels the op). Optionally `sqlite3_interrupt` from another thread. ([progress_handler](https://www.sqlite.org/c3ref/progress_handler.html), [interrupt](https://www.sqlite.org/c3ref/interrupt.html)) |
| Max rows | **200** | Stop `sqlite3_step` after 200 `SQLITE_ROW`. Set `truncated=true` in the tool result. |
| SQL bytes | **8192** | `sqlite3_limit(db, SQLITE_LIMIT_SQL_LENGTH, 8192)` plus reject before prepare. |
| Statements | **1** | Non-empty prepare tail → error. |
| Shape | **SELECT-only** | Authorizer + first-token check. No `ATTACH`. |
| Concurrent queries per IP | **5** in flight, **30** `tools/call` per minute | Gateway on `Mcp-Method` / `Mcp-Name`. |

2000 ms is enough for indexed Catalog lookups. It cuts Cartesian products and `LIKE '%x%'` scans. 200 rows matches agent context size; clients must add `LIMIT` and filters.

## Why not GitHub on the request path

The Snapshot on GitHub is canonical. Raw/git HTTP is a shared, unmetered-for-you origin with no query SLA. Each MCP call would pay TLS + full-file or range latency. `immutable=1` on a remote-backed FUSE path is unsafe (file view can change; SQLite random reads are slow).

R2 (or a VM disk filled from R2) is the read replica. Bytes must match the manifest content-hash.

## Out of scope

- Implementing the MCP server.
- D1 schema for Observed.
- REST entity routes.
- OAuth for the public Catalog.

## Sources

- [MCP Streamable HTTP 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [MCP transports 2025-06-18 (stdio vs HTTP)](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)
- [MCP tools 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP authorization (optional)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- [SEP-2567 sessionless MCP](https://modelcontextprotocol.io/seps/2567-sessionless-mcp.md)
- [SQLite sqlite3_open_v2 / URI mode and immutable](https://www.sqlite.org/c3ref/open.html)
- [SQLite URI filenames](https://www.sqlite.org/uri.html)
- [SQLite PRAGMA query_only](https://www.sqlite.org/pragma.html#pragma_query_only)
- [SQLite sqlite3_set_authorizer](https://www.sqlite.org/c3ref/set_authorizer.html)
- [SQLite sqlite3_limit](https://www.sqlite.org/c3ref/limit.html)
- [SQLite sqlite3_progress_handler](https://www.sqlite.org/c3ref/progress_handler.html)
- [SQLite sqlite3_interrupt](https://www.sqlite.org/c3ref/interrupt.html)
- [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/)
- [Cloudflare Durable Objects limits](https://developers.cloudflare.com/durable-objects/platform/limits/)
- [Cloudflare R2](https://developers.cloudflare.com/r2/get-started/)
- [Cloudflare Containers FAQ (ephemeral disk)](https://developers.cloudflare.com/containers/faq/)
- [Cloudflare Containers R2 FUSE](https://developers.cloudflare.com/containers/examples/r2-fuse-mount/)
