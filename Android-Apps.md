# Android apps

Five apps connect an Android phone to your Curodav server. Each one is version 1.1.

| App | What it does |
|---|---|
| Curodav Mini | Files, notes, tasks, calendar and habits |
| Curodav Plack | Books, films and series, with a reader |
| Curodav Sound | Music |
| Curodav Pineart | Pictures, boards and keywords |
| Curodav Purse | Money: expenses, accounts and scheduled payments |

## Before you install

- You need Android 8.0 or newer.
- The server must run Curodav 5.1.6 or newer. Purse and the dictionary in Plack need 5.3.0.
- The phone must reach the server over HTTPS. See [Exposing it safely](Configuration#exposing-it-safely).
- Notes need the Notebook module switched on, books, music and pictures need the Library, and Purse needs Finance.

The apps keep a cache on the phone. Your data stays on the server.

## Install

1. On the phone, open the [releases page](https://github.com/istorie-petru/curodav-sdk/releases/latest).
2. Download the APK of each app you want.
3. Open the file and allow the install when Android asks.

To update, install the newer APK over the old one.

## Pair the phone

1. In the web app, open Settings, then Connections.
2. Next to All phone apps, press Connect all.
3. In any Curodav app, choose Scan QR code and point the phone at the code.

The app that scans the code passes the other installed Curodav apps their own access. This works only between apps signed with the same key, so install them all from the same releases page.

The code is shown once. If a phone cannot reach the address in your browser, open Curodav at the server's network address and connect again. To connect or remove one app, use its own row on the same page.

## Curodav Mini

Mini browses and edits your files, writes notes in Markdown and keeps your tasks, events, habits and agenda. It has widgets for the agenda, the month, habits and notes, and it makes its own reminders. While a phone is reminding you, your browsers stop getting the same reminders as web notifications.

Notes can be written offline. Task changes and habit days made offline are sent later. Changing events or files needs the server.

## Curodav Plack

Plack shows your library and reads EPUB, MOBI, AZW3, FB2, PDF and comic files. It keeps your place, highlights and bookmarks in step with the web reader, counts reading time and has a Continue reading widget. Protected (DRM) books cannot be opened. It also tracks titles by status and adds new ones from trending, popular and search lists. Films need a free TMDB key in the web settings.

## Curodav Sound

Sound plays your music in the background. It has playlists and collections, synced lyrics, an equaliser, a sleep timer, downloads, listening statistics and a player widget.

## Curodav Pineart

Pineart shows your pictures as a feed, with boards, links and keywords. Keywords can be grouped into categories and drawn as a graph. Pictures marked as sensitive stay hidden unless you ask for them. You can save a picture shared from another app.

If you already use Pineart, see [Syncing Pineart](Pineart-Sync).

## Curodav Purse

Purse records expenses, income and transfers, offline too, shows account balances and spending by tag, and reminds you of scheduled payments. It has widgets and can be locked. Accounts are made in the web app.
