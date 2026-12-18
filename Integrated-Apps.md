# Integrated apps

Several of the author's own programs used to run beside Curodav. They are now part of it and are managed there, so there is nothing separate to install, update or keep in step. The stand-alone versions are archived.

| Was | Is now | Where to find it |
|---|---|---|
| Texign | The Texign module: PDFs from notes and designed documents | The Notebook's Documents tab, and Export on a note |
| mdpdf | Part of Texign: covers, callouts, the colophon, exercise sheets, checks and word count | The same |
| Cartobench | The Atlas module: maps and a map maker | The Notebook's Atlas tab |
| Forgesmith | Sound's Library care: tags, covers, lyrics, MusicBrainz, genres, file names | Library care in [Sound](Sound) |

## Texign and Documents

Texign is the LaTeX engine that prints notes and designed documents. It is a module, off until you switch it on in Settings, Modules. The engine comes with Curodav; the server only needs TeX Live, which `sudo curodav-ctl texign install` installs (several gigabytes) and test-builds. `update` keeps it current.

Export, on a note or in the explorer, prints notes as they are: one note, every note with a tag, or Markdown files. Library citations written as `[@handle, page]` become footnotes or endnotes, with a bibliography of only what is cited. Chicago is the default style and Academia Română the other.

Documents is a tab of the Notebook, beside Notes, Entries and Atlas. It is a list like the notes, one row per document, with All documents, Recent, the kinds and your templates in the right sidebar. The + asks first for a title and what to start from: a blank kind, one of your templates or an example. A row opens the designer, with the parts on the left, the pages in the middle and the picked part's settings on the right.

- Kinds: worksheet (also exams and handouts), article, book, letter, form, poster, plan, CV and slides. Each starts with its own parts.
- Parts sit in sections and columns, three levels deep. Columns are the one way to put things side by side, such as logos, signatures or a picture beside its text. Ready-made blocks, such as Place, date and signature or Three logos, add several parts at once.
- Themes are Texign, Academic, Classroom, Ceremony, Bold or your own colours. Each has two faces: Paper, a white page for printing, and Screen, the theme's own coloured page for a PDF read on a screen or shown on a projector.
- The preview draws true pages, and Fit on one page grows or shrinks a page's parts to fill it, as posters and slides do by default.
- Several parts can be picked at once with Ctrl or Shift, as in a file manager, then moved, duplicated or removed together.
- My details (name, school, address, logo, signature picture) are typed once in the settings and fill any part left empty.
- A note is copied in as text, never linked.

Documents exports to PDF, a LaTeX zip, Markdown and a plain Word file. Builds run one at a time in Texign's own worker process, never inside a page request, and each PDF is kept in `Documents/Exports` in α. Settings, PDF engine holds the engines, the defaults per kind, the themes, the maps, the place database and the builds.

What mdpdf did is in Texign now: covers, callouts, the colophon, exercise sheets with an answer key, the checks run before a build, and a word count. Any `.md` file in the explorer is a source, so pandoc is not needed.

## Atlas

Atlas is Cartobench's map engine and map maker, inside Curodav. It is a module: switch it on in Settings, Modules, then install its engine and map data (about 270 MB) on the server:

```bash
sudo curodav-ctl atlas install
```

Atlas is a tab of the Notebook. It lists every map with a small picture of it, its title, region and year, with All maps, Recent, Made and the regions in the right sidebar. New map asks for a title, a region, a year and a type, then opens the maker. Without the engine, + uploads a finished map instead.

The maker shows the layers on the left, the live map in the middle and the picked layer's settings on the right. The live map has five tools:

- Look opens a country's card, and Paint gives land to a country. Painted borders and colours belong to that map only; a country you made can be saved in the place database with a citation.
- Words places and bends the names of countries, seas, lakes and rivers.
- Nature draws deserts, mountains, wetlands, lakes and rivers from the data, and forests and the rest by hand.
- Arrows tells a map in steps, with campaign, migration, trade and retreat arrows and the land taken in each step. The PDF prints one page per step.

Borders come from Cliopatria before 1800 and from OpenHistoricalMap from 1800, with Curodav's own dated and sourced borders where they fall short. Towns, capitals, Greek poleis and leagues are drawn by era, under their names of the time. Only openly licensed sources are used.

Maps reach the rest of Curodav in three places:

- In a note, the Figure block offers the maps. A map goes in as a numbered figure that always shows its latest build, and Texign prints it as a vector figure with its sources in the bibliography.
- In a worksheet, a blank map numbers its places (or its steps), and the answer sheet lists them.
- The place database is a page of its own: filter places by years and a drawn region, and add a town with its citation.

`curodav-ctl atlas remove` takes the engine away and keeps the maps and the data.

## Forgesmith

Forgesmith was a desktop music tagger. Its engine lives inside Curodav as Sound's Library care; the desktop app is not ported:

- tags, covers and lyrics read and written in the file itself, for FLAC, MP3, M4A, Ogg Vorbis and Opus;
- album lookups on MusicBrainz, one by one or in bulk;
- Forgesmith's genre list and its genre clean-up;
- duplicates, artists spelled several ways and tidy file names.

Every change can be undone. Your music stays in plain files, readable by any other player.
