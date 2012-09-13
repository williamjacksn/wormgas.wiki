You can use the `!election` command to see candidates in an election on the radio. You must specify a Rainwave radio channel code. For example, to see the election that is currently being decided on the Game channel:

    !election game

The candidates in the election are assigned a number that you can use with the [`!vote`](vote) command to vote in the election.

To look into the future and see the next election that will begin after the current election ends, specify `1` as the second argument:

    !election game 1

The short form of this command:

    !elgame

If you are currently tuned in to a channel and your IRC nick matches your Rainwave username (or you have associated your IRC nick to your Rainwave account with [`id`](id)), you can omit the channel code:

    !el

This command can only be used in the public channel once per song. If you use the command publicly and it has already been used during the currently playing song, wormgas will send you a private message in response to your command. If you use the command in a private message with wormgas, this restriction does not apply.
