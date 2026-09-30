Vsesvit is a web browser for Windows 11 and Linux, written in Rust. This wiki covers running your own sync server.

## Sync

Vsesvit syncs bookmarks, history, open tabs, extensions, settings, search engines and site permissions between your devices through a sync server. Out of the box it uses `https://vsesvit-service.mrquantumoff.dev` and signs you in with Quadrant ID. You can run your own server instead, with any OpenID Connect provider for sign-in.

- [[Sync server setup|Sync-Server-Setup]]: run the server with Docker, put it behind HTTPS, register it with your sign-in provider, and point Vsesvit at it.
- [[Sync server configuration|Sync-Server-Configuration]]: every environment variable.
- [[How sync sign-in works|Sync-Sign-In]]: what the browser and the server check, and why.
- [[Operating a sync server|Sync-Server-Operations]]: upgrades, migrations, backups, quotas and logs.

The server's source is in [`server/`](https://github.com/mrquantumoff/vsesvit/tree/main/server). The browser's side is [`crates/vsesvit-sync`](https://github.com/mrquantumoff/vsesvit/tree/main/crates/vsesvit-sync).
