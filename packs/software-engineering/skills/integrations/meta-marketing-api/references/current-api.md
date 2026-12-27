# Current Meta Marketing API reference

verified_at: 2026-10-03
version_status_checked_at: 2026-12-27
freshness_threshold_days: 30
verified_current_graph_api_version: v27.0
verified_current_marketing_api_version: v27.0

## Authority and revalidation

Use sources in this order:

1. Current Meta Marketing API and Graph API reference pages.
2. Graph API / Marketing API changelog and out-of-cycle changes.
3. Current permissions/features documentation and App Dashboard requirements.
4. Current official Business SDKs and official samples.
5. Meta developer blog posts as release context.
6. Community implementations only as corroborating evidence.

The version and lifecycle snapshot was checked on 2026-12-27. Meta documentation
lists Graph API v27.0 and Marketing API v27.0, both released on 2026-11-04.
Other reference claims retain their existing verification dates.

The two APIs have separate lifetimes even for the same version number. For
example, the [Marketing API version history](https://developers.facebook.com/documentation/ads-commerce/marketing-api/marketing-api-changelog/versions)
lists v25.0 expiration as 2027-02-23, while the Graph API changelog lists
Graph API v25.0 available until 2028-07-29. Marketing v24.0 expired on
2026-11-10 according to its version history, although Graph v24.0 remains
available until 2028-02-18. The Graph changelog's embedded Marketing table
differs for v24 and v25; use the dedicated Marketing history for Marketing
expiry and re-check both sources before migration.

Marketing API v27.0 deprecates the Catalog Batch API in favor of the Catalog
Items Batch API. For eligible ad sets, omitting
`targeting.targeting_automation.individual_setting.device` now enables
cross-device delivery. Set `device` to `0` when the intended targeting must
remain limited to the specified devices and operating systems. The v27 release
also rejects `lookalike_spec.country` and `lookalike_spec.location_spec` on new
Lookalike audience creation.

Read the [Graph API changelog](https://developers.facebook.com/documentation/development/graph-api/changelog),
[Marketing API changelog](https://developers.facebook.com/documentation/ads-commerce/marketing-api/marketing-api-changelog),
and [Marketing API v27.0 changes](https://developers.facebook.com/documentation/ads-commerce/marketing-api/marketing-api-changelog/version27.0)
before relying on version-specific behavior.

Marketing API compatibility can change through versioned releases and
out-of-cycle changes. Before implementation, inspect both the version changelog
and out-of-cycle notices that apply to the requested endpoint family.

## Transport and versioning

Typical base URL:

`https://graph.facebook.com/v{VERSION}`

Explicitly version every Marketing API request: unversioned Marketing API
calls fail. An expired Marketing version may fail or, for eligible unaffected
endpoints, auto-upgrade to the next available version. Do not rely on
auto-upgrade; check the affected-endpoint changelog, monitor
`X-Ad-Api-Version-Warning`, and migrate before expiration. Meta documents an
app setting to disable auto-upgrade in its
[versioning guide](https://developers.facebook.com/documentation/ads-commerce/marketing-api/overview/versioning).

Treat these as independently changeable contracts:

- fields and edges;
- objective/optimization/billing enums;
- placement and targeting schema;
- creative specifications;
- permissions/features and App Review requirements;
- Insights fields, breakdowns, action attribution, and retention;
- deprecated fields and removal dates.

## Marketing API access-tier terminology

Meta's current changelog calls the access program "Marketing API Access Tier."
It uses "Limited Access" and "Full Access" for tier labels. Its 2026-05-04
update lowered the auto-approval threshold to 500 Marketing API calls in 15
days, uses a rolling 500-request error-rate window below 15%, and removed the
screen-recording requirement for tier-upgrade submissions. Confirm current
eligibility in the developer dashboard because these criteria can change
independently of API versions.

## Version-specific v27 behavior

The v27 changelog also removes `meta_moment_maker_spec` from v27 reads and
rejects it on ad set create/update requests. Use the documented `product_type`
parameter on reach and frequency predictions where applicable. Verify each
affected endpoint in the v27 changelog before using fields or parameters that
changed in that release.

## Current-v26 change risk

The v26 changelog removed several delivery-estimate fields for v26+ and
announced cross-version application later in 2026. This is why old response
fields must not be treated as stable just because older SDKs or examples still
contain them.

## Official implementation research

Use official Business SDKs in multiple languages to understand Graph edge/request
composition, token placement, paging cursors, batch requests, media upload
behavior, async Insights jobs, and error-object parsing.

Do not copy SDK version defaults, generated field enums, retry policy, or object
models without checking current reference pages. Generated SDKs can lag newly
introduced or removed fields.
