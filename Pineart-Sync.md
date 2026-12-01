# Syncing Pineart

From version 5.1.5, Curodav can follow a Pineart collection through Syncthing. Pineart's data folder is copied to the server, and Curodav brings what is new into Art. Curodav only reads that folder.

## What you need

- Curodav 5.1.5 or newer with the Library switched on.
- Syncthing on the Curodav server (`curodav-ctl` installs it) and on the computer that holds Pineart's data.
- Pineart's data folder, which holds `db.sqlite3` and `images/`.

Pineart's backup export (a zip file) cannot be used. Share the data folder itself.

## Set it up

1. In Curodav, open Settings, then Connections, and switch on Syncthing under Computers.
2. Copy the server's device ID and add it as a remote device in Syncthing on your computer.
3. Back in Curodav, accept your computer.
4. In Syncthing on your computer, add Pineart's data folder, set its folder type to Send Only and share it with the server.
5. In Curodav, accept the offered folder as Pineart.

The server takes this folder as receive only. When a transfer finishes, the import starts within about a minute.

## What comes over

New pictures, keywords, boards, links and graph rules are added. A change made in Pineart comes over unless the same thing was also changed in Curodav.

Deletions in Pineart are not carried over, and Pineart's password is never taken.

## Import once, without Syncthing

If the folder is already on the server, run this from Curodav's `webapp` folder, with the app's Python environment:

```bash
python -m src.art_import /path/to/pineart-data --dry-run
```

Check the report, then run it again without `--dry-run`. Pass `--database` if your database is not in the default place. It is safe to run more than once.
