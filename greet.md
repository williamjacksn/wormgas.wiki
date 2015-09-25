The [`greet`][0] plugin allows Wormgas to automatically send a message to the channel when certain users join. The plugin provides the `!greet` command to manage user greetings.

[0]: https://github.com/williamjacksn/wormgas/blob/master/plugins/greet.py

    <William> !help greet  
    <wormgas> Use !greet add <nick> <message> to register a greeting.  
    <wormgas> Whenever <nick> joins the channel (and auto-greeting is on), I will send <message> to the channel.  
    <wormgas> If <message> starts with '/me' I will perform the action.  
    <wormgas> Use !greet drop <nick> to remove the greeting for <nick>  
    <wormgas> Use !greet list to see all the currently registered greetings.  
    <wormgas> Use !greet send <nick> to send the greeting for <nick> to the channel.  
    <wormgas> Use !greet auto [<on|off>] to turn on or off automatic greeting.
