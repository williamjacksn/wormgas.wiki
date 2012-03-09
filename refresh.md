A music manager can use `!refresh` to check the status of and request playlist refresh jobs. To see if there are any pending or running playlist refresh jobs, use:

    !refresh

To request a playlist refresh for a channel, specify a Rainwave radio channel code:

    !refresh game

Only administrators with a [privlevel](privlevel) greater than or equal to 1 can use the `!refresh` command. The command can be used in the public channel or in a private message, but wormgas will always respond with a private message.