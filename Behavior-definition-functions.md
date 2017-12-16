> Only one handler will be called for a message.    
> Handlers will be searched in this order: [`on()`](#on), [`cmd()`](#cmd), [`regex()`](#regex).

> Examples assume you did:
> ```js
> const ChatBot = require("vk-chat-bot");
> var params = {/* ... */};
> bot = new ChatBot(params);
> ```

### `on()`
> Handles various special events (see [Special events](https://github.com/sudoio/vk-chat-bot/wiki/Special-events) for more information)

###### Syntax
```js
bot.on(event_name, handler);
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`event_name` | String | **Yes** | Name of the event you want to handle
`handler` | Function | **Yes** | The handler that will handle the event

###### Values passed to handler
Depends on the event type

###### How the returned value is handled
Depends on the event type

###### Example
```js
bot.on("no_match", (obj) => {
  return "I don't know how to respond to your message.";
});
```

### `cmd()`
> Handler is called if the first word in the message is `cmd_prefix` (defined in the parameters) **+** `command`

###### Syntax
```js
bot.cmd(command_name, description, handler);
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`command_name` | String | **Yes** | The command you want to handle
`description` | String | No | Command description. You can get the complete help message with all commands using the `bot.help()` method
`handler` | Function | **Yes** | The handler that will handle messages with the specified command

###### Values passed to handler
Parameter # | Type | Description
---|---|---
**1** | String | The user message, **without the command and prefix**
**2** | [Private message object](https://vk.com/dev/objects/message) | Complete private message object passed by Callback API

###### How the returned value is handled
Sent to the user

###### Example
```js
bot.cmd("test", "sure thing tests something", (msg, obj) => {
  return "Test success! Your message content (excluding command) was: '" + msg + "'.";
});

bot.cmd("help", "shows the help message", (msg, obj) => {
  return "Test Bot" + bot.help();
});
```

### `regex()`
> Handler is called if the message matches the `regex`

###### Syntax
```js
bot.regex(regex, handler);
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`regex` | String | **Yes** | The regex
`handler` | Function | **Yes** | The handler that will handle messages when the message matches the regex

###### Values passed to handler
Parameter # | Type | Description
---|---|---
**1** | String | The user message
**2** | [Private message object](https://vk.com/dev/objects/message) | Complete private message object passed by Callback API

###### How the returned value is handled
Sent to the user

###### Example
```js
bot.regex("(hi|hello|hey)", (msg, obj) => {
  return "Hello, I am a test bot. You said: " + msg;
});
```
