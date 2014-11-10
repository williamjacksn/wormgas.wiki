Use the `!request` (or `!rq`) command to manage your request queue.

If your IRC nickname is not the same as your Rainwave username, you must link your IRC nickname with your Rainwave account (using [`!id`](id)) before you can use `!request`.

You must also link your Rainwave API Key (using [`!key`](key)), even if your IRC nickname and Rainwave username are the same.

You must be tuned in to request.

If you know the `song_id` of the song you want to request, request it by specifying the `song_id`.

    !rq 965

wormgas will respond with a private message stating whether your request was accepted or not.

Use `!rq unrated` to fill your request queue with unrated songs, and `!rq fav` to fill your request queue with favourite songs.

If you want to stay tuned in but do not want your requests to play, use `!rq pause` to pause your request queue.

To resume your request queue, use `!rq resume`.

Use `!rq clear` to remove all songs from your request queue.