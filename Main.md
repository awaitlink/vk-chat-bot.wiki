> Do not forget to:
> ```js
> const vk = require('vk-chat-bot')
> ```
> To create a new bot, use the [`vk.bot()`](#bot) function.    
> After [configuring the behavior](https://github.com/u32i64/vk-chat-bot/wiki/Core) using `core`, [`start()`](#start) the bot.

#### `bot()`
> Creates all the necessary objects for the bot and the Bot object itself

###### Usage
```js
var params = {/* ... */}
var {bot, core} = vk.bot(params)
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`params` | [Params object](#params-object) | **Yes** | Object containing the parameters

###### Params object
Property name | Type | Required | Description
---|---|---|---
`vk_token` | String | **Yes** | A VK community API token
`confirmation_token` | String | **Yes** | Confirmation token from Callback API settings
`group_id` | String | **Yes** | Group ID from Callback API settings
`secret` | String | **Yes** | Secret key can be set in Callback API settings
`port` | Number | **Yes** | The port bot will run at
`cmd_prefix` | String | No | Each command (for [`cmd()`](https://github.com/u32i64/vk-chat-bot/wiki/Core#cmd) handlers) should start with this prefix

#### `start()`
> Starts the Chat Bot

###### Usage
```js
bot.start()
```
