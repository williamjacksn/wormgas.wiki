A music manager can use the `!cooldown` command to manage cooldown groups for music on the radio. To add all songs in an album to a cooldown group, use:

    !cooldown add album [album_id] [cdg_name]

To add an individual song to a cooldown group, use:

    !cooldown add song [song_id] [cdg_name]

To remove all songs in an album from a cooldown group. use:

    !cooldown drop album [album_id] [cdg_name]

To remove an individual song from a cooldown group, use:

    !cooldown drop song [song_id] [cdg_name]

If you do not specify a cooldown group name to the `drop` command, the song or album will be removed from all cooldown groups.

You can find song and album ids using the [`!lookup`](lookup) command.

You can use the short form `!cd` instead of `!cooldown`.

Only administrators with a [privlevel](privlevel) greater than or equal to 1 can use the `!cooldown` command. The command can be used in the public channel or in a private message, but wormgas will always respond with a private message.