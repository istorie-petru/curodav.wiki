# Pictures and photos

Curodav keeps two kinds of image apart. Pictures are images you collect, such as art, references and screenshots, and they live in Pineart. Photos are the pictures and videos you take, and they live in Captures. Each is a web app of its own with a phone app beside it.

## Pineart

Pineart is at `/pineart`, and Pictures in the sidebar opens it. It shows your pictures as a feed, in the manner of Pinterest. A picture opens in its own window, with its variants in a strip under it and its boards, tags and source beside it.

- Boards group pictures by hand, and keywords describe them. Keywords can be grouped into categories and drawn as a graph.
- A picture can have versions and crops, and look-alike pictures are found for you.
- Pictures with a sensitive (NSFW) keyword show only in NSFW mode, even when a search names the keyword. On the web the mode lasts until the tab closes.
- Deleted pictures go to the trash, where they can be restored.

Pineart's links are Feeds links with the keyword Pineart, with their covers. See [Feeds, Finance and Accounts](Feeds-Finance-and-Accounts). A link with a sensitive keyword shows only in Pineart's Links in NSFW mode, never in Feeds or search.

The phone app Curodav Pineart shows the same pictures, and a picture shared from another app on the phone can be saved into it. To bring a collection from the old stand-alone Pineart, see [Syncthing](Syncthing#bringing-a-pineart-collection).

## Captures

Captures is a module: switch it on in Settings, Modules. It is at `/captures` and in the avatar menu. It shows the photos and phone videos you upload or sync.

| View | What it shows |
|---|---|
| Timeline | Every photo by day and month, newest first |
| Places | Photos grouped by the town they were taken in |
| Videos | Only the videos |
| Albums | Albums you make by hand, and albums made for you from a place or a time |
| Favourites, Archive, Bin | Photos you starred, put away or deleted |

Place names come from a list of towns kept on the server, so a photo's position is never sent anywhere. HEIC pictures from iPhones are read, and small copies for the timeline are made on first use, outside the synced folder.

## Getting photos onto the server

Captures keeps the photos as plain files in `YYYY/MM` folders. There are three ways to fill it:

- Upload in Captures, or put a photo in α and choose Add to Photos. Big uploads carry on where they stopped if the connection drops, and a photo already on the server is never stored twice.
- Share the phone's camera folder through Syncthing and accept it as Photos in Settings, Connections.
- The Curodav Captures phone app backs up the phone's photos and videos by itself, sending only what the server lacks.

A photo moved or renamed on disk keeps its place in Captures, its album and its favourite mark. A photo deleted on disk goes to the Captures bin. If most photos vanish at once, as when a sync goes wrong, nothing is binned.

Deleting a photo on the phone never deletes it on the server, and the phone app offers to remove only copies the server confirms it holds.

## Their own addresses

Pineart and Captures can each open at the root of a host name of their own, such as `photos.example.com`. See [Web apps on their own names](Deploying-with-curodav-ctl#web-apps-on-their-own-names).
