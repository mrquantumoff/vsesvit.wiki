This page explains how a browser signs in to a sync server. In short: Vsesvit signs in to the **sync server**, and the server signs the person in with its provider. The browser never learns who the provider is, and holds no client id, secret or provider token. Any copy of Vsesvit works with any server.

## The flow

The sync server is an OAuth 2.0 authorization server for the browser (the authorization code flow with PKCE for native apps, RFC 7636 and RFC 8252), and an OpenID Connect client of its provider.

1. The browser asks the server for `/v1/info` and checks it speaks the same protocol.
2. It starts listening on a free loopback port, and opens the server's `/v1/auth/authorize` in a new tab with that port as the `redirect_uri`, a random `state`, and a PKCE challenge.
3. The server records the sign-in and sends the tab on to the provider, as its client: its own client id, its PKCE challenge, and `{PUBLIC_URL}/v1/auth/callback` as the redirect.
4. The person signs in at the provider, which sends the tab back to the server's callback.
5. The server trades the provider's code for an access token (with its client secret, if it has one), and asks the provider's userinfo endpoint who it belongs to. The account is that `sub` at that provider.
6. The server sends the tab to the browser's loopback address with a one-time code and the browser's `state`. The tab says the browser is finishing the sign-in.
7. The browser trades the code, with its PKCE verifier, at `/v1/auth/token` for a session: a random token the server stores only as a hash.

A one-time code works once, within two minutes, and only with the verifier of the browser that started the sign-in. A sign-in left at the provider expires after ten minutes.

## Why it is built this way

- **Server-agnostic browsers.** The browser needs nothing but the server's address. Whoever runs the server chooses the provider, and can change it without touching any browser.
- **Secrets stay on the server.** The server can be a confidential client with a secret; a browser can't keep one.
- **One redirect URI.** The provider only needs the server's HTTPS callback registered. The browser's loopback port can be anything, because the server, not the provider, sends the tab there.
- **No sign-in phishing.** If someone sends you a link to a sign-in they started, the code still goes to your own computer's loopback address, where nothing of theirs is listening.
- **Why userinfo.** Every OpenID Connect provider's userinfo answers the same way, and its `sub` is the stable user id. An access token's own `sub` need not be the user: some providers put the granted scopes there.

## Sessions

Every request for records carries the session. The provider sees one request per sign-in and none for syncing.

- **Sign out.** Signing out of sync in Settings ends that device's session on the server (`DELETE /v1/auth/session`). Other devices stay signed in.
- **Idle sessions.** A session unused for [`SESSION_IDLE_DAYS`](Sync-Server-Configuration#session_idle_days) ends, and that device signs in again.
- **On the device.** The session is kept in the profile, encrypted with a per-profile key the OS protects (see [[Using sync|Using-Sync#where-your-sign-in-is-kept]]).
- **At the provider.** Disabling someone at the provider doesn't end their sync sessions. To do that, delete their rows from the server's `sessions` table.
