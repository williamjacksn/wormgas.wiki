Use `!nowplaying` to see what is currently playing on the radio.

You must specify a Rainwave radio channel code. For example, to see what is currently playing on the Game channel:

    !nowplaying game

The short form of this command:

    !npgame

Output is in the form:

    Now playing on the {channel_name} channel: {album} // {title} // {artist} [ url ] (# votes, rated #, requested by {requester})

This command can only be used in the public channel once per song. If you use the command publicly and it has already been used during the currently playing song, wormgas will send you a private message in response to your command. If you use the command in a private message with wormgas, this restriction does not apply.

### Related commands

To see what was previously playing on the radio, use the [`!prevplayed`](prevplayed) command. To see what is coming up next, use the [`!next`](next) command.