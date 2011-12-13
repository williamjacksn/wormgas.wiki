Use the `!flip` command to simulate a coin toss. wormgas will respond with `Heads!` or `Tails!`.

    !flip

This command is subject to a cooldown timer when used in the public channel.
If you use the command publicly and the cooldown timer is in effect, wormgas
will send you a private message in response to your command.

If you use the command in a private message with wormgas, no cooldown timer
applies.

An administrator can configure the cooldown timer with [`!config wait:flip`](config).