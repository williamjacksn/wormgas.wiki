The `eight_ball` plugin provides the `!8ball` command.

You can simulate the responses of a [Magic 8-Ball][0] with this command:

    !8ball

This command is subject to a waiting period when used in the public channel.
If you use the command publicly during the waiting period, Wormgas
will send you a private message in response to your command.

If you use the command in a private message with Wormgas, the waiting period does not apply.

### Settings

*   `8ball:wait`: how long (in seconds) to wait between responses in a public channel. If someone uses the `!8ball` command before the waiting period is over, Wormgas will respond with a private message and report how much time is left in the waiting period.

[0]: http://en.wikipedia.org/wiki/Magic_8-Ball
