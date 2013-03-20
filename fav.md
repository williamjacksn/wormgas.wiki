Use the `!fav` command to find songs that you have marked as favourite on the radio. Specify a Rainwave radio channel code and, optionally, the number of favourite songs you want to see.

    !fav ocr 6

wormgas will include the `song_id` in the response, which you can then use with the [`!rq`](request) command to add a song to your request queue.

If a favourite song is currently in cooldown, wormgas will also mention how long until the song becomes available.

The `!fav` command can be used in the public channel or in a private message, but wormgas will always respond with a private message.