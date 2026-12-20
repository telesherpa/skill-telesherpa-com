# Hosting option A — hosted on Telesherpa

The app runs as a static site at `https://userapps.telesherpa.com/<slug>/`. Telesherpa provides
the HTTPS certificate, the domain and the same-origin paths `/api/` and `/oauth/` — the app only
has to call `/api/...` and `/oauth/...` on its own origin, exactly like the two templates in this
bundle do. There is nothing to configure in the app for that.

**What a hosted user app can be:** static files only — HTML, CSS, JavaScript, images. No PHP, no
Node, no Python, no database, no server-side code. If the app needs a server-side part, say so in
the request and Telesherpa will answer whether that fits there or needs another route.

## Steps

1. **Pick a slug** — lowercase letters, digits, hyphens (`my-app`) → the app lives at
   `https://userapps.telesherpa.com/my-app/`, `index.html` is served for the directory.
2. **Send one service request** (`ontouser_service_request` via MCP, or the service request form
   on the platform) that contains:
   - the app name,
   - the `client_id` you want (lowercase letters, digits, hyphens),
   - the **exact** `redirect_uri` your app uses — usually
     `https://userapps.telesherpa.com/<slug>/`, or `.../<slug>/index.html` if the app redirects
     to that; it has to be character-identical to the `redirect_uri` in the app,
   - the slug you want,
   - the request to host the app there,
   - the files themselves (attached to the request) or a line on how to get them.
3. **Telesherpa sets up** the client entry (`client_id` + `redirect_uri`) and publishes the files
   under the slug.
4. **Check the result** on the live URL: the app shows its sign-in; signing in comes back to
   `<slug>/` with the code handled invisibly by the app; your name and your scopes appear.

## Things to know

- **`redirect_uri` is compared character for character.** Changing the slug, the path or the
  `index.html` suffix later means a new registration request.
- **The proxy is built in.** `/api/<path>` on `userapps.telesherpa.com` reaches
  `https://app.telesherpa.com/de/<path>`; `/oauth/<path>` reaches
  `https://app.telesherpa.com/de/ontouser/oauth/<path>`. The browser therefore only ever talks to
  the app's own origin — no CORS involved. The two paths live at the host root, so the app calls
  them root-absolute (`/api/...`, `/oauth/...`) regardless of its slug.
- **Every file is public.** Anyone can read the app like any website. Nothing secret belongs in
  it (see the mandatory list in `security-and-go-live.md`).
- **Updates** go the same way as the first upload: send the changed files with a service request.
  Only if the `redirect_uri` changes does the registration have to change with it.
- **No directory listing** (the server answers a bare directory path with `index.html`), and the
  app has to work under a path prefix (`/my-app/`): use relative paths for your own assets, and
  root-absolute paths `/api/...` and `/oauth/...` for the platform.
