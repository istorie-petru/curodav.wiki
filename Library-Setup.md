# Setting up the Library

This page walks through the Library's tools and what each one needs. What the Library is for is in [Library and reading](Library-and-Reading).

## What needs what

| Feature | Needs | Install it with |
|---|---|---|
| The Library, covers, ratings, tracking | Nothing | Already part of Curodav |
| Book files | Nothing: they live in Plack's books folder | Already part of Curodav |
| Reading EPUB, MOBI, AZW3, FB2, PDF and CBZ | Nothing extra | Already part of Curodav |
| Reading Word, ODT, RTF, TXT, Markdown, CBR and CB7 | Calibre's `ebook-convert`; LibreOffice for old `.doc` | [Converting other formats](#converting-other-formats) |
| Searching inside PDFs | poppler's `pdftotext` | The same step |
| Reading scanned PDFs | `ocrmypdf` and tesseract | [Scanned PDFs](#scanned-pdfs-ocr) |
| Read aloud, basic | `espeak-ng` on the server | [Read aloud](#read-aloud) |
| Read aloud, natural voices | Piper on the server | The same section |
| Finding details online | Internet access from the server; a free TMDB key for films | [Finding details](#finding-details-and-covers) |

On a Debian server, `curodav-ctl` installs the tools for you. On your own computer you install them yourself; the commands for Arch Linux are given next to each step.

## Where books live

Books live in Plack's books folder (`Collections/Books` in the file tree, not shown in the explorer), each in a plain `Author/Title` folder with its files and a `cover.jpg`. Curodav indexes them in its own database, so nothing needs to be set up and no Calibre library is used. Calibre is still useful on the server as a tool: its `ebook-convert` opens formats the reader cannot draw itself.

A server that kept books in a Calibre library up to 5.4.0 has them moved into that folder once, during the update (see [Moving from 5.4.0](Moving-from-5.4.0)). Calibre's `metadata.db` and `.opf` files go to the Bin.

To keep the books on a computer as well, share the books folder with it through [Syncthing](Syncthing). Curodav never syncs `metadata.db` or `.opf` files.

## Adding books

Drop book files onto Plack, add them through a Syncthing books folder, or put them in α and choose Add to Plack. Each file becomes an entry. The title and author are read from inside the file when Calibre's `ebook-meta` is installed, and otherwise from the file name: `Author - Title.epub` or `Title (Author).epub`.

The formats are PDF, EPUB, MOBI, AZW3, FB2, CBZ, CBR, CB7, DjVu, TXT, DOCX, ODT and RTF. One file may be a quarter of the free disk space, between 512 MB and 4 GB (`CC_MAX_UPLOAD_MB` fixes it).

To attach a file to an entry that already exists, open it and use its File row. An entry holds one file.

## Finding details and covers

While adding an entry, use Find details. It searches the sources that suit the kind: Open Library and Google Books for books, Crossref for articles, AniList for anime and manga, TVmaze for series, TMDB and iTunes for films. Pick a result and it fills the entry and sets the cover.

In the Library settings, Find details, each source can be switched off, and Find details can run over every book with something missing. Films need a TMDB key:

1. Make a free account at themoviedb.org and request an API key under your account's API settings.
2. In the Library settings, Find details, open TMDB and paste the key.

The server needs internet access to reach these sources. Only the words you search for are sent.

## Reading in the browser

Open a book with Read in its three-dots menu, or with Read in its window's Done menu. The reader draws EPUB, MOBI, AZW3 and FB2 with foliate-js and PDF with PDF.js. Comics (CBZ) show as pages, two at a time with the cover alone, and read right to left for manga.

Keys and touch: the arrow keys, Page Up and Page Down, a swipe, or a tap near the left or right edge turn pages. Drag the progress bar to jump; its ticks mark where chapters start. The reader remembers where you stopped, per book.

The appearance button in the header changes text size, line spacing, margins, font (the book's own, serif, sans or mono), theme, layout (two columns, one column or scrolling), justification, hyphenation and brightness. PDFs and comics show a page layout and zoom instead. These are the same settings as in the Library settings, Reader, so a change in either place applies to both. The full-screen button fills the whole window and hides the app's navigation.

### Highlights, notes and bookmarks

Select text for a menu: pick one of five colours to highlight it, or use Copy with citation, Define, Find in book and Search online. Click an existing highlight to change its colour, edit its note or remove it. In the sidebar, the Annotations view lists every highlight; click a note to edit it in place. The bookmark button next to the page buttons keeps a place, and the Bookmarks view lists them.

A PDF has no highlight layer of its own, so Curodav finds the highlighted words again on the page. A scanned PDF with no text cannot be highlighted or searched until it is made searchable (see [Scanned PDFs](#scanned-pdfs-ocr)).

### Search, chapters and citation

The sidebar's Chapters view is the book's table of contents. Search looks for words in the book and lists each hit with the words around it, grouped by chapter, or by page for a PDF; click one to go there. Citation gives the book's footnote and reference in your citation style, and References lists the entries that cite it.

### Looking words up

Define shows the meaning of the selected word inside the menu: an English dictionary, then Wiktionary in the book's language, then Wikipedia. Search online opens the selected text in a new tab on a site of your choice. Choose the sites in the Library settings, Look up in the reader: Wikipedia and Wiktionary are on by default, Merriam-Webster, Cambridge Dictionary and DEX online (Romanian) can be switched on, and you can add your own address, using `%s` where the selected text goes, for example `https://dexonline.ro/definitie/%s`. Only the selected text is sent, and only when you click.

## Converting other formats

The reader opens Word, OpenDocument, RTF, plain-text and Markdown books, and CBR and CB7 comics, by converting them once with Calibre. The first time takes a few seconds ("Preparing the book"); the result is kept in a `book_conversions` folder beside the database and reused until the source file changes. Your original file is not changed.

You need Calibre's `ebook-convert`, and LibreOffice for the old binary `.doc` format.

- Server installed with curodav-ctl (Debian, Ubuntu): `sudo curodav-ctl update` installs `calibre`, `libreoffice-writer`, `poppler-utils`, `ocrmypdf` and `espeak-ng` when they are missing. These are large downloads.
- Arch Linux, on your own computer:

```bash
sudo pacman -S calibre libreoffice-fresh poppler
```

- Docker: the image includes poppler, ocrmypdf, tesseract (English) and espeak-ng, but not Calibre or LibreOffice, because they add over a gigabyte. Add `calibre libreoffice-writer` to the `apt-get install` line in `deploy/docker/Dockerfile` and rebuild to have them.

Without `ebook-convert`, such a book shows "This book can't be opened". The same tools give PDF search through `pdftotext` (poppler) and the title and author reading on upload (`ebook-meta`, part of Calibre).

## Scanned PDFs (OCR)

A PDF made from page images has no text, so it cannot be searched or highlighted. When such a PDF opens, the reader says so and offers Make it searchable. The work runs in the background with a progress toast, the page reloads on the new copy, and the original file is kept. The copy is stored beside the converted books.

This needs `ocrmypdf` and tesseract with the language data for your books.

- Server installed with curodav-ctl: the default install adds English. For other languages:

```bash
sudo curodav-ctl ocr install --langs=eng+ron
```

The command installs the packs (`tesseract-ocr-eng`, `tesseract-ocr-ron` and so on), sets `CC_OCR_LANGS=eng+ron` in the environment file and restarts Curodav. Use tesseract's three-letter codes joined with `+`.

- Arch Linux, on your own computer:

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

By default the reader uses the server's voice, so every device sounds the same. In the Library settings, Reader, set Read-aloud voice to "The browser's" to use the device's own voices instead.

### Piper on the server

```bash
sudo curodav-ctl voice install --voices=en_US-lessac-medium,ro_RO-mihai-medium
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

## Reading statistics

The reader counts the time you spend in a book, only while the page is shown and you have done something in the last minute. The numbers come from `GET /library/stats?range=week|month|year|all` (logged in) and from `GET /api/v1/library/stats` with a token that may read notes: time read, progress made, days read, books read, books finished and started, the most read books, per-day figures and reading streaks. There is no page for them yet, and no goals; goals are planned together with habits.

## Settings that live in the environment

| Variable | What it does |
|---|---|
| `CC_OCR_LANGS` | Tesseract language codes for OCR, joined with `+`; `eng` by default |
| `CC_PIPER_URL` | Where Piper's HTTP service listens, for example `http://127.0.0.1:5150`; unset means espeak-ng |
| `CC_MAX_UPLOAD_MB` | The largest file one upload may be |

See [Configuration](Configuration) for how to set them on each install path.

## When something does not work

| What you see | Why, and what to do |
|---|---|
| "This book can't be opened" | The file's format needs `ebook-convert` (and LibreOffice for `.doc`); see [Converting other formats](#converting-other-formats) |
| A PDF says it has no text | It is a scan; use Make it searchable (needs ocrmypdf and tesseract) |
| Read aloud says the server cannot read aloud | Install `espeak-ng`, or Piper with `curodav-ctl voice install` |
| Read aloud is silent | Click the speaker button again; browsers allow sound only after a click. Check the tab is not muted |
| Read aloud sounds robotic | The server is on espeak-ng; install Piper (above) |
| A PDF page stays blank | Pages draw only while the browser tab is visible; bring it to the front |
| The reader looks old after an update | The browser cached the reader's scripts; reload with Ctrl+Shift+R |
| A book moved on disk shows no file | Curodav finds moved books again on its next look at the folder; open the Library once more after a minute |
