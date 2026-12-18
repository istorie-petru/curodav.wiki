# Sound

Sound is Curodav's music player, a web app of its own at `/sound`. Music in the sidebar opens it. It plays the songs in its music folder, and the phone app Curodav Sound plays the same music. Films and series moved to [Plack](Library-and-Reading#reading-and-watching).

## Music

Sound reads every song in its music folder, in any folder inside it, and keeps a song's number, plays and history when the file is renamed or moved. A song with missing details is named from its folders and file name.

Its sidebar has Home, Songs, Albums, Artists, Genres, Liked songs and your playlists, with Library care at the foot. Home plays a song with one click, and opens albums, mixes, artists and playlists in two. Every page has search and filters for genre, decade, country, language and liked songs. Search understands `artist:`, `year:>1990`, `is:liked`, `-live` and `or`.

The player plays in the background while you move around Curodav, follows media keys, skips a broken song and has a queue in the right panel. Space plays and pauses. The full screen player shows the cover and synced lyrics, word by word where the lyrics file has it.

Playlists are made by hand or with rules, and export and import as M3U. Liked songs is a playlist of its own. Mixes get a cover made for them.

Japanese, Korean, Chinese and Cyrillic titles, names and lyrics can show in Latin letters (on by default). The originals stay the real details.

## Adding songs

Drop files onto Sound, or press + in its header. Each song is one step with Next, Skip and Done, and MusicBrainz fills in its details. Two or more files of one album become one album page. Files are kept as `Artist/Album/NN Title.ext`.

## Editing songs

Edit details, in every song's menu, edits the artists, album, date, disc, up to three genres, cover and lyrics, and writes them into the file. Select several songs to give them the same details at once, a cover too, undone in one step. Every picture, for a song, album, artist or playlist, can come from your computer or from Pineart, and goes through the crop editor.

Country and language fill in by themselves, only where they are empty and never into the files: the country is the artist's, and the language comes from the release, the lyrics or the title.

## Library care

Library care looks after the music files. It is Forgesmith's engine, now part of Curodav (see [Integrated apps](Integrated-Apps)).

- It finds duplicates, odd genres and artists written several ways. Merge artists joins several spellings of one artist into one and remembers the others, so later matches keep yours.
- It fetches lyrics from LRCLIB and matches albums on MusicBrainz, one by one or in bulk. Songs without an album are matched by their sound (with an AcoustID key) and then by title.
- An album or song MusicBrainz does not have can keep its own details.
- It tidies file names.

Every change is shown before it is written and can be undone, and a deleted song goes to the Bin.

## Guess the song

Guess the song, in the sidebar, is a game. It plays short clips from your library, and you type the title, artist or album; close spellings count. Choose the clip length, the time to guess, and where the songs come from: genres, languages and countries, or one playlist or Liked songs.

## Getting music onto the server

- Drop files onto Sound in the browser.
- Or share your music folder from a computer through [Syncthing](Syncthing) and accept it as Music in Settings, Connections. New songs come in by themselves when a sync finishes.

## Its own address

Sound can open at the root of a host name of its own, such as `sound.example.com`. See [Web apps on their own names](Deploying-with-curodav-ctl#web-apps-on-their-own-names). You sign in once on each address.
