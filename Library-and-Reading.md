# Library and reading

The Library is the one list of every work you read, watch or cite: books, manga, comics, articles, web pages, films, series, anime and games. Each work appears once, however many notes cite it. What the reader's extra tools need, such as conversion, OCR and read aloud, is in [Setting up the Library](Library-Setup).

## Works and editions

One entry is one edition with one file. Its page shows the title, author, kind, original year, status, publisher, year of the edition and the file, then series, volume and ISBN for books or a DOI for articles, keywords and space. Every row is edited in place and saves as you change it. Another edition of the same work is an entry of its own, told apart by publisher and year.

Films, series, anime and games have no editions and keep a single link. Their files, when you have them, live in `C:/Videos` and play in [Sound](Sound) or in Plack.

## Where the files are

Book files live in `C:/Books`, each book in a plain `Author/Title` folder with its files and a `cover.jpg`. Articles live in `C:/Articles`. Curodav indexes them in its own database, so you can move or rename a book's folder in the explorer and the Library follows it.

Calibre is no longer used. A server that kept its books in a Calibre library has them moved into `C:/Books` once, on the update to 5.4.1 (see [Moving from 5.4.0](Moving-from-5.4.0)).

## Adding works

- Drop book files into `C:/Books` or articles into `C:/Articles`, in the explorer or through Syncthing.
- Add from the web searches Open Library and Google Books for books, Crossref for articles, AniList for anime and manga, TVmaze for series, and TMDB or iTunes for films, and makes the work with its cover.
- Add by hand opens an empty entry.

Find details reads the ISBN inside a file, asks the online sources, checks their answer against the first pages of the book and shows what it found before anything changes. Settings, Modules, Library runs it over every book with something missing.

## Tracking and ratings

Every work can be tracked. The status words follow the kind: a book is To read, Reading or Read, an anime To watch, Watching or Watched, and On hold and Dropped exist for all. Progress counts pages, chapters or episodes. Moving it from nothing starts the work, and reaching the total finishes it with today's date.

Ratings use the scale chosen in the Library settings (5 stars, half stars, 10 or 100 points). Criteria such as Story or Art can be added, each with a weight, and the overall rating is their weighted mean unless you set it by hand.

## Reading

There is one reader, in the browser and in the explorer. It opens EPUB, MOBI, AZW3, FB2, PDF and comics as they are, and Word, OpenDocument, RTF and text files after a one-time conversion. Pages turn with the arrows, a swipe or a tap near the edge, and the reader remembers where you stopped.

Selecting text offers coloured highlights, Copy with citation, Define, Find in book and Search online. Highlights with their notes, bookmarks, chapters and search results are in the sidebar. Each book has a note that gathers its highlights and is never overwritten. Read aloud starts at the open page, or reads only the selected text.

In a note, a cited book can be read beside the text and quoted into it with its citation.

## On a phone or e-reader

Curodav Plack reads the same books and keeps your place, highlights and bookmarks in step with the browser. Any OPDS reader, such as KOReader, Moon+ Reader or Librera, can browse and download your books at `https://<your-address>/opds`, signed in with your Curodav user name and password. The feed answers only over HTTPS.

## Moving lists in and out

Settings, Data exports anime and manga as MyAnimeList XML, films in Letterboxd's columns, and everything as JSON. The same place imports a MyAnimeList or AniList export, a Letterboxd CSV or a Curodav JSON file. A work with the same title is updated, not added twice.

## Where details come from

The Library settings list each source Curodav asks: Open Library, Google Books, Crossref, AniList, TVmaze, TMDB and iTunes. Open one to switch it off or give it a key. Films need a free TMDB key, and Google Books takes an optional one. Games have no source and are added by hand.
