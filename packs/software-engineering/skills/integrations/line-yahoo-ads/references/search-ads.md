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

## Safety

- Keep naming stable enough to reconcile UI objects with reports and bulk sheets.
- Validate destination URLs and tracking parameters before enabling.
- Treat keyword/match-type changes as delivery-affecting changes, not cosmetic edits.
- Confirm review state after material ad/URL edits.
- Do not increase bids or budgets merely to resolve lack of delivery unless explicitly requested.

Primary sources:
- https://www.lycbiz.com/jp/service/ly-ads/searchads/
- https://www.lycbiz.com/jp/ebook/ly-ads/searchads/usermanual/
