# Sound and Pineart

From version 5.3.0, two web apps of their own come with Curodav. Both use your Curodav login and follow the Library switch. Settings, Modules lists them under Services beside Curodav.

## Sound

Open `/sound`. It plays your music with playlists, liked songs, synced lyrics and a full screen player.

Films and series are the files in Collections, Videos. Put them there in the explorer, or share a folder to Videos under Settings, Connections. Name episodes like `Show S01E02 - Title` or keep them in `Show/Season 1/`. Subtitle files with the video's name are offered while watching.

Nothing is converted while you watch. A file the browser cannot open is repackaged once with ffmpeg, which can take a few minutes; a picture format the browser cannot play is marked.

## Pineart

Open `/pineart`. It shows the same pictures as the phone app: the feed, boards, links, tags and the trash. To bring a collection from the old Pineart, see [Syncing Pineart](Pineart-Sync).

## Their own addresses

A host name starting with `sound.` or `pineart.` opens that app at its root. Use names one level below your domain, such as `sound.example.com`, because Cloudflare's free certificate covers no deeper. With the Cloudflare tunnel that `curodav-ctl` sets up, add this line to `/srv/curodav/shared/deploy.env` and run `sudo curodav-ctl install --dav` again:

    EXTRA_DOMAINS="sound.example.com pineart.example.com"

You sign in once on each address.
