# Library, bibliography, entries and media

Curodav keeps four related things, and it helps to know which is which before using them.

## The Library

The Library is the one list of every work you read, watch or cite: books, manga, articles, web pages, films, TV series, anime and any kind you add yourself. Each work appears once, however many notes use it. Open it from the sidebar or at `/library`; the bookmark button opens the Now page.

A work has two halves. The work itself holds the title, authors, original year, kind, status, progress, ratings, keywords, summary and cover. Its editions hold what differs between printings: edition, year of publishing, publisher, place, ISBN, DOI, a link and, for books and manga, the files. Films, series, anime and your own kinds have no editions; they keep a single link.

## Media tracking

Every work can be tracked. The status words follow the kind, so a book is To read, Reading or Read and an anime is To watch, Watching or Watched; On hold and Dropped exist for all of them. Progress counts pages, chapters or episodes against a total. Moving it from nothing starts the work, and reaching the total finishes it with today's date.

Ratings use the scale chosen in Settings, Library (5 stars, half stars, 10 or 100 points). You can add criteria there, such as Story or Art, each with a weight and the kinds it applies to. The overall rating is the weighted mean of the criteria unless you set it by hand.

The Now page shows what you are reading and watching as cover cards with plus and minus buttons, then what is on hold, what is next and what you finished in the last 30 days.

## Adding works

Add from the web searches Open Library for books, Crossref for articles and DOIs, AniList for anime and manga, TVmaze for series, and TMDB or the iTunes search for films, then creates the work with its cover. Add by hand opens the empty window. On a work you already have, Find details fills in what is blank. Click the cover in a work's window to use your own image instead of the fetched one.

## Books, manga and Calibre

Only books and manga keep files, and they live in a Calibre library. Choose its folder in Settings, Library: an empty folder becomes a new library, and an existing Calibre library is opened as it is. Calibre, Calibre-Web and e-book readers then see the same books and files. Each edition of a book is one Calibre book. Curodav's own details (status, progress, criteria, place) stay in Curodav and are never written into Calibre's database.

## Reading on a phone or e-reader

Any OPDS reader, such as KOReader, Moon+ Reader or Librera, can browse and download the books in your Calibre library. Add a catalogue at `https://your-curodav-address/opds` and sign in with your Curodav user name and password. The feed only answers over HTTPS.

## The bibliography

A note's bibliography is the list of works that note cites. Choose them in the note's Bibliography window; for a work with several editions you can cite one edition, and its year and publisher then appear in the reference. Generated endnotes add their work to the bibliography on save. The citation format (Chicago or Academia Română) is set in Settings, Notebook.

## Entries

Entries are short records of terms, people, places or events, kept in the Notebook. An entry can point to works in the Library as its references, with pages, and it can link to a longer note. Entries are found automatically in notes that mention them. They are not works and are not part of the Library.

## Moving lists in and out

Settings, Library exports anime and manga as MyAnimeList XML (which AniList also imports), films in Letterboxd's import columns, and everything as JSON. The same place imports a MyAnimeList or AniList export, a Letterboxd CSV or a Curodav JSON file; a work with the same title is updated rather than added twice.
