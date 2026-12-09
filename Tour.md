# A tour of Curodav

Curodav runs on one server you own and keeps everything there. You use it in a browser, as three focused web apps beside the main one, and through phone apps. This page says what each part is for and where to open it.

## How it is put together

Your files are the truth. Books, articles, notes, music, films, pictures and photos are real files in folders on the server disk, and Curodav keeps an index of them in its database. Records that are not files, such as tasks, events, contacts, transactions and tracked films, live in the database only.

Everything is organised by spaces and tags. A space is a large area of your life, such as Work or University, and a tag is a smaller group inside it. A note's space and tag are also the folders its file sits in.

## The main app

The sidebar opens the apps. Its order, and which apps show, are set in Settings, Appearance.

| App | What it is for |
|---|---|
| Home | The Secretariat: what is due, what is next and what you are working on |
| Calendar | Month, four-week and week views of your events, with a planner for work sessions |
| Tasks | Tasks and habits |
| Explorer | Every file, in volumes like the drives of a computer. See [Files and volumes](Files-and-Volumes) |
| Notebook | Notes, the journal, entries and citations. See [Notes](Notes) |
| Library | Books, articles, films, series, anime and games, with a reader. See [Library and reading](Library-and-Reading) |
| Music and Pictures | Open the Sound and Pineart web apps |
| Feeds | News sources, articles and saved links |
| Contacts | People, with their own page each |
| Finance | Accounts and transactions |
| Accounts | A password vault |
| University and Teaching | Study and teaching modules. See [Study and teaching](Study-and-Teaching) |
| Documents and Atlas | PDF exports with Texign, and maps. See [Integrated apps](Integrated-Apps) |

The avatar at the top right opens a menu with Home, Settings, Logs and Backup, and links to the web apps. The plus button next to it adds anything from anywhere, and `Ctrl+K` searches every app.

## The web apps

Three apps have their own layout and can have their own address, such as `sound.example.com`. They use the same login and the same theme as the main app.

| App | Address | What it is for |
|---|---|---|
| Sound | `/sound` | Music, films and series. See [Sound](Sound) |
| Pineart | `/pineart` | Pictures in boards, with keywords and a keyword graph |
| Captures | `/captures` | The photos and videos you take. See [Pictures and photos](Pictures-and-Photos) |

## Modules

Some parts are modules that you switch on in Settings, Modules: Notebook, Library, Finance, Accounts, University, Teaching, Captures, Texign and Atlas. A module that is off has no pages, no sidebar entry and no API routes.

## The phone apps

Six Android apps talk to the same server: Mini, Plack, Sound, Pineart, Purse and Feeds. A seventh, Captures, is being built. See [Android apps](Android-Apps).

## Settings

Settings has five groups:

- General holds your profile, notifications, time zone, wording, theme and the sidebar.
- Core holds the calendar, tasks, spaces and tags.
- Modules switches modules on and off and holds their settings.
- Connections pairs phones and computers, holds the On Android row, makes volumes from Syncthing folders and connects AI tools.
- Data holds backups, export and import, maintenance, published lists and logs.
