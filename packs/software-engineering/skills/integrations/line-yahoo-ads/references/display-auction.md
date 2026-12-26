# Display Ads (Auction) trafficking

Display Ads (Auction) is the unified auction-based display offering across LINE, Yahoo! JAPAN, and related inventory.

## Core hierarchy

Treat the common operational structure as:

Account -> Campaign -> Ad Group -> Ad

Current LINE Ads manuals describe:
- campaign: objective, delivery period, optional campaign budget;
- ad group: targeting, placements, optimization/bidding, daily budget;
- ad: parent campaign/ad group, format/media, title/description, destination URL, status.

## Resolve before entry

- objective and conversion/optimization event;
- campaign dates and budget ownership;
- audience/demographic/location/placement targeting;
- automatic vs selected placements;
- bid strategy and bid/target values;
- daily budget;
- image/video/app/product-feed assets;
- destination and tracking;
- review/policy requirements;
- initial status.

For chat-directed ads, the Business Manager and LINE Official Account must be
verified and connected to the display ad account. Create an automated response
scenario, then use a chat-directed responsive ad in a chat-directed or
friend-addition campaign. Scenario messages are subject to ad review.
https://www.lycbiz.com/jp/news/ly-ads/20261111-02/

## Current-platform caution

Some indexed manuals still carry the "LINE広告" title. Use them only to interpret behavior that remains in LINEヤフー広告, after checking current product notices and the management UI. The separate LINE Ads service stopped delivery in Japan on 2026-10-26, including API creation and editing. Do not use its legacy tools or API to manage current campaigns.

Do not hard-code placement lists from an old manual. LINE VOOM delivery ended on 2026-09-30. Historical performance remains available in performance reports.

Primary sources:
- https://www.lycbiz.com/jp/service/ly-ads/displayads-auc/
- https://www.lycbiz.com/jp/manual/line-ads/ad_001/
- https://www.lycbiz.com/jp/manual/line-ads/ad_002/
- https://www.lycbiz.com/jp/manual/line-ads/ad_005/
- https://www.lycbiz.com/jp/news/line-ads/20261026/
- https://www.lycbiz.com/jp/news/ly-ads/20260730/
