# Integrated apps

Several of the author's own programs used to run beside Curodav. They are now part of it and are managed there, so there is nothing separate to install, update or keep in step.

| Was | Is now | Where to find it |
|---|---|---|
| Texign | The Texign module: PDFs from notes and Markdown | Settings, Modules, Texign, and Export on a note |
| Forgesmith | Sound's Library care: tags, covers, lyrics, MusicBrainz, genres, file names | Library care in [Sound](Sound) |
| mdpdf | Texign's export of Markdown files to PDF | Export on a Markdown file in the explorer |

## Texign

Texign turns notes into typeset PDFs with LaTeX. It is a module, off until you switch it on, and it needs TeX Live on the server: `sudo curodav-ctl texign install` installs TeX Live, the fonts and Texign itself (several gigabytes), and `update` keeps them current.

Export, on a note or in the explorer, opens a window that picks the sources: one note, every note with a tag, or Markdown files. Library citations written as `[@handle, page]` become footnotes or endnotes, with a bibliography of only what is cited. Chicago is the default style, and Academia Română is the other.

Builds run one at a time in Texign's own worker process, never inside a page request, so a long build never slows the app. Each PDF is kept in `Home/Documents/Exports`, beside a `.texign.json` file that builds it again. Saved recipes, a one-line form and custom themes are in the Texign settings, and the same is open to the API and the AI connector.

Nothing written in a note reaches LaTeX unescaped.

## Forgesmith

Forgesmith was a desktop music tagger. Its engine now lives inside Curodav as Sound's Library care, without the desktop interface:

- tags, covers and lyrics read and written in the file itself, for FLAC, MP3, M4A, Ogg Vorbis and Opus;
- album lookups on MusicBrainz, one by one or in bulk;
- Forgesmith's genre list and its genre clean-up;
- duplicates, artists spelled several ways and tidy file names.

Every change can be undone. Your music stays in `C:/Music`, readable by any other player.

## mdpdf

mdpdf turned Markdown into PDF through pandoc. Notes are Markdown files now, so Curodav does that itself: Texign's export takes any `.md` file from the explorer as a source, with the same citations and themes as notes. pandoc is not needed.

## Coming next

Cartobench, the map workbench, is being rebuilt inside Curodav as a module of its own, Atlas, for maps in notes and blank-map worksheets. It is not in 5.4.1.
