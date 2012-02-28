User the `!request` command to add a song to your request queue.

If your IRC nickname is not the same as your Rainwave username, you must link your IRC nickname with your Rainwave account (using [`!id`](id)) before you can vote.

You must also link your Rainwave API Key (using [`!key`](key)), even if your IRC nickname and Rainwave username are the same.

Use the [`!lookup`](lookup) or [`!unrated`](unrated) commands to find the `song_id` of the song you want to request. Request a song by specifying the Rainwave radio channel code and `song_id`.

    !request game 965

The short form of this command:

    !rqgame 965

wormgas will respond with a private message stating whether your request was accepted or not.