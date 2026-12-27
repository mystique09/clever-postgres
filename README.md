# clever-postgres (`v0.2.0`)

> [!WARNING]
> **Experimental — Not Production-Ready.** This library targets CleverLang `0.4` (beta) and implements a custom pure-CleverLang PostgreSQL v3 wire client, SCRAM-SHA-256 auth, and TLS 1.3 upgrade stack that have not undergone a formal security audit. CleverLang's native `Net` runtime is currently POSIX-only (Linux/macOS), and APIs may change before `1.0`. Use for experimentation, learning, and prototyping rather than production workloads.

A pure-CleverLang PostgreSQL wire-protocol v3.0 client library (`tokio-postgres` / `sqlx` ergonomics) with **`0 unsafe`**, **`0 extern`**, and zero third-party I/O capabilities (`caps = []` on all dependencies).

## Features

- **Fluent Query & Prepared Statement Builders (`src/query.clvr`)**:
  - Zero-boilerplate `pgQuery(sql).bindI32(...).bindStr(...).bindOptStr(...).bindStrArray(...).fetchOne(client, net)`
  - Full chainable binders: `bind`, `bindNull`, `bindBool`, `bindI16`, `bindI32`, `bindI64`, `bindF32`, `bindF64`, `bindStr`, `bindOptStr`, `bindOptI32`, `bindOptI64`, `bindOptBool`, `bindOptF64`, `bindOptBytes`, `bindBytes`, `bindJson`, `bindJsonb`, `bindUuid`, `bindTimestamp`, `bindTimestamptz`, `bindStrArray`, `bindI64Array`, `bindI32Array`
  - Terminal runners: `.fetchAll(client, net)`, `.fetchOne(client, net)`, `.fetchOpt(client, net)`, `.execute(client, net)`
  - Fluent prepared statement runner via `PgBoundStatement`: `stmt.bind().bindI32(1i32).fetchOne(client, net)`
- **Ergonomic Client & Pool Builders (`src/config.clvr`, `src/pool.clvr`)**:
  - `pgConfig().host(...).port(...).user(...).password(...).database(...).sslMode(...).applicationName(...).connect(net, rng)` and `.buildPool(maxSize)`
  - `pgPoolBuilder(url).maxSize(16u64).testOnAcquire(true).build()` and scoped `pool.withConn(net, rng, { conn, n -> ... })` with automatic release & dirty-transaction rollback
  - Libpq-compatible `postgres://` and `postgresql://` URL parser with IPv6 (`[::1]`), percent-decoding, and `sslmode=disable|prefer|require`
- **PostgreSQL 1D Array Codecs & Type System (`src/types.clvr`)**:
  - Built-in scalar & 1D array OIDs (`OID_BOOL_ARR`, `OID_INT2_ARR`, `OID_INT4_ARR`, `OID_TEXT_ARR`, `OID_INT8_ARR`, `OID_FLOAT4_ARR`, `OID_FLOAT8_ARR`, `OID_UUID_ARR`)
  - Pure PostgreSQL `{...}` array text encoders/decoders (`encodePgTextArray`, `encodePgOptTextArray`, `decodePgTextArray`, `encodePgI64Array`, `decodePgI64Array`, `encodePgI32Array`, `decodePgI32Array`) with full quoting/escaping (`"`, `\`, commas, braces, whitespace, `NULL`)
  - Typed `PgRow` getters by index & name including `getStrArray`, `getStrOptArray`, `getI64Array`, `getI32Array` and `*ByName` variants
- **`suspend` Async Client (`src/async_client.clvr`)**:
  - Non-blocking `suspend` helpers over CleverLang's M:N reactor (`Net.connectAsync`, `Net.recvAsync`, `Net.sendAllAsync`): `pgStreamOpenAsync`, `PgStream.writeAllAsync`, `PgStream.readMsgAsync`, `pgConnectAsync`, `pgConnectUrlAsync`, `PgClientBuilder.connectAsync`, `PgClient.queryAsync` / `queryOneAsync` / `queryOptAsync` / `executeAsync` / `pingAsync` / `closeAsync`, and `PgQuery.fetchAllAsync` / `fetchOneAsync` / `fetchOptAsync` / `executeAsync`
- **Wire Protocol v3.0, Auth & TLS 1.3 (`src/wire.clvr`, `src/scram.clvr`, `src/transport.clvr`)**:
  - Complete frontend encoders & streaming backend decoder with full SQLSTATE `ErrorResponse` extraction
  - **SCRAM-SHA-256** (RFC 5802 / RFC 7677) with constant-time `ServerSignature` verification, **MD5** (RFC 1321), Cleartext, and Trust auth
  - Plain TCP plus in-place **TLS 1.3** upgrade after PostgreSQL `SSLRequest` powered by `tls13` (`caps = []`)
  - Transactions, savepoints, out-of-band `cancel`, `ping`, and automatic post-error `ReadyForQuery` recovery
- **Specification Laws (`src/laws.clvr`)**: 42 custom property-based & RFC test vector laws (`184` total with prelude/std: `172` ok, `0` failed) covering wire framing, RFC 4231 HMAC-SHA-256, RFC 1321 MD5, RFC 7677 SCRAM-SHA-256, URL parsing, `bytea` & scalar codecs, 1D array roundtrips (quotes, backslashes, commas, spaces, empty arrays, NULLs), `PgQuery` / `PgBoundStatement`, and `PgClientBuilder` / `PgPoolBuilder`.

## Quickstart (v0.2 Fluent API)

> **Note:** In CleverLang string literals, `$` begins string interpolation, so write PostgreSQL placeholders as `\$1`, `\$2`, etc.

```clever
import clever_postgres.*

fun run(net: &mut Net, rng: &mut Rng): Result<Bool, PgError> {
  // 1. Connect fluently with pgConfig() (or pgConnectUrl)
  var client = pgConfig()
    .host("127.0.0.1")
    .port(5432u64)
    .user("postgres")
    .password("secret")
    .database("mydb")
    .sslMode(SslMode.Disable)
    .applicationName("my_service")
    .connect(net, rng)?

  client.batchExecute(
    net,
    "CREATE TABLE IF NOT EXISTS users (id INT PRIMARY KEY, name TEXT NOT NULL, tags TEXT[] NOT NULL, bio TEXT)"
  )?

  // 2. Chainable PgQuery binders (no manual Buf<PgValue>!)
  var tags = Buf<String>()
  tags.push("admin")
  tags.push("a,b")
  val bio: String? = null

  pgQuery("INSERT INTO users (id, name, tags, bio) VALUES (\$1, \$2, \$3, \$4)")
    .bindI32(1i32)
    .bindStr("Ada")
    .bindStrArray(tags)
    .bindOptStr(bio)
    .execute(client, net)?

  val row = pgQuery("SELECT id, name, tags FROM users WHERE id = \$1")
    .bindI32(1i32)
    .fetchOne(client, net)?
  val name = row.getStrByName("name")
  val gotTags = row.getStrArrayByName("tags")

  // 3. Fluent prepared statements
  val stmt = client.prepare(net, "SELECT name FROM users WHERE id = \$1")?
  val hit = stmt.bind().bindI32(1i32).fetchOpt(client, net)?
  client.closeStatement(net, stmt)?

  client.close(net)
  Ok(true)
}
```

### Connection Pooling (`PgPoolBuilder` + `withConn`)

```clever
var pool = pgPoolBuilder("postgres://postgres:secret@127.0.0.1:5432/mydb?sslmode=disable")
  .maxSize(16u64)
  .testOnAcquire(true)
  .build()?

val countRes: Result<I64, PgError> = pool.withConn(net, rng, { conn, n ->
  val r = pgQuery("SELECT COUNT(*) FROM users").fetchOne(conn, n)
  when (r) {
    is Ok -> {
      val c = r.value.getI64(0u64)
      when (c) {
        is Ok -> Ok(c.value)
        is Err -> Err(pgErr(PgErrorKind.Codec, c.error.share()))
      }
    }
    is Err -> Err(r.error.share())
  }
})
val totalUsers = countRes?

pool.closeAll(net)
```

### Async Coroutines (`suspend`)

```clever
suspend fun fetchUserAsync(net: &mut Net, rng: &mut Rng, url: &String, id: I32): Result<PgRow, PgError> {
  var client = pgConnectUrlAsync(net, rng, url)?
  val row = pgQuery("SELECT id, name FROM users WHERE id = \$1")
    .bindI32(id)
    .fetchOneAsync(client, net)?
  client.closeAsync(net)
  Ok(row)
}
```

## Layout

| File | Responsibility |
| --- | --- |
| `src/clever_postgres.clvr` | Root package header & module overview |
| `src/config.clvr` | `PgConfig`, `PgClientBuilder`, `pgConfig()`, `SslMode`, libpq `parseUrl` |
| `src/wire.clvr` | PostgreSQL v3.0 encoders & streaming frame decoder |
| `src/scram.clvr` | HMAC-SHA-256, PBKDF2-HMAC-SHA-256, SCRAM-SHA-256, MD5 |
| `src/types.clvr` | Scalar & 1D array OIDs, `PgValue`, 1D array codecs, bytea hex, typed `PgRow` getters |
| `src/transport.clvr` | `PgStream` (plain TCP + `SSLRequest` TLS 1.3 upgrade) |
| `src/client.clvr` | `PgClient`, `PgError`, `PgStatement`, transactions, savepoints |
| `src/query.clvr` | Fluent `PgQuery` & `PgBoundStatement` builders |
| `src/pool.clvr` | `PgPool`, `PgPoolBuilder`, `pgPoolBuilder()`, `PgPool.withConn` |
| `src/async_client.clvr` | `suspend` async stream, client, and `PgQuery` helpers over `Net.*Async` |
| `src/laws.clvr` | Property-based & RFC vector laws |
| `examples/integration_test.clvr` | End-to-end integration test suite against live PostgreSQL |

## Checking & Testing

```bash
# Lock store dependencies
clever lock --accept

# Type-check and effect-check the library
clever check src/async_client.clvr
clever check examples/integration_test.clvr

# Run property-based & protocol laws
clever test src/laws.clvr --n 100

# Verify the 4096-iteration RFC 7677 SCRAM-SHA-256 vector in compiled C
clever run src/laws.clvr verifyRfc7677ScramVector --target c

# Build native executable (Linux/macOS with CleverLang's POSIX Net runtime)
clever c examples/integration_test.clvr --exe --via-c -o pg_itest
```

> **Windows note:** Set `CLEVER_CACHE` (e.g. `$env:CLEVER_CACHE = "$HOME\.clever"`) when invoking `clever` on Windows. CleverLang 0.4.3's bundled `runtime/clever_io.c` targets POSIX sockets (Linux/macOS); `clever check`, `clever test`, and `clever c --caps=host` run natively on Windows, and the live integration suite (`examples/integration_test.clvr`) has been verified end-to-end against PostgreSQL 18.6 (`scram-sha-256`) using a Winsock2 host harness.

## License

Licensed under the [MIT License](LICENSE).
