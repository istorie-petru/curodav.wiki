# Files and volumes

Every file Curodav keeps is a real file on the server disk. The explorer shows them as volumes, like the drives of a computer, and the database only indexes them. If you rename, move or delete a file on disk or through Syncthing, Curodav follows the change.

## The volumes

The explorer's root lists the volumes and the Bin.

| Volume | What it holds |
|---|---|
| C: | Curodav's own managed volume. Each folder takes only its own kind of file |
| D: Home | Your own files, of any kind |
| E: and on | Folders a computer or phone shares with the server through Syncthing |

The letters can start at C: like Windows (the default), at A:, or be Greek letters. Choose in Settings, Appearance, Volume names. The first volume shows only its letter; the others show their letter and name.

## The managed volume

Each folder of C: belongs to an app, and a file dropped there is taken in by that app. A PDF dropped in Articles becomes an article in the Library; a song dropped in Music shows in Sound.

| Folder | Takes | Used by |
|---|---|---|
| Books | EPUB, PDF, MOBI, AZW3, FB2, comics (CBZ, CBR, CB7), DjVu, Word, OpenDocument, RTF, text | Library and Plack |
| Articles | PDF, EPUB, HTML, Word, OpenDocument, RTF, text, DjVu | Library |
| Notes | Markdown (`.md`) | Notebook and Mini |
| Music | MP3, FLAC, WAV, Ogg, Opus, M4A, AAC and `.lrc` lyrics | Sound |
| Videos | MP4, MKV, WebM, MOV and `.srt` or `.vtt` subtitles | Sound and Plack |
| Pictures | JPEG, PNG, WebP, GIF, AVIF, BMP, SVG | Pineart |
| Photos | Pictures, HEIC and phone videos | Captures |
| Maps | Map folders and finished maps: YAML, JSON, SVG, PDF, PNG, JPEG, WebP, `.bib` | Atlas |
| Templates | Any file | New file from a template |

Inside these folders you can make, rename, move and delete folders of your own, and they take the same kinds of file. Only the top folders keep their names. A file of the wrong kind is refused with a message that says where it belongs.

## Your own volumes

Home is yours: any file goes there, in any folder. Curodav's Syncthing can offer Home to a paired device by itself, from Settings, Connections.

Any other folder a paired computer or phone shares can become a volume of its own. Accept it in Settings, Connections, and it shows in the explorer with the next letter. Curodav never shares a folder you did not choose. See [Syncthing](Syncthing).

## Opening and adding

Everything opens inside the explorer: a book in the reader, a note over the page, a picture in the viewer, a song or film in the player, and a text or code file in a code editor. A double click always opens.

There is no add button in the explorer header. Right click inside a folder, or on a folder row, and New offers only what that folder can hold: a note in Notes, books in Books, a folder or a file from a template in Home. On a phone, a long press gives the same menu. You can also drop files onto a folder.

A folder shows an info pane with its kind and size. The tree on the left loads folders as they open, remembers which ones were open and works with the keyboard.

## The Bin

A deleted file goes to the Bin, at the end of the root. Each item keeps a note of where it came from, so Restore puts it back. A note put back from the Bin comes back as a note.

If most of the files of a folder vanish at once, as when a sync goes wrong, Curodav does not bin their items. It writes the files again instead.

## Where it is on disk

The tree sits in a `files` folder next to the database, or wherever `CC_FILES_DIR` points. C: is the `Collections` folder, Home is `Home`, and Syncthing volumes are folders under `Volumes`. The Bin is `System/Bin`.

On a server installed with curodav-ctl, that is `/srv/curodav/shared/data/files`.
