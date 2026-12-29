# Resource and mutation model

## Resource model

Google Ads API exposes account, campaign, ad group, ad, asset, criterion, bidding, conversion, audience, budget, billing, recommendation, planning, and reporting resources through versioned services.

Do not reduce every campaign type to one fixed hierarchy. Resolve the dependency graph from the requested campaign/channel type and the current version reference.

Typical delivery dependencies can include:
- customer/account context;
- campaign budget;
- campaign;
- ad group or asset group;
- targeting/criteria;
- assets and asset links;
- ads;
- conversion goals and bidding configuration.

Some campaign types use different resource combinations.

## Mutation choices

Use resource-specific mutate methods when working within one resource family and the method contract is sufficient.

Use `GoogleAdsService.Mutate` when a single request benefits from mixed operation types or temporary resource IDs across related objects.

Official mutation overview:
https://developers.google.com/google-ads/api/docs/mutating/overview

## Update semantics

For updates:
- read the current resource when needed;
- set only intended fields;
- use the explicit update mask required by the service/client;
- never send broad masks merely to make an update succeed;
- do not silently overwrite user-managed fields.

For removals, verify whether removal is reversible and whether child/dependent resources remain queryable.

## Temporary IDs

Temporary resource IDs can connect dependent creates in one mutate request or batch job. Keep them unique within the request/job and map them back to returned real resource names.

Do not persist temporary IDs as durable identifiers.

## validate_only

Where a request exposes `validate_only`, use it for risky or structurally complex writes before execution. Validation does not prove policy approval, delivery eligibility, budget sufficiency, or future state.

## Partial failure

By default, a mutate request may fail atomically when any operation is invalid. Where supported, `partial_failure=true` allows independent valid operations to commit while failures are returned separately.

Use partial failure only when successful operations are safe without failed siblings.

Avoid it for tightly dependent operation sets unless the documented dependency semantics make partial execution acceptable. A failed parent referenced by temporary ID can cause dependent child operations to fail as well.

Official guidance:
https://developers.google.com/google-ads/api/docs/best-practices/partial-failures

## Delivery safety

For campaign/ad creation:
- create the minimum required resources;
- prefer paused state where supported;
- verify budget, bidding, targeting, schedules, URLs, tracking, creatives/assets, conversion goals, and policy/review readiness before enabling;
- confirm both object status and relevant parent status.

Starting in January 2027, Search campaigns (including AI Max for Search)
reject creation or updates of campaign-level `CampaignCriterion.language`
with `ContextError.OPERATION_NOT_PERMITTED_FOR_CONTEXT`. Omit these operations
from Search mutation plans to avoid invalidating otherwise valid atomic
requests. Existing Search language criteria remain queryable and removable
via `CampaignCriterionService`, but no longer control serving; removal is
optional. Search ad serving determines language automatically from creatives,
landing pages, and user preferences. Performance Max still supports manual
language criteria for non-Search channels; do not remove them globally.
[Feature deprecations](https://developers.google.com/google-ads/api/docs/deprecations)
and [language targeting criteria](https://developers.google.com/google-ads/api/docs/targeting/criteria#language_targeting_criteria).

For new Demand Gen video responsive ads created in v26, the
`OVERLAY_TEXT_ON_VIDEOS` ad-level asset automation defaults to `OPTED_IN`;
earlier versions default to `OPTED_OUT` for new ads and return `UNKNOWN` for
this type when queried. Check the intended creative treatment and configure
`ad_group_ad_asset_automation_settings` accordingly instead of assuming
version-independent defaults.
[Release notes](https://developers.google.com/google-ads/api/docs/release-notes#v26-2-2026-11-11)
and [asset automation settings](https://developers.google.com/google-ads/api/docs/assets/asset-automation-settings).

A successful mutate response does not mean the ad is approved or delivering.
