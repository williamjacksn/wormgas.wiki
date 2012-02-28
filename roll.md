Use the `!roll` command to simulate rolling dice. With no arguments, wormgas will roll a single 20-sided die. You can specify a different number of dice and a different number of sides. For example, for 5 rolls of a 6-sided die:

    !roll 5d6

The maximum number for either sides or dice is 100.

This command is subject to a cooldown timer when used in the public channel. If you use the command publicly and the cooldown timer is in effect, wormgas will send you a private message in response to your command.

If you use the command in a private message with wormgas, no cooldown timer applies.

An administrator can configure the cooldown timer with [`!config wait:roll`](config).