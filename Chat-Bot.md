> Examples assume you did:
> ```js
> const ChatBot = require('vk-chat-bot')
> var params = {/* ... */}
> ```
> See [Params object](#params-object) for more information about `params`.
> ```js
> var bot = new ChatBot(params)
> ```

# Methods
- [Initialization](#initialization)
  - [`constructor()`](#constructor) (`new ChatBot()`)
  - [`start()`](#start)
- [Setting behavior](#setting-behavior)
  - [`on()`](#on)
  - [`cmd()`](#cmd)
  - [`regex()`](#regex)
- [Other](#other)
  - [`noEventWarnings()`](#noeventwarnings)
  - [`help()`](#help)

## Initialization
#### `constructor()`
> Creates a new Chat Bot

###### Syntax
```js
var params = {/* ... */}
var bot = new ChatBot(params)
```
> See [Params object](#params-object) for more information about `params`.

###### Parameters
Name | Type | Required | Description
---|---|---|---
`params` | Parameters object | **Yes** | Object containing the required parameters

###### Params object
Property name | Type | Required | Description
---|---|---|---
`vk_token` | String | **Yes** | A VK community API token
`confirmation_token` | String | **Yes** | Confirmation token from Callback API settings
`group_id` | String or Number | **Yes** | Group ID from Callback API settings
`secret` | String | **Yes** | Secret key can be set in Callback API settings
`cmd_prefix` | String | **No** | Each command (for [`cmd()`](#cmd) handlers) should start with this prefix

#### `start()`
> Starts a Chat Bot

###### Syntax
```js
bot.start(port)
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`port` | Number | **Yes** | The port bot will run at

## Setting behavior

> Only one handler will be called for a message.    
> Handlers for `message_new` will be searched in this order:
> 1. [`cmd()`](#cmd)
> 1. [`regex()`](#regex)

#### `on()`
> Handles various special events (see [Special events](https://github.com/u32i64/vk-chat-bot/wiki/Special-events) for more information)    
> Does not work for `message_new`, as it is handled by [`cmd()`](#cmd) and [`regex()`](#regex)

###### Syntax
```js
bot.on(event_name, handler)
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`event_name` | String | **Yes** | Name of the event you want to handle
`handler` | Function | **Yes** | The handler that will handle the event

###### Value passed to handler
A `Context` object is passed. See [Context](https://github.com/u32i64/vk-chat-bot/wiki/Context) wiki for information about using it.

###### Example
```js
bot.on('no_match', $ => {
  $.text('I don\'t know how to respond to your message.')
})
```

#### `cmd()`
> Handler is called if the first word in the message is `cmd_prefix` (defined in the parameters) **+** `command`

###### Syntax
```js
bot.cmd(command_name, handler [, description])
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`command_name` | String | **Yes** | The command you want to handle
`handler` | Function | **Yes** | The handler that will handle messages with the specified command
`description` | String | No | Command description. You can get the complete help message with all commands using the [`help()`](#help) method

###### Value passed to handler
A `Context` object is passed. See [Context](https://github.com/u32i64/vk-chat-bot/wiki/Context) wiki for information about using it.

###### Example
```js
bot.cmd('test', $ => {
  $.text(`Test success! Your message content was: ${$.msg}.`)
}, 'sure thing tests something')

bot.cmd('help', $ => {
  // bot.help() returns the help message
  $.text('Test Bot' + bot.help())
}, 'shows the help message')
```

#### `regex()`
> Handler is called if the message matches the `regex`

###### Syntax
```js
bot.regex(regex, handler)
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`regex` | String | **Yes** | The regex
`handler` | Function | **Yes** | The handler that will handle messages when the message matches the regex

###### Value passed to handler
A `Context` object is passed. See [Context](https://github.com/u32i64/vk-chat-bot/wiki/Context) wiki for information about using it.

###### Example
```js
bot.regex(/h(i|ello|ey)/i, $ => {
  $.text('Hello, I am a test bot. You said: ' + $.msg)
})
```

## Other
#### `noEventWarnings()`
> Do not warn about missing event handlers

###### Syntax
```js
bot.noEventWarnings()
```

#### `help()`
> Returns a help message containing all commands' descriptions (defined with [`cmd()`](#cmd))

###### Syntax
```js
bot.help()
```
