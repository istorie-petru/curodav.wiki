# Moving from 5.4.0

Version 5.4.1 makes the files on disk the truth and retires Radicale. Most of it happens by itself during the update, after a backup. This page says what changes, so nothing surprises you.

## Before you update

- The server must run Debian 13. On Debian 12, `curodav-ctl` and `curodav-update` stop with a message.
- Run `sudo curodav-ctl update --dry-run` first. It tries the new migrations on a copy of your database and changes nothing.
- Make sure the disk has room for a second copy of your books for a moment, if they are in a Calibre library on another disk.

Then update as usual with `sudo curodav-update`. An old `curodav-ctl` hands over to the new one, which fetches its parts once. If GitHub cannot be reached at that moment, it says so, changes nothing, and `sudo curodav-ctl self-update` finishes the job later.

## What the update does

### Server commands

Commands are now `curodav-ctl PART ACTION`, and the old flag forms are gone (see [Older commands](curodav-ctl-Reference#older-commands)). After the first update, `curodav-ctl adopt` runs once by itself. It reads how the server is really set up, including what was done by hand: the domain, the tunnel that actually runs, every host the tunnel routes to Curodav and the web apps' addresses. It writes that into `deploy.env`, which is the only thing it changes, and prints what it found.

### Notes become files

Migration 172 writes every note as its own Markdown file in `C:/Notes/<space>/<tag>/<title>.md` and removes the read-only copies the earlier file tree kept. From then on, the file is the note. See [Notes](Notes).

### Books leave Calibre

Migration 173 runs only where a Calibre library is set. It moves each book's files and cover into a plain `Author/Title` folder of `C:/Books`, keeps the conversions and OCR made for them, and puts Calibre's `metadata.db` and `.opf` files in the Bin. Editions, reading progress, highlights, OPDS and Plack carry on unchanged. Anything else left in the old library folder stays there.

A computer that still runs Calibre on a synced copy of that folder loses its files: there is one copy of each book now, in Curodav.

### The explorer becomes volumes

The explorer's root lists volumes instead of Collections and Home. C: is the old Collections, and each of its folders now takes only its own kind of file. Your Home folder becomes the volume D: Home, and folders shared through Syncthing follow as E: and on. Notebook, Library, Feeds, Contacts, Finance and Accounts have their own pages again. See [Files and volumes](Files-and-Volumes).

### Radicale is retired

Curodav no longer uses Radicale or DAVx5. Curodav Mini carries contacts and the calendar, and can write a read-only copy of them into Android.

On a curodav-ctl server, the update retires Radicale once by itself:

- Items changed on a phone through DAVx5 that Curodav does not have are brought in. Older ones that are missing are written to `radicale-leftovers.ics` and `.vcf` in the backup folder for you to check.
- `/srv/radicale` is archived into the backup folder and kept on disk.
- The Radicale service is stopped and removed, and nginx drops its `/radicale/` route.

The `CC_RADICALE_*`, `CC_SYNC_INTERVAL` and `CC_*_COLLECTION` variables are ignored and can be deleted from `.env`. A published list keeps its public read-only link; a private one has no link any more.

On Docker, bring in what a phone changed with:

```bash
docker compose run --rm app python -m src.radicale_import /path/to/collections
```

### Scheduled payments are gone

Finance and Purse no longer have scheduled payments. Any you made stay in the database, hidden.

## After the update

- Open the Explorer and check C:/Notes and C:/Books.
- Pair the phone apps again only if one says so. Mini needs the contacts permission once for the copy into Android.
- `sudo curodav-ctl status` shows every part.

If something is wrong, `sudo curodav-ctl revert` goes back to 5.4.0 and puts the database back as it was. It does not move files back: the notes written into `C:/Notes` and the books moved into `C:/Books` stay where they are. That is why the dry run comes first.
