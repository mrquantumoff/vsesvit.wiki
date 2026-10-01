## What the server stores

The server keeps the last upload of each record, per account, and never reads or merges it. Merging happens in each browser. There are two tables:

- **`sessions`.** One row per signed-in browser: the SHA-256 of its session token, the account, and when it was created and last used.
- **`logins`.** Sign-ins under way, for ten minutes at most.
- **`accounts`.** One row per (issuer, subject). Each row holds a sequence counter, the bytes and records the account stores, and when it was created.
- **`records`.** Per account and record: the kind, the id and a SHA-256 of the id (the key), the body, its size, the write's sequence number and when it was written.

Every stored write takes the account's next sequence number, and a download lists records by that number. A browser keeps the last number it saw, and gets each later write exactly once.

## Upgrades

To upgrade, pull the new image and restart the container. To have that happen by itself after each release, see [Redeploying on release](#redeploying-on-release). With the default `RUN_MIGRATIONS=true`, the server applies new migrations at startup and logs each one. On Postgres, each migration runs in a transaction, and on SQLite too, so a crash can't leave one half applied.

To migrate separately, set `RUN_MIGRATIONS=false` and run the migration CLI first. The server then refuses to start until nothing is pending.

## Redeploying on release

The repository's workflow can tell your deployment when a release is out. After it publishes `ghcr.io/mrquantumoff/vsesvit-sync-server:X.Y.Z` for a `sync-server-vX.Y.Z` tag, it sends a POST to the repository secret `SYNC_SERVER_UPDATE_WEBHOOK_URL`. It skips prereleases such as `-rc.1` and pushes to main. The request body looks like this:

```json
{"image": "ghcr.io/mrquantumoff/vsesvit-sync-server:X.Y.Z", "version": "X.Y.Z"}
```

If the secret `SYNC_SERVER_UPDATE_WEBHOOK_TOKEN` is set, it's sent as `Authorization: Bearer <token>`. Point the URL at your deployment's redeploy hook:

- **Watchtower.** Run it with `WATCHTOWER_HTTP_API_UPDATE=true` and `WATCHTOWER_HTTP_API_TOKEN=<token>`. Use `https://<host>/v1/update` as the URL and the same token. Watchtower then pulls the tag the container runs (`latest`, say) and recreates it.
- **Portainer, Dokploy, Coolify and similar.** Use the stack's or service's redeploy webhook URL. Leave the token unset unless the hook wants one.

Set the secrets with:

```bash
gh secret set SYNC_SERVER_UPDATE_WEBHOOK_URL --repo mrquantumoff/vsesvit
gh secret set SYNC_SERVER_UPDATE_WEBHOOK_TOKEN --repo mrquantumoff/vsesvit
```

Hooks that redeploy a fixed tag need the container on `latest`. The release's own tag is only in the body.

## Backups

- **SQLite.** Back up the volume with the server stopped. With it running, use `sqlite3 /data/vsesvit-sync.db ".backup /backup/vsesvit-sync.db"`, which is safe in WAL mode.
- **Postgres.** Use `pg_dump`.

A lost server isn't a disaster, because every browser holds the full data. After restoring from an old backup or starting an empty server, sign out and back in on each device. Signing in starts a device's cursors over, so it uploads everything it holds and downloads everything the others uploaded. Without that, a device's cursors would still say the server has everything they uploaded before. What's lost for good is only what a device changed and hadn't uploaded yet.

## Quotas and limits

Each account may store up to [`MAX_ACCOUNT_BYTES`](Sync-Server-Configuration#max_account_bytes) and [`MAX_ACCOUNT_RECORDS`](Sync-Server-Configuration#max_account_records). A full account gets `507` on uploads that would grow it, and Settings shows the sync as failed. History is usually the largest part: it keeps up to 64 visits per page.

## Deleting an account's data

A user can do this from Settings, then Sync, then **Delete Data on Server…**, which also signs that device out. Any client with the user's session can also call `DELETE /v1/account`. That deletes all of the account's records and resets its usage to zero. The account row stays, and its sequence counter keeps counting, so every device's cursors stay valid and later uploads reach all of them. Devices keep their own copies, but upload only what changes from then on. To put everything back on the server, sign out and back in on a device.

## Logs

The server logs at `info`: startup, migrations, provider discovery, provider failures and database errors. Set `RUST_LOG=info,tower_http=debug` to also log each request. Neither logs tokens. Colors are used only when the output is a terminal.

## Health

`GET /healthz` answers `ok` without touching the database or the provider.

## Status codes the browser may see

| Code | Meaning |
|---|---|
| `401` | The session is missing, unknown, signed out, or ended after being idle. The browser asks the person to sign in again. |
| `408` | The request took longer than 60 seconds. |
| `413` | Too many records, or a record too large, in one upload. |
| `429` | The reverse proxy's rate limit. |
| `503` | Too many sign-ins are under way at once. |
| `507` | The account's quota is full. |
