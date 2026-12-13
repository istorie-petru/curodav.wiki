# UI design guide

Every screen in Curodav should look as if one hand made it. This page is the short catalogue: one pattern per recurring piece, and the rule for when a new one is allowed. Many of these rules are checked by the core tests in `webapp/tests/core/`.

Before adding a CSS class that is a near copy of something that exists, look for the existing piece below. If nothing fits, say in plain words what the new piece needs that none of these can do, and add it here in the same change.

## Shared across the web apps

The main app, Sound, Pineart, Plack and Captures share one set of tokens, fonts, buttons, inputs, windows, toasts, menus and icons, and one theme read from the account. Each app keeps its own layout. Shared scripts are in `static/ui/`.

- Themes are Fidelity (the default), Nord, Gruvbox, Black (dark only) and White (light only), each with its own accents and a custom colour.
- Text is Noto Sans. A note's live view uses Literata, so it reads like a printed page; headings and controls stay Noto Sans.
- Icons are Lucide, 16 pixels at desktop size, never emoji and never a raw SVG pasted into a template.

## Text and colour

- Text is never coloured. Colour belongs to a pill, an icon badge or a background, never to a word.
- One palette of nine colours serves tags, events and pills, and follows the theme.
- Contrast is checked by a readability index: accents must read clearly in both light and dark themes.
- Links are not underlined, except inside the text of a note.
- Quiet text: nothing explains what a label already says. No how-to lines in windows or empty states. Hint text exists only in Settings, and only for a setting that is not obvious.

## Buttons

Buttons in page headers, toolbars and bulk bars show only their icon, with a tooltip and an accessible name. A window's footer keeps words. There is one filled primary action per view, at the far right. A destructive action asks first or can be undone.

## Pills

One pill system, with an icon and a colour, for anything chosen from a short list: tags, statuses, types. One pill style per kind of data. A tag pill is a link to that tag's page, except inside another link.

## Views and inline editing

An object is shown as a view: a quiet table of rows, one field per row, label on the left and value on the right. Clicking a value swaps in the matching input, and the change saves at once; Esc puts it back. There are no edit windows, with one exception: the Accounts vault, where a password must never be saved by a stray click.

New makes the object and opens its view directly.

## Windows

Every window is written with the `modal` macro in `_modal.html`: a header with an optional Back chevron, one title and the close button; a body; and a footer with Cancel or Done on the left and the one primary on the right. An unused slot stays empty so the others do not move.

- A window is a view, a question, a pick or an action such as upload, import, unlock or new note.
- Windows never nest. Opening one from another replaces it, and Back returns.
- A body holds only rows, fields, one sentence or a list. No paragraphs, no hint text, no placeholders.
- Organisation windows (a tag, a space, a published list) put every action except Done in one three-dots menu in the header.
- A long text field in a window uses the compact note editor, with a full screen button.

## Inputs

Every control comes from `_inputs.html` or a shared component; a bare HTML control anywhere else is a violation.

- Every input has a visible label. No placeholder text.
- Numbers have no spinner arrows; dates and times use Curodav's own fields, never the browser's picker.
- A dropdown with more than seven items gets a search box by itself.
- Validation errors appear as toasts that name the field.
- Everything works from the keyboard, with a visible focus ring when reached by keyboard.

## Floating menus

Any menu, popover or bar closes on a click outside it, on Esc, and when another one opens. In the note editor, each registers with `NotebookFloating.open`.

## Settings

A Settings page is a section heading and a card of rows. Each row has its name on the left and its control on the right, and saves as it changes. A list of things you make (tags, holidays, accounts) is a list of rows with a three-dots menu each and one Add line. A log with actions per row stays a table, with anything urgent at the top and anything destructive in its own section at the bottom.

## Lists, grids and empty states

- Data with three or more columns is a real table, such as the explorer's folder table. A one-column list is a plain list.
- Cards sit in `.card-grid`, which fits as many as the width allows and lets the last row stretch. No module sets its own column count.
- A calendar event is one block look everywhere, in its colour, with no stripe or border.
- There is one empty-state component: an icon, a short title and an optional action.
- A long list pages at its foot.
