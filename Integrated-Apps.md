# Integrated apps

Several of the author's own programs used to run beside Curodav. They are now part of it and are managed there, so there is nothing separate to install, update or keep in step. The stand-alone versions are archived.

| Was | Is now | Where to find it |
|---|---|---|
| Texign | The Texign module: PDFs from notes and Markdown | Documents in the sidebar, and Export on a note |
| mdpdf | Part of Texign: covers, callouts, the colophon, exercise sheets, checks and word count | The same |
| Cartobench | The Atlas module: maps and a map maker | Atlas in the sidebar, and `C:/Maps` |
| Forgesmith | Sound's Library care: tags, covers, lyrics, MusicBrainz, genres, file names | Library care in [Sound](Sound) |

## Texign and Documents

Texign turns notes into typeset PDFs with LaTeX. It is a module, off until you switch it on in Settings, Modules. The engine comes with Curodav; the server only needs TeX Live, which `sudo curodav-ctl texign install` installs (several gigabytes) and test-builds. `update` keeps it current.

Export, on a note or in the explorer, opens a window that picks the sources: one note, every note with a tag, or Markdown files. Library citations written as `[@handle, page]` become footnotes or endnotes, with a bibliography of only what is cited. Chicago is the default style and Academia Română the other. The window also picks a cover (none, plain or modern) and whether to add a colophon.

The Documents page in the sidebar has four views:

- Builds lists each build with its sources, word count, what the checks found, the PDF and Build again.
- Recipes are saved export settings, built again with one click.
- Themes are edited in Curodav, colour by colour: text, labels, lines, accent, examples, notes, warnings and primary sources.
- Cover details hold the author, organisation, department, role, contact, version, status, place, copyright year and document ID. Empty ones are left out.

Builds run one at a time in Texign's own worker process, never inside a page request. Each PDF is kept in `Home/Documents/Exports`, beside a `.texign.json` file that builds it again. Nothing written in a note reaches LaTeX unescaped.

What mdpdf did is in Texign now: covers, callouts, the colophon, exercise sheets with an answer key, the checks run before a build, and a word count. Any `.md` file in the explorer is a source, so pandoc is not needed.

## Atlas

Atlas is Cartobench's map engine and map maker, inside Curodav. It is a module: switch it on in Settings, Modules, then install its engine and map data (about 270 MB) on the server:

```bash
sudo curodav-ctl atlas install
```

The Atlas page has three views:

- Maps shows every map in `C:/Maps` as a card with its thumbnail. Its menu opens the map maker, builds the map, makes its blank map for worksheets, and downloads the PDF or the sources. An Upload card takes a finished map.
- Map maker is Cartobench's maker, inside the page.
- Builds lists the build jobs and their state.

`C:/Maps` is a managed folder: it takes map folders and finished maps (YAML, JSON, SVG, PDF, PNG, JPEG, WebP and `.bib`).

Maps reach the rest of Curodav in two places:

- In a note, the Figure block offers the maps. A map goes in as a numbered figure that always shows its latest build, and Texign prints it as a vector figure with its sources in the bibliography.
- In Teaching, the worksheet designer has a Blank map block. Each exam numbers its own random places, and the answer sheet reads "1 = Susa; 2 = Tyre". Make the map's blank map in Atlas first.

Without the engine installed, the Atlas page still lists and serves maps; Build and the map maker say to run the install. `curodav-ctl atlas remove` takes the engine away and keeps the maps and the data.

## Forgesmith

Forgesmith was a desktop music tagger. Its engine lives inside Curodav as Sound's Library care; the desktop app is not ported:

- tags, covers and lyrics read and written in the file itself, for FLAC, MP3, M4A, Ogg Vorbis and Opus;
- album lookups on MusicBrainz, one by one or in bulk;
- Forgesmith's genre list and its genre clean-up;
- duplicates, artists spelled several ways and tidy file names.

Every change can be undone. Your music stays in `C:/Music`, readable by any other player.
