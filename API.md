# API and AI connector

Curodav has a JSON API under `/api/v1` and an MCP server at `/mcp` for AI assistants. The [Android apps](Android-Apps) use the API, and so can your own scripts. Your server's address is shown in Settings, Connections.

## Access

Make a token in Settings, Connections, New token, and send it with every request:

```bash
curl -H "Authorization: Bearer cdv_..." https://your-server/api/v1/tasks
```

A token holds only the access you switch on. Editing an area includes reading it.

| Area | Read | Edit |
|---|---|---|
| Notes, entries and citations | `read:notes` | `write:notes` |
| Library sources | `read:notes` | `write:library` |
| Tasks, events, habits and reminders | `read:calendar` | `write:calendar` |
| Files | `read:files` | `write:files` |
| Library items, reading, music and art | `read:media` | `write:media` |
| Pictures and photos | `read:images` | `write:images` |
| Finance | `read:finance` | `write:finance` |
| Contacts | `read:contacts` | `write:contacts` |
| Feeds, articles and saved links | `read:feeds` | `write:feeds` |
| University | `read:university` | `write:university` |
| Teaching | `read:teaching` | none: Teaching is read-only |

A browser login is not accepted on these addresses. After 30 failed attempts from one address within 15 minutes, further requests are refused for a while.

## Errors

An error answers with a status code and `{"detail": {"error": "...", "message": "..."}}`. A switched-off module answers 404, and so does a file that is missing on disk.

## General

| Address | Returns |
|---|---|
| `GET /server` | The version, the modules that are on and the API features, so an app can ask you to update the server |
| `GET /search` | Search across every app: notes, tasks, files, songs, articles, links, transactions and pictures |
| `GET /organisation` | Spaces and tags |
| `GET /media/now`, `GET /library/stats` | What you are reading or watching, and reading figures |

## Tasks, events and habits

| Address | Does |
|---|---|
| `GET`, `POST /tasks`; `GET`, `PATCH`, `DELETE /tasks/{uid}` | Tasks |
| `GET`, `POST /events`; `GET`, `PATCH`, `DELETE /events/{uid}` | Events. A repeating event is deleted one occurrence at a time |
| `GET /habits`, `GET /habits/{uid}`, `PUT /habits/{uid}/days/{day}` | Habits and their days |
| `GET /reminders`, `POST /reminders/phone` | Reminder settings; a phone says which reminders it handles |

Tasks and events accept only existing tags from one space.

## Notes

| Address | Does |
|---|---|
| `GET /notes`, `GET /notes/{uid}` | Notes |
| `GET /notebook/index`, `POST /notebook/bodies` | The note list, then the Markdown of up to 100 notes |
| `PUT /notebook/notes/{uid}` | Save a whole note as Markdown |
| `GET /notes/{uid}/versions`, `POST /note-versions/{uid}/restore` | History |
| `GET /notebook/names`, `GET /notebook/library` | Names for links and mentions; sources |
| `PUT /notebook/notes/{uid}/sources`, `PUT /notebook/sources/{uid}` | A note's sources; save a source |
| `GET /citations`, `GET /citations/{uid}` | Sources; `.../book/search`, `/book/contents` and `/book/read` look inside a book |
| `GET /entries`, `GET /entries/{uid}`, `PUT /notebook/entries/{uid}` | Entries |
| `POST /notebook/images`, `GET /notebook/images/{id}` | Pictures in notes |

## Files

| Address | Does |
|---|---|
| `GET /files`, `/files/search`, `/files/recent` | List a folder, search, recent files |
| `GET /files/content`, `/files/thumbnail` | Download (with `Range`) and thumbnails |
| `PUT /files/content` | Save a text file of your own (in α or a volume), up to 2 MB |
| `POST /files/folder`, `/files/upload`, `/files/rename`, `/files/move` | Change files; a managed folder takes only its own kinds |
| `DELETE /files` | Move to the Bin |
| `GET`, `DELETE /files/trash`; `POST /files/trash/restore` | List, purge and restore from the Bin |

A path that a file was renamed or moved from keeps working for a while, so a phone app that cached it still finds it.

## Library, films and reading

| Address | Does |
|---|---|
| `GET /media/items`, `.../{uid}/cover`, `/citation`, `/file`, `/rating`, `/reading` | Items and book files |
| `PUT .../{uid}/position`, `POST .../{uid}/time` | Reading place and time |
| `POST`, `PATCH`, `DELETE .../{uid}/highlights`; `POST`, `DELETE .../{uid}/bookmarks` | Highlights and bookmarks |
| `PATCH .../{uid}/tracking` | Status, progress and rating |
| `GET /media/browse`, `/media/search`; `POST /media/items` | Trending, popular and found titles, and adding one |
| `GET /media/videos`, `GET /media/videos/{id}` | Films and episodes, joined to their Library entries |
| `GET .../{id}/file`, `/poster`, `/subtitles/{which}`; `POST .../{id}/prepare`; `PUT .../{id}/place` | Play a video, get it ready, keep the place |

## Music and art

| Address | Does |
|---|---|
| `/media/music/tracks`, `/tracks/{id}/stream`, `/cover`, `/lyrics` | Songs. A renamed song keeps its number |
| `/media/music/playlists`, `/favourites`, `/plays`, `/stats` | Playlists, favourites, plays and listening figures |
| `/media/art`, `/media/art/items/{uid}`, `/boards`, `/keywords/{name}`, `/rules` | Pineart's pictures, boards, keywords and graph rules |
| `/images`, `/images/albums`, `/images/slots/{kind}/{target}` | Picking a picture as a cover, banner or profile photo |

## Captures

All under `/captures`, with `read:images` or `write:images`.

| Address | Does |
|---|---|
| `GET /captures`, `/days`, `/places`, `/folders`, `/suggest` | The timeline and its filters |
| `GET /{uid}/file`, `/{uid}/rendition` | A photo or video, or a smaller copy |
| `GET`, `POST /albums`; `GET`, `PATCH`, `DELETE /albums/{uid}` | Albums |
| `POST /known` | Which content hashes the server already has |
| `POST /uploads`, `PUT /uploads/{id}`, `POST /uploads/{id}/finish` | A resumable upload in parts |

## Finance, contacts and feeds

| Address | Does |
|---|---|
| `GET /finance`; `GET`, `POST /finance/transactions`; `PUT`, `DELETE /finance/transactions/{uid}` | Accounts, balances and transactions |
| `GET`, `POST /contacts`; `GET`, `PATCH`, `DELETE /contacts/{uid}`; `GET /contacts/{uid}/photo` | Contacts |
| `GET`, `POST /feeds`; `PATCH`, `DELETE /feeds/{uid}`; `POST /feeds/{uid}/refresh` | Sources |
| `GET /feeds/items`, `PATCH /feeds/items/{uid}`, `POST /feeds/items/read` | Articles, and marking them read |
| `GET`, `POST /feeds/opml` | OPML export and import |
| `GET`, `POST /links`; `PATCH`, `DELETE /links/{uid}`; `GET /links/{uid}/cover` | Saved links |

## Study and teaching

| Address | Does |
|---|---|
| `GET /university`, `/university/exams`, `/university/disciplines/{name}` | University |
| `GET /teaching`, `/teaching/courses/{uid}`, `/teaching/plans`, `/teaching/questions`, `/teaching/worksheets` | Teaching, read only |

## Documents

All under `/documents`, while the Texign module is on. Reading needs `read:notes`; building or changing needs `read:notes` and `write:files`.

| Call | Does |
|---|---|
| `POST /documents` | Queues a build from a spec, `{"text": ...}` or `{"recipe": name}`; answers 202 |
| `GET /documents/jobs`, `GET /documents/jobs/{id}` | Recent builds, or one with its state and file |
| `GET /documents/options`, `PATCH /documents/settings` | Choices and defaults |
| `PUT`, `DELETE /documents/themes/{name}`; `GET`, `PUT`, `DELETE /documents/recipes/{name}` | Custom themes and saved specs |

## Connecting an AI assistant

The MCP address is `https://<your-address>/mcp`, shown in Settings, Connections. Add it to your assistant as a custom connector: it signs in through OAuth, or uses a token as above.

The assistant gets tools for notes, citations, the Library, tasks, events, contacts, University, finance, feeds, habits, music, files, pictures and Teaching, each under the same access as the API. No tool deletes anything: entries, notes and files can be changed or added, never removed. Teaching can only be read.
