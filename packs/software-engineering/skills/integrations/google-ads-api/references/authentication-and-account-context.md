# Authentication and account context

## Required credentials

Google Ads API calls require:
- OAuth 2.0 authorization;
- a Google Cloud project with the Google Ads API enabled and the appropriate API access level;
- the target customer ID;
- a `login-customer-id` when the authenticated principal reaches the target through a manager account.

Official REST authorization guidance:
https://developers.google.com/google-ads/api/rest/auth

The Google Ads OAuth scope is:
`https://www.googleapis.com/auth/adwords`.

Use the authentication flow appropriate to the application and deployment model. Official guides support user OAuth and service-account based setups where the service account has been granted access to the relevant Google Ads account hierarchy.

## Customer identity

Keep these concepts separate:

- **target customer ID**: the customer whose resources are queried or mutated;
- **login customer ID**: the manager customer through which access is established;
- **authenticated principal**: the Google user or service account represented by the OAuth token.

Customer IDs are ten digits and must be sent without hyphens.

When access is direct to the client account, `login-customer-id` can generally be omitted. When access is through an MCC/manager hierarchy, set it to the manager account that provides the access path.

Do not guess the manager context from a resource name alone.

## HTTP metadata

For REST calls, expect:
- `Authorization: Bearer <access-token>`
- optional legacy `developer-token: <developer-token>` (ignored by the Google Ads API since 2026-09-09; omit for new integrations)
- `login-customer-id: <manager-customer-id>` when required
- normal content headers for the chosen transport.

Capture the response `request-id` for support and diagnostics. Do not log secret-bearing request headers.

## API access and Cloud projects

Google retired developer tokens for the Google Ads API on 2026-09-09.
Access levels and daily operation allowances now belong to the Cloud project
that owns the OAuth client or service account. Manage API access in the Google
Cloud Console, not the Ads manager account's legacy API Center. Enable the API
for Test access; obtain an appropriate production access level (Explorer,
Basic, or Standard) before making production requests.

Do not confuse project-level API approval with the authenticated principal's
permission to the target Ads account. In v25 and later, production requests
from a Test-access project return
`AuthorizationError.CLOUD_PROJECT_NOT_APPROVED_FOR_PRODUCTION`; earlier
versions return `AuthorizationError.ACTION_NOT_PERMITTED` in this case.
Do not treat these errors as transient. Legacy clients can still send a
`developer-token` header, but the server ignores it; check the client library's
release notes before removing a locally required config field. The separate
App Conversion Tracking API still requires a developer token.

[API access management and developer token sunset](https://developers.google.com/google-ads/api/docs/api-policy/developer-token)

## Secret handling

Never commit or print:
- refresh tokens;
- OAuth client secrets;
- service-account private keys or key files;
- access tokens;
- developer tokens.

Use the consuming project's secret manager and least-privilege access controls. Rotate credentials when exposure is suspected.

## Preflight

Before the first mutation, verify:
1. the target customer ID;
2. the login customer ID or direct-access path;
3. OAuth principal access to that hierarchy;
4. the OAuth credentials' owning Cloud project and its API access level;
5. API version;
6. whether the target is test or production;
7. billing/funding and account status when delivery is in scope.
