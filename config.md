An administrator can use the `!config` command to see and change many settings
that affect how wormgas operates. Use the command with no arguments to see all
available settings:

    !config

If you want to see the current value of a particular setting, use `!config
[name]`, where `[name]` is the name of the setting you want to see. For example,
to see how long the `!8ball` cooldown timer is:

    !config wait:8ball

To change a setting, specify a new value as a second argument. For example, to
change the `!8ball` cooldown timer to 60 seconds:

    !config wait:8ball 60

To remove or unset a setting, specify a value of -1. This command will remove a
join response for a particular IRC nickname:

    !config joinresponse:William -1

Only administrators with a [privlevel](privlevel) greater than or equal to 2 can use the
`!config` command. The command can be used in the public channel or in a private
message, but wormgas will always respond with a private message.
