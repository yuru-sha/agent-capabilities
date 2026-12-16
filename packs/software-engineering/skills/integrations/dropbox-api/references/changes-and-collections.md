# Changes, cursors, pagination, and batching

verified_at: 2026-10-03

Partial official-source check on 2026-12-11: checked the current `list_folder`
reference and [Detecting Changes guide](https://docs.dropboxapi.com/dropbox-api/docs/detecting-changes.md) only. This did not re-verify the rest of this file or the other references; `verified_at` remains 2026-10-03.

## list_folder cursor model

Use `/files/list_folder` for initial traversal and retain its cursor. Continue
with `/files/list_folder/continue` while `has_more` is true.

Dropbox states that a folder cursor can expire if unused for an extended time.
On a `409 reset` error, start a new `/files/list_folder` traversal to obtain a
fresh cursor. Reconcile the completed new traversal with locally stored state,
including entries removed while the old cursor was invalid. A `409 path` can
instead indicate that the folder was deleted; handle it separately. Always
persist the latest cursor returned by a continuation call, even when it returns
no entries. If you need only a starting cursor for future changes,
`/files/list_folder/get_latest_cursor` avoids an initial traversal.

See the [official Detecting Changes guide](https://docs.dropboxapi.com/dropbox-api/docs/detecting-changes.md) and the [`list_folder` API reference](https://docs.dropboxapi.com/dropbox-api/api-reference/user-endpoints/files/list-folder.md).

For incremental change tracking:

1. perform an initial scan or obtain the appropriate starting cursor;
2. persist the cursor only after the application has durably processed the corresponding page;
3. later call the continuation endpoint with that cursor;
4. process additions, modifications, moves/deletions as represented by current metadata/tombstone semantics;
5. persist the new cursor.

Treat cursors as opaque. Never parse or manufacture them.

Folder cursors track file changes, not sharing-setting changes or other metadata
changes. A continuation also does not report path changes that only alter case.
Use the appropriate sharing APIs or team event mechanisms when those changes
matter; do not treat an unchanged folder cursor as proof that permissions are
unchanged. For interactive change detection use `list_folder/longpoll`, and for
background notifications consider webhooks followed by cursor continuation.
See the [Detecting Changes guide](https://docs.dropboxapi.com/dropbox-api/docs/detecting-changes.md)
and [`list_folder/continue` reference](https://docs.dropboxapi.com/dropbox-api/api-reference/user-endpoints/files/list-folder-continue.md).

## Processing guarantee

Choose an application-level delivery model deliberately:

- at-least-once processing is usually simpler: process page, commit local state,
  then persist cursor;
- exactly-once effects require idempotent local writes or deduplication and
  cannot be obtained merely from a Dropbox cursor.

Do not advance a cursor before durable local processing if losing changes would
be unacceptable.

## Collection pagination

Many sharing/team endpoints use cursor + continuation families independent of
`files/list_folder`. Follow each endpoint's own response shape and continue
until exhausted.

Do not assume:

- every endpoint uses `has_more`;
- all cursors share one type;
- page size defaults or maximums are stable.

## Sorting

Do not rely on undocumented server order. If the product requires a stable
presentation order, sort after collection using explicit keys. For very large
collections, use bounded-memory/external sorting or downstream storage rather
than accumulating all entries in memory.

## Batching

Prefer batch endpoints when they reduce API calls and preserve acceptable
failure semantics. A batch response can contain mixed per-item success and
failure; do not treat HTTP success as proof that every entry succeeded.
