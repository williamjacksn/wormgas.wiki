You can use the `!next` command to see what is coming up next on the radio. You must specify a Rainwave radio channel code. For example, to see the next event scheduled on the Game channel:

    !next game

If the next event is an election, the candidates in the election are assigned a number that you can use with the [`!vote`](vote) command to vote in the election.

The short form of this command:

    !nxgame

If you are currently tuned in to a channel and your IRC nick matches your Rainwave username (or you have associated your IRC nick to your Rainwave account with [`!id`](id)), you can omit the channel code:

    !nx

This command can only be used in the public channel once per song. If you use the command publicly and it has already been used during the currently playing song, wormgas will send you a private message in response to your command. If you use the command in a private message with wormgas, this restriction does not apply.
