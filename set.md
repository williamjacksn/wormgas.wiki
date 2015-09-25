An administrator can use the `!set` command to see and change many settings that affect how Wormgas operates. Use the command with no arguments to see all available settings:

    !set

If you want to see the current value of a particular setting, use `!set [name]`, where `[name]` is the name of the setting you want to see. Setting names are usually prefixed with the name of the plugin they affect. For example, to see how long the `!8ball` cooldown timer is:

    !set 8ball:wait

To change a setting, specify a new value as a second argument. For example, to change the `!8ball` cooldown timer to 60 seconds:

    !set 8ball:wait 60

To remove or unset a setting, use `!unset`. This command will remove the `!8ball` cooldown timer:

    !unset 8ball:wait

See plugin-specific documentation for a list of available settings and a description of what each settings does.

Only half-operators, operators, or owners can use the `!set` command. The command can be used in the public channel or in a private message, but Wormgas will always respond with a private message.