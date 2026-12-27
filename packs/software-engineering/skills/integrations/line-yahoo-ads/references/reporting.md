# Reporting

Define the analytical question before exporting data.

## Report plan

Record:
- product: Search / Display Auction / Display Guaranteed;
- account;
- reporting level (campaign, ad group, ad, keyword, targeting, placement, etc.);
- date range and timezone;
- metrics and conversions;
- attribution/conversion definition;
- breakdown/dimensions;
- filters;
- output format;
- report generation time.

## Performance reports

Search Ads performance reports can be configured by hierarchy, fields, and aggregation period. Current LINE Ads documentation also distinguishes performance reports from Custom Reports (beta): performance reports reflect delivered-user attributes, while custom reports use configured targeting attributes.

For historical extraction, respect product retention limits. LINEヤフー announced that Search Ads performance report/data retrieval is limited to the 11 years preceding extraction.

## Comparability

When comparing periods across the 2026 LINE/Yahoo unification:
- keep product/account identifiers;
- preserve old product/placement names in raw data;
- map names only in a derived normalization layer;
- note discontinued placements and metric-definition changes;
- do not fill missing historical dimensions with zero.

Search Ads plans to replace the ad asset statistics breakdown "click type"
with "click target" on 2027-01-27, subject to schedule changes. Historical
statistics will also be viewable under the new categories, but their
definitions differ; do not directly compare old and new breakdown values.
This affects the asset association list and asset reports in the specified
management tools, not every Search report.
https://www.lycbiz.com/jp/news/ly-ads/20261216/

On the same scheduled date, all public Search Ads API versions will change
`ReportDefinitionService` for `ACCOUNT_ASSET`, `CAMPAIGN_ASSET`, and
`ADGROUP_ASSET`. For these report types, `getReportFields` will return
`CLICK_TARGET` instead of `CLICK_TYPE`, and `add` will reject `CLICK_TYPE`
in `fields[]`. Discover the supported fields for each report type before
building the report definition; do not replace `CLICK_TYPE` globally or
combine the old and new breakdowns into a single historical series.
https://ads-developers.yahoo.co.jp/ja/ads-api/announcement/261216.html

For large downloads, stream/process incrementally where practical and retain the original export plus report-definition metadata.

LINEヤフー plans to end Shift_JIS downloads from Search Ads and Search Ads
(Shopping) management-tool list screens around late January 2027. This is a
planned change, not a blanket statement about every report export; confirm the
current schedule and use a supported encoding such as UTF-8 for affected
downloads.
https://www.lycbiz.com/jp/news/ly-ads/20261210/

Primary sources:
- https://www.lycbiz.com/jp/column/ly-ads/technique/performance_report/
- https://www.lycbiz.com/jp/manual/line-ads/other_003/
- https://www.lycbiz.com/jp/news/yahoo-ads/20250116/
