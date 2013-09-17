Use the `!wa` command to send a query to Wolfram Alpha:

    <William> !wa population of texas  
    <wormgas> 25.67 million people  (2012)

This command is subject to a cooldown timer when used in the public channel. If you use the command publicly and the cooldown timer is in effect, wormgas will send you a private message in response to your command.

If you use the command in a private message with wormgas, no cooldown timer applies.

Before using this command, an administrator must obtain a [Wolfram Alpha AppID](https://developer.wolframalpha.com/portal/myapps/) and give it to wormgas using [`!set wa:apikey <app-id>`](set). An administrator can configure the cooldown timer with [`!set wait:wa`](set).