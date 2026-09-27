# Published Lists

A Published List is a saved, named filter over your labels — for example, "everything tagged University, except anything also tagged Archived" — that turns into a real, syncable calendar or contacts feed. This is the one thing Radicale (the CalDAV/CardDAV sync server) is used for beyond ordinary phone sync — see [Architecture](Architecture) for why the rest of the app doesn't touch it directly.

A List covers exactly one kind of thing — tasks, events, or contacts — and today it's **read-only**: changes made through the synced feed don't flow back into the app (two-way sync is a possible future direction, not implemented).

## Sharing a list

Every List has one of three states:

- **Private** (the default) — reachable only by whoever already has your shared Radicale/CalDAV account credentials.
- **Public** — everything Private gets, plus a standalone, unguessable link served directly by the app, with no login and no Radicale account needed at all — this is the actual "share with a friend" case. The link works even if you don't have Radicale configured, since the feed is generated fresh on every request straight from your label filter.
- **Archived** — paused. The underlying feed stops serving, but the List's name and filter are kept, so turning it back on needs no reconfiguring.

A public link, once generated, keeps its address even if you later switch the List back to private and then public again — so a link you've already shared doesn't silently break and re-break. Switching away from Public simply makes it stop resolving until you switch it back.

## Managing lists

Create, toggle visibility, or delete a List from Settings — there's no "edit" for a List's filter or type once created; delete and recreate it instead. Deleting a List is the one place in this feature that's a genuine, permanent removal — it also tears down the underlying Radicale collection.
