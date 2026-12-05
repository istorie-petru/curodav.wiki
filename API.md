# REST API

Curodav has a JSON API under `/api/v1`. The [Android apps](Android-Apps) use it, and so can your own scripts. Your server's address is shown in Settings, Connections.

## Access

Make a token in Settings, Connections, New token, and send it with every request:

```bash
curl -H "Authorization: Bearer cdv_..." https://your-server/api/v1/tasks
```

A token holds only the access you switch on. Editing an area includes reading it.

| Scope | Allows |
|---|---|
| `read:notes`, `write:notes` | Notes, entries and citations |
| `write:library` | Editing sources in the library |
| `read:calendar`, `write:calendar` | Tasks, events, habits and reminders |
| `read:university`, `write:university` | University |
| `read:files`, `write:files` | Files |
| `read:media`, `write:media` | Library items, reading, music and art |

A browser login is not accepted on these addresses. After 30 failed attempts from one address within 15 minutes, further requests are refused for a while.

## Errors

An error answers with a status code and `{"detail": {"error": "...", "message": "..."}}`. A missing module, such as a switched-off Library, answers 404.

## General reading

| Address | Returns |
|---|---|
| `GET /search`, `GET /organisation` | Search results; spaces and tags |
| `GET /notes`, `GET /notes/{uid}` | Notes |
| `GET /citations`, `GET /citations/{uid}` | Sources; `.../book/search`, `/book/contents` and `/book/read` look inside a book |
| `GET /entries`, `GET /entries/{uid}`, `GET /entry-kinds`, `GET /entry-subjects` | Entries |
| `GET /university`, `GET /university/exams`, `GET /university/disciplines/{name}` | University |
| `GET /media/now`, `GET /library/stats` | Current media and reading figures |

## Tasks, events and habits

| Address | Does |
|---|---|
| `GET`, `POST /tasks`; `GET`, `PATCH`, `DELETE /tasks/{uid}` | Tasks |
| `GET`, `POST /events`; `GET`, `PATCH`, `DELETE /events/{uid}` | Events |
| `GET /habits`, `GET /habits/{uid}`, `PUT /habits/{uid}/days/{day}` | Habits and their days |
| `GET /time-blocks` | Time blocks |
| `GET /reminders`, `POST /reminders/phone` | Reminder settings; a phone says which reminders it handles |

Tasks and events accept only existing tags from one space.

## Notes for apps

| Address | Does |
|---|---|
| `PATCH /notes/{uid}/blocks` | Edit blocks; send the revision in `If-Match` |
| `GET /notes/{uid}/versions`, `POST /note-versions/{uid}/restore` | History |
| `GET /notebook/index`, `POST /notebook/bodies` | The note list, then the text of up to 100 notes |
| `GET /notebook/names`, `GET /notebook/library` | Names for links and mentions; sources |
| `PUT /notebook/notes/{uid}` | Save a whole note |
| `PUT /notebook/notes/{uid}/sources` | Set a note's sources |
| `PUT /notebook/sources/{uid}`, `GET /notebook/sources/{uid}/citation` | Save a source; get its citation |
| `PUT /notebook/entries/{uid}` | Save an entry |
| `POST /notebook/images`, `GET /notebook/images/{id}` | Pictures in notes |

## Files

| Address | Does |
|---|---|
| `GET /files`, `/files/search`, `/files/recent` | List a folder, search, recent files |
| `GET /files/content`, `/files/thumbnail` | Download (with `Range`) and thumbnails |
| `PUT /files/content` | Save a text file under Home, up to 2 MB |
| `POST /files/folder`, `/files/upload`, `/files/rename`, `/files/move` | Change files |
| `DELETE /files` | Move to the bin |
| `GET`, `DELETE /files/trash`; `POST /files/trash/restore` | List, purge and restore from the bin |

Finance, Accounts and System are not listed or readable.

## Library and reading

| Address | Does |
|---|---|
| `GET /media/items`, `.../{uid}/cover`, `/citation`, `/file`, `/rating`, `/reading` | Items and book files |
| `PUT .../{uid}/position`, `POST .../{uid}/time` | Reading place and time |
| `POST`, `PATCH`, `DELETE .../{uid}/highlights` | Highlights |
| `POST`, `DELETE .../{uid}/bookmarks` | Bookmarks |
| `PATCH .../{uid}/tracking` | Status, progress and rating |
| `GET /media/browse`, `/media/search`, `/media/browse/cover` | Trending, popular and found titles |
| `POST /media/items` | Add one of them to the library |
| `GET /media/lookups`, `GET /media/stats` | Lookup sources and statistics |

## Music

All addresses start with `/media/music`.

| Address | Does |
|---|---|
| `GET /tracks`, `POST /scan` | The track list; read the folder again |
| `GET /tracks/{id}/stream`, `/cover`, `/lyrics` | One track |
| `GET`, `PUT /lyrics-online`, `PUT /favourites`, `POST /plays` | Lyrics setting, favourites, plays |
| `GET`, `POST /playlists`; `PATCH`, `DELETE /playlists/{uid}` | Playlists; `/restore` and `/picture` also exist |
| `GET /stats` | Listening figures |

## Art

All addresses start with `/media/art`.

| Address | Does |
|---|---|
| `GET /media/art` | The whole collection; add `?sensitive=true` to include hidden pictures |
| `POST /items`, `PATCH`, `DELETE /items/{uid}`, `POST /bulk` | Add and edit pictures; `/restore` brings one back |
| `GET /items/{uid}/image`, `/related` | The picture and similar ones |
| `POST /items/{uid}/crop`, `/versions`; `PUT /items/{uid}/shown` | Crops and versions |
| `GET /near-duplicates` | Look-alike pictures |
| `/keywords/{name}`, `/categories/{name}`, `/rules` | Keywords, categories and graph rules |
| `/boards`, `/links`, `/profile` | Boards, saved links and the profile |

## Documents

All under `/api/v1/documents`, while the Texign module is on. Reading needs `read:notes` (recipes need `read:files`); building or changing needs `read:notes` and `write:files`.

| Call | Does |
|---|---|
| `POST /documents` | Queues a build from a spec, `{"text": ...}` or `{"recipe": name}`; answers 202 |
| `GET /documents/jobs`, `GET /documents/jobs/{id}` | Recent builds, or one with its state and file |
| `GET /documents/options` | Allowed choices, defaults and themes |
| `PATCH /documents/settings` | Changes the defaults |
| `PUT`, `DELETE /documents/themes/{name}` | Saves or removes a custom theme |
| `GET /documents/recipes`, `PUT`, `DELETE /documents/recipes/{name}` | Saved specs |

## Connecting AI tools

The MCP address, `/mcp`, is shown on the same Settings page. It uses the same tokens, or signs in through OAuth.
