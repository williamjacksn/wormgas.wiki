An administrator can use the `!set` command to see and change many settings that affect how wormgas operates. Use the command with no arguments to see [all available settings](config-reference):

    !set

If you want to see the current value of a particular setting, use `!set [name]`, where `[name]` is the name of the setting you want to see. For example, to see how long the `!8ball` cooldown timer is:

    !set wait:8ball

To change a setting, specify a new value as a second argument. For example, to change the `!8ball` cooldown timer to 60 seconds:

    !set wait:8ball 60

To remove or unset a setting, use `!unset`. This command will remove a join response for a particular IRC nickname:

    !unset joinresponse:William

Only half-operators, operators, or owners can use the `!set` command. The command can be used in the public channel or in a private message, but wormgas will always respond with a private message.