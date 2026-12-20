# Files and volumes

Every file Curodav keeps is a real file on the server disk. The explorer shows your own files as volumes, like the drives of a computer, and the database only indexes them. If you rename, move or delete a file on disk or through Syncthing, Curodav follows the change.

## The volumes

The explorer's root lists the volumes and the Bin.

| Volume | What it holds |
|---|---|
| α | Your own volume: your notes and your own files, in folders you make. Any file goes anywhere in it |
| β and on | Folders a computer or phone shares with the server through Syncthing |

α is always there and can never be renamed or deleted. Templates shows inside it. The first volume shows only its letter; the others show their letter and name.

The letters are Greek by default. They can also start at C: like Windows, or at A:. Choose in Settings, Appearance, Volume names.

## What is not in the explorer

Books, articles, songs, films, pictures and photos belong to their apps and open there: books, comics and films in [Plack](Library-and-Reading), songs in [Sound](Sound), pictures in Pineart and photos in [Captures](Pictures-and-Photos). The maps Atlas built show inside α as Maps, ordinary files (Atlas moved to [Cphy](Integrated-Apps#atlas)). Their files stay on disk in the apps' own folders, and each of those folders takes only its own kinds of file.

A book, song, film or photo that you put in α stays an ordinary file there. Right click it and choose Add to Plack, Add to Sound or Add to Photos to move it into that app.

## Home became α

Up to 5.7.0 there were two volumes of your own: C:, whose folders each belonged to an app, and D: Home for everything else. Now there is one. On the first start after the update, everything in Home moves into α, keeping its folders. A name that α already holds gets " (Home)" added. A record of every move is kept in the hidden System folder.

If Home was shared through Syncthing, the move waits until Syncthing answers, and the same Syncthing folder then shares α.

## Opening and adding

One click opens an item; the selection box, Shift and Ctrl select. Everything opens inside the explorer: a note in the editor, a book in the reader, a picture in the viewer, a song or film in the player, and a text or code file in a code editor. Back returns to the folder with its selection and scroll.

New sits in the header's add button, in the right click menu of a folder, and on a phone under a long press. It offers only what that folder can hold: a note, a folder, or a file from a template. You can also drop files onto a folder.

The folder tree sits in the explorer's right column. It loads folders as they open, keeps its open branches while you move between folders and works with the keyboard.

## The Bin

A deleted file goes to the Bin, at the end of the root. Each item keeps a note of where it came from, so Restore puts it back. A note put back from the Bin comes back as a note.

If most of the files of a folder vanish at once, as when a sync goes wrong, Curodav does not bin their items. It writes the files again instead.

## Where it is on disk

The tree sits in a `files` folder next to the database, or wherever `CC_FILES_DIR` points. On a server installed with curodav-ctl, that is `/srv/curodav/shared/data/files`.

| On disk | What it is |
|---|---|
| `Collections/Notes` | α |
| `Collections/Books`, `Articles`, `Music`, `Videos`, `Pictures`, `Photos`, `Maps` | The apps' own folders |
| `Templates` | Templates, shown inside α |
| `Volumes/<name>` | Syncthing volumes |
| `System/Bin` | The Bin |
