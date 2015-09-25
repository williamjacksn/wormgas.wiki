The [`greet`][0] plugin allows Wormgas to automatically send a message to the channel when certain users join. The plugin provides the `!greet` command to manage user greetings.

[0]: https://github.com/williamjacksn/wormgas/blob/master/plugins/greet.py

Only administrators (channel half-operators, operators, and owners) can use `!greet`.

To begin, use `!greet auto` to see if the automatic greeting system is on or off. Use `!greet auto on` to turn it on and `!greet auto off` to turn it off.

Use `!greet list` to see all currently registered greetings. User nick matches ignore case, so the list of nicks that Wormgas reports will be all lower-case.

Use `!greet add <nick> <message>` to register a greeting. Whenever `<nick>` joins the channel (and the automatic greeting system is turned on), Wormgas will send `<message>` to the channel. If `<message>` starts with `/me`, Wormgas will perform the action indicated instead of sending a message.

Use `!greet drop <nick>` to remove the greeting for `<nick>`.

Use `!greet send <nick>` to send the greeting for `<nick>` to the channel, as if the user just joined.