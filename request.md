Use the `!rq` command to manage your request queue.

If your IRC nickname is not the same as your Rainwave username, you must link your IRC nickname with your Rainwave account (using [`!id`](id)) before you can vote.

You must also link your Rainwave API Key (using [`!key`](key)), even if your IRC nickname and Rainwave username are the same.

You must be tuned in to request.

Use the [`!lookup`](lookup), [`!fav`](fav), or [`!unrated`](unrated) commands to find the `song_id` of the song you want to request. Request a song by specifying the `song_id`.

    !rq 965

wormgas will respond with a private message stating whether your request was accepted or not.

Use `!rq unrated` to quickly request many unrated songs, and `!rq fav` to quickly request many favourite songs. If you only want to request a certain number of unrated or favourite songs, specify a limit: `!rq unrated 2`.

If you want to stay tuned in but do not want your requests to play, use `!rq stash` to stash them with wormgas and remove them from your request queue. You can think of this as "pausing" your queue. You will forfeit your place in the request line if you do this.

To "resume" your request queue, use `!rq loadstash`.

Use `!rq showstash` to inspect the stash and `!rq clearstash` to clear it.