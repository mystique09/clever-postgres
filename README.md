# clever-postgres

A pure-CleverLang PostgreSQL wire-protocol v3.0 client library (`tokio-postgres` equivalent) with **`0 unsafe`**, **`0 extern`**, and zero third-party I/O capabilities (`caps = []` on all dependencies).

## Features

- **Wire Protocol v3.0 (`src/wire.clvr`)**: Complete frontend message encoders (`SSLRequest`, `CancelRequest`, `StartupMessage`, `PasswordMessage`, `SASLInitialResponse`, `SASLResponse`, `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Sync`, `Flush`, `Close`, `Terminate`) and streaming backend frame decoder with full SQLSTATE `ErrorResponse` field extraction.
- **Authentication (`src/scram.clvr`)**:
  - **SCRAM-SHA-256** (RFC 5802 / RFC 7677) with PBKDF2-HMAC-SHA-256 and constant-time `ServerSignature` verification
  - **MD5** (`md5` + RFC 1321) fallback for legacy servers
  - **Cleartext** & **Trust** authentication
- **Transport (`src/transport.clvr`)**: Plain TCP over CleverLang's `Net` capability plus in-place **TLS 1.3** upgrade after PostgreSQL `SSLRequest` (`'S'` reply) powered by `tls13` (`caps = []`).
- **Connection URLs (`src/config.clvr`)**: Libpq-compatible `postgres://` and `postgresql://` parser with IPv6 (`[::1]`), percent-decoding, `sslmode=disable|prefer|require`, `application_name`, and timeouts.
- **Type System & Decoders (`src/types.clvr`)**: Built-in PostgreSQL OIDs, `PgValue` codecs (`Null`, `Bool`, `Int2`, `Int4`, `Int8`, `Float4`, `Float8`, `Text`, `Bytea` `\x...` hex, `Json`, `Jsonb`, `Uuid`, `Timestamp`, `Timestamptz`, `Raw`), and typed `PgRow` getters by column index and name.
- **Client API (`src/client.clvr`)**:
  - `pgConnect`, `pgConnectUrl`, `pgConnectAt`
  - `simpleQuery`, `batchExecute`
  - Single-round-trip pipelined extended queries: `query`, `queryOne`, `queryOpt`, `execute`
  - Named prepared statements: `prepare`, `queryPrepared`, `executePrepared`, `closeStatement`
  - Transactions & savepoints: `begin`, `beginIsolation`, `commit`, `rollback`, `savepoint`, `releaseSavepoint`, `rollbackToSavepoint`
  - Out-of-band query cancellation (`cancel`), `ping`, automatic post-error `ReadyForQuery` synchronization, and graceful `close`.
- **Connection Pool (`src/pool.clvr`)**: `PgPool` with `maxSize`, LIFO warm connection reuse, optional `testOnAcquire` health checks, automatic rollback of dirty transactions on `release`, and broken-socket eviction.
- **Specification Laws (`src/laws.clvr`)**: Property-based and RFC test vector laws (big-endian roundtrips, wire framing, RFC 4231 HMAC-SHA-256, RFC 1321 MD5, RFC 7677 SCRAM-SHA-256, URL parsing, `bytea` hex & integer/bool codecs, `PgRow` getters).

## Quickstart

> **Note:** In CleverLang string literals, `$` begins string interpolation, so write PostgreSQL placeholders as `\$1`, `\$2`, etc.

```clever
import clever_postgres.*

fun run(net: &mut Net, rng: &mut Rng): Result<Bool, PgError> {
  var client = pgConnectUrl(
    net,
    rng,
    "postgres://postgres:secret@127.0.0.1:5432/mydb?sslmode=disable"
  )?

  client.batchExecute(
    net,
    "CREATE TABLE IF NOT EXISTS users (id INT PRIMARY KEY, name TEXT NOT NULL)"
  )?

  var params = Buf<PgValue>()
  params.push(PgValue.Int4(1i32))
  params.push(PgValue.Text("Ada"))
  client.execute(net, "INSERT INTO users (id, name) VALUES (\$1, \$2)", params)?

  var q = Buf<PgValue>()
  q.push(PgValue.Int4(1i32))
  val row = client.queryOne(net, "SELECT id, name FROM users WHERE id = \$1", q)?
  val name = row.getStrByName("name")

  client.close(net)
  Ok(true)
}
```

### Connection Pooling

```clever
var pool = pgPoolFromUrl("postgres://postgres:secret@127.0.0.1:5432/mydb?sslmode=disable", 16u64)?
var conn = pool.acquire(net, rng)?
val ok = conn.ping(net)?
pool.release(net, conn)
pool.closeAll(net)
```

## Layout

| File | Responsibility |
| --- | --- |
| `src/config.clvr` | `PgConfig`, `SslMode`, libpq `parseUrl` |
| `src/wire.clvr` | PostgreSQL v3.0 encoders & streaming frame decoder |
| `src/scram.clvr` | HMAC-SHA-256, PBKDF2-HMAC-SHA-256, SCRAM-SHA-256, MD5 |
| `src/types.clvr` | OIDs, `PgValue`, `PgCell`, bytea hex, typed `PgRow` getters |
| `src/transport.clvr` | `PgStream` (plain TCP + `SSLRequest` TLS 1.3 upgrade) |
| `src/client.clvr` | `PgClient`, `PgError`, `PgStatement`, transactions, savepoints |
| `src/pool.clvr` | `PgPool` connection pool |
| `src/laws.clvr` | Property-based & RFC vector laws |
| `examples/integration_test.clvr` | End-to-end integration test suite against live PostgreSQL |

## Checking & Testing

```bash
# Type-check and effect-check the library
clever check src/pool.clvr
clever check examples/integration_test.clvr

# Run property-based & protocol laws
clever test src/laws.clvr --n 200

# Verify the 4096-iteration RFC 7677 SCRAM-SHA-256 vector in compiled C
clever run src/laws.clvr verifyRfc7677ScramVector --target c

# Build native executable (Linux/macOS with CleverLang's POSIX Net runtime)
clever c examples/integration_test.clvr --exe --via-c -o pg_itest
```

> **Windows note:** Set `CLEVER_CACHE` (e.g. `$env:CLEVER_CACHE = "$env:USERPROFILE\.clever"`) when invoking `clever` on Windows. CleverLang 0.4.3's bundled `runtime/clever_io.c` targets POSIX sockets (Linux/macOS); `clever check`, `clever test`, and `clever c --caps=host` run natively on Windows, and the live integration suite (`examples/integration_test.clvr`) has been verified end-to-end against PostgreSQL 18.6 (`scram-sha-256`) using a Winsock2 host harness.
