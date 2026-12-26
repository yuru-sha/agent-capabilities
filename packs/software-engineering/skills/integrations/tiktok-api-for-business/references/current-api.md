# Current API and source priority

checked_at: 2026-12-11

## Source priority

1. Current official TikTok API for Business documentation and API reference.
2. Current official migration guides, deprecation notices, changelog, and return-code documentation.
3. Official SDKs and samples for protocol clarification.
4. Third-party material only as a discovery aid.

The current official API reference identifies `v2.0` as the current API version.
TikTok's v2.0 Marketing API documentation is incremental: the overview says
that more endpoints were updated than the categories with new or significantly
revised guides. Do not infer availability or compatibility from the guide
index; check each endpoint's version-specific reference and migration
requirements.

The official Marketing API overview warns that, starting 2027-01-01, the
v1.3 Legacy Manual Flow campaign creation/copy and child ad group/ad creation
routes will stop supporting non-Search campaigns with Sales, App Promotion, and
Lead Generation objectives. Migrate affected flows to Upgraded Smart+ APIs. See the
[Marketing API overview](https://business-api.tiktok.com/portal/docs/marketing-api/v2.0)
and the [official changelog](https://business-api.tiktok.com/portal/docs/changelog/v2.0).

Targeted check on 2026-12-27: TikTok publishes a separate
[v1.3 breaking-changes and deprecation timeline](https://business-api.tiktok.com/portal/docs/breaking-changes-and-deprecation-timeline/v1.3)
covering upcoming and effective changes. Consult it and the
[v1.3 What's New page](https://business-api.tiktok.com/portal/docs/whats-new/v1.3)
in addition to the v2.0 changelog; neither version's changelog is a complete
substitute for the other. This check does not re-verify all bundled claims.

The same timeline states that the sandbox environment and its accounts were
deprecated on 2026-12-01. TikTok directs developers to create dedicated test
accounts in the production environment instead; treat these as real accounts
and avoid unintended delivery or spending.

Primary documentation:
- https://business-api.tiktok.com/portal/docs/api-reference/v2.0
- https://business-api.tiktok.com/portal/docs/changelog/v2.0
