This page explains how a browser signs in to a sync server, and what the server checks on each request.

## The browser

1. The browser asks the server for `/v1/info`, which names the provider, the client id, the scopes and the loopback redirect URIs.
2. It fetches the provider's `/.well-known/openid-configuration`, and checks that the issuer matches the one the server named.
3. It starts listening on the first free redirect port.
4. It opens the provider's sign-in page in a new tab. The request uses the authorization code flow with PKCE (RFC 7636) and a random `state`.
5. The provider sends the tab back to `http://127.0.0.1:<port>/callback`. The browser checks `state` and trades the code and its PKCE verifier for tokens. This follows RFC 8252, the standard for native apps.
6. The access and refresh tokens are kept in the profile, encrypted with a per-profile key that the OS protects (see [[Using sync|Using-Sync#where-your-sign-in-is-kept]]). The browser refreshes the access token shortly before it expires, and again if the server refuses it. If the provider refuses the refresh token, Settings asks the user to sign in again.

Signing out forgets the account on that device, and asks the provider to revoke the refresh token if it offers a revocation endpoint.

The sync when the browser quits never refreshes tokens. The browser gives it at most 3 seconds, and a refresh abandoned halfway would lose the new refresh token and sign the device out. So when the access token is about to expire, that final sync doesn't run.

## The server

On each request, the server takes the bearer token and does the following:

1. If the token was checked in the last five minutes, the server reuses that answer. A token the provider refused is remembered for one minute.
2. If `OIDC_ALLOWED_CLIENT_IDS` isn't `*`, the token must be a JWT whose `client_id` and `azp` claims name nothing outside that list. Otherwise the request fails with `403`.
3. If the JWT has already expired, the request fails with `401` without asking the provider.
4. The server asks the provider's userinfo endpoint about the token. At most 32 of these calls run at once, the server doesn't follow redirects, and it refuses answers over 64 KiB.
5. The account is the pair (issuer, userinfo `sub`). It's created on its first request.

### Why userinfo, and not a local JWT check

Every OpenID Connect provider's userinfo answers the same way. It accepts opaque tokens and JWTs alike, it refuses revoked tokens, and its `sub` is the stable user id. A local JWT check can't promise any of that. An access token's own `sub` need not be the user: some providers put the granted scopes there, and the user's id appears only in the ID token and in userinfo. Signing keys and claim names also vary from one provider to another.

The claims in step 2 are read without checking the token's signature. That's safe because of step 4: a token edited to name a different client no longer matches its signature, so the provider's userinfo refuses it.

### Opaque access tokens

Userinfo doesn't say which app a token was issued to. With opaque tokens, the server can't tell your browser's token from one that another app got from the same provider for the same user. `OIDC_ALLOWED_CLIENT_IDS=*` accepts such tokens and gives up that protection. If your provider supports it, configure it to issue JWT access tokens (RFC 9068) instead.

### Revocation

A token revoked at the provider keeps working on the server for up to five minutes, because of the cache.
