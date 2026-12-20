# Hosting option B — your own server

Same static app files as option A — HTML, CSS, JavaScript — served from your own domain, e.g.
`https://apps.example.com/graph/`. One thing has to be added on your side, because the platform
sends **no CORS headers** and the browser may therefore only talk to your own origin:

| Your server receives | and forwards to |
|---|---|
| `/api/<path>` | `https://app.telesherpa.com/de/<path>` |
| `/oauth/<path>` | `https://app.telesherpa.com/de/ontouser/oauth/<path>` |

Both over HTTPS with `Host: app.telesherpa.com` (SNI on). That is the whole proxy.

## nginx

```nginx
server {
    listen 443 ssl http2;
    server_name apps.example.com;

    ssl_certificate     /etc/letsencrypt/live/apps.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/apps.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/apps;        # your static files; the app at /graph/index.html
    index index.html;
    autoindex off;

    location /api/ {
        proxy_pass https://app.telesherpa.com/de/;
        proxy_set_header Host app.telesherpa.com;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_ssl_server_name on;
        proxy_read_timeout 60s;
    }
    location /oauth/ {
        proxy_pass https://app.telesherpa.com/de/ontouser/oauth/;
        proxy_set_header Host app.telesherpa.com;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_ssl_server_name on;
        proxy_read_timeout 60s;
    }
}
```

With nginx the trailing slash on `proxy_pass` is what strips the matched prefix: `/api/x` becomes
`/de/x`, `/oauth/token` becomes `/de/ontouser/oauth/token`. Any other reverse proxy (Caddy, Apache,
Traefik, a tiny Node/Python server) needs the same two rules: replace the prefix, set
`Host: app.telesherpa.com`, keep HTTPS and SNI.

## Steps

1. **Serve the files** from your web root — the app may live in a sub-path (`/graph/`) or at the
   domain root. Both templates call `/api/...` and `/oauth/...` root-absolute, so nothing else has
   to be adjusted.
2. **Add HTTPS** — a valid certificate is required; the redirect URI is `https://`. Renewal is
   your job (certbot / acme.sh timer) — an expired certificate breaks the sign-in.
3. **Register the client via service request** (`ontouser_service_request` via MCP, or the service
   request form): app name, `client_id`, the **exact** `redirect_uri` = your URL. It is compared
   character for character: `https://apps.example.com/graph/` and
   `https://apps.example.com/graph/index.html` are two different redirect URIs. Set `REDIRECT` in
   the app to exactly the value you had registered.
4. **Test** the live URL: sign in → consent on `app.telesherpa.com` → back on your domain → your
   name and your scopes. Details in `security-and-go-live.md`.

## Things to know

- **Without the proxy there is no sign-in and no data.** A browser call to
  `https://app.telesherpa.com/...` from your page is blocked by the browser (no CORS headers on
  the platform side) — the console shows a CORS error and the app cannot proceed. Shared hosting
  that does not allow proxy rules is therefore not a suitable place for the app.
- **Check the proxy from the outside** before blaming the app:
  `curl -s -o /dev/null -w '%{http_code}\n' https://apps.example.com/api/ontouser/scope?format=json`
  should answer `403` with the JSON body `{"result":"Error","error":"Not authorized"}` (the API's
  "no token" answer — it does not use `401`) — an HTML page or 404 means the proxy is wrong.
- **Do not cache the proxy paths** in your web server or a CDN — responses depend on the
  `Authorization` header. Static files can be cached as you like.
- **Hardening is yours:** standard security headers (`X-Content-Type-Options: nosniff`,
  `Referrer-Policy`, `X-Frame-Options`), gzip for static files, optionally a Content Security
  Policy. Keep `.md`, `.map`, `.env`, `.log` files and dotfiles out of the web root.
- **The app is public** — nothing secret in it, same as option A.
- The visitor's browser only ever talks to your domain. Your server talks to Telesherpa; it never
  has to store the visitor's token.
