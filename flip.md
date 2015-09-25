The `flip` plugin provides the `!flip` command.

Use the `!flip` command to simulate a coin toss. Wormgas will respond with `Heads!` or `Tails!`.

    <William> !flip  
    <wormgas> Heads!

This command is subject to a waiting period when used in the public channel.
If you use the command publicly during the waiting period, Wormgas
will send you a private message in response to your command.

If you use the command in a private message with Wormgas, the waiting period does not apply.

### Settings

*   `flip:wait`: how long (in seconds) to wait between responses in a public channel. If someone uses the `!flip` command before the waiting period is over, Wormgas will respond with a private message and report how much time is left in the waiting period.
