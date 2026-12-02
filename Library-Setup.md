# Setting up the Library

This page walks through every feature of the Library module and what it needs. The page [Library, bibliography and media](Library-and-Media) says what each part is for; this one says how to switch it on. Start with the table, then read the sections for the features you want.

## What needs what

| Feature | Needs | Install it with |
|---|---|---|
| The Library itself, covers, ratings, tracking | Nothing | Already part of Curodav |
| Book files and Add books | A book library folder (Calibre layout) | [The book library](#the-book-library) |
| Reading EPUB, MOBI, AZW3, FB2, PDF and CBZ | Nothing extra | Already part of Curodav |
| Reading Word, ODT, RTF, TXT, Markdown, CBR and CB7 | Calibre's `ebook-convert`; LibreOffice for old `.doc` | [Converting other formats](#converting-other-formats) |
| Searching inside PDFs | poppler's `pdftotext` | The same step |
| Reading scanned PDFs | `ocrmypdf` and tesseract | [Scanned PDFs](#scanned-pdfs-ocr) |
| Read aloud, basic | `espeak-ng` on the server | [Read aloud](#read-aloud) |
| Read aloud, natural voices | Piper on the server | The same section |
| Looking up and finding details online | Internet access from the server; a free TMDB key for films | [Finding details](#finding-details-and-covers) |
| Reading statistics | Nothing | [Statistics](#reading-statistics) |

On a Debian or Ubuntu server, `curodav-ctl` installs the tools for you. On your own computer, or on another system, you install them yourself; the commands for Arch Linux are given next to each step.

## The book library

Books and manga keep their files in a Calibre library: a folder that holds a `metadata.db` database and one folder per author. Curodav writes this folder itself, so Calibre, Calibre-Web and e-book readers can use the same books. You do not need Calibre installed to have a library folder, but a few features below do (see [Converting other formats](#converting-other-formats)).

### Choosing the folder

There are three ways, and the first one found is used:

1. The folder chosen in **Settings, Library, Book library**. Type the full path and press the check mark.
2. The `CC_LIBRARY_PATH` environment variable.
3. On a server installed with `curodav-ctl`, `/srv/curodav-library`.

If the folder is empty, Curodav makes a new library in it the first time the Library opens. If it already holds a Calibre library, that library is used as it is, with every book in it. A folder that holds other files and no `metadata.db` is refused, so that Curodav never writes into a folder that is not a library.

On a server installed with `curodav-ctl`, make the folder with:

```bash
sudo curodav-ctl install --library --path=/srv/curodav-library
```

The command creates the folder, gives the `curodav` user write access to it (also to an existing Calibre library in that folder), sets `CC_LIBRARY_PATH` and restarts the service. The folder is kept outside `/srv/curodav` on purpose: `remove` and `revert` never touch your books.

If Settings says "That folder cannot be used" with a permission message, the user that runs Curodav cannot write there. On a server, run the command above. On your own computer, make the folder yourself, or pick one inside your home folder.

### Importing an existing Calibre library

Point Curodav at the library folder as described above. Every Calibre book becomes a Library entry with one edition, and its title, authors, year, publisher, ISBN, tags, series, rating, summary and cover come across. The book files stay where Calibre keeps them.

The first import of a large library (thousands of books) takes a few minutes and runs in the background, so the pages stay usable while it works. If a book matches an entry you already have (same title and author), the two are linked instead of making a copy.

It is safest not to edit the library in Calibre's own program at the same moment as an import is running. Close Calibre while a large first import runs.

After that, Curodav reads changes made in Calibre, Calibre-Web or by hand automatically. Turn this off with the switch **Keep in sync automatically** in **Settings, Organise, Calibre**; with it off, only the actions on that page change anything.

### The Calibre page

**Settings, Organise, Calibre** is a plain text table of where the library folder and Curodav disagree, with a fix for each row:

- Only in Calibre: the book is not in Curodav. Fix: add it.
- Looks like the same book: an entry and a Calibre book share a title and author but are not linked. Fix: link them.
- Only in Curodav: a book entry that is not in the Calibre library. Fix: write it into Calibre.
- Gone from Calibre: the Calibre book was deleted. Fix: unlink it.
- Details differ: the title, authors, year, publisher or ISBN differ. Choose Use Calibre or Use Curodav for each row.
- File outside Calibre: a file is still in Curodav's own older store. Fix: move it into Calibre.
- Entered twice: several entries stand for one Calibre book. Fix: remove the copies.
- Twice in Calibre: two Calibre books share a title and author. This is only reported.

Fix all applies every suggested fix after a confirmation; use it after reading the list.

### Maintenance actions

In **Settings, Library, Book library, Maintenance** are five actions. Each runs in the background and shows a toast with a progress bar until it is done.

| Action | What it does |
|---|---|
| Check for duplicates | Counts the books that have more than one entry. Changes nothing. |
| Remove duplicates | Deletes the extra entries of one Calibre book and keeps the one you worked on. An entry with a status, rating, progress, note or own cover is never deleted. Calibre is not touched. |
| Reimport the list | Adds the Calibre books Curodav does not have, and links the ones that match an entry. |
| Reimport metadata | Reads every book's details from Calibre again. Where they differ, Calibre's values replace Curodav's. |
| Write metadata to Calibre | Writes every book entry's details into Calibre. Where they differ, Curodav's values replace Calibre's. |

To clean up a library that was imported badly, run Check for duplicates, read the result, then Remove duplicates, then Reimport metadata.

## Adding books

Open **Add books** at `/library/add-books` (the address; a menu entry for it is planned) and drop one or many book files at once. For a single book, the **+** in the Library's header opens a new entry, whose **File** row attaches a file. Each file becomes an entry and is written into the Calibre library. The title and author are read from inside the file when Calibre's `ebook-meta` command is installed, and otherwise from the file name: `Author - Title.epub` or `Title (Author).epub`.

Files up to 200 MB are accepted. The formats are the ones Calibre knows: PDF, EPUB, MOBI, AZW3, FB2, CBZ, CBR, CB7, DJVU, TXT, Markdown, DOC, DOCX, ODT, RTF and a few more. Video and audio files are not books and are refused.

To attach a file to an entry that already exists, open it and use its **File** row. Any readable file or a link can be attached to an entry that is not a film or game; an entry holds one file.

## Finding details and covers

While adding an entry, use **Find details**. It searches the sources that suit the kind: Open Library for books, Crossref for articles, AniList for anime and manga, TVmaze for series, TMDB and iTunes for films. Pick a result and it fills the entry's rows and sets the cover.

In **Settings, Library, Find details** you can switch each source off, and choose whether Find details also sets covers. Films need a TMDB key:

1. Make a free account at themoviedb.org and request an API key under your account's API settings.
2. In **Settings, Library, Find details**, open TMDB and paste the key.

The server needs internet access to reach these sources. Only the words you search for are sent.

## Tracking progress and ratings

Every entry has a status (planned, in progress, on hold, finished, dropped), a progress count and a rating. The status words follow the kind: a book is To read, Reading, Read; an anime is To watch, Watching, Watched. In an entry's window, click the status, rating, year, publisher or ISBN to change it in place.

Ratings use the scale chosen in **Settings, Library, Ratings** (5 stars, half stars, 10 or 100 points). Turn on **Advanced rating** there to rate by criteria such as Story or Art. Each criterion has a weight and the kinds it applies to, and the overall rating becomes the weighted mean unless you set it by hand. The criteria appear in the same window as soon as the switch is on.

## Reading in the browser

Open a book with **Read** in its three-dots menu, or with Read in its window's Done menu. The reader draws EPUB, MOBI, AZW3 and FB2 with foliate-js and PDF with PDF.js. Comics (CBZ) show as pages, two at a time with the cover alone, and read right to left for manga.

Keys and touch: the arrow keys, Page Up and Page Down, a swipe, or a tap near the left or right edge turn pages. Drag the progress bar to jump; its ticks mark where chapters start. The reader remembers where you stopped, per book.

The appearance button in the header changes text size, line spacing, margins, font (the book's own, serif, sans or mono), theme, layout (two columns, one column or scrolling), justification, hyphenation and brightness. PDFs and comics show a page layout and zoom instead. These are the same settings as in **Settings, Library, Reader**, so a change in either place applies to both. The full-screen button fills the whole window and hides the app's navigation.

### Highlights, notes and bookmarks

Select text for a menu: pick one of five colours to highlight it, or use Copy with citation, Define, Find in book and Search online. Click an existing highlight to change its colour, edit its note or remove it. In the sidebar, the **Annotations** view lists every highlight; click a note to edit it in place. The bookmark button next to the page buttons keeps a place, and the **Bookmarks** view lists them.

A PDF has no highlight layer of its own, so Curodav finds the highlighted words again on the page. A scanned PDF with no text cannot be highlighted or searched until it is made searchable (see [Scanned PDFs](#scanned-pdfs-ocr)).

### Search, chapters and citation

The sidebar's **Chapters** view is the book's table of contents. **Search** looks for words in the book and lists each hit with the words around it, grouped by chapter, or by page for a PDF; click one to go there. **Citation** gives the book's footnote and reference in your citation style, and **References** lists the entries that cite it.

### Looking words up

**Define** shows the meaning of the selected word inside the menu: an English dictionary, then Wiktionary in the book's language, then Wikipedia. **Search online** opens the selected text in a new tab on a site of your choice. Choose the sites in **Settings, Library, Look up in the reader**: Wikipedia and Wiktionary are on by default, Merriam-Webster, Cambridge Dictionary and DEX online (Romanian) can be switched on, and you can add your own address, using `%s` where the selected text goes, for example `https://dexonline.ro/definitie/%s`. Only the selected text is sent, and only when you click.

## Converting other formats

The reader opens Word, OpenDocument, RTF, plain-text and Markdown books, and CBR and CB7 comics, by converting them once with Calibre. The first time takes a few seconds ("Preparing the book"); the result is kept in a `book_conversions` folder beside the database and reused until the source file changes. Your original file is not changed.

You need Calibre's `ebook-convert`, and LibreOffice for the old binary `.doc` format.

- **Server installed with curodav-ctl (Debian, Ubuntu):** `sudo curodav-ctl update` installs `calibre`, `libreoffice-writer`, `poppler-utils`, `ocrmypdf` and `espeak-ng` when they are missing. These are large downloads.
- **Arch Linux, on your own computer:**

```bash
sudo pacman -S calibre libreoffice-fresh poppler
```

- **Docker:** the image includes poppler, ocrmypdf, tesseract (English) and espeak-ng, but not Calibre or LibreOffice, because they add over a gigabyte. Add `calibre libreoffice-writer` to the `apt-get install` line in `deploy/docker/Dockerfile` and rebuild to have them.

Without `ebook-convert`, such a book shows "This book can't be opened". The same tools give PDF search through `pdftotext` (poppler) and the title and author reading on upload (`ebook-meta`, part of Calibre).

## Scanned PDFs (OCR)

A PDF made from page images has no text, so it cannot be searched or highlighted. When such a PDF opens, the reader says so and offers **Make it searchable**. The work runs in the background with a progress toast, the page reloads on the new copy, and the original file is kept. The copy is stored beside the converted books.

This needs `ocrmypdf` and tesseract with the language data for your books.

- **Server installed with curodav-ctl:** the default install adds English. For other languages:

```bash
sudo curodav-ctl install --ocr --langs=eng+ron
```

The command installs the packs (`tesseract-ocr-eng`, `tesseract-ocr-ron` and so on), sets `CC_OCR_LANGS=eng+ron` in the environment file and restarts Curodav. Use tesseract's three-letter codes joined with `+`.

- **Arch Linux, on your own computer:**

```bash
sudo pacman -S ocrmypdf tesseract tesseract-data-eng tesseract-data-ron
```

Then start Curodav with `CC_OCR_LANGS=eng+ron` (or just `eng`). A book of a few hundred scanned pages can take many minutes.

## Read aloud

The speaker button in the reader's footer reads aloud from the page you are on and turns pages by itself, with the sentence being read underlined. Click it again to stop. There are three voices, and Curodav picks the best one available.

| Voice | Quality | Where it runs | Setup |
|---|---|---|---|
| Piper | Natural | The server | One command, below |
| espeak-ng | Robotic | The server | Installed by `curodav-ctl`; `sudo pacman -S espeak-ng` on Arch |
| The browser's own voices | Depends on the system | The device | Nothing on most systems; Linux needs speech-dispatcher |

By default the reader uses the server's voice, so every device sounds the same. In **Settings, Library, Reader**, set **Read-aloud voice** to "The browser's" to use the device's own voices instead.

### Piper on the server

```bash
sudo curodav-ctl install --voice --voices=en_US-lessac-medium,ro_RO-mihai-medium
```

This installs Piper in its own environment under `/srv/curodav/piper`, downloads the voices you name, starts a `curodav-piper` service that listens only on `127.0.0.1:5150`, sets `CC_PIPER_URL` and restarts Curodav. Each voice is about 60 MB. Run the command again with more voices to add them. The reader picks the voice that matches the book's language, and uses the English voice for a language with no voice installed. If the service is stopped, it falls back to espeak-ng.

Voice names are Piper's: language, speaker and quality, such as `en_US-lessac-medium`. The full list, with audio samples, is at huggingface.co/rhasspy/piper-voices.

### Piper on your own computer

A local copy of Curodav (started with `./run.sh`) does not use the server's service, so run Piper yourself and tell Curodav where it is. This works on any system with `uv`:

```bash
mkdir -p ~/piper && cd ~/piper && uv venv && uv pip install "piper-tts[http]"
```
```bash
.venv/bin/python -m piper.download_voices en_US-lessac-medium ro_RO-mihai-medium --data-dir voices
```
```bash
.venv/bin/python -m piper.http_server --data-dir voices -m en_US-lessac-medium --host 127.0.0.1 --port 5150
```

Leave that running, and start Curodav with `CC_PIPER_URL=http://127.0.0.1:5150 ./run.sh`.

### The browser's own voices on Linux

Chrome, Chromium and Firefox on Linux take their voices from speech-dispatcher, which is not always installed.

```bash
sudo pacman -S speech-dispatcher espeak-ng
```

For natural voices there as well, install Piper from the AUR (`yay -S piper-tts --mflags "--nocheck"`), download a voice (the model and its `.json` file) into `~/.local/share/piper-voices`, check that it speaks with `piper-tts -m <model>.onnx -f /tmp/test.wav && aplay /tmp/test.wav`, and register it in speech-dispatcher as a generic module. The server route above is simpler, because it needs no setup on each device.

On Windows, macOS, Android and iOS the browser's voices are already good; Edge on Windows has the best ones, including Romanian.

## Notes and the Library

In a note, put the cursor in a quote block. The toolbar shows **Fill from a book highlight**. It opens a window with the list of your highlights on the left, each with its note in italics and its citation in gray, and a search box, a book filter, a colour filter and "With a note" on the right. Choosing one replaces the quote's text with the highlight, puts the citation on the quote's source line, and adds the book to the note's bibliography. The citation format is set in **Settings, Notebook**.

## Reading on an e-reader or phone

Any OPDS reader (KOReader, Moon+ Reader, Librera and others) can browse and download your books. Add a catalogue at `https://your-curodav-address/opds` and sign in with your Curodav user name and password. It only answers over HTTPS, or from the same machine. Syncing your reading place with KOReader is not built yet.

## Reading statistics

The reader counts the time you spend in a book, only while the page is shown and you have done something in the last minute. The numbers come from `GET /library/stats?range=week|month|year|all` (logged in) and from `GET /api/v1/library/stats` with a token that may read notes: time read, progress made, days read, books read, books finished and started, the most read books, per-day figures and reading streaks. There is no page for them yet, and no goals; goals are planned together with habits.

## Moving lists in and out

**Settings, Data & Maintenance** exports anime and manga as MyAnimeList XML (which AniList also imports), films in Letterboxd's columns, and everything as JSON. It also imports a MyAnimeList or AniList export, a Letterboxd CSV or a Curodav JSON file. A work with the same title is updated, not added twice.

## Settings, Library at a glance

**Settings, Library** is a short list of rows that each open a window:

| Row | What is in it |
|---|---|
| Book library | The library folder, adding new Calibre books, moving old files, and the Maintenance actions |
| Reader | Text size, spacing, margins, font, theme, layout, PDF zoom, comic direction, justification, hyphenation, brightness, read-aloud voice |
| Look up in the reader | The sites Search online offers, and your own |
| Ratings | The rating scale, advanced rating and its criteria |
| Find details | Which sources are on, their keys, and covers |

## Settings that live in the environment

| Variable | What it does |
|---|---|
| `CC_LIBRARY_PATH` | The book library folder, used when none is chosen in Settings |
| `CC_OCR_LANGS` | Tesseract language codes for OCR, joined with `+`; `eng` by default |
| `CC_PIPER_URL` | Where Piper's HTTP service listens, for example `http://127.0.0.1:5150`; unset means espeak-ng |

See [Configuration](Configuration) for how to set environment variables on each install path.

## When something does not work

| What you see | Why, and what to do |
|---|---|
| "That folder cannot be used", permission denied | The user running Curodav cannot write to the folder. On a server run `sudo curodav-ctl install --library --path=...`; locally pick a folder you own |
| A big import makes pages slow or doubles books | Update to 5.0.15 or later, run Check for duplicates and Remove duplicates in Maintenance, then Reimport metadata |
| "This book can't be opened" | The file's format needs `ebook-convert` (and LibreOffice for `.doc`); see [Converting other formats](#converting-other-formats) |
| A PDF says it has no text | It is a scan; use Make it searchable (needs ocrmypdf and tesseract) |
| Read aloud says the server cannot read aloud | Install `espeak-ng`, or Piper with `curodav-ctl install --voice` |
| Read aloud is silent or says the browser would not play the reading | Click the speaker button again; browsers allow sound only after a click. Check the tab is not muted |
| Read aloud sounds robotic | The server is on espeak-ng; install Piper (above) |
| A PDF page stays blank | Pages draw only while the browser tab is visible; bring it to the front |
| The reader looks old after an update | The browser cached the reader's scripts; reload with Ctrl+Shift+R |
| The Calibre tests or `calibredb` complain "Another calibre program is running" | Close the Calibre application on that computer |
