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

###### Value passed to handler
An `APIBuffer` object is passed. See [API Buffer](https://github.com/sudoio/vk-chat-bot/wiki/API-Buffer) wiki for information about using it.

###### Example
```js
bot.on("no_match", ($) => {
  $.text("I don't know how to respond to your message.");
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

###### Value passed to handler
An `APIBuffer` object is passed. See [API Buffer](https://github.com/sudoio/vk-chat-bot/wiki/API-Buffer) wiki for information about using it.

###### Example
```js
bot.cmd("test", "sure thing tests something", ($) => {
  $.text("Test success! Your message content was: '" + $.msg + "'.");
});

bot.cmd("help", "shows the help message", ($) => {
  // bot.help() returns the help message
  $.text("Test Bot" + bot.help());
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

###### Value passed to handler
An `APIBuffer` object is passed. See [API Buffer](https://github.com/sudoio/vk-chat-bot/wiki/API-Buffer) wiki for information about using it.

###### Example
```js
bot.regex(/(hi|hello|hey)/gi, ($) => {
  $.text("Hello, I am a test bot. You said: " + $.msg);
});
```
