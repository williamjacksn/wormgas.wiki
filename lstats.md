Use the `!lstats` command to see information about current Rainwave radio listeners. The command alone will report aggregate listener statistics for all channels.

    William: !lstats
    wormgas: Rainwave Network: 76 registered users, 130 guests.

Specify a Rainwave radio channel code if you only want statistics for one channel.

    William: !lstats cover
    wormgas: Covers channel: 2 registered users, 5 guests.

Use `!lstats chart` to see a chart of average hourly listener activity over the last 30 days.

    William: !lstats chart
    wormgas: http://goo.gl/3AVv5

You can customize the number of days that are used to build the chart.

    William: !lstats chart 5
    wormgas: http://goo.gl/qZXeb