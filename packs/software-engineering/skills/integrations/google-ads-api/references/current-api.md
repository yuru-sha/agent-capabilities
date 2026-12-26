# Current Google Ads API

Baseline checked: 2026-10-05. Version and lifecycle status rechecked: 2026-12-11. Other reference claims were not re-verified in that check.

## Source priority

Use these official sources in this order:

1. Google Ads API release notes: https://developers.google.com/google-ads/api/docs/release-notes
2. Versioned API reference: https://developers.google.com/google-ads/api/reference/rpc
3. Guides: https://developers.google.com/google-ads/api/docs/start
4. Fields/GAQL reference and Query Builder: https://developers.google.com/google-ads/api/fields/overview
5. Deprecations and sunset guidance linked from the release notes.

Do not treat blog posts, generated client code from an older dependency, examples pinned to older versions, or search snippets as stronger than the current official reference.

## Version and lifecycle snapshot

On 2026-12-11, the latest documented major line is Google Ads API v26, with
v26.3 released on 2026-12-09. The official timetable lists tentative sunsets
of November 2027 for v26 and August 2027 for v25; these month-level dates
may change. Google recommends new integrations start with v26.

Minor releases update their major line and share its sunset date. The API routes
requests to the latest minor version of a major line. It does not support
pinning a specific minor version.

Confirm the current supported versions and sunset dates before implementation.
Match code, REST paths, generated clients, field metadata, and resource schemas
to the same major version.

Official sources:
- [Google Ads API release notes](https://developers.google.com/google-ads/api/docs/release-notes)
- [Version sunset timetable and lifecycle rules](https://developers.google.com/google-ads/api/docs/sunset-dates)

## Version-sensitive areas

The API version is a time-sensitive baseline, not a durable compatibility
guarantee. Re-check it before implementation.

Re-check these areas before relying on memory:

- campaign types and channel subtypes;
- bidding strategy fields and goals;
- Performance Max, Demand Gen, App, Shopping, and asset automation features;
- conversion goals and lifecycle/customer acquisition schemas;
- ad and asset types;
- reporting fields, metrics, segments, and compatibility;
- planning and audience insight services;
- synthetic/AI-generated content declarations;
- YouTube/video upload integration exposed through Google Ads API;
- deprecated fields and sunset versions.

## Upgrade discipline

When upgrading:
1. read the release notes between the source and target versions;
2. identify removals, replacements, renamed fields, enum changes, and behavior changes;
3. regenerate or upgrade client libraries if used;
4. validate GAQL fields against the target version;
5. run `validate_only` or non-delivering test mutations where supported;
6. verify report parity and mutation results against representative accounts.

Do not mix examples from different major versions in one implementation.
