# Offline-first editing & sync

Install Curodav as a PWA (an installable web app) and it opens with no network at all, using a local copy of your data. You can create, edit, schedule, and complete things while offline; changes queue up and sync automatically once you're back online, with a small status indicator (offline / syncing / pending changes / synced) so you always know where things stand. No action is required to trigger a sync — it just happens.

This is purely additive: the plain browser-tab experience (no install, no offline support) is untouched and works exactly as it always has, fully online.

## How conflicts are handled

Every offline edit is recorded field by field, not as a whole-row change — so if two devices edit *different* fields of the same task while both offline, both edits survive; there's nothing to actually conflict about. Each field's edit carries a timestamp from a clock that stays consistent across devices even without them ever being online at the same time, and the newer edit to a given field wins.

Two situations get special handling, because a plain "newest wins" rule isn't quite right for them: two devices both moving the same calendar event while offline, and two devices both trying to assign a task to different projects while offline (only one project per task is allowed). In both cases, one side still wins automatically — nothing is ever blocked waiting for a decision — but the value that lost gets recorded as an inspectable conflict under Settings > Data & Maintenance, where you can restore it or dismiss it.

## Deletions

Deleting something offline doesn't remove it immediately — it's marked, and actually cleaned up only after a configurable retention window (90 days by default) once everything is confirmed synced. This is what lets an edit that arrives late still "win" against a deletion made on another device, if it's genuinely newer.

## What's explicitly not supported

Real-time collaborative editing and multi-user sharing aren't goals here — this is a single-user app, and the field-level conflict handling above is sufficient for one person syncing across their own devices, without needing anything more elaborate.
