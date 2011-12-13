You can use the `!election` command to see candidates in an election on the radio. You must specify a Rainwave radio channel code. For example, to see the election that is currently being decided on the Game channel:

    !election game

The candidates in the election are assigned a number that you can use with the [`!vote`](vote) command to vote in the election.

To look into the future and see the next election that will begin after the current election ends, specify `1` as the second argument:

    !election game 1

The short form of this command:

    !elgame
