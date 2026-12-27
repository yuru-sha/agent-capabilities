# Current SmartNews Marketing API

verified_at: 2026-10-05
openapi_version: 3.0.9 (checked 2026-12-27)
base_url: https://ads.smartnews.com/

The 2026-12-27 check covered the official version, changelog, and Insights and
Aggregated Insights date parameters. It did not re-verify all endpoint details
across the bundled references.

## Source priority

1. Current SmartNews Marketing API docs and downloadable OpenAPI definition.
2. SmartNews changelog and official help.
3. Existing implementation behavior only when still consistent with the current contract.

## Version policy

Marketing API v3 is current. v2 has been fully disabled; `/api/ma/v2/*`
returns `410 Gone`.

v3 introduced pagination behavior for Insights and Campaign / AdGroup /
Ad collection endpoints. Never port v2 collection assumptions into new code.

## Known 2026 changes

- January: v3 released; pagination added to major list/Insights endpoints; CSV Insights supported.
- April: Catalog and ProductSet APIs added for allowlisted developer apps.
- May: OAuth token issuance rate limit documented; tokens remain valid for 24 hours.
- July: v2 fully disabled.
- September: Insights breakdown `target_ids` became optional; non-hourly maximum removed while hourly remains limited to 5 IDs.
- October: ProductSet creation gained the optional `return_existing_if_duplicate` parameter. When enabled and a matching product set already exists, the API returns it with status `200` instead of creating a duplicate.
- December: Insights and Aggregated Insights accept `yyyy-MM-dd` dates interpreted in the ad account timezone, inclusive at both ends; `since` and `until` must use the same format. Existing UTC ISO 8601 date-time requests remain supported.

Source: [official Marketing API OpenAPI documentation and changelog](https://ads.smartnews.com/developers).

## Base families

- OAuth: `/api/oauth/v1/*`
- Marketing API: `/api/ma/v3/*`
- Business/catalog external APIs: `/api/bm-external/v1/*`

Do not assume all features are available to every developer app or region.
