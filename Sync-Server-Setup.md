This page takes you from nothing to a sync server your browsers use. You need a Linux host with Docker, a domain name, and an OpenID Connect provider where you can register an app. The server has no default provider: you choose one and set it with `OIDC_ISSUER`.

## 1. Register Vsesvit with your provider

The server doesn't sign anyone in. It tells the browser which provider and client to use, and the browser signs in there. So first register a client with the provider:

- **Client type.** Public, with no client secret.
- **Grant.** Authorization code with PKCE (S256), plus refresh tokens.
- **Scopes.** `openid profile`. `openid` is required, because the server identifies users through the provider's userinfo endpoint.
- **Redirect URIs.** `http://127.0.0.1:47801/callback`, then the same with ports 47802, 47803, 47804 and 47805. The browser listens on the first of these ports that is free. If you register other URIs, set [`OIDC_REDIRECT_URIS`](Sync-Server-Configuration#oidc_redirect_uris) to match.
- **Access tokens.** They should be JWTs that name the client in `client_id` or `azp`. Many providers can be set to issue them. If yours only issues opaque access tokens, read [[How sync sign-in works|Sync-Sign-In]] before setting `OIDC_ALLOWED_CLIENT_IDS=*`.

Keep the client id the provider gives you: it goes in `OIDC_CLIENT_ID`. Some providers match redirect URIs exactly, port included, which is why the ports are fixed.

### Find your issuer URL

The issuer is the base URL your provider serves `/.well-known/openid-configuration` under. That document's `issuer` field must equal it exactly; a trailing slash doesn't matter. Check it before you start the server:

```bash
curl https://<issuer>/.well-known/openid-configuration
```

The answer must include `issuer`, `authorization_endpoint`, `token_endpoint` and `userinfo_endpoint`. Common providers' issuers look like this:

| Provider | Issuer |
|---|---|
| Keycloak | `https://<host>/realms/<realm>` |
| Authentik | `https://<host>/application/o/<application slug>/` |
| Zitadel | `https://<instance domain>` |
| Auth0 | `https://<tenant>.<region>.auth0.com/` |
| Microsoft Entra ID | `https://login.microsoftonline.com/<tenant id>/v2.0` |

Your provider's documentation or admin console names its issuer too, often as "OpenID configuration" or "discovery URL" (the issuer followed by `/.well-known/openid-configuration`).

Then look at one of the provider's access tokens. A JWT is three base64url parts joined by dots, and the middle one decodes to its claims. If it has `client_id` or `azp` set to your client id, the default `OIDC_ALLOWED_CLIENT_IDS` works. If the access tokens are opaque, see [[How sync sign-in works|Sync-Sign-In#opaque-access-tokens]].

## 2. Run the server

The image is `ghcr.io/mrquantumoff/vsesvit-sync-server`. Tags are `latest` for main and a version such as `0.2.0` for each release. It's a small Alpine image with a statically linked server. It listens on port 8080 and runs as an unprivileged user.

### With SQLite

SQLite is the simplest option and is enough for a household or a small group. The database lives in the `/data` volume:

```bash
docker run -d --name vsesvit-sync --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -v vsesvit-sync:/data \
  -e OIDC_ISSUER=<your issuer URL> \
  -e OIDC_CLIENT_ID=<your client id> \
  ghcr.io/mrquantumoff/vsesvit-sync-server:0.2.0
```

### With Postgres

For many users, use Postgres. [`server/compose.yaml`](https://github.com/mrquantumoff/vsesvit/blob/main/server/compose.yaml) runs both containers. Put the settings in a `.env` file next to it:

```bash
OIDC_ISSUER=<your issuer URL>
OIDC_CLIENT_ID=<your client id>
POSTGRES_PASSWORD=<output of: openssl rand -hex 24>
```

Then start it:

```bash
docker compose -f server/compose.yaml up -d
```

Keep that password. Postgres sets it when the database is created and ignores later changes to the variable.

### Check it

```bash
curl http://127.0.0.1:8080/v1/info
```

It answers with the provider, the client id and the limits. `docker logs vsesvit-sync` shows the migrations it applied and the address it listens on. If a setting is missing or wrong, such as `OIDC_ISSUER`, the server exits at startup with a message naming the variable. The first request that needs the provider fetches its discovery document, and the log says `discovered the sign-in provider`. If the issuer is wrong, that request fails with `502` and the log says why.

## 3. Put it behind HTTPS

Vsesvit only talks plain HTTP to a server on `localhost`. Anywhere else it needs HTTPS. Both commands above publish the server on `127.0.0.1` only, so a reverse proxy on the same host is the only way in.

[`server/nginx.conf`](https://github.com/mrquantumoff/vsesvit/blob/main/server/nginx.conf) is a ready configuration:

- **TLS.** Certificates from certbot, and HTTP redirected to HTTPS.
- **Request size.** A 32 MB body limit that matches [`MAX_REQUEST_BYTES`](Sync-Server-Configuration#max_request_bytes).
- **Rate limit.** Ten requests a second per address, with a burst of 40.

To use it:

1. Copy it to `/etc/nginx/sites-available/`.
2. Replace `vsesvit-service.mrquantumoff.dev` with your domain.
3. Run `certbot certonly --nginx -d <your domain>`.
4. Link the file from `sites-enabled` and reload nginx.

The rate limit matters. Each token the server hasn't seen in the last five minutes costs one call to your provider, so floods of made-up tokens should stop at the proxy.

### Behind Cloudflare

If the domain is proxied through Cloudflare, change the setup as follows:

- **TLS.** Set SSL/TLS mode to **Full (strict)**. Serve a Cloudflare Origin CA certificate from nginx instead of a certbot one.
- **Authenticated Origin Pulls.** Turn them on. In nginx, require Cloudflare's client certificate with `ssl_client_certificate` pointing at [Cloudflare's origin-pull CA](https://developers.cloudflare.com/ssl/static/authenticated_origin_pull_ca.pem), plus `ssl_verify_client on`. Then only Cloudflare can reach the server.
- **Real client IP.** Set `real_ip_header CF-Connecting-IP`, with one `set_real_ip_from` line for each of [Cloudflare's IP ranges](https://www.cloudflare.com/ips/). Otherwise the rate limit counts Cloudflare's edge servers instead of your users.
- **No caching.** Add `add_header Cache-Control "no-store" always`, so Cloudflare never caches one account's data.
- **Other names.** A `default_server` block with `ssl_reject_handshake on` refuses TLS for any other name or the bare IP.
- **DNS.** Keep the DNS record proxied (the orange cloud).

## 4. Point Vsesvit at it

On each device:

1. Open Settings. Sync is the first page.
2. Enter your server's address, such as `https://sync.example.com`, in **Sync server**. You can only change it while signed out.
3. Click **Sign In**. Your provider's page opens in a new tab.
4. After you sign in, the tab says you can close it, and Settings shows who is signed in.

The first sync starts right away. After that, Vsesvit syncs every minute while it runs, and whenever you click **Sync Now**. Sign in with the same account on every device.
