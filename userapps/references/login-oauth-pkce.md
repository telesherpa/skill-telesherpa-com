# Sign-in: OAuth 2 authorisation code + PKCE (S256)

A user app is a **public client**: no client secret, everything in browser JavaScript. The
person signs in on `app.telesherpa.com` (passkey or password), confirms that the app may access
their account, and the app receives a short-lived access token plus a rotating refresh token.

`client_id` and `redirect_uri` must be registered by Telesherpa beforehand — see the hosting
reference of your choice; a single service request does both (registration + hosting).

## The flow

1. **Start the sign-in.** Build the verifier and state, remember them for the redirect, go to the
   authorisation page:

   ```
   GET https://app.telesherpa.com/de/ontouser/oauth/authorize
       ?response_type=code
       &client_id=<your client_id>
       &redirect_uri=<urlencode(exact redirect_uri)>
       &state=<random>
       &code_challenge=<BASE64URL(SHA-256(code_verifier))>
       &code_challenge_method=S256

   code_verifier : 48 random bytes, base64url → 64 characters (43–128 characters are allowed)
   state         : 16 random bytes, base64url
   sessionStorage: "ge_verifier", "ge_state"   (name them however you like)
   ```

   Without a login session the authorisation page redirects to the platform's login form and
   comes back to the authorisation page afterwards — the user sees the consent page, not an
   error. No `?back=` parameter is needed in the app's own links.

2. **The browser returns** to your registered `redirect_uri` with `?code=...&state=...`.

3. **Check `state`** against the value from step 1, then remove the verifier and the state from
   `sessionStorage` — they are single-use. On a mismatch: stop, show "please sign in again".

4. **Exchange the code for tokens** (through your proxy: `POST /oauth/token`):

   ```
   POST https://app.telesherpa.com/de/ontouser/oauth/token
   Content-Type: application/json

   { "grant_type": "authorization_code",
     "code": "<code from the URL>",
     "code_verifier": "<verifier from sessionStorage>",
     "client_id": "<your client_id>" }

   → 200 { "access_token": "...", "refresh_token": "...", "expires_in": 900 }
   ```

   The code is single-use and lives 60 seconds. Errors: `invalid_grant` (code reused, wrong
   verifier, expired, client mismatch), `invalid_client`, `unsupported_grant_type`.

5. **Clean the address bar** so the code does not stay in bookmarks or history:
   `history.replaceState(null, "", location.pathname)` — the app is then on its plain URL.

6. **Keep the tokens in memory.** A JavaScript variable `tok = {access, refresh, expires}` is the
   whole store. `localStorage` is off limits; `sessionStorage` holds only verifier and state.

7. **Refresh** — the code exchange issues a short-lived access token: 15 minutes (`expires_in: 900`).
   A token renewed through `/ontouser/user/token_refresh` lives 10 hours (`expires_in: 36000`).
   Renew shortly before expiry, or when a call answers HTTP `403` with `"error": "Not authorized"`
   (the API does not use `401`; exactly one attempt, then retry the failed call once):

   ```
   POST /api/ontouser/user/token_refresh?format=json        (through the proxy)
   Content-Type: application/json

   { "grant_type": "refresh_token", "refresh_token": "<current refresh token>" }

   → 200 { "access_token": "...", "token": "...", "expires_in": 36000, "refresh_token": "<new>" }
   ```

   **The refresh token rotates on every use — the old one dies.** Never run two refreshes at the
   same time (two tabs, parallel calls — e.g. a loop that fires several API calls at once): the
   second one loses. Keep one shared in-flight promise (`refreshPromise`) and let every caller await
   it — see `refreshToken()` in the JavaScript core below. The `/oauth/token` endpoint does **not**
   know `grant_type=refresh_token` (it answers `unsupported_grant_type`); the refresh path above is
   the only one.

8. **Sign out** — drop the tokens and the app state. There is no server-side logout call to make;
   the visitor can revoke an app's access in their Telesherpa account. Reloading the page after
   sign-out shows the sign-in again (tokens were only in memory — that is intended).

## The complete JavaScript core (taken from the reference app)

```js
var API = "/api", OAUTH = "/oauth";                    // same origin, never app.telesherpa.com
var CLIENT_ID = "your-client-id";
var REDIRECT = location.origin + "/<slug>/";          // must equal the registered redirect_uri
var tok = null;                                      // { access, refresh, expires }

function b64url(bytes) {
  return btoa(String.fromCharCode.apply(null, bytes))
    .replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
}
function rnd(n) { return crypto.getRandomValues(new Uint8Array(n)); }

async function doLogin() {
  var verifier = b64url(rnd(48));
  var state = b64url(rnd(16));
  sessionStorage.setItem("verifier", verifier);
  sessionStorage.setItem("state", state);
  var digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(verifier));
  var q = new URLSearchParams({
    response_type: "code", client_id: CLIENT_ID, redirect_uri: REDIRECT,
    state: state, code_challenge: b64url(new Uint8Array(digest)),
    code_challenge_method: "S256"
  });
  location.href = "https://app.telesherpa.com/de/ontouser/oauth/authorize?" + q.toString();
}

async function completeLogin(q) {
  if (q.get("state") !== sessionStorage.getItem("state")) throw new Error("State mismatch — please sign in again.");
  var verifier = sessionStorage.getItem("verifier");
  sessionStorage.removeItem("verifier");
  sessionStorage.removeItem("state");
  var r = await fetch(OAUTH + "/token", {
    method: "POST", headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ grant_type: "authorization_code", code: q.get("code"),
                           code_verifier: verifier, client_id: CLIENT_ID })
  });
  if (!r.ok) throw new Error("Token exchange failed (HTTP " + r.status + ")");
  var d = await r.json();
  tok = { access: d.access_token, refresh: d.refresh_token,
          expires: Date.now() + (d.expires_in || 900) * 1000 };
}

var refreshPromise = null;                            // single flight: only one refresh at a time

function refreshToken() {
  if (refreshPromise) return refreshPromise;          // concurrent callers await the same refresh
  refreshPromise = (async function () {
    try {
      var r = await fetch(API + "/ontouser/user/token_refresh?format=json", {
        method: "POST", headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ grant_type: "refresh_token", refresh_token: tok.refresh })
      });
      if (!r.ok) throw new Error("Session expired — please sign in again.");
      var d = await r.json();
      tok.access = d.access_token || d.token;
      if (d.refresh_token) tok.refresh = d.refresh_token;
      tok.expires = Date.now() + (d.expires_in || 36000) * 1000;
    } finally {
      refreshPromise = null;
    }
  })();
  return refreshPromise;
}

// A missing or expired token is HTTP 403 {"result":"Error","error":"Not authorized"} — never 401.
// Every other 403 (different error text) means "no access" and must not trigger a refresh.
async function isAuthFailure(r) {
  if (r.status === 401) return true;
  if (r.status !== 403) return false;
  try { var d = await r.clone().json(); return !!d && d.error === "Not authorized"; } catch (e) { return false; }
}

async function api(path, opts, retry) {
  opts = opts || {};
  if (!tok) throw new Error("Not signed in.");
  if (Date.now() > tok.expires - 30000) { try { await refreshToken(); } catch (e) {} }
  var headers = Object.assign({}, opts.headers || {}, { "Authorization": "Bearer " + tok.access });
  var r = await fetch(API + path, Object.assign({}, opts, { headers: headers }));
  if (retry !== false && await isAuthFailure(r)) { await refreshToken(); return api(path, opts, false); }
  if (!r.ok) throw new Error("HTTP " + r.status + " — " + path);
  return r.json();
}
```

`boot()` then looks for `?code=&state=` in `location.search`: if present, it calls
`completeLogin`, cleans the URL with `history.replaceState` and starts the app; otherwise it
shows the sign-in screen.

## What the app never does

- ask for a Telesherpa password, or post one anywhere;
- keep a token in `localStorage`, a cookie, the URL or a log;
- call the platform with somebody else's token, or with a service account of its own;
- refresh in two places at once.
