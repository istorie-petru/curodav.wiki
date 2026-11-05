# Library, bibliography, entries and media

Curodav keeps four related things, and it helps to know which is which before using them.

## The Library

The Library is the one list of every work you read, watch or cite: books, manga, articles, web pages, films, TV series, anime and games. Each work appears once, however many notes use it. Open it from the sidebar or at `/library`. With nothing typed in the search box it shows what you are reading and watching; typing a search or choosing a kind lists every matching work.

A work has two halves. The work itself holds the title, authors, original year, kind, status, progress, ratings, keywords, summary and cover. Its editions hold what differs between printings: edition, year of publishing, publisher, place, ISBN, DOI, a link and, for books and manga, the files. Films, series, anime and games have no editions; they keep a single link.

## Media tracking

Every work can be tracked. The status words follow the kind, so a book is To read, Reading or Read and an anime is To watch, Watching or Watched; On hold and Dropped exist for all of them. Progress counts pages, chapters or episodes against a total. Moving it from nothing starts the work, and reaching the total finishes it with today's date.

Ratings use the scale chosen in Settings, Library (5 stars, half stars, 10 or 100 points). You can add criteria there, such as Story or Art, each with a weight and the kinds it applies to. The overall rating is the weighted mean of the criteria unless you set it by hand.

The Library's opening view shows what you are reading and watching as cover cards with plus and minus buttons, then what is on hold, what is next and what you finished in the last 30 days.

## Adding works

Add from the web searches Open Library for books, Crossref for articles and DOIs, AniList for anime and manga, TVmaze for series, and TMDB or the iTunes search for films, then creates the work with its cover. Add by hand opens the empty window. On a work you already have, Find details fills in what is blank. Click the cover in a work's window to use your own image instead of the fetched one.

## Books, manga and Calibre

Only books and manga keep files, and they live in a Calibre library. The library is for books and articles in document formats (PDF, EPUB, MOBI, AZW3, CBZ and the like). It is not for video or audio such as MP4 or MP3.

Curodav finds the library folder by itself. It uses the folder chosen in Settings, Library, and otherwise `/srv/curodav-library` (made by `curodav-ctl install --library`). An empty folder becomes a new library the first time the Library opens. A folder that already holds a Calibre library, or any other library laid out the same way, is used as it is, and Calibre, Calibre-Web and e-book readers then see the same books and files.

The layout is Calibre's own:

- `metadata.db` at the top of the folder is the SQLite database that lists every book.
- One folder per author, and inside it one folder per book, named `Title (id)`.
- A book's folder holds its files (`Title - Author.epub`, `.pdf`, `.mobi`), its `cover.jpg` and an `metadata.opf` file.

Each edition of a book is one Calibre book. Curodav's own details (status, progress, criteria, place) stay in Curodav and are never written into Calibre's database. Books that are in the folder but not yet in Curodav are listed in Settings, Library, with a button to add them.

## Reading on a phone or e-reader

Any OPDS reader, such as KOReader, Moon+ Reader or Librera, can browse and download the books in your Calibre library. Add a catalogue at `https://your-curodav-address/opds` and sign in with your Curodav user name and password. The feed only answers over HTTPS.

## The bibliography

A note's bibliography is the list of works that note cites. Choose them in the note's Bibliography window; for a work with several editions you can cite one edition, and its year and publisher then appear in the reference. Generated endnotes add their work to the bibliography on save. The citation format (Chicago or Academia Română) is set in Settings, Notebook.

## Entries

Entries are short records of terms, people, places or events, kept in the Notebook. An entry can point to works in the Library as its references, with pages, and it can link to a longer note. Entries are found automatically in notes that mention them. They are not works and are not part of the Library.

## Moving lists in and out

Settings, Data & Maintenance exports anime and manga as MyAnimeList XML (which AniList also imports), films in Letterboxd's import columns, and everything as JSON. The same place imports a MyAnimeList or AniList export, a Letterboxd CSV or a Curodav JSON file; a work with the same title is updated rather than added twice.

## Where details come from

Settings, Library lists each source Curodav asks for details: Open Library, Crossref, AniList, TVmaze, TMDB and iTunes. Open a source to switch it off. TMDB also takes its API key there. Games have no source and are added by hand.
