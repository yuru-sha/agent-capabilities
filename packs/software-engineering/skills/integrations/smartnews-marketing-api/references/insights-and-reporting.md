# Insights and reporting

Use `GET /api/ma/v3/ad_accounts/{ad_account_id}/insights/{layer}` for
Campaign, AdGroup, or Ad reporting, or
`GET /api/ma/v3/ad_accounts/{ad_account_id}/aggregated_insights/{layer}` for
aggregated reporting. Aggregated Insights supports only `metrics_` fields.

Resolve explicitly: layer, target IDs when needed, date/time range, fields,
metrics, breakdowns, response format, and supported filters. For Insights,
also resolve page size/page and sorting; check each endpoint's own schema.

The caller must explicitly request fields. Do not assume default metric sets.

## Date range

For both endpoints, `since` and `until` must use the same format: either ISO
8601 UTC date-times ending in `Z`, or local dates in `yyyy-MM-dd` format. Local
dates use the ad account's timezone: `since` starts at the beginning of that
day and `until` ends at 23:59:59 on that day; both bounds are inclusive.
Confirm the account timezone before constructing a range.
See the [official API reference and December 2026 changelog](https://ads.smartnews.com/developers).

## JSON and CSV

The Insights endpoint supports `application/json` and `text/csv`.

JSON includes pagination metadata. CSV does not expose the pagination summary.
For multi-page CSV export, set `remove_csv_header=true` after page 1 and
continue until an empty page is returned.

## Breakdown changes

As of September 2026, `target_ids` is optional for breakdown requests and the
general maximum-size restriction was removed; hourly breakdowns remain limited
to 5 IDs. Re-check this rule before implementing hourly reports.

## Large exports

Stream response bodies and incrementally parse/write rows.
