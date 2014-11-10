Use the `!prevplayed` command to see what was previously playing on the radio.

You must specify a Rainwave radio channel code. For example, to see what just finished playing on the Game channel:

    !prevplayed game

Rainwave keeps track of the last three songs played. To look further into the past, add a number (`0`, `1`, `2`, `3`, or `4`) as the second argument. Leaving off the number is the same as specifying `0` as the second argument.

    !prevplayed game 2

The short form of this command:

    !ppgame

This command can only be used in the public channel once per song. If you use the command publicly and it has already been used during the currently playing song, wormgas will send you a private message in response to your command. If you use the command in a private message with wormgas, this restriction does not apply.

### Related commands

To see what is currently playing on the radio, use the [`!nowplaying`](nowplaying) command. To see what is coming up next, use the [`!next`](next) command.