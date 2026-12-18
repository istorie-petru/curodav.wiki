# Android apps

Seven apps connect an Android phone to your Curodav server. Each one does one job well, and all of them keep only a cache on the phone: your data stays on the server.

| App | What it does |
|---|---|
| Curodav Mini | Today, tasks and habits, notes, files, calendar and contacts |
| Curodav Plack | Books, comics, films and series, with a reader and a player |
| Curodav Sound | Music |
| Curodav Pineart | Pictures, boards and keywords |
| Curodav Purse | Money: expenses, income, transfers and balances |
| Curodav Feeds | News sources, articles and saved links |
| Curodav Captures | The phone's photos and videos, backed up to [Captures](Pictures-and-Photos#captures) |

All the apps share one version number, such as 8.5.6.5 Histria: the eighth release, made for Curodav 5.6.5. The changelog in the apps' repository says which server each release needs.

## Before you install

- You need Android 8.0 or newer.
- The phone must reach the server over HTTPS, or over plain HTTP at a home network address (192.168.x.x, 10.x.x.x, a .local or .lan name) or a Tailscale address (100.x.y.z, a .ts.net name). An address typed without `http://` or `https://` gets the right one. See [Exposing it safely](Configuration#exposing-it-safely).
- Each app needs its part of Curodav switched on: notes need the Notebook, books, music and pictures need the Library, Purse needs Finance and Captures needs Captures.

## Install

The easiest way is [Droid-ify](https://github.com/Droid-ify/client), an F-Droid client, which also keeps the apps up to date:

1. In Droid-ify, add the repository `https://istorie-petru.github.io/curodav-sdk/repo`.
2. Install the apps you want from it.

Without Droid-ify, open the [releases page](https://github.com/istorie-petru/curodav-sdk/releases/latest) on the phone, download the APK of each app, open the file and allow the install when Android asks. To update, install the newer APK over the old one. All the apps are signed with the same key, which lets them share one pairing.

## Pair the phone

1. In the web app, open Settings, Connections.
2. Next to All phone apps, press Connect all.
3. In any Curodav app, choose Scan QR code and point the phone at the code.

The app that scans the code gives every other installed Curodav app its own access, each with only the rights it needs. The code is shown once. To connect or remove one app, use its own row on the same page. Settings, Connections warns you when the address in the code is one a phone would refuse.

## Finding your way

Every app has the same header on its main pages: a search pill, the page's own actions and your picture. Your picture opens a card with your notifications, the app's places, a switcher to the other apps, Settings and Sign out. Back is Android's back gesture.

If an app crashes or freezes, it sends a report to the server, which you find in Settings, Logs on the web.

## The apps

### Curodav Mini

Mini is the everyday app. Its bar is Today, Tasks, Notes and Files. Today shows the agenda, tasks and habits; Notes writes notes in Markdown, offline too, in a calm editor with a row of keys above the keyboard; Files browses your volumes. The calendar and contacts open from your picture's card. Mini makes its own reminders, and while it does, your browsers stop getting the same ones.

It can put your calendar into Android, synced both ways, and a read-only copy of your contacts, in a Curodav account of their own, so the phone's own apps show them. See [Calendar, tasks and contacts](Calendar-Tasks-and-Contacts#on-the-phone).

### Curodav Plack

Plack's bar is Home, Library and Tracking. It reads EPUB, MOBI, AZW3, FB2, PDF and comics, and keeps your place, highlights and bookmarks in step with the web reader; the side edges of a page turn it. It tracks titles by status, adds new ones from trending, popular and search lists, and plays the server's films and episodes, marking them watched. Protected (DRM) books cannot be opened.

### Curodav Sound

Sound plays your music in the background, with playlists, synced lyrics, an equaliser, a sleep timer, downloads with a queue, Android Auto and listening statistics. It shows the artists' pictures and the mixes' covers made on the web.

### Curodav Pineart

Pineart shows your pictures as a feed, with boards and keywords and a keyword graph. NSFW mode sits behind the phone's lock: sensitive pictures are fetched only in that mode and never written to the phone. A picture shared from another app can be saved into it.

### Curodav Purse

Purse records expenses, income and transfers on a keypad, offline too, and shows balances, history and spending by tag. It can be locked. Accounts are made in the web app.

### Curodav Feeds

Feeds shows your sources grouped by keyword, with unread, starred and all articles, search and a whole-article mode. It sends one digest in the morning and one in the evening for the feeds you marked important, and saves links from the browser's share menu.

### Curodav Captures

Captures shows the server's photos on a timeline, and the phone's own photos under On this phone, kept apart. Backup sends only what the server lacks, in pieces that carry on after a dropped connection. Deleting a photo on the phone never deletes it on the server, and Remove phone copies offers only the photos the server confirms it holds.

## Widgets and year in review

Every app has home screen widgets, each with its own look (app or phone colours, light or dark, solid or see-through) chosen on the home screen. In December, each app makes a three-page year in review as a PDF under Settings, Statistics: Mini Rundown, Plack Marginalia, Sound Replay, Pineart Gallery Night, Purse Receipts and Captures Contact Sheet.

## Building the apps

The source is in the [curodav-sdk](https://github.com/istorie-petru/curodav-sdk) repository, with build steps in its README.
