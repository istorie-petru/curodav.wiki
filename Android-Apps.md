# Android apps

Six apps connect an Android phone to your Curodav server. Each one does one job well, and all of them keep only a cache on the phone: your data stays on the server.

| App | What it does |
|---|---|
| Curodav Mini | Today, tasks and habits, notes, files, calendar and contacts |
| Curodav Plack | Books, comics, films and series, with a reader and a player |
| Curodav Sound | Music |
| Curodav Pineart | Pictures, boards and keywords |
| Curodav Purse | Money: expenses, income, transfers and balances |
| Curodav Feeds | News sources, articles and saved links |

A seventh app, Curodav Captures, is being built: it will back up the phone's photos and videos to [Captures](Pictures-and-Photos#captures).

## Before you install

- You need Android 8.0 or newer.
- The phone must reach the server over HTTPS, or over plain HTTP at a home network address (192.168.x.x, 10.x.x.x, a .local name) or a Tailscale address (100.x.y.z, a .ts.net name). See [Exposing it safely](Configuration#exposing-it-safely).
- Each app needs its part of Curodav switched on: notes need the Notebook, books, music and pictures need the Library, and Purse needs Finance.
- Use a server as new as the apps. Films in Plack and the newest Mini need 5.4.1.

## Install

1. On the phone, open the [releases page](https://github.com/istorie-petru/curodav-sdk/releases/latest).
2. Download the APK of each app you want.
3. Open the file and allow the install when Android asks.

To update, install the newer APK over the old one. All the apps are signed with the same key, which lets them share one pairing.

## Pair the phone

1. In the web app, open Settings, Connections.
2. Next to All phone apps, press Connect all.
3. In any Curodav app, choose Scan QR code and point the phone at the code.

The app that scans the code gives every other installed Curodav app its own access, each with only the rights it needs. The code is shown once. To connect or remove one app, use its own row on the same page.

## The apps

### Curodav Mini

Mini is the everyday app. Today shows the agenda, tasks and habits; Notes writes notes in Markdown, offline too; Files browses the volumes, opening at C:; and More holds the calendar and contacts. It makes its own reminders, and while it does, your browsers stop getting the same ones.

It can put your calendar into Android, synced both ways, and a read-only copy of your contacts, in a Curodav account of their own, so the phone's own apps show them. See [Calendar, tasks and contacts](Calendar-Tasks-and-Contacts#on-the-phone).

### Curodav Plack

Plack reads EPUB, MOBI, AZW3, FB2, PDF and comics, and keeps your place, highlights and bookmarks in step with the web reader. It tracks titles by status, adds new ones from trending, popular and search lists, and plays the films and episodes in `C:/Videos`, marking them watched in the Library. Protected (DRM) books cannot be opened.

### Curodav Sound

Sound plays your music in the background, with playlists, synced lyrics, an equaliser, a sleep timer, downloads with a queue, and listening statistics.

### Curodav Pineart

Pineart shows your pictures as a feed, with boards and keywords, a keyword graph and a lock for sensitive pictures. A picture shared from another app can be saved into it.

### Curodav Purse

Purse records expenses, income and transfers on a keypad, offline too, and shows balances, history and spending by tag. It can be locked. Accounts are made in the web app.

### Curodav Feeds

Feeds shows your sources grouped by keyword, with unread, starred and all articles, search and a whole-article mode. It sends one digest in the morning and one in the evening for the feeds you marked important, and saves links from the browser's share menu.

## Widgets and year in review

Every app has home screen widgets, each with its own look (app or phone colours, light or dark, solid or see-through) chosen on the home screen. In December, each app makes a three-page year in review as a PDF under Settings, Statistics: Mini Rundown, Plack Marginalia, Sound Replay, Pineart Gallery Night and Purse Receipts.

## Building the apps

The source is in the [curodav-sdk](https://github.com/istorie-petru/curodav-sdk) repository, with build steps in its README.
