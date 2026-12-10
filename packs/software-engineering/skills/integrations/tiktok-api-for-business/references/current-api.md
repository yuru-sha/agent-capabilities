# Current API and source priority

verified_at: 2026-12-11

## Source priority

1. Current official TikTok API for Business documentation and API reference.
2. Current official migration guides, deprecation notices, changelog, and return-code documentation.
3. Official SDKs and samples for protocol clarification.
4. Third-party material only as a discovery aid.

The current official API reference identifies `v2.0` as the current API version.
TikTok's v2.0 Marketing API documentation remains incremental: guides focus on
materially changed categories, and the API reference may omit endpoints that
only require a version-path update. Do not infer that an endpoint absent from a
v2.0 guide is unavailable in v2.0; check its endpoint-specific path and
migration requirements.

The official Marketing API overview warns that, starting 2027-01-01, the
v1.3 Legacy Manual Flow campaign creation/copy and child ad group/ad routes
will stop supporting non-Search campaigns with Sales, App Promotion, and Lead
Generation objectives. Migrate affected flows to Upgraded Smart+ APIs. See the
[Marketing API overview](https://business-api.tiktok.com/portal/docs/marketing-api/v2.0)
and the [official changelog](https://business-api.tiktok.com/portal/docs/changelog/v2.0).

Primary documentation:
- https://business-api.tiktok.com/portal/docs/api-reference/v2.0
- https://business-api.tiktok.com/portal/docs/changelog/v2.0
