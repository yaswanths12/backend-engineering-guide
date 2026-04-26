# Part 5: Authentication and Authorization

- **Authentication (authn)** — *who are you?* Assigns identity in a given context.
- **Authorization (authz)** — *what can you do?* Capabilities and permissions.

Authn happens once per session; authz happens on every action. A bouncer does both: checking your ID is authn; saying "VIP only" is authz.

## A short history

Each leap is a reaction to an attack the previous generation couldn't survive.

- **Implicit trust** (pre-industrial) — recognition + handshakes. Didn't scale beyond one community.
- **Wax seals** (medieval) — first auth tokens, principle: **something you have**. Forgeable → first **bypass attacks**.
- **Pass phrases** (Industrial Revolution, telegraph) — principle shifted to **something you know**. Ancestor of every password.
- **Mainframe passwords** (1961, MIT CTSS) — stored in plaintext until someone literally printed the password file. Birth of **hashing**.
- **Asymmetric crypto** (1970s, Diffie–Hellman) — secrets over untrusted channels. Foundation of PKI and **Kerberos** (precursor to tokens).
- **MFA + biometrics** (1990s) — combined know + have + **something you are**.
- **Modern** — OAuth 2.0, JWTs, zero-trust, passwordless (WebAuthn).
- **Future** — decentralised identity, behavioural biometrics, **post-quantum cryptography**.

## Three components you'll see everywhere

### 1. Sessions

HTTP is stateless. The early read-only web didn't care. The dynamic web (carts, "stay logged in") did. A **session** = server-side memory about a user.

```
1. User logs in.
2. Server creates session_id + stores {user_id, role, ...} alongside it
   in a persistent store (Redis, DB).
3. Server sends session_id back as a cookie.
4. Browser auto-attaches it on every later request.
5. Server reads session_id → looks up the data → knows who you are.
6. Sessions expire (e.g. 15 min); login creates a new one.
```

Storage evolved: **file → DB → distributed in-memory (Redis, Memcached)** for speed and cross-server sharing.

### 2. JWTs

By the mid-2000s, sessions hurt at scale: **memory cost** for millions of users + **cross-region replication** latency. JWTs (formalised 2015) carry claims **statelessly** — the token itself is the proof.

A JWT is three Base64URL parts joined by dots (paste any one into **jwt.io**):

```
[ header ].[ payload ].[ signature ]
```

- **Header** — metadata, including the signing algorithm.
- **Payload** — claims by convention: `sub` (user ID), `iat` (issued at), `exp` (expiry), plus optional `name`, `role`, `email`.
- **Signature** — generated with a secret key only the server knows. Tamper anything → verification fails.

**Pros.** Stateless (no session store), scales across microservices with a shared key, portable.

**Cons.** **Token theft** = impersonation until expiry; rotating the secret logs out *everyone*. **No per-user revocation.** A common hybrid (verify JWT + check a Redis blacklist) raises an honest question — *if you're hitting Redis anyway, why not just use sessions?*

> **Practical advice.** Implement auth once for learning. In production, use a provider (Auth0, Clerk, Okta, Cognito, **Keycloak**, Supabase). Hashing strategies, MFA, key rotation, audit logs — that's their problem.

### 3. Cookies

A way for the **server** to store data **in the browser**. Two key properties:

- **Origin-locked** — only sent back to the server that set them.
- **Auto-attached** — sent on every later request to that origin, no JS needed.

Critical flags: `HttpOnly` (JS can't read), `Secure` (HTTPS only), `SameSite=Lax|Strict` (CSRF), `Max-Age`.

## Types of authentication

### Stateful

```
Client ──login──► Server ──validate──► creates sid → stores in Redis
                                       Set-Cookie: sid=…; HttpOnly; Secure
Client ──any request──► Server ──looks up sid in Redis──► knows user
```

### Stateless (JWT)

```
Client ──login──► Server ──validate──► signs JWT with secret
                                       returns token
Client ──Authorization: Bearer …──► Server ──verifies signature──► no DB hit
```

### When to use which

| | Stateful | Stateless (JWT) |
|---|---|---|
| **Pros** | Centralised control, real-time view of sessions, trivial revocation | Scales without a store, mobile-friendly, cross-service |
| **Cons** | Replication latency across regions | Hard to revoke before expiry |
| **Use for** | Web app dashboards, SaaS | APIs, mobile, partner integrations |

**Hybrid recommendation:** stateful for the browser web app, stateless JWT for mobile + partner APIs.

### API-key authentication (machine-to-machine)

API keys solve a different problem: **a server, not a human, needs access**. No login form, no human in the loop.

```
Authorization: Bearer sk_live_4eC39HqLyjWDarjtT1zdp7dc
```

You generate the key in the provider's UI, store it in env vars / secrets manager, send on every request. Used for server-to-server calls (your backend → OpenAI, Stripe, Twilio) and partner integrations.

**Hygiene:** recognisable prefix (`sk_live_…` for secret scanners), hash in DB like a password, scope per-key, rate-limit per-key, support rotation, never put in URLs.

### OAuth 2.0 and OpenID Connect

**The delegation problem.** A travel app needs your Gmail to scan tickets. A social app wants your Google contacts. The first user solution — **share your password** — was disastrous: full access, no per-resource scoping, no revocation without changing your password everywhere.

**OAuth 1.0** (2007) introduced **scoped tokens instead of passwords**. Four actors in any OAuth flow:

| Actor | "Let Facebook import my Google contacts" |
|---|---|
| **Resource owner** | You |
| **Client** | Facebook |
| **Resource server** | Google (holds the data) |
| **Authorization server** | Google (issues the token) |

**OAuth 2.0** (2010) simplified to **bearer tokens** and added flows per device type:

- **Authorization Code** — server-side web apps (with PKCE, also for SPAs/mobile).
- **Client Credentials** — machine-to-machine.
- **Device Code** — input-limited devices (smart TVs).
- **Implicit** — deprecated.

OAuth 2.0 was for *authorization*, not *authentication*. **OIDC (2014)** layered on top, adding the **ID token** — a JWT containing user identity (`sub`, `iat`, `name`, `email`, issuer). Every "Sign in with Google/Facebook/Discord" is OIDC.

**OIDC flow** (notes app + Google):

```
1. You click "Sign in with Google" in the notes app.
2. Notes app redirects you to Google's authorization server.
3. You log in to Google, grant scopes (read profile, read Google Keep).
4. Google redirects back with an authorization code.
5. Notes app's SERVER exchanges the code for access_token + id_token.
6. Notes app calls Google APIs as you, within granted scopes.
```

Your password never reaches the notes app. Tokens never sit in browser URLs. Permissions are scoped. Revocation is per-app.

**Don't roll your own OAuth/OIDC.** Use a battle-tested library and provider.

### Cheat sheet — when to use which

| Use case | Pick |
|---|---|
| Web app dashboard, SaaS | **Stateful sessions** |
| API consumed by mobile/SPA/many services | **Stateless JWT** |
| Server-to-server, scripts, partner APIs | **API key** |
| "Sign in with Google", access to user's third-party data | **OAuth 2.0 / OIDC** |

## Authorization

**Scenario.** You build a notes app. "Delete" moves notes to a 30-day **dead zone**. *You* want an admin UI to inspect it. Bad answers: a magic god-mode string in API requests (one leak = compromised), or hard-coded admin emails (doesn't scale). The right answer models permissions in data.

### RBAC — Role-Based Access Control

```
roles:
  user      → notes:read, notes:write, notes:delete
  admin     → user perms + dead_zone:read

users: alice → admin, bob → user
```

Runtime flow:

```
1. Register → server assigns a role.
2. Login → token (or session) includes the role.
3. Middleware reads the token, attaches role to request context.
4. Handler/guard checks: "does this role have this permission?"
5. Yes → proceed. No → 403 Forbidden.
```

When per-resource permissions explode ("Alice can edit *this* doc but not *that* one"), look at **ReBAC** with OpenFGA, SpiceDB, Casbin, or OPA.

> **Always do authorization server-side, on every action.** Hidden buttons aren't authorization — anyone can `curl` your endpoints.

## Two security essentials at the auth boundary

### Generic error messages

"User not found" → email is invalid, attacker moves on. "Incorrect password" → email is valid, attacker brute-forces just the password. **Always send the same generic message** for any auth failure: `"invalid email or password"`. Specific messages are fine for *validation* errors, never for *authentication*.

### Timing attacks

```
Step 1: lookup user      (fast)   ─── invalid email returns here
Step 2: account locked?  (fast)
Step 3: hash + compare   (slow)   ─── invalid password returns here
```

Hashing is deliberately slow, so step 3 takes hundreds of ms longer than step 1. An attacker measuring response time learns *which* step failed.

**Defenses:** constant-time comparison (`hmac.compare_digest` in Python, `crypto.timingSafeEqual` in Node) **and** a dummy hash on the no-user path so all responses take roughly the same time.

## Production extras (not in the video, but worth knowing)

- **Hash with Argon2id (or bcrypt).** Never plain SHA-256/MD5 — they're fast, exactly wrong for passwords.
- **MFA** — TOTP via Authenticator apps; **WebAuthn / passkeys** are stronger.
- **Cookies** — `HttpOnly`, `Secure`, `SameSite=Lax|Strict`.
- **JWT pitfalls** — never accept `alg: none`; always validate against the *expected* algorithm; keep tokens lean; short-lived access + rotating refresh tokens.
- **CSRF / XSS / MITM** — `SameSite` cookies + CSRF tokens; escape output + CSP; HTTPS + HSTS. More in [Part 19](./part-19-security.md).
- **Audit log** every login attempt (IP/UA/time), session events, privilege changes.
- **Rate-limit logins** per IP and per username; prefer backoff over permanent lockouts (DoS vector).
- **Secrets** — never commit, never log full auth headers, use a KMS.

---

## Bonus: Keycloak + FastAPI (your personal track)

The instructor's advice was: use a provider. **Keycloak** is the open-source one — a self-hosted IAM server giving you OIDC/OAuth/SAML, SSO, federation (Sign in with Google/GitHub), MFA, RBAC, and an admin UI for free.

### Architecture

```
┌──────────┐      1. login redirect / credentials      ┌─────────────┐
│  Browser ├──────────────────────────────────────────►│  Keycloak   │
│          │      4. tokens                            │  (IAM)      │
│          │◄──────────────────────────────────────────┤             │
└────┬─────┘                                           └──────┬──────┘
     │                                                        │
     │ 2. API call: Authorization: Bearer <access_token>      │
     ▼                                                        │
┌──────────┐                                                  │
│ FastAPI  │  3. verify signature via Keycloak's public JWKS  │
│ backend  ├─────────────────────────────────────────────────►│
└──────────┘                                                  │
                                            Optional federation:
                                            Google / GitHub / Azure AD
```

Three things to internalise:

1. The browser talks to Keycloak to get tokens.
2. The browser (or your frontend) calls FastAPI with `Authorization: Bearer <token>`.
3. FastAPI verifies the token's signature using Keycloak's **JWKS** (public keys). FastAPI never sees passwords.

### Vocabulary cheatcode

| Term | One-liner |
|---|---|
| **Realm** | A tenant inside Keycloak. One realm per app/company. |
| **Client** | An app using Keycloak. Backend = confidential client. SPA = public client (uses PKCE). |
| **Roles** | Realm roles (across the realm) or client roles (scoped to one client). |
| **Identity Provider** | External auth source brokered through Keycloak (Google, GitHub…). |
| **JWKS endpoint** | `/protocol/openid-connect/certs` — public keys for signature verification. |
| **Token endpoint** | `/protocol/openid-connect/token` — exchange credentials/codes for tokens. |
| **Auth endpoint** | `/protocol/openid-connect/auth` — login screen redirect. |
| **End-session endpoint** | `/protocol/openid-connect/logout` — RP-initiated logout. |

### Five-minute setup

```bash
docker run -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:latest start-dev
```

In the Keycloak UI: create realm `myapp` → create client `fastapi-backend` (confidential, copy its secret) → create user `alice / Password123` → create role `admin` and assign it.

### Shared building blocks

```python
# config.py
KEYCLOAK = "http://localhost:8080"
REALM    = "myapp"
ISSUER   = f"{KEYCLOAK}/realms/{REALM}"
OIDC     = f"{ISSUER}/protocol/openid-connect"

CLIENT_ID     = "fastapi-backend"
CLIENT_SECRET = "<from-keycloak-ui>"
AUDIENCE      = "account"
```

**JWKS verification with caching** (best practice — fetch keys once, refresh periodically, fail closed):

```python
# security.py
import time, httpx
from fastapi import Header, HTTPException, Depends
from jose import jwt, JWTError

_jwks: dict | None = None
_jwks_fetched_at = 0.0
_JWKS_TTL = 3600  # 1h

async def _get_jwks() -> dict:
    global _jwks, _jwks_fetched_at
    if _jwks is None or time.time() - _jwks_fetched_at > _JWKS_TTL:
        async with httpx.AsyncClient(timeout=5) as c:
            _jwks = (await c.get(f"{OIDC}/certs")).json()
        _jwks_fetched_at = time.time()
    return _jwks

async def current_user(authorization: str = Header(...)) -> dict:
    if not authorization.startswith("Bearer "):
        raise HTTPException(401, "missing bearer token")
    token = authorization.removeprefix("Bearer ").strip()
    try:
        claims = jwt.decode(
            token, await _get_jwks(),
            algorithms=["RS256"],            # never trust header alg blindly
            audience=AUDIENCE,
            issuer=ISSUER,
            options={"require": ["exp", "iat", "sub"]},
        )
    except JWTError:
        raise HTTPException(401, "invalid token")
    return claims

def require_role(role: str):
    async def _dep(user=Depends(current_user)):
        roles = user.get("realm_access", {}).get("roles", [])
        if role not in roles:
            raise HTTPException(403, "forbidden")
        return user
    return _dep
```

### Pattern A — Normal login (Resource Owner Password Credentials)

User types email/password into your form; FastAPI exchanges them at Keycloak. **Use only inside trusted environments** (internal tools, same team owns frontend + backend). For anything user-facing on the open internet, use Pattern B.

**Best practices baked in below:**
- Tokens stored in `HttpOnly` cookies (not localStorage) → safer against XSS.
- Generic error message on failure → no enumeration.
- Refresh and logout endpoints.

```python
# pattern_a_login.py
from fastapi import FastAPI, HTTPException, Request, Response, Depends
from pydantic import BaseModel
from .config import OIDC, CLIENT_ID, CLIENT_SECRET
from .security import current_user, require_role
import httpx

app = FastAPI()

class LoginIn(BaseModel):
    username: str
    password: str

def _set_auth_cookies(resp: Response, tokens: dict) -> None:
    resp.set_cookie("access_token",  tokens["access_token"],
                    httponly=True, secure=True, samesite="lax",
                    max_age=tokens.get("expires_in", 300))
    resp.set_cookie("refresh_token", tokens["refresh_token"],
                    httponly=True, secure=True, samesite="strict",
                    max_age=tokens.get("refresh_expires_in", 1800),
                    path="/auth")  # only sent to /auth/* endpoints

def _clear_auth_cookies(resp: Response) -> None:
    resp.delete_cookie("access_token")
    resp.delete_cookie("refresh_token", path="/auth")

@app.post("/auth/login")
async def login(body: LoginIn, response: Response):
    async with httpx.AsyncClient(timeout=5) as c:
        r = await c.post(f"{OIDC}/token", data={
            "grant_type": "password",
            "client_id": CLIENT_ID,
            "client_secret": CLIENT_SECRET,
            "username": body.username,
            "password": body.password,
            "scope": "openid profile email",
        })
    if r.status_code != 200:
        raise HTTPException(401, "invalid email or password")  # generic
    _set_auth_cookies(response, r.json())
    return {"ok": True}

@app.post("/auth/refresh")
async def refresh(request: Request, response: Response):
    rt = request.cookies.get("refresh_token")
    if not rt:
        raise HTTPException(401, "no refresh token")
    async with httpx.AsyncClient(timeout=5) as c:
        r = await c.post(f"{OIDC}/token", data={
            "grant_type": "refresh_token",
            "client_id": CLIENT_ID,
            "client_secret": CLIENT_SECRET,
            "refresh_token": rt,
        })
    if r.status_code != 200:
        _clear_auth_cookies(response)
        raise HTTPException(401, "session expired")
    _set_auth_cookies(response, r.json())
    return {"ok": True}

@app.post("/auth/logout")
async def logout(request: Request, response: Response):
    rt = request.cookies.get("refresh_token")
    if rt:
        async with httpx.AsyncClient(timeout=5) as c:
            await c.post(f"{OIDC}/logout", data={
                "client_id": CLIENT_ID,
                "client_secret": CLIENT_SECRET,
                "refresh_token": rt,
            })
    _clear_auth_cookies(response)
    return {"ok": True}

@app.get("/me")
async def me(user=Depends(current_user)):
    return {"id": user["sub"], "email": user.get("email"),
            "roles": user.get("realm_access", {}).get("roles", [])}

@app.get("/admin", dependencies=[Depends(require_role("admin"))])
async def admin_only():
    return {"secret": "admins only"}
```

For browser clients you'll also want to read `access_token` from the cookie automatically. Add a small dependency that prefers the cookie when no header is present:

```python
async def current_user_cookie_or_header(
    request: Request,
    authorization: str | None = Header(default=None),
) -> dict:
    token = (authorization or "").removeprefix("Bearer ").strip() \
            or request.cookies.get("access_token") or ""
    if not token:
        raise HTTPException(401, "not authenticated")
    return await current_user(authorization=f"Bearer {token}")
```

### Pattern B — SSO login (Authorization Code + PKCE)

The real-world pattern. Users never type a password into your app — they're redirected to Keycloak (which itself can federate Google/GitHub/Azure AD), authenticate there, and come back with a code your backend swaps for tokens.

**Best practices baked in below:**
- **PKCE** end-to-end (`code_verifier` + `code_challenge`) → safe even for public clients.
- **`state`** to bind the round-trip → CSRF defense.
- **`nonce`** in the request, verified in the ID token → replay defense.
- Tokens stored server-side in a session (only an opaque session id sits in the cookie).
- RP-initiated logout calls Keycloak's end-session endpoint.

```python
# pattern_b_sso.py
import base64, hashlib, secrets, urllib.parse, httpx
from fastapi import FastAPI, Request, HTTPException, Response
from fastapi.responses import RedirectResponse
from starlette.middleware.sessions import SessionMiddleware
from jose import jwt
from .config import OIDC, ISSUER, CLIENT_ID, CLIENT_SECRET, AUDIENCE
from .security import _get_jwks

REDIRECT_URI = "http://localhost:8000/auth/callback"
POST_LOGOUT  = "http://localhost:8000/"

app = FastAPI()
app.add_middleware(SessionMiddleware,
                   secret_key=secrets.token_urlsafe(32),  # set from env in prod
                   https_only=True, same_site="lax")

def _b64url(b: bytes) -> str:
    return base64.urlsafe_b64encode(b).rstrip(b"=").decode()

@app.get("/auth/login")
async def login(request: Request):
    state          = _b64url(secrets.token_bytes(32))
    nonce          = _b64url(secrets.token_bytes(32))
    code_verifier  = _b64url(secrets.token_bytes(64))
    code_challenge = _b64url(hashlib.sha256(code_verifier.encode()).digest())

    request.session["oidc"] = {
        "state": state, "nonce": nonce, "verifier": code_verifier,
    }
    params = {
        "response_type": "code",
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,
        "scope": "openid profile email",
        "state": state,
        "nonce": nonce,
        "code_challenge": code_challenge,
        "code_challenge_method": "S256",
    }
    return RedirectResponse(f"{OIDC}/auth?{urllib.parse.urlencode(params)}")

@app.get("/auth/callback")
async def callback(request: Request, code: str, state: str):
    saved = request.session.pop("oidc", None)
    if not saved or saved["state"] != state:
        raise HTTPException(400, "invalid state")  # CSRF / replay

    async with httpx.AsyncClient(timeout=5) as c:
        r = await c.post(f"{OIDC}/token", data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": REDIRECT_URI,
            "client_id": CLIENT_ID,
            "client_secret": CLIENT_SECRET,    # omit for true public clients
            "code_verifier": saved["verifier"],
        })
    if r.status_code != 200:
        raise HTTPException(401, "token exchange failed")
    tokens = r.json()

    id_claims = jwt.decode(
        tokens["id_token"], await _get_jwks(),
        algorithms=["RS256"], audience=CLIENT_ID, issuer=ISSUER,
    )
    if id_claims.get("nonce") != saved["nonce"]:
        raise HTTPException(401, "invalid nonce")  # replay defense

    request.session["user"]   = {
        "sub": id_claims["sub"],
        "email": id_claims.get("email"),
        "name": id_claims.get("name"),
    }
    request.session["tokens"] = {
        "access_token":  tokens["access_token"],
        "refresh_token": tokens["refresh_token"],
        "id_token":      tokens["id_token"],
    }
    return RedirectResponse("/me")

@app.get("/me")
async def me(request: Request):
    user = request.session.get("user")
    if not user:
        raise HTTPException(401, "not logged in")
    return user

@app.post("/auth/logout")
async def logout(request: Request):
    id_token = (request.session.get("tokens") or {}).get("id_token")
    request.session.clear()
    if not id_token:
        return RedirectResponse(POST_LOGOUT)
    params = {
        "id_token_hint": id_token,
        "post_logout_redirect_uri": POST_LOGOUT,
        "client_id": CLIENT_ID,
    }
    return RedirectResponse(f"{OIDC}/logout?{urllib.parse.urlencode(params)}")
```

To enable **"Sign in with Google" via Keycloak**: in the Keycloak UI go to *Identity Providers → Add → Google* and paste your Google OAuth credentials. Your FastAPI code does not change — Keycloak now shows a "Google" button on its login page and hands you back the same tokens.

### Cheatcodes

- **Verify tokens via JWKS, never a shared secret.** Asymmetric, rotation-safe.
- **Cache JWKS for ~1 hour**, refresh in the background.
- **Pin the algorithm** (`algorithms=["RS256"]`). Don't trust the JWT header.
- **Pattern B (Auth Code + PKCE) for anything user-facing on the internet.** Pattern A only for trusted internals.
- **Tokens belong in `HttpOnly` cookies**, not `localStorage`. Or in a server-side session.
- **Always validate `state` and `nonce`** in the SSO callback.
- **RP-initiated logout** = call Keycloak's `/logout` with the `id_token_hint` so the user is logged out at Keycloak too.
- **Roles**: `realm_access.roles` (realm-wide) vs `resource_access.<client>.roles` (per-client).
- **Production**: HTTPS, short access-token lifespans, enable Keycloak's brute-force detection, use Postgres (not the dev H2 store), set session cookie secret from env.

## Common pitfalls (compressed)

- SHA-256 / MD5 for passwords. Use Argon2id or bcrypt.
- Tokens in `localStorage`. Use `HttpOnly` cookies.
- Trusting JWT contents without verifying the signature.
- Authorization in the frontend only.
- Reusing the session ID across login (session fixation). Rotate on login.
- Long-lived JWTs with no revocation. Short access + rotating refresh.
- Logging full auth headers.
- Mixing authn and authz code paths.

## Exercises

1. A user logs in successfully and gets a JWT. The next request fails with 401. Give three plausible reasons and what you'd check for each.
2. Walk through the OIDC flow when a user clicks "Sign in with Google" on a notes app that wants to read their Google Keep notes. Identify each of the four OAuth actors at every step, and show where the user's Google password is and isn't allowed to go.
3. Take Pattern A above and add: rate limiting per username + IP, a constant-time dummy hash on the no-user path, and an audit log entry on every attempt. Sketch in pseudo-code.
4. In Pattern B, what concrete attack does each of `state`, `nonce`, and PKCE prevent? One sentence per item.

When ready, head to [Part 6: Validation and Transformation](./part-06-validation.md).
