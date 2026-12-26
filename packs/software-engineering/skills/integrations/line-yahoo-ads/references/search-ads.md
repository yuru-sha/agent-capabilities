# Search Ads trafficking

Use Search Ads for text ads triggered by user search queries on Yahoo! JAPAN search results.

## Resolve before entry

- advertising account and billing readiness;
- campaign objective/type and campaign name;
- daily/total budget where supported;
- schedule;
- ad group structure;
- keywords, match behavior, and exclusions;
- bids/bidding strategy;
- targeting settings supported by the current UI;
- ad text/assets and landing URL;
- tracking parameters and conversion measurement;
- initial status.

The current LINEヤフー guide describes the practical setup flow as campaign -> ad group -> keywords -> ad creation, followed by funding/review steps before delivery.

Since 2026-12-15, Search Ads supports the shared measurement tag and the new
Conversion API. Search uses data sent through this API for conversion
measurement, not audience-list accumulation. Check the Search-specific
required parameters and migration guidance before changing an existing setup;
the older tags and Conversion API remain available.
https://www.lycbiz.com/jp/news/ly-ads/20261208/

For Search Ads (Shopping), the search-linked Shopping product supports
ad-group-level geographic targeting by prefecture, municipality/county, or
ward as of 2026-12-16. Radius targeting is not supported; location bid
adjustments do not apply when the campaign uses automatic bidding.
https://www.lycbiz.com/jp/news/ly-ads/20261202-01/

For that Shopping product, `{device}` now returns `SMARTPHONE`, `TABLET`, or
`DESKTOP` instead of `m`, `t`, or `c`; `{account}` was added. Account for this
2026-12-16 change in tracking and historical interpretation rather than
assuming it applies to every Search Ads product.
https://www.lycbiz.com/jp/news/ly-ads/20261118/

## Safety

- Keep naming stable enough to reconcile UI objects with reports and bulk sheets.
- Validate destination URLs and tracking parameters before enabling.
- Treat keyword/match-type changes as delivery-affecting changes, not cosmetic edits.
- Confirm review state after material ad/URL edits.
- Do not increase bids or budgets merely to resolve lack of delivery unless explicitly requested.

Primary sources:
- https://www.lycbiz.com/jp/service/ly-ads/searchads/
- https://www.lycbiz.com/jp/ebook/ly-ads/searchads/usermanual/
