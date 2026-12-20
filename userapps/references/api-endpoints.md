# JSON endpoints a user app reads

Everything goes through the app's **own origin**; on the proxy side that is
`https://app.telesherpa.com/de`. From JavaScript you therefore call `/api/<path>` (and
`/oauth/token` for the code exchange), never `app.telesherpa.com` itself — the platform sends no
CORS headers.

Add `?format=json` to every call. Send `Authorization: Bearer <access_token>` on every call
except the token exchange (which sends the code instead, see `login-oauth-pkce.md`).

| What | Call (same origin) | Answer |
|---|---|---|
| Signed-in account | `GET /api/ontouser/user/profile?format=json` | the account behind the token (`displayname`, `email`, ... in `data`) |
| Own scopes | `GET /api/ontouser/scope?format=json` | `{own: [...], public: [...], credit_balance, own_count, max_scopes, scope_price_next}`; each entry `id, name, visibility, can_read, can_write, can_manage_scope, in_use, use_text` |
| Objects of a scope | `GET /api/onto/object/index?format=json&limit=200&page=1&col_scope=<scope name>` | `{objects: [{udid, name, type_name, scope_name, ...}]}` |
| Neighbourhood of an object | `GET /api/onto/object/graph/<udid>?format=json&depth=1&limit=40` | `{root, nodes: [{id, name, type, scope_id, depth, root}], edges: [{from, to, linktype, verb, linkvalue}], node_count, edge_count, scope_names}` |
| Object detail | `GET /api/ontouser/object/show/<udid>?format=json` | `{object: {type, type_label, scope_id, scope_name, properties: {key: {value, scope_id}}, links: [...], comments: [...], files: [...]}}` |
| Refresh | `POST /api/ontouser/user/token_refresh?format=json` (JSON body) | `{access_token, token, expires_in, refresh_token}` |

## Working with the list

- **Only show scopes where `can_read` is true.** A member account sees only its own scopes and
  public ones; the listing is fail-closed. `GET /api/onto/scope/index` is an admin endpoint and
  answers 403 for a member — do not use it as a source.
- **`col_scope` is the scope NAME**, not an id (it is matched with LIKE against the scope name).
  Unknown query parameters are ignored silently.
- **There is no `total` in the answer.** Pass `limit` in every call (default is 10) and increase
  `page` from 1 until a page returns fewer than `limit` entries.
- **Do not pull a whole big scope.** A scope can hold hundreds of thousands of objects. Load a
  page you can display (the Graph Explorer caps at about 1200 objects, 600 by default — it reads
  the number from the scope's `use_text` when present), then let the user expand on click.

## Working with the graph

- `depth` is 1..5, `limit` 1..50 (the number of links expanded per step), `id` is a udid (32 hex
  characters, case-insensitive).
- `nodes[].id` is the udid; a node that already exists in your view is the same object — merge
  by id. `edges[]` carry `linktype`, and `verb` in the direction `from → to`.
- **Aggregate nodes.** If 20 or more links of the same link type and the same target type hang on
  one object, the graph does not return them individually but as one placeholder node:

  ```json
  { "id": "agg_0123456789abcdef0123456789abcdef_concerns_portVisit",
    "name": "28 × portVisit", "type": "portVisit", "count": 28, "aggregated": true }
  ```

  It is **not** an object: never pass it to `object/show`, never store it as an id. Expand it with
  the same graph endpoint:

  ```
  GET /api/onto/object/graph/agg_<udid>_<linktype>_<type>?format=json
  ```

  The answer has the same shape as any graph answer: the parent object in `nodes` plus the
  underlying objects individually (up to 200), connected by their edges, and
  `aggregate: {linktype, type}` naming what was expanded. After loading them, remove the
  placeholder node from your view.
- The graph costs no extra credits of its own — it is part of the reads a user causes anyway
  (see the platform guide for pricing).

## Detail

- Use `/api/ontouser/object/show/<udid>`. `/api/onto/object/show/<udid>` is the **web page** and
  answers HTML with status 200 — a classic mix-up when probing with curl.
- `properties` is a map `key -> {value, scope_id}`; empty values are common — skip them when
  rendering.
- `links[]` carries `linktype` and both ends (`object1_udid`, `object2_udid`, names) and the verb:
  enough to draw relations without extra calls. `files[]` entries come with a ready `url`.
- Timestamps in object fields are UTC (e.g. `2026-11-25 19:40:42`, no suffix); the sibling
  `_local` / `value_local` is the viewer's zone. Compare in UTC, never convert by hand — the same
  rule as in the platform guide.

## Errors you will see, and what they mean for the app

| Response | Meaning | What the app does |
|---|---|---|
| `403` with `{"result":"Error","error":"Not authorized"}` | no token, token expired or revoked (the API does not answer `401`) | one refresh, retry once; then drop the session and show sign-in |
| `403` with any other `error` text | this account may not read here | show "no access" as an answer; do not refresh, do not retry differently |
| empty list (200) | no data within this account's rights | show "nothing here" — that is an answer, not an error |
| `400` on `/oauth/token` with `invalid_grant` | code reused, expired, wrong verifier, client mismatch | restart the sign-in |
| error page on `/oauth/authorize` | `client_id` / `redirect_uri` not registered or not identical | registration has to be corrected by Telesherpa (service request) |
