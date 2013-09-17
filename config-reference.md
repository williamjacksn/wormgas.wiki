`api:key`  
A valid Rainwave API key for the user specified in `api:user_id`.

`api:user_id`  
User ID to use when making authenticated calls to the Rainwave API that are user-agnostic.

`db:name`  
The name of the Rainwave database.

`db:pass`  
The password for the user specified in `db:user`.

`db:user`  
The PostgreSQL user to use when connecting to the Rainwave database.

`el:<channel>:<index>`  
Where `<channel>` and `<index>` are both integers, these entries allow the bot to determine when the [`!election`](election) command has been called more than once during the same election. The bot manages these entries automatically.

`funnytopic:forum_id`  
The numeric id of the forum in which to post topic changes.

`funnytopic:nicks`  
Space-delimited list of nicks. When a nick on the list changes the IRC channel topic, the bot will attempt to post the topic to a particular thread in the forum.

`funnytopic:password`  
phpBB password for the user specified in `funnytopic:username`.

`funnytopic:topic_id`  
The numeric id of the forum topic in which to post topic changes.

`funnytopic:url`  
URL of `phpbb_posts.php`, which should be in the same directory as phpBB's `index.php`, e.g. `!set funnytopic:url http://example.com/forums/phpbb_posts.php`.

`funnytopic:username`  
phpBB username to use when posting IRC topic changes to the forum.

`googleapikey`  
A Google API key with permission to use Google's URL shortener API.

`irc:channel`  
The IRC channel to join. The bot should have at least halfop privileges in the channel to perform regular functions. Include the `#`, e.g. `!set irc:channel #wormgas`.

`irc:name`  
The real name you want your bot to have.

`irc:nick`  
The IRC nick you want your bot to have.

`irc:nickservpass`  
If the bot's IRC nick is registered with NickServ, this entry is the NickServ password.

`irc:server`  
The address of the IRC server.

`joinaction:<nick>`  
An action that the bot will send to the public channel when the user with nick matching `<nick>` joins the channel, e.g. `!set joinaction:William bows before his master.`.

`joinresponse:<nick>`  
A message that the bot will send to the public channel when the user with nick matching `<nick>` joins the channel, e.g. `!set joinresponse:William Hi there, William!`.

`lasttime:8ball`  
A Unix timestamp representing the last time the bot responded to the [`!8ball`](8ball) command in the public channel. The bot manages this entry automatically.

`lasttime:flip`  
A Unix timestamp representing the last time the bot responded to the [`!flip`](flip) command in the public channel. The bot manages this entry automatically.

`lasttime:forumcheck`  
A Unix timestamp representing the last time the bot checked for new posts in the forum. The bot manages this entry automatically.

`lasttime:lstats`  
A Unix timestamp representing the last time the bot responded to the [`!lstats`](lstats) command in the public channel. The bot manages this entry automatically.

`lasttime:msg`  
A Unix timestamp representing the last time anyone said anything in the public channel.

`lasttime:musiccheck`  
A Unix timestamp representing the last time the bot checked for new music added to the radio.

`lasttime:respond`  
A Unix timestamp representing the last time the bot responded to his nick being mentioned in the public channel. The bot manages this entry automatically.

`lasttime:roll`  
A Unix timestamp representing the last time the bot responded to the [`!roll`](roll) command in the public channel. The bot manages this entry automatically.

`lasttime:rps`
A Unix timestamp representing the last time the bot responded to any [`!rps`](rps) command in the public channel. The bot manages this entry automatically.

`lasttime:stats`  
A Unix timestamp representing the last time the bot responded to the [`!stats`](stats) command in the public channel. The bot manages this entry automatically.

`lasttime:ustats`  
A Unix timestamp representing the last time the bot responded to the [`!ustats`](ustats) command in the public channel. The bot manages this entry automatically.

`lasttime:wa`  
A Unix timestamp representing the last time the bot responded to the [`!wa`](wa) command in the public channel. The bot manages this entry automatically.

`maxid:<channel>`  
Where `<channel>` is an integer, these entries represent the id of the song most recently added to the radio and announced in the channel. The bot manages this entry automatically.

`maxid:forum`  
An integer that represents the id of the forum post that the bot last announced in the channel. The bot uses this entry to determine when there is new content on the forums. The bot manages this entry automatically.

`maxlength:configlist`  
When displaying the list of config items (e.g. in response to [`!set`](set)), the number of config items to show on one line.

`maxlength:nicklist`  
When displaying lists of nicks (e.g. in response to [`!rps who`](rps)), the number of nicks to show on one line.

`maxlength:unrated`  
The maximum number of songs that can be returned in response to the [`!unrated`](unrated) command.

`msg:ignore`  
A regular expression that matches any message you want the bot to silently ignore, e.g. if you want the bot to silently ignore profanity, use something like `!set msg:ignore (dang|frak|cuss)`.

`msg:last`  
The last thing anyone said in the public channel, excluding messages that match commands, URLs that the bot reports the title of, or messages that match `msg:ignore`.

`msg:quit`  
Message to send to the IRC server when quitting.

`np:<channel>`  
Where `<channel>` is an integer, these entries allow the bot to determine when the [`!nowplaying`](nowplaying) command has been called more than once during the same song. The bot manages these entries automatically.

`pp:<channel>:<index>`  
Where `<channel>` and `<index>` are both integers, these entries allow the bot to determine when the [`!prevplayed`](prevplayed) command has been called more than once during the same song. The bot manages these entries automatically.

`restart_on_stop`  
If set to anything, the bot will start back up automatically after being told to [`!stop`](stop).

`timeout:chat`  
Number of seconds to wait after the last thing anyone said in the public channel before replying, e.g. if you want the bot to say something random after one hour of inactivity, `!set timeout:chat 3600`.

`timeout:forumcheck`  
Number of seconds to wait between checks for new posts on the forum.

`timeout:musiccheck`  
Number of seconds to wait between checks for new music added to the radio.

`wa:apikey`  
A [Wolfram Alpha AppID](https://developer.wolframalpha.com/portal/myapps/).

`wait:8ball`  
Number of seconds to wait, after responding to the [`!8ball`](8ball) command in the public channel, before responding again.

`wait:flip`  
Number of seconds to wait, after responding to the [`!flip`](flip) command in the public channel, before responding again.

`wait:lstats`  
Number of seconds to wait, after responding to the [`!lstats`](lstats) command in the public channel, before responding again.

`wait:respond`  
Number of seconds to wait, after responding to the bot's nick being mentioned in the public channel, before responding again.

`wait:roll`  
Number of seconds to wait, after responding to the [`!roll`](roll) command in the public channel, before responding again.

`wait:rps`  
Number of seconds to wait, after responding to any [`!rps`](rps) command in the public channel, before responding again.

`wait:stats`  
Number of seconds to wait, after responding to the [`!stats`](stats) command in the public channel, before responding again.

`wait:ustats`  
Number of seconds to wait, after responding to the [`!ustats`](ustats) command in the public channel, before responding again.

`wait:wa`  
Number of seconds to wait, after responding to the [`!wa`](wa) command in the public channel, before responding again.

`who_stopped_me`  
The IRC nick of the admin who last used [`!restart`](restart) or [`!stop`](stop).