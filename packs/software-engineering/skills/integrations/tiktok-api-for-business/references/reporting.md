# Reporting

api_reference_checked_at: 2026-12-11

Current official API-reference navigation uses `v2.0` for Reporting API
endpoints. TikTok launched Reporting API v2.0 on 2026-10-23, consolidating
Basic, Audience, and DSA reports into the Ad Report; the changelog raises the
maximum advertisers per request from 5 to 20 and records new sorting/filtering
and time dimensions, parameter-name changes, and task-status changes. Version
2.0 task-check, download, and cancel endpoints no longer require the redundant
`advertiser_id` parameter. Do not apply v2.0 request shapes or limits to v1.3
without checking the version-specific reference. Sources: [Reporting API v2.0
reference](https://business-api.tiktok.com/portal/docs/reference-reporting/v2.0)
and [official changelog](https://business-api.tiktok.com/portal/docs/changelog/v2.0).

TikTok Reporting API supports synchronous and asynchronous report workflows.

Use synchronous reporting for bounded queries that fit the current endpoint limits. Use asynchronous reporting for larger exports or workflows where the API recommends task creation and download.

## Resolve before querying

- advertiser(s);
- report type;
- data level;
- dimensions;
- metrics;
- date range and timezone semantics;
- attribution settings;
- filters;
- sorting;
- pagination;
- sync vs async mode;
- output/download format.

Do not assume arbitrary dimensions and metrics can be combined. Validate supported dimension/metric/filter combinations from the current report type reference.

## Async workflow

Model async reporting as:

create task -> poll task status -> download output -> persist/stream result -> cancel only when needed

Use bounded polling with backoff and cancellation. Stream downloaded results.

## Data latency

TikTok documents both real-time and offline reporting data. Real-time values can be adjusted later, while offline data is refreshed differently.

Do not treat a freshly queried value as immutable. Record retrieval time and report date window, and design reconciliation where downstream decisions require stable numbers.

TikTok explicitly notes that Reporting API data is intended for reporting; use a more appropriate API such as Automated Rules for automated-control use cases when available.
