# Notes

The Notebook holds your notes, a weekly journal, entries and citations, with Documents and Atlas as its other tabs. Every note is a Markdown file, so the file is the note: edit it in Curodav, in another editor on your computer or in Curodav Mini, and the others follow.

## Where a note's file sits

Notes live in α, your own volume (see [Files and volumes](Files-and-Volumes)). Any `.md` file in α is a note, wherever it is.

- A new note made in the Notebook starts in `<space>/<tag>/`. A note with no space starts in `Unfiled`.
- A journal entry starts in `Journal/<year>` and is named by its week, such as `2026-49`.
- A note made in a folder of the explorer starts in that folder.

After that, the file stays where you put it, and the folder says nothing about the note. Tags are labels written in the note's header, and the note's space follows its tags, as a task's does. Moving a file changes only where it is. Renaming a file renames the note, and every note that links to it is updated.

## What a note file looks like

The file holds a short header with the note type, tags, journal week, pin, creation time and the note's own fields. The title is the file name. The body is Markdown.

```markdown
---
type: Lecture
tags: [history]
created: 2026-12-09T10:15:00
---
The treaty was signed in 1920 [@hitchins1996, 45]. See [[Trianon]].
```

Pictures in a note are kept in a hidden `.attachments` folder beside it.

Curodav Markdown adds a few things to plain Markdown:

- `[[Title]]` links to another note by its title.
- `[@handle, page]` cites a source from the Library, and becomes a footnote or endnote when exported.
- Callouts, tables, footnotes, checklists and mentions of people and entries.

## Writing

A note opens over the page you were on, with its title and one line of properties at the top, edited in place. The live view shows the note like a printed page, in the Literata typeface, without Markdown marks. `Ctrl+E` switches to the Markdown view, which shows the source with line numbers, find and replace and folding. The view you used last is kept.

Type `/` for the slash menu: headings, lists, tables, callouts, figures, a citation, a link to a note. A figure can be a map from [Atlas](Integrated-Apps#atlas), which always shows its latest build. A right panel has four tabs: Outline, Links, Sources and Highlights. A cited book can be opened beside the note and quoted into it.

Saving is automatic. What you type is kept in the browser first and written to the server after, and the file follows three seconds after you stop typing. Back walks your browser history, as on any other page.

## New notes and templates

New note asks for a template. Templates are Markdown files in `Templates/Notes`, so you can make one by saving any note there. The note's type decides its fields, set in Settings, Modules, Notebook.

## Versions and conflicts

Each note keeps earlier versions, which you can restore. When a file changes on disk and the note changed in Curodav at the same time, the later change wins and the other is kept as a version. No conflict is ever shown. A Syncthing conflict copy becomes a version of its note.

A deleted file deletes its note and keeps its text as a version. A note deleted in Curodav puts its file in the Bin.

## Entries and citations

Entries are short records of terms, people, places or events. Curodav finds them in notes that mention them, and an entry can point to Library works with pages.

A source gets a handle, such as `hitchins1996`, the first time it is cited. The citation format is Chicago or Academia Română, chosen in the Notebook settings. Ibid. and op. cit. are worked out for you. BibLaTeX export is keyed by handle.

## Export

A note exports as Markdown. With the Texign module on, notes also export to PDF: one note, every note with a tag, or Markdown files from the explorer, with footnotes or endnotes and a bibliography of what is cited. To design a document rather than print a note, use the Notebook's Documents tab, which copies notes in as text. See [Integrated apps](Integrated-Apps).

## On the phone

Curodav Mini reads and writes notes as Markdown, offline too. See [Android apps](Android-Apps).

## Editing files from a computer

Share α with your computer through Syncthing (see [Syncthing](Syncthing)) and edit the files with any Markdown editor. Curodav looks for changed files every 15 seconds, and reads at once what you change in the explorer.
