---
name: userapps
description: Use when a Telesherpa customer wants their own web UI (a user app) — a static single-file app that signs in with Telesherpa accounts, reads the customer's scopes and objects, and runs either on userapps.telesherpa.com/<slug>/ or on the customer's own server. Keywords — Telesherpa user app, web UI, HTML, OAuth 2 PKCE, JSON API, MCP, Graph Explorer, ontology platform.
version: 1.0.0
author: Telesherpa
license: MIT
platforms: [linux, macos, windows]
---

# User apps — your own UI on Telesherpa

**Location in the repo:** `userapps/`, next to `telesherpa-ontology-platform/`. Load the platform
skill first (`telesherpa-ontology-platform/SKILL.md`): accounts, scopes, rights and credits come
from there; this bundle only adds what a browser app needs.

**Language:** this file is English because agents read it. Answer the customer in their language.
Keep endpoint paths, JSON keys and error strings verbatim.

**A user app is a web app that signs its visitors in with their own Telesherpa account** and then
works with their scopes, objects and links through the same JSON API the web platform uses. The
platform keeps the data, the rights and the billing; the app is the UI in front of it — your own
brand, your own layout, a view the platform does not have.

**The reference is the Graph Explorer:** <https://userapps.telesherpa.com/graph-explorer/> — one
HTML file, no build step, no server code: sign-in, scope choice, object list, neighbourhood graph
on a canvas, detail panel on hover and click, refresh without re-login. Its source is
`templates/graph-explorer.html` in this bundle.

## Decide first: user app or platform feature?

The platform already renders lists, detail pages, forms, actions, reports and start cards from
configuration. Check those first — a view, a form or a report is live in minutes and needs no
deployment. A user app is the right answer when

- the customer wants their **own look** or their own domain in front of the data, or
- the interface is **not a list or a form**: a graph, a map, a board, a timeline, a canvas, or
- the workflow needs **interaction the platform views do not offer**, or
- the app has to sit **inside the customer's own website**.

A user app should stay thin: it reads and writes through the platform API and leaves identity,
permissions, credit accounting and history to the platform. Do not rebuild rights or billing in
the app.

## The five rules that make a user app work

1. **Static files only.** HTML, CSS, JavaScript, images. No build step required at the hosting
   side, no server-side code. One file is enough; the Graph Explorer is one file.
2. **Sign-in is OAuth 2 authorisation code + PKCE (S256), run in the browser** against
   `https://app.telesherpa.com/de/ontouser/oauth/authorize`. The app never sees a password, and
   there is no client secret. The access token lives in a JavaScript variable (memory); the
   `sessionStorage` keeps the PKCE verifier and state for the redirect only.
3. **No CORS — same-origin proxy instead.** The platform sends no CORS headers, so a browser page
   cannot call `app.telesherpa.com` directly. An app calls `/api/...` and `/oauth/...` on **its own
   origin**, and that origin forwards both paths to the platform. Hosting on Telesherpa has these
   two paths built in; on your own server you add them (`references/hosting-own-server.md`).
4. **Data moves with the user's rights.** Only scopes where `can_read` is true are shown. Every
   list, graph and detail the platform returns is already filtered to the signed-in account, and
   it fails closed: an empty list or a 403 is an answer to display, never something to work around.
5. **No secrets in the app.** No client secret, no API key, no service token, no service account.
   The app is a public website; the token it uses is the visitor's own.

### What it costs

Nothing extra. A user app produces the same reads and writes a user produces in the web
platform, and the platform bills them the same way — there is no separate app price and no
hosting fee for option A below. Pricing lives in the platform guide and in `onto_credit_pricing`;
it is not repeated here.

## The two hosting options

Both need the client registered with Telesherpa: a `client_id` and the **exact** `redirect_uri` are
compared character for character, so they have to be entered before the first sign-in works.
The registration request is a **service request** (`ontouser_service_request` via MCP, or the
service request form on the platform): app name, `client_id` you want, exact `redirect_uri`.

| | A — hosted on Telesherpa | B — your own server |
|---|---|---|
| URL | `https://userapps.telesherpa.com/<slug>/` | your domain and path |
| You provide | the files + the registration request | the files, HTTPS, the two proxy rules, the registration request |
| Telesherpa provides | HTTPS, domain, `/api/` and `/oauth/` proxy | client registration only |
| What can run | static files only — no PHP, Node, database | whatever your server runs; the app itself is still static |
| Details | `references/hosting-telesherpa.md` | `references/hosting-own-server.md` |

## What is mandatory and what is your choice

**Mandatory** (the platform depends on it; a violation breaks the app or the user's account):

- Authorisation code flow with PKCE (`S256`) and `state`; sign-in happens on `app.telesherpa.com`.
  **Never** show a Telesherpa password field in the app, never send a password anywhere.
- Tokens in memory only; `sessionStorage` at most for verifier and state; nothing auth-related in
  `localStorage` or cookies.
- All API calls through the app's own origin (`/api/...`, `/oauth/...`) — never directly to
  `app.telesherpa.com` from browser JavaScript.
- A missing or expired token comes back as HTTP `403` with `{"result":"Error","error":"Not authorized"}`
  (the API does not answer `401`): one refresh attempt via `/api/ontouser/user/token_refresh?format=json`
  and one retry, then drop the session and show the sign-in again. Any other `403` is "no access" —
  show it as an answer. Do not refresh in parallel (tokens rotate and old ones die): share one
  in-flight refresh (`refreshPromise`).
- Respect the user's rights — show only scopes with `can_read`, send nothing but the visitor's own
  token, no hard-coded scope ids or udids.
- No secrets in the client (see rule 5).
- Render API data as text (`textContent`), never as HTML (`innerHTML` with API values).
- `redirect_uri` must be https and registered exactly; a change means a new registration request.

**Your choice:**

- UI, colours, dark or light, layout, language of the interface.
- Plain JavaScript or a framework with a bundler — the result that gets hosted must be static files.
- Which of the two hosting options you take.
- Which platform data the app surfaces and what it adds (search, filters, export, canvas drawing,
  keyboard shortcuts, ...).
- Extra features (links to the platform object page, CSV download of what is already on screen,
  browser bookmarks, ...).

## Build in seven steps

1. **Start from a template** — `templates/starter.html` (small, commented: sign-in → scopes →
   objects → detail → neighbours) or `templates/graph-explorer.html` (the full reference app).
2. **Set two constants:** `CLIENT_ID` and the redirect URL (`location.origin + ...path...`) —
   character-identical to what you request from Telesherpa.
3. **Build the screens** you need; every piece of data comes from the endpoints in
   `references/api-endpoints.md`; the sign-in flow is in `references/login-oauth-pkce.md`.
4. **Request the client registration** by service request: app name, `client_id`, exact
   `redirect_uri`. For option A add: host under `userapps.telesherpa.com/<slug>/`, slug you want,
   and attach the files (or agree on how to send them).
5. **Deploy** — option A: Telesherpa publishes the files and the slug is live; option B: put the
   files and the proxy rules on your server (`references/hosting-own-server.md`).
6. **Test** the sign-in against the live URL, without dev tools tricks: sign in → back on your URL
   → your name and your scopes → one object → its detail → one expansion. The full list of checks
   is in `references/security-and-go-live.md`.
7. **Go live** and keep the checklist as your acceptance sheet.

## Pitfalls measured in the reference app

- **No CORS.** A `fetch("https://app.telesherpa.com/...")` from browser JavaScript fails. Use
  `/api/...` (→ `/de/...`) and `/oauth/...` (→ `/de/ontouser/oauth/...`) on your own origin.
- **Object list filter is a name, not an id.** `GET /api/onto/object/index?format=json&col_scope=<scope NAME>&limit=200&page=1`
  — `col_scope` is a LIKE on the scope name; unknown parameters are ignored silently. Always pass
  `limit` (default 10). The answer has no `total`: page until a page returns fewer than `limit`.
- **The graph aggregates.** When 20 or more links of the same link type and the same target type
  hang on one object, `GET /api/onto/object/graph/<udid>` returns one placeholder node with
  `id: "agg_<udid>_<linktype>_<type>"`, `aggregated: true`, `count: N` instead of N nodes. It is not
  an object — never call `object/show` with it. Expand it with the same endpoint:
  `GET /api/onto/object/graph/agg_<udid>_<linktype>_<type>?format=json` answers with the parent
  object and the underlying objects individually (up to 200).
- **Refresh is not on `/oauth/token`.** That endpoint only knows `grant_type=authorization_code`.
  Refresh runs via `POST /api/ontouser/user/token_refresh?format=json` with a JSON body.
- **`redirect_uri` is compared exactly** — no wildcard, no prefix, trailing slash and `index.html`
  count. An unregistered value fails on the authorisation page.
- **Two object-show endpoints exist.** `/api/ontouser/object/show/<udid>?format=json` is the JSON
  detail; `/api/onto/object/show/<udid>` returns the web page (HTML, status 200).
- **Big scopes are not pulled whole.** A scope can hold hundreds of thousands of objects. Start
  with a page you can draw (the Graph Explorer takes at most about 1200, default 600) and let the
  user expand on click with `graph` at `depth=1`.

## Files in this bundle

```
userapps/SKILL.md                          this file
references/login-oauth-pkce.md            the sign-in flow, token lifetimes, refresh, errors
references/api-endpoints.md               the JSON endpoints a user app reads, with shapes and traps
references/hosting-telesherpa.md          option A — hosted under userapps.telesherpa.com/<slug>/
references/hosting-own-server.md          option B — your own server: proxy, TLS, redirect_uri
references/security-and-go-live.md        mandatory vs optional, browser test, go-live checklist
references/graph-explorer-reference.md    what the reference app does, piece by piece
templates/starter.html                    minimal commented start: sign-in → scopes → objects → detail
templates/graph-explorer.html             the full Graph Explorer reference app
```
