# Sound

Sound is Curodav's music player and video player, a web app of its own at `/sound`. Music in the sidebar opens it. It uses the files in `C:/Music` and `C:/Videos`, and the phone app Curodav Sound plays the same music.

## Music

Sound reads every song in `C:/Music`, in any folder inside it, and keeps a song's number, plays and history when the file is renamed or moved. A song with missing tags is named from its folders and file name.

Home shows shortcuts, mixes, songs, playlists, albums and artists, with the full song list behind All. The library column on the left folds away. Every singer on a song has an artist page, and names on songs are links.

The player plays in the background while you move around Curodav, follows media keys, skips a broken song and has a queue. Space plays and pauses. The full screen player shows the cover and synced lyrics, word by word where the lyrics file has it, with duets and backing vocals.

Playlists are made and edited in one window, either by hand or with rules for genre, years and order. Liked songs is a playlist of its own.

## Editing songs

Edit details, in every song's menu, edits the artists, album, date, disc, genre, cover and lyrics, and writes them into the file. Select several songs to give them the same details at once, undone in one step. Fill from MusicBrainz looks the album up and fills what it finds.

Genres come from a fixed list. A file keeps another genre until it is changed.

## Library care

Library care, in Sound's top bar, looks after the music files. It is Forgesmith's engine, now part of Curodav (see [Integrated apps](Integrated-Apps)).

- It finds duplicates, odd genres and artists written several ways.
- It fetches lyrics from LRCLIB and matches albums on MusicBrainz, one by one or in bulk, with a manual search for the rest.
- It tidies file names.

Every change can be undone, and a deleted song goes to the Bin. When there is nothing left to review, the review page says All caught up.

## Films and series

Films and series are the files in `C:/Videos`. Name episodes like `Show S01E02 - Title`, or keep them in `Show/Season 1/`. A subtitle file with the video's name is offered while watching.

Sound shows Continue watching, seasons and episodes, resumes where you stopped and plays the next episode. Nothing is converted while you watch. A file the browser cannot open is repackaged once with ffmpeg, which can take a few minutes. The server has no live transcoding.

The same films play in Curodav Plack on a phone, which marks them watched in the Library.

## Getting music and films onto the server

- Drop files into `C:/Music` or `C:/Videos` in the explorer.
- Or share your music or videos folder from a computer through [Syncthing](Syncthing), and accept it as Music or Videos in Settings, Connections. New songs come in by themselves when a sync finishes.

## Its own address

Sound can open at the root of a host name of its own, such as `sound.example.com`. See [Web apps on their own names](Deploying-with-curodav-ctl#web-apps-on-their-own-names). You sign in once on each address.
