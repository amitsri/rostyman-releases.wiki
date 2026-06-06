# Authentication

Rostyman supports **14 authentication types** with full Postman parity. Configure auth on the **Auth** tab of any request, folder, or collection.

All auth is computed in the Electron main process (and identically in `rosty-cli`) before the request is sent — so there are no CORS limitations, and challenge/signature schemes behave the same in CI as in the app. **Every auth field supports `{{variables}}`**, so you can store different credentials per environment.

## Where Auth Can Be Set

Auth can be configured at three levels:

- **Request** — on the request's Auth tab
- **Folder** — on the folder's Authorization tab
- **Collection** — on the collection's Authorization tab (inherited by all requests)

### Inheritance

Set a request or folder to **Inherit from Parent** to use the auth configured higher up. Rostyman walks up the chain:

**Request → Folder → Parent Folder → … → Collection**

The first non-inherit auth found in the chain is used.

> Example: Collection (Bearer) → Folder A (Inherit) → Folder B (API Key) → Request (Inherit) → **resolves to API Key from Folder B**.

When a request inherits auth, the Auth tab shows a preview of the resolved auth and a link to edit it at the source. This lets you set auth once at the collection level and override it for specific folders or requests.

## Supported Auth Types

| Type | Best for |
|------|----------|
| **No Auth** | Public endpoints |
| **Inherit from Parent** | Use the parent folder/collection's auth |
| **Bearer Token** | JWTs, OAuth 2.0 access tokens |
| **Basic Auth** | Username + password |
| **API Key** | Key in a header or query param |
| **OAuth 2.0** | Modern OAuth flows |
| **OAuth 1.0** | Legacy OAuth (Twitter v1.1, etc.) |
| **Digest** | Challenge-response HTTP auth |
| **AWS Signature v4** | AWS services (S3, API Gateway, DynamoDB, …) |
| **NTLM** | Windows / on-prem (SharePoint, IIS, Exchange) |
| **Hawk** | HMAC-based request signing |
| **JWT Bearer** | Sign your own JWT and send it |
| **Akamai EdgeGrid** | Akamai `{OPEN}` API signing |
| **ASAP** | Atlassian service-to-service auth |

---

## Bearer Token

Enter a **Token**. Rostyman adds `Authorization: Bearer <token>`. Use `{{accessToken}}` to pull a value set by a pre-request script.

## Basic Auth

Enter **Username** and **Password**. Rostyman sends `Authorization: Basic <base64(user:pass)>`.

## API Key

Enter the **Key** name (e.g. `X-API-Key`), the **Value**, and choose **Add to: Header or Query Params**.

## OAuth 2.0

Supports all major grant types — **Authorization Code**, **Authorization Code with PKCE**, **Client Credentials**, **Password Credentials**, and **Implicit (legacy)**.

1. Pick the grant type and fill the required fields (Auth URL, Token URL, Client ID/Secret, Redirect URI, Scope as applicable).
2. Click **Get Token**. For Authorization Code flows a real browser window opens for consent; the code is captured automatically after the redirect.
3. The token is applied to the request. If a refresh token is returned, Rostyman uses it to renew the access token automatically when it expires.

Tokens are stored in the tab's session state and persist across restarts (not shared between tabs).

## OAuth 1.0

Fields: **Consumer Key**, **Consumer Secret**, **Access Token**, **Token Secret**, **Signature Method** (`HMAC-SHA1` default, or `PLAINTEXT`), and **Add params to** (Header or Query Params). Rostyman signs each request (method + URL + params + auto-generated timestamp/nonce) and adds the `Authorization: OAuth …` header.

## Digest

Enter **Username** and **Password**. Rostyman performs the full challenge-response handshake automatically: sends the initial request, reads the `401 WWW-Authenticate: Digest …` challenge, computes the MD5 response (with `qop`/`nc`/`cnonce`), and resends with the `Authorization: Digest …` header.

## AWS Signature v4

Fields: **Access Key**, **Secret Key**, **Region** (e.g. `us-east-1`), **Service** (e.g. `s3`, `execute-api`, `dynamodb`), and an optional **Session Token** for STS temporary credentials. Rostyman computes the full SigV4 `Authorization` header (method, URL, query, headers, body hash, timestamp) and adds the signed headers automatically.

## NTLM

Windows domain authentication for on-prem Microsoft services. Fields: **Username**, **Password**, and optional **Domain** and **Workstation**. Rostyman runs the full NTLMv2 three-message handshake (Type 1 negotiate → Type 2 challenge → Type 3 authenticate) over a single kept-alive connection.

## Hawk

HMAC-based per-request signing. Fields: **Auth ID**, **Auth Key**, **Algorithm** (`sha256` / `sha1`), and optional **User**, **Nonce**, and **Ext**. Rostyman builds the `Authorization: Hawk id="…", ts="…", nonce="…", mac="…"` header (nonce auto-generated when blank).

## JWT Bearer

Signs a JWT from your own claims and sends it. Fields: **Algorithm** (`HS256/384/512`, `RS256/384/512`, `ES256/384/512`, `PS256/384/512`), **Secret** (HS) or **Private Key** (RS/ES/PS), a "Secret is Base64 encoded" toggle, **Payload** (claims JSON), and where to add the token — a header (configurable prefix, default `Bearer `) or the query string (configurable param, default `token`).

## Akamai EdgeGrid

Signs requests for Akamai `{OPEN}` APIs. Fields: **Access Token**, **Client Token**, **Client Secret**, and optional **Headers to Sign**. Rostyman builds the `Authorization: EG1-HMAC-SHA256 …;signature=…` header per the EdgeGrid spec (including the request body).

## ASAP (Atlassian)

Atlassian service-to-service auth — a signed JWT with prescribed claims. Fields: **Algorithm** (default `RS256`), **Key ID** (`kid`), **Issuer** (`iss`), **Audience** (`aud`), optional **Subject**, **Private Key**, and optional extra **Claims**. Rostyman builds the JWT (`iss`/`aud`/`iat`/`exp`/`jti` plus `sub` and your extras), signs it, and sends it as `Authorization: Bearer …`.

---

## Notes

- All 14 types are importable from Postman — fields map automatically.
- All types run identically in [`rosty-cli`](Collection-Runner), so collections behave the same in CI as in the app.
- Use `{{variables}}` for every credential and store the values per [environment](Environments).

## See Also

- [Collections & Requests](Collections-and-Requests) — auth inheritance chain
- [Environments](Environments) — per-environment credentials
- [Certificates](Certificates) — client certificates / mTLS
