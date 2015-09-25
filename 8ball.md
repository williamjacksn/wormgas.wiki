The [`eight_ball`][0] plugin provides the `!8ball` command.

[0]: https://github.com/williamjacksn/wormgas/blob/master/plugins/eight_ball.py

Use the `!8ball` command to simulate the responses of a [Magic 8-Ball][1]:

[1]: http://en.wikipedia.org/wiki/Magic_8-Ball

    <William> !8ball Should I go to bed?  
    <wormgas> William: Most likely.

This command is subject to a waiting period when used in the public channel.
If you use the command publicly during the waiting period, Wormgas
will send you a private message in response to your command.

If Wormgas tells you to ask again, the waiting period is temporarily deactivated.

If you use the command in a private message with Wormgas, the waiting period does not apply.

### Settings

*   `8ball:wait`: how long (in seconds) to wait between responses in a public channel. If someone uses the `!8ball` command before the waiting period is over, Wormgas will respond with a private message and report how much time is left in the waiting period.
