The server reads its settings from environment variables, or from a `.env` file in its working directory. It checks all of them at startup: a value that couldn't work stops the server with a message naming the variable, before it listens. Lists are separated by spaces or commas.

| Variable | Default |
|---|---|
| [`DATABASE_URL`](#database_url) | `sqlite://vsesvit-sync.db?mode=rwc`; in the image, `sqlite:///data/vsesvit-sync.db?mode=rwc` |
| [`DATABASE_MAX_CONNECTIONS`](#database_max_connections) | `10` |
| [`RUN_MIGRATIONS`](#run_migrations) | `true` |
| [`BIND_ADDRESS`](#bind_address) | `0.0.0.0:8080` |
| [`PUBLIC_URL`](#public_url) | required |
| [`OIDC_ISSUER`](#oidc_issuer) | required |
| [`OIDC_CLIENT_ID`](#oidc_client_id) | required |
| [`OIDC_CLIENT_SECRET`](#oidc_client_secret) | none |
| [`OIDC_SCOPES`](#oidc_scopes) | `openid profile` |
| [`SESSION_IDLE_DAYS`](#session_idle_days) | `180` |
| [`MAX_BATCH`](#max_batch) | `500` |
| [`MAX_RECORD_BYTES`](#max_record_bytes) | `1048576` (1 MiB) |
| [`MAX_REQUEST_BYTES`](#max_request_bytes) | `33554432` (32 MiB) |
| [`MAX_ACCOUNT_BYTES`](#max_account_bytes) | `1073741824` (1 GiB) |
| [`MAX_ACCOUNT_RECORDS`](#max_account_records) | `1000000` |
| [`RUST_LOG`](#rust_log) | `info` |

## Storage

### `DATABASE_URL`

The database, as a URL. Its scheme picks the backend:

- `sqlite://path/to/file.db?mode=rwc` for SQLite. `mode=rwc` creates the file if it's missing.
- `postgres://user:password@host:5432/database` for Postgres.

For SQLite, the server turns on WAL mode.

For Postgres in another container, use its container or compose service name as the host, and the port Postgres listens on inside that container (usually 5432), not one published on the host. For example, `postgres://vsesvit:<password>@maindb:5432/vsesvit` for a container named `maindb` on the same Docker network. Percent-encode special characters in the password (`@` is `%40`). The database must exist, and the user needs the right to create tables in it; making the user the database's owner does that. `?sslmode=require` asks for TLS.

### `DATABASE_MAX_CONNECTIONS`

The most connections the server opens to the database, 1 to 1000. It opens them as requests need them and closes idle ones. On a Postgres shared with other services, or when the server's role has a connection limit (`ALTER ROLE … CONNECTION LIMIT`), keep this below that limit. Otherwise Postgres refuses connections with `too many connections for role`, and the server reports `pool timed out while waiting for an open connection`.

### `RUN_MIGRATIONS`

With `true`, the server applies the database migrations it has and the database lacks at startup, and logs each one. With `false`, it refuses to start while any are pending, and names them. Use `false` when you migrate separately, for example with a database user that has no rights to change the schema:

```bash
DATABASE_URL=... cargo run --manifest-path server/Cargo.toml -p migration -- up
```

## Network

### `BIND_ADDRESS`

The address and port to listen on. Put a reverse proxy with HTTPS in front of the server; see [[Sync server setup|Sync-Server-Setup#3-put-it-behind-https]].

## Sign-in

### `PUBLIC_URL`

Required. The address browsers reach this server at, such as `https://vsesvit-service.mrquantumoff.dev`: the same one people enter in Vsesvit's Sync settings. Your provider sends people back to `{PUBLIC_URL}/v1/auth/callback`, so that is the redirect URI to register. Use the public HTTPS address in front of your reverse proxy, not the container's own. A path is kept (`https://example.com/sync`), a trailing slash doesn't matter, and plain HTTP is accepted only for `localhost` or a loopback IP.

### `OIDC_ISSUER`

Required. The provider's issuer URL, exactly as its `/.well-known/openid-configuration` states it. There is no default: which provider signs people in is always your choice. [[Sync server setup|Sync-Server-Setup#find-your-issuer-url]] shows how to find it. It must use HTTPS. The one exception is plain HTTP on `localhost` or a loopback IP, for a provider you run on the same machine. The endpoints named in the discovery document must follow the same rule. The server fetches discovery on the first sign-in, not at startup, so a provider that is down doesn't stop the server from starting.

### `OIDC_CLIENT_ID`

The client this server signs people in as, registered with the provider. Browsers never see it.

### `OIDC_CLIENT_SECRET`

The client's secret, for a confidential client; it is sent to the provider's token endpoint in the request body (`client_secret_post`). Leave it unset for a public client. The server uses PKCE either way. It never appears in logs.

### `OIDC_SCOPES`

The scopes the server asks the provider for. They must include `openid`: the server learns who signed in from the provider's userinfo endpoint, which needs it. `profile` lets Settings show the person's name.

### `SESSION_IDLE_DAYS`

A browser's session ends after this many days without a request, 1 to 3650. A device that syncs at all keeps its session; one left unused for longer signs in again.

## Limits

### `MAX_BATCH`

The most records in one upload and in one download page. It must be between 1 and 10000.

### `MAX_RECORD_BYTES`

The largest record body the server takes. It can be at most half of `MAX_REQUEST_BYTES`. The browser leaves out a record that's larger, and logs it.

### `MAX_REQUEST_BYTES`

The largest upload request, JSON and base64 included. It's also roughly the most one download page holds, which keeps a page's memory use bounded. It must be at least 65536. If you run nginx in front, keep its `client_max_body_size` equal to this.

### `MAX_ACCOUNT_BYTES`

What one account may store, counting each record's body and id. An upload that would go over is refused with `507 Insufficient Storage`, and Settings shows the sync as failed. An upload that doesn't grow the account, such as an edit that shortens records, always goes through.

### `MAX_ACCOUNT_RECORDS`

How many records one account may store. It's enforced the same way as `MAX_ACCOUNT_BYTES`.

## Logging

### `RUST_LOG`

Log filter, in [`tracing-subscriber`'s syntax](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/filter/struct.EnvFilter.html). For example, `info,tower_http=debug` also logs every request. Logs never contain tokens.
