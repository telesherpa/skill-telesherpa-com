# Security, test, go-live

## Mandatory — do not ship without it

| Rule | Check |
|---|---|
| Sign-in is OAuth 2 authorisation code + PKCE (`S256`) with `state`, on `app.telesherpa.com` | the app has a "Sign in" button, **no** password field anywhere |
| Tokens in memory only; `sessionStorage` at most for verifier and state | dev tools → Application → Local Storage is empty for the app's origin |
| No secrets in the app | search the files for `client_secret`, `api_key`, `Bearer`, tokens — there is only the visitor's own token at runtime |
| All API calls same-origin via `/api/...` and `/oauth/...` | dev tools → Network: no request to `app.telesherpa.com` except the navigation to `/ontouser/oauth/authorize` |
| One refresh attempt after a missing/expired token (`403` with `"error": "Not authorized"` — the API does not use `401`), then drop the session; never two refreshes at once | look at `api()` / `refreshToken()`; a double click must not start two refreshes (one shared `refreshPromise`) |
| Only scopes with `can_read` are shown; empty list and `403` are displayed as answers | open the app with a member account that has one scope read and one not |
| `redirect_uri` is https and exactly the registered value | compare with the service request; a single differing character fails |
| API values are rendered as text, not as HTML | view source: `textContent` / text nodes, no `innerHTML` with `d.*` |

## Your choice

- UI, colours, layout, dark/light, interface language; plain JavaScript or a framework/bundler
  (the deployed result must be static files).
- Hosting option A (Telesherpa) or B (own server).
- Which platform data the app shows and what it adds: search, filters, a canvas/graph, maps,
  export, deep links to the platform's object page, keyboard shortcuts.
- Extra features — anything that still follows the mandatory table.

## Test in the browser, in this order

Use a private window and an ordinary member account of the customer (not the owner account, not
a service account).

1. **Open the live URL.** The app shows its sign-in screen, nothing else; the console is empty.
2. **Sign in.** You arrive on `app.telesherpa.com` (passkey or password), see the consent page and
   confirm. The browser comes back to the app's URL.
3. **The code is handled and gone.** The address bar shows the plain app URL (`history.replaceState`),
   no `?code=`, no `?state=`.
4. **The app is signed in.** Your display name / e-mail appears; the scope list shows only scopes
   with `can_read`.
5. **Pick a scope** → objects appear (a page, not a spinner forever). **Click one** → the detail
   panel shows its type and properties.
6. **Expand it** → neighbours appear; an aggregate node (`N × type`) expands into single objects
   when clicked.
7. **Reload the page** → the app asks to sign in again (tokens live in memory — this is correct,
   not a bug).
8. **Network tab:** every request goes to the app's origin (`/api/...`, `/oauth/...`); no request to
   `app.telesherpa.com` besides the authorize navigation.
9. **Dev tools → Storage:** nothing auth-related in Local Storage or cookies; at most two
   `sessionStorage` values (verifier, state) during the sign-in.
10. **Second tab / second user:** two people signed in at once do not see each other's data — the
    token each browser holds is their own.

## Check the registration without a browser

A `client_id` + `redirect_uri` pair that Telesherpa has registered answers the authorisation
endpoint with a redirect to the login page; an unregistered pair answers an error page:

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' \
  'https://app.telesherpa.com/de/ontouser/oauth/authorize?response_type=code&client_id=<client_id>&redirect_uri=<urlencoded redirect_uri>&state=x&code_challenge=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA&code_challenge_method=S256'
# registered  → 302  https://app.telesherpa.com/de/ontouser/user/login?back=...
# not ok      → an error page
```

And on your own domain check the proxy (option B):

```bash
curl -s -o /dev/null -w '%{http_code}\n' 'https://apps.example.com/api/ontouser/scope?format=json'
# 403 = proxy reaches the API (JSON {"result":"Error","error":"Not authorized"}, no token) · anything HTML or 404 = proxy wrong
```

## Go-live checklist

- [ ] `CLIENT_ID` and `REDIRECT` in the app equal what the service request registered.
- [ ] All items of the mandatory table hold.
- [ ] The ten browser checks above were walked through on the live URL with a member account.
- [ ] Option A: slug and files are in place; option B: HTTPS valid, certificate renewal timer set,
      proxy paths pass the curl check.
- [ ] No development leftovers: no debug output, no test scopes, no placeholder text, no `.md`,
      `.map`, `.env` files in the web root.
- [ ] The customer knows: the app is public; it costs nothing extra on top of the reads the user
      causes anyway; the account's rights decide what the app can show.
- [ ] A change of the `redirect_uri` needs a new registration request — noted somewhere the
      customer will find it.
