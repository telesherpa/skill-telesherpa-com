# The reference app: Graph Explorer

Live: <https://userapps.telesherpa.com/graph-explorer/>
Source: `templates/graph-explorer.html` (one file, about 32 KB, no dependencies, no build)

It shows what a user app can do with nothing but static files and the JSON endpoints from
`api-endpoints.md` — and it is small enough to read in one sitting.

## What it does

1. **Sign-in screen** – "Sign in with Telesherpa" runs the PKCE flow (`login-oauth-pkce.md`); no
   password field, no registration form.
2. **Scope picker** (header) – calls `/ontouser/scope?format=json`, lists scopes with `can_read`,
   preselects the biggest one. The number in `use_text` ("Objekte: N") is only used to size the
   initial load.
3. **Load the start set** – pages through `/onto/object/index?...&col_scope=<name>&limit=200` until
   the cap is reached (total if ≤ 1200, else 600) and turns every object into a node
   (`udid → {name, type, scope}`).
4. **Edges between what is on screen** – one `graph?depth=1&limit=50` call per loaded node (four
   workers in parallel); only edges whose both ends are loaded are kept. This is where the
   neighbourhood view fills up without pulling the whole scope.
5. **Canvas graph** – a simple force simulation (Coulomb repulsion between nodes, spring along
   edges, cooling alpha), drawn on a `<canvas>` with pan, zoom, drag, click to select, hover
   tooltip, double-click or Shift-click to expand two levels. Node radius follows the node's degree.
6. **Colours by type** – assigned in order of appearance: the first types take the palette in order
   (16 fixed colours), later ones get a golden-angle hue on a fixed lightness; per scope the
   assignment restarts. Stable within a scope and clearly distinguishable for small type counts.
7. **Legend (types)** – per type the node count; clicking a type hides or shows all its nodes.
8. **Search** – filters the already loaded nodes by name or type (no extra request), sorted by
   degree, top 12 as suggestions; clicking centres and selects the node.
9. **Detail panel** – `ontouser/object/show/<udid>?format=json`: type badge, scope, every non-empty
   property as a table, plus the neighbours from the loaded graph — click one to jump there.
10. **Expand** – "Load neighbours" calls `graph/<udid>?format=json&depth=1&limit=40`; a double-click
    or Shift-click on a node loads **two** levels (`depth=2`). Either way the answer (nodes + edges)
    is merged into the graph. `depth` is the only dial that shapes the answer: the endpoint parses
    `limit`, but the server currently does not apply it (it caps links per object at 500 and
    aggregates from 20 links of the same kind), and the client stops adding nodes at 1200. The
    traversal does **not** descend into aggregate nodes, so `depth=2` on a ship still shows its
    visits only as one `agg_…` node until that aggregate is expanded by its own click.
    **Aggregate nodes** (`agg_…`, see `api-endpoints.md`) are expanded by the same call and then
    removed from the view; hovering an aggregate node never calls `object/show`.
11. **Refresh and session** – the API wrapper refreshes shortly before expiry and once when the API
    answers `403` with `"error": "Not authorized"` (the API does not use `401`); concurrent calls
    share one in-flight refresh (`refreshPromise`), because the refresh token rotates. If that fails
    the sign-in screen returns. "Sign out" drops the tokens and reloads the page.

## Structure of the file

| Part | What lives there |
|---|---|
| `<style>` | layout: header, left aside (search, legend, status), `<canvas>` stage, right aside (detail), tooltip, login card; dark theme via CSS variables |
| `b64url`, `rnd`, `doLogin`, `completeLogin`, `refreshToken`, `api` | the OAuth/PKCE core from `login-oauth-pkce.md` — copy as is |
| `boot()` | reads `?code=&state=` (completes login, cleans the URL), wires the buttons, starts the app |
| `loadScope(s)` | scope change: clear graph, load the object pages, `scatter()`, `loadAllEdges()` |
| `loadAllEdges()` | graph calls for all loaded nodes, four parallel workers, progress in the status line |
| `addNode`/`addEdge`, `G` | the graph model: `Map` of nodes, edge list, `edgeKeys` (dedupe), `hiddenTypes`, selection |
| `tick`, `draw`, `loop`, `resize`, `fitView`, `centerOn`, `screenToWorld`, `hitNode` | the canvas simulation and interaction |
| `loadDetail`, `renderDetail`, `selectNode`, `showTip`, `hideTip` | detail panel and hover tooltip (`object/show`) |
| `buildLegend`, `setupSearch`, `status` | the left aside |
| `expand(id, limit)` | one graph call, merge, aggregate clean-up |

## Reuse and change

- For a different app (a map, a table, a board) keep the OAuth core, the fetch wrapper and the
  aggregate handling — replace the canvas part. The model `G` and `loadScope` are the template for
  "which data do I hold".
- `CLIENT_ID` and `REDIRECT` are the only deployment-specific constants.
- Colours: `PALETTE` and `colorFor(type)`; node type colours are an aesthetic decision, not a
  platform requirement.

## Traps this app already handles (copy the handling, not the bug)

- **Aggregate nodes** — `agg_…` ids are not objects: expanding them goes through `graph/<agg id>`
  (the platform resolves it), and the placeholder is removed after the expansion; detail/hover
  skip them.
- **Aggregate without that support** returned `HTTP 404 — /onto/object/graph/agg_…` on expand —
  if your app gets that 404, your platform base is older than this handling; the fix is the
  `graph` endpoint resolving `agg_` ids.
- **List paging** — no `total`; the loop ends when a page returns fewer than `limit` entries.
- **Token in memory only** — a reload shows the sign-in again by design.
- **One refresh at a time** — a single `api()` wrapper with `retry` guard; never refresh from two
  timers or two clicks.
- **Rendering** — all API strings go through `textContent`; the one place that builds HTML creates
  elements with `document.createElement`.
