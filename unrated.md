Use the `!unrated` command to find songs that you have not yet rated. Specify a Rainwave radio channel code and, optionally, the number of unrated songs you want to see.

    !unrated ocr 6

wormgas will include the `song_id` in the response, which you can then use with the [`!request`](request) command to add a song to your request queue.

If an unrated song is currently in cooldown, wormgas will also mention how long until the song becomes available.

The `!unrated` command can be used in the public channel or in a private message, but wormgas will always respond with a private message.