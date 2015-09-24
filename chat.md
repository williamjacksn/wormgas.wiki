With the `chat` plugin enabled, Wormgas will learn from the messages he sees and build a language database. He will respond to certain messages using the language database. Hilarity often ensues.

    <William> What's up, wormgas?  
    <wormgas> William: I dunno what's different

In a public channel, Wormgas will respond when someone mentions his nick (subject to the waiting period described below). Wormgas will also respond to any private message he receives that is not handled by another command.

### Configuration

*   `chat:ignore`: a regular expression. If a message matches this regular expression, Wormgas will not learn it and will respond with a randomly selected pre-programmed nugget of wisdom. This is useful for keeping undesirable words out of Wormgas's vocabulary.
*   `chat:wait_respond`: how long (in seconds) to wait between responses in a public channel. If someone invokes a response (by mentioning Wormgas's nick) before the waiting period is over, Wormgas will respond with a private message and report how much time is left in the waiting period.
*   `chat:wait_revive`: how long (in seconds) to wait before automatically saying something in a dead channel. If no one says anything in the channel for `chat:wait_revive` seconds, Wormgas will offer something to start the conversation again.