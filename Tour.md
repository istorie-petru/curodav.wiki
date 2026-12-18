# A tour of Curodav

Curodav runs on one server you own and keeps everything there. You use it in a browser, as four focused web apps beside the main one, and through phone apps. This page says what each part is for and where to open it.

## How it is put together

Your files are the truth. Notes, books, articles, music, films, pictures and photos are real files in folders on the server disk, and Curodav keeps an index of them in its database. Records that are not files, such as tasks, events, contacts, transactions and tracked films, live in the database only.

Everything is organised by spaces and tags. A space is a large area of your life, such as Work or University, and a tag is a smaller group inside it, which belongs to one space.

## The main app

Every page has the same frame: the sidebar, one header bar and, on a computer, a panel on the right where an item opens. The header holds Back and Forward, a search of the page you are on, Filters, the page's own buttons and a ⋯ menu. The sidebar opens the apps; its order, and which apps show, are set in Settings, Appearance.

| App | What it is for |
|---|---|
| Home | The Secretariat: what is due, what is next and what you are working on |
| Calendar | Four-week, week, month, day, agenda and timetable views of your events |
| Tasks | Tasks and habits |
| Explorer | Your own files, in volumes like the drives of a computer. See [Files and volumes](Files-and-Volumes) |
| Notebook | Notes, the journal, entries and citations, with Documents and Atlas as tabs. See [Notes](Notes) and [Integrated apps](Integrated-Apps) |
| Library | Every work you read, watch or cite. See [Library and reading](Library-and-Reading) |
| Feeds | News sources, articles and saved links |
| Contacts | People and organisations |
| Finance | Transactions, accounts and insights |
| Accounts | A password vault |
| University and Teaching | Study and teaching modules. See [Study and teaching](Study-and-Teaching) |

Your picture at the top right opens a menu with Home, Settings, Logs and Backup, and links to the web apps. The bell beside it holds notifications and the long jobs that are running, which you can stop. The plus button adds anything from anywhere, and `Ctrl+K` searches every app.

## The web apps

Four apps have their own layout and sidebar and can have their own address, such as `sound.example.com`. They use the same login and the same theme as the main app.

| App | Address | What it is for |
|---|---|---|
| Plack | `/plack` | Reading books and comics, watching films and series, and tracking them. See [Library and reading](Library-and-Reading) |
| Sound | `/sound` | Music. See [Sound](Sound) |
| Pineart | `/pineart` | Pictures in boards, with keywords and a keyword graph |
| Captures | `/captures` | The photos and videos you take. See [Pictures and photos](Pictures-and-Photos) |

## Modules

Some parts are modules that you switch on in Settings, Modules: Notebook, Library, Finance, Accounts, University, Teaching, Captures, Texign and Atlas. A module that is off has no pages, no sidebar entry and no API routes.

## The phone apps

Seven Android apps talk to the same server: Mini, Plack, Sound, Pineart, Purse, Feeds and Captures. See [Android apps](Android-Apps).

## Settings

Settings has these groups:

- General holds your profile, notifications, preferences, the theme and the sidebar.
- Core holds the calendar, tasks, tags, spaces and feeds.
- Modules switches modules on and off and holds their settings.
- Web apps holds Plack, Sound, Pineart and Captures: each one's address, whether it shows in your menu, its phone app and its own settings.
- PDF engine holds the engines, documents, themes, maps, the place database and builds, for Documents and Atlas.
- Connections pairs phones and computers, makes volumes from Syncthing folders and connects AI tools.
- Data holds backups, export and import, maintenance, published lists and logs.
