Use the `!rock`, `!paper`, or `!scissors` commands to play a game of Rock, Paper, Scissors with wormgas.

    William: !rock
    wormgas: You challenge with rock. I counter with rock. We draw! Your current record is 0-1-1 (w-d-l).

wormgas uses your IRC nick to keep track of your RPS record. You can see your own record with this command:

    !rps record

You can see another person's record if you include their IRC nick:

    !rps record Blorp

You can also see the aggregate global record for all RPS games:

    !rps record !global

Use `!rps stats` to see how often you choose rock, paper, or scissors. You can see another player's statistics if you specify their IRC nick.

Use `!rps reset` to reset your record and delete you game history. There is no confirmation and this cannot be undone.

Use `!rps who` to see a list of known players.

An administrator with [privlevel](privlevel) greater than or equal to 2 can use `!rps rename` to reassign stats and game history from one nick to another. For example, if a player used two different nicks and wants to combine the record and statistics for both nicks, an administrators can do so with this command.

    !rps rename oldnick newnick

These commands are subject to a cooldown timer when used in the public channel. If you use any of these commands publicly and the cooldown timer is in effect, wormgas will send you a private message in response to your command.

If you use any of these commands in a private message with wormgas, no cooldown timer applies.

An administrator can configure the cooldown timer with [`!config wait:rps`](config).