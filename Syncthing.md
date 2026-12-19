# Syncthing

Curodav runs its own Syncthing on the server. It brings folders from your computer or phone to the server, and back, without any cloud in between. You set it up in Settings, Connections, and the browser never talks to Syncthing itself.

Curodav never shares a folder you did not choose, and never shares the whole tree.

## Pair a computer or phone

1. Install Syncthing on the computer or phone. `curodav-ctl` and the Docker image install it on the server for you.
2. In Curodav, open Settings, Connections, and switch on Syncthing under Computers.
3. Copy the server's device ID and add it as a remote device in Syncthing on your computer.
4. Back in Curodav, accept your computer.

## Share a folder

In Syncthing on your computer, share a folder with the server. Curodav offers it in Settings, Connections, and you accept it as one of these:

| Accept it as | It lands in | Direction |
|---|---|---|
| Music | Sound's music folder | Both ways |
| Videos | Plack's videos folder | Both ways |
| Books | Plack's books folder | Both ways |
| Notes | α, with your notes | Both ways |
| Photos | Captures' photos folder | From the device only |
| Pineart | Pineart's own data | From the device only |
| A volume | A volume of its own, with the next letter | Both ways |

When a transfer finishes, Curodav takes in what is new by itself: songs appear in Sound, books in Plack, notes in the Notebook, photos in Captures.

What a sync deletes or replaces on the server is kept for 30 days, in case a computer sends a mistake.

## When Curodav moves files

An update sometimes moves files to a new place, as when books left the Calibre library. To Syncthing, a file that leaves a shared folder looks deleted, and it would delete it on your other devices too. So while files move, Curodav pauses every Syncthing folder that holds them, both its own on the server and the Syncthing on the same computer.

- A folder whose place moved follows it, and syncs again by itself.
- A folder that lost files stays paused. The bell tells you which one and why, and Settings, Connections shows it as "Paused: files moved".
- Check that the files are where you expect them, then choose Resume syncing in the folder's ⋯ menu. For the Syncthing on your computer, resume the folder in Syncthing itself.

## Share α with a device

α, your own volume, can go the other way. In Settings, Connections, offer it to a paired device, and Syncthing on that device asks where to keep it. A device that had Home before 5.7.1 keeps the same Syncthing folder, which now holds α.

## Notes through Syncthing

A Notes folder waits 30 seconds after a change before syncing and sends the newest files first, so a note you are writing is not sent at every keystroke. Temporary and lock files, `.DS_Store`, `Thumbs.db`, `metadata.db` and `.opf` files are never synced. A conflict copy that Syncthing makes becomes a version of its note. See [Notes](Notes).

## Bringing a Pineart collection

Curodav can follow a collection kept by the stand-alone Pineart app. Share Pineart's data folder, the one that holds `db.sqlite3` and `images/`, as Send Only, and accept it as Pineart. A zip from Pineart's backup export cannot be used.

New pictures, keywords, boards, links and graph rules come over, and a change made in Pineart comes over unless the same thing was changed in Curodav. Deletions are not carried over, and Pineart's password is never taken.

If the folder is already on the server, import it once instead, from Curodav's `webapp` folder:

```bash
python -m src.art_import /path/to/pineart-data --dry-run
```

Check the report, then run it again without `--dry-run`. It is safe to run more than once.

## Versions of Syncthing

Curodav works with Syncthing 1.x and 2.x. The notes options were checked against 2.2.0.
