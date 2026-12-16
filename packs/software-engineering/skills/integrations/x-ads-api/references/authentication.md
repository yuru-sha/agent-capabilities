# Authentication and token lifecycle

verified_at: 2026-12-04

## Current authentication contract

Use OAuth 2.0 user-context authorization for new Ads API integrations. Send
the user's access token as `Authorization: Bearer <access_token>` over HTTPS
to `https://ads-api.x.com`. Verify Ads API approval, the user's account access,
and the required `ads.read` and/or `ads.write` scopes for the operation.

- OAuth 1.0a is disabled for newly created apps.
- Existing apps with OAuth 1.0a enabled can continue using it until 2027-03-31;
  complete token exchange before that date.
- OAuth 1.0a retirement date rechecked 2026-12-11. Other authentication details
  retain the reference's 2026-12-04 verification date.
- OAuth 2.0 app-only authentication is distinct from user context. Consumer
  Key and Secret remain usable for app-only authentication, but an app-only
  token is not a substitute for the Ads user's token.
- OAuth 2.0 Client ID and, for confidential clients, Client Secret are
  distinct from the legacy API key and secret.

The current Ads authentication page still contains legacy signing and Twurl
examples. Its retirement notice takes precedence. Do not implement new OAuth
1.0a clients or assume older SDKs implement OAuth 2.0.

## New user authorization

Use the official Authorization Code flow with PKCE, a maintained OAuth 2.0
library, state validation, registered redirect URIs and S256 PKCE. Request
only the necessary scopes; request `offline.access` when background refresh
is needed. Confirm the current authorization and token endpoints, client
authentication rules, and scope requirements in the official reference.
Never expose confidential client credentials in browser or mobile code.

## Token storage and refresh

The migration guide documents a two-hour access-token lifetime and rotating,
single-use refresh tokens with an approximately six-month lifetime.
Use returned expiry metadata rather than a fixed refresh timer.

- Store access token, refresh token, expiry, and granted scopes per app/user,
  encrypted at rest.
- Refresh before expiry; serialize refreshes across workers and processes
  for the same app/user and re-read persisted credentials after taking the lock.
- Persist the replacement token pair and metadata atomically before releasing
  the lock or using the replacement access token. Use version checks to prevent
  stale writes.
- Bound retries and honor rate limits. A timeout may have consumed a refresh
  token; do not blindly replay it. Recover from durable state, or require
  authorization again when recovery is not possible.
- Treat revoked/invalid grants separately from missing scopes, Ads approval,
  account permissions, transport failures, and rate limits. Do not refresh
  repeatedly on authorization failures.

## Legacy migration

Follow the official token-exchange guide for the same app that issued the
legacy credentials. Enable OAuth 2.0, inventory signing and storage paths,
and exchange each user's legacy token pair before retirement.

Use POST `https://api.x.com/2/oauth2/token` with the documented token-exchange
grant, subject token/type and token secret; use the documented OAuth 2.0
client authentication method. Verify returned scopes, including Ads scopes,
before cutover; obtain user authorization if required permissions are absent.

An exchange grants only scopes derived from the original authorization; it
always includes `offline.access`. Exchanging the same legacy token again
invalidates the previously issued OAuth 2.0 pair. Serialize exchanges,
refreshes, and reauthorization handling for the same app/user, and atomically
store the latest pair before allowing other workers to use it. Before retirement,
a valid legacy token can be exchanged again to recover a lost or expired refresh
token; after retirement the user must authorize again.

Run a resumable, rate-limited exchange with per-user exclusion and outcome
tracking. Test internal accounts first, then migrate in batches. Retain
encrypted legacy credentials only for the documented migration/recovery window.
Do not rely on rollback to OAuth 1.0a after retirement. Remove legacy signing
and credentials after cutover and the retirement window as appropriate.
Users with unusable legacy tokens or missed exchanges need OAuth 2.0 login.

## Account access and secret handling

List or read accessible accounts, confirm the intended account, verify
roles/scopes and resource ownership before mutation. A valid token alone
does not prove Ads account access.

Never log tokens, token secrets, client secrets, Authorization headers,
credential-bearing request bodies or environment values. Log only
non-secret operation/account/resource identifiers, HTTP status and sanitized
error/correlation metadata.

## Verification and sources

Test authorization state and PKCE validation, scope checks, token exchange,
expiry, rotation, concurrent refresh, ambiguous failures, revoked grants,
rate limits and account permission errors with mocked endpoints. Verify
read-only access before any authorized live mutation.

- https://docs.x.com/x-ads-api/fundamentals/making-authenticated-requests
- https://docs.x.com/fundamentals/authentication/oauth-2-0/oauth-1-0a-token-exchange
- https://docs.x.com/llms.txt

Re-check these sources before implementation, especially during the migration
window. Use official SDKs for protocol examples only after verifying their
authentication support against the current contract.
