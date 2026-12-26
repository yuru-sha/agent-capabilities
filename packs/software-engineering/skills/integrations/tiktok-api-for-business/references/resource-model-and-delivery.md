# Resource model and delivery

## Core hierarchy

For manual advertising, model the common ownership chain explicitly:

Advertiser -> Campaign -> Ad Group -> Ad

Do not assume every workflow maps identically to that shape. Upgraded Smart+ has dedicated campaign/ad-group operations and compatibility behavior.

## Migration notice

TikTok's official Marketing API overview states that from 2027-01-01, v1.3
Legacy Manual Flow create/copy and ad-group/ad creation endpoints no longer
support non-Search campaigns with Sales, App Promotion, or Lead Generation
objectives. Migrate affected workflows to Upgraded Smart+ APIs. Do not infer
that this change applies to Search campaigns or other workflows. See the
[official notice](https://business-api.tiktok.com/portal/docs/marketing-api/v2.0).

The following v1.3 changes were checked on 2026-12-27 against TikTok's
[breaking-changes timeline](https://business-api.tiktok.com/portal/docs/breaking-changes-and-deprecation-timeline/v1.3):

- Since 2026-12-07, creating Upgraded Smart+ App Install or App Retargeting ad
  groups for apps eligible for Attribution Source Optimization requires
  `app_attribution_source` and `app_data_source`. Check
  `is_attribution_flex_enable` via `/app/list/` or `/app/info/`, then use
  `/tool/available/attribution_source/` to find valid configurations.
- Since 2026-11-21, affected creation, modification and copy requests targeting
  Singapore require completed ad-account business verification. Check
  `/account/verification/status/` with `advertiser_id`.
- From 2027-01-15, campaign-level customized posts for GMV Max are being
  sunset. Migrate to shop-level customized posts and omit
  `custom_anchor_video_list` on campaign create/update; the old retrieval
  endpoint and listed response fields are also being removed.
- From 2027-02-28, use `/campaign/gmv_max/status/update/` rather than
  `/campaign/status/update/` to enable, disable, or delete GMV Max campaigns.

For active Upgraded Smart+ campaign capacity, TikTok introduced
`/smart_plus/campaign/quota/get/` on 2026-12-18; consult the current endpoint
contract rather than assuming a fixed quota. Source:
[v1.3 What's New](https://business-api.tiktok.com/portal/docs/whats-new/v1.3).

## Plan resources first

For each requested operation mark resources as:

- create
- reuse
- update
- copy
- enable/disable
- not_required

Resolve dependencies before mutation.

## Campaign and ad-group concerns

Verify current endpoint-specific support for:

- objective / campaign type;
- Manual vs Upgraded Smart+;
- budget strategy and budget ownership;
- placements and automatic search placement;
- targeting and Smart Targeting;
- optimization/conversion event;
- bidding and bid limits;
- attribution settings;
- schedule and timezone;
- catalog/product dependencies;
- app/web destination;
- operation status.

## Lifecycle safety

- Prefer inactive/disabled creation when the API supports it and activation was not explicitly requested.
- Do not infer delivery from operation status alone.
- Diagnose parent status, review state, account status, schedule, budget, targeting, creative readiness, identity authorization, and billing/funding constraints.
- Treat deprecated Legacy Smart+ and deprecated ad formats as migration work, not as preferred implementation paths.
- Re-read affected objects after writes.
