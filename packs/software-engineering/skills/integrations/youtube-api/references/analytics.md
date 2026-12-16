# YouTube Analytics API

verified_at: 2026-10-03

Use Analytics for targeted, interactive queries over authorized channel/content-owner performance data.

## Query model

The core reports query is defined by:

- ids: channel or content-owner scope;
- startDate;
- endDate;
- metrics;
- optional dimensions;
- optional filters;
- optional sort;
- optional row pagination parameters;
- optional currency for supported monetary metrics.

Treat the valid combinations of metrics, dimensions, and filters as a schema that must be verified against the current report documentation.

## Metrics, dimensions, filters

- Metrics are measurements such as views or engagement/revenue measures.
- Dimensions group results, such as day, country, video, device, traffic source, or demographic categories.
- Filters restrict the dataset by supported dimension values.
- Sorting can use dimensions/metrics supported by the query; a leading `-` indicates descending order.

Do not invent a metric/dimension combination because each name exists independently.

The December 2026 revision documents `SHORTS_CONTENT_LINKS` as an
`insightTrafficSourceType` value. Preserve unknown dimension values rather than
discarding their rows; check the [revision history](https://developers.google.com/youtube/analytics/revision_history)
and current dimension reference when categorizing traffic.

## Example intent translation

Intent: "top videos by views for the last 30 days"

Conceptual query:

- ids: authenticated channel;
- dimensions: `video`;
- metrics: `views`;
- date range: last 30 complete/desired days;
- sort: `-views`;
- optional maxResults.

Resolve video IDs to titles with the Data API only if the output actually needs titles.

## Authorization

Analytics requires OAuth. Verify the current required YouTube/Analytics scopes for the chosen query, especially when monetary data is requested.

## Groups

Analytics groups can aggregate supported resource IDs. Use them when they materially simplify repeated analysis, but do not create persistent groups merely for one query if direct filters are sufficient.

## Date/data availability

Analytics data typically has 48–72 hours of processing latency. The requested
`endDate` is effectively limited to the last day for which all metrics in the
query are available. Do not interpret absent recent rows as zero. See the
[data model](https://developers.google.com/youtube/analytics/data_model).

Preserve "no row", zero, null, and unavailable/deprecated metric states distinctly.

The view-count definitions changed in 2026. `views` for video formats includes
co-views when multiple people watch together on a television.
`averageConcurrentViewers` and `peakConcurrentViewers` also include co-viewers.
`engagedViews` excludes co-views and counts playback past the first frame or a
click/tap to play. Record the metric definition when comparing data across the
change. See [YouTube Analytics metrics](https://developers.google.com/youtube/analytics/metrics)
and the [Analytics and Reporting API revision history](https://developers.google.com/youtube/analytics/revision_history).

## Analytics versus Reporting

Choose Analytics when the caller needs ad-hoc, filtered, sorted, targeted answers.

Choose Reporting when the system needs recurring bulk datasets for storage/ETL/warehouse processing.
