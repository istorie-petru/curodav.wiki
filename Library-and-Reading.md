# Library and reading

The Library is the one list of every work you read, watch or cite: books, manga, comics, articles, web pages, films, series, anime and games. Each work appears once, however many notes cite it. Since 5.9.0 the Library lives in Plack: it has no page of its own in the sidebar, and `/library` or an entry's address opens it in Plack. Plack is the app you read, watch, track and edit them in, on the web and on the phone; the Notebook still cites from the same entries. What the reader's extra tools need, such as conversion, OCR and read aloud, is in [Setting up the Library](Library-Setup).

## Works and editions

One entry is one edition with one file. Its page shows the title, author, kind, original year, status, publisher, year of the edition and the file, then series, volume and ISBN for books or a DOI for articles, keywords and space. Every row is edited in place and saves as you change it. Another edition of the same work is an entry of its own, told apart by publisher and year. An entry with no file is a cited work and keeps the shape its citations need.

Films, series, anime and games have no editions. Their files, when you have them, play in Plack.

## Plack on the web

Plack is a web app of its own at `/plack`, or at a host name of its own such as `plack.example.com`. It has its own sidebar: Home, Search, Tracking, Library, Authors, Genres, your collections, and Library care at the foot. Its header views, Books, Comics and Shows, narrow every page; with none picked, everything shows.

- Home continues what you were reading or watching with one click, then shows what is in progress, planned and recently added.
- Search looks in your library and the online sources at once. Before you type, it shows shelves of trending books, manga, anime, series and films. One click adds a found work as planned.
- Tracking and Library list your works as a list, a table or a grid, from the View, sort and filter button in the header. A work opens in a panel on the right, where every detail is edited in place. Its ⋯ menu removes the reading progress or deletes the entry, putting its files in the Bin.
- Genres are broad, such as romance or science fiction: up to three per work, from one list. Authors and Genres have pages of their own.
- Collections sit in the sidebar. Fill one by hand, by dragging works onto it, or by rules (kind, genre, status, author, year). Each has its own icon and cover.

The main Library page stays where you cite works and add them to notes.

## Adding works

- Drop files anywhere in Plack, or press + in its header. Each file is read first, then you go through them one step at a time with Next, Skip and Done, while the online sources fill in the details. Films and episodes are kept as videos, and the episodes of one show share its page.
- A manga folder, with its chapter `.cbz` files, Mihon's `details.json` and a cover, becomes one entry: the chapters are joined into one file, sorted into volumes.
- Films, series and anime can also be added without a file, to track them.
- Through Syncthing, share your books folder with the server and accept it as Books. New books come in by themselves when a sync finishes.

The online sources are Open Library and Google Books for books, Crossref for articles, AniList for anime and manga, TVmaze for series, and TMDB for films.

## Library care

Library care, in Plack's sidebar, looks for missing details, authors written several ways and duplicates. Every change is shown for review before anything is written, and each run can be undone in one step.

## Tracking and ratings

Every work can be tracked. The status words follow the kind: a book is To read, Reading or Read, an anime To watch, Watching or Watched, and On hold and Dropped exist for all. How far you are comes from what the server knows: the reader's place for a book, the episodes you played for a series. Nothing asks you to type a page or episode number.

Ratings use the scale chosen in the settings (5 stars, half stars, 10 or 100 points). Criteria such as Story or Art can be added, each with a weight, and the overall rating is their weighted mean unless you set it by hand.

## Reading and watching

There is one reader, in Plack, in the Library and in the explorer. It opens EPUB, MOBI, AZW3, FB2, PDF and comics as they are, and Word, OpenDocument, RTF and text files after a one-time conversion. Pages turn with the arrows, a swipe or a tap near the edge, and the reader remembers where you stopped. Plack reads full screen, with only a thin bar on top.

Selecting text offers coloured highlights, Copy with citation, Define, Find in book and Search online. The panel on the right has three tabs: Contents, Highlights (with bookmarks) and About. Each book has a note that gathers its highlights and is never overwritten. Read aloud starts at the open page, or reads only the selected text.

Films and series play in the browser, full screen, from where you stopped, and finishing one marks it watched. Name episodes like `Show S01E02 - Title`, or keep them in `Show/Season 1/`. A file the browser cannot play is repackaged once with ffmpeg; the server has no live transcoding.

In a note, a cited book can be read beside the text and quoted into it with its citation.

## On a phone or e-reader

Curodav Plack on Android reads the same books and keeps your place, highlights and bookmarks in step with the browser, and plays the same films and episodes. Any OPDS reader, such as KOReader, Moon+ Reader or Librera, can browse and download your books at `https://<your-address>/opds`, signed in with your Curodav user name and password. The feed answers only over HTTPS.

## Moving lists in and out

Settings, Data exports anime and manga as MyAnimeList XML, films in Letterboxd's columns, and everything as JSON. The same place imports a MyAnimeList or AniList export, a Letterboxd CSV or a Curodav JSON file. A work with the same title is updated, not added twice.

## Where details come from

Plack's settings, in Settings, Web apps, Plack, list each source Curodav asks. Open one to switch it off or give it a key. Films need a free TMDB key, and Google Books takes an optional one. Games have no source and are added by hand.
