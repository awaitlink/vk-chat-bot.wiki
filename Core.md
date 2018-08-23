> A `Core` object is returned from [`vk.bot()`](https://github.com/u32i64/vk-chat-bot/wiki/Main#bot):
> ```js
> var params = {/* ... */}
> var {bot, core} = vk.bot(params)
> ```

## Setting behavior

> **Only one handler will be called for an event** (the only exception is the `handler_error` event, which is called when an error is thrown in other handler).
>
> Handlers for the `message_new` event will be searched in this order:
> 1. If service action message => [`on()`](#on) handler for the [`service_action` event](https://github.com/u32i64/vk-chat-bot/wiki/Special-events)
> 1. If user pressed the `Start` button => [`on()`](#on) handler for the [`start` event](https://github.com/u32i64/vk-chat-bot/wiki/Special-events)
> 1. [`payload()`](#payload)
> 1. [`cmd()`](#cmd)
> 1. [`regex()`](#regex)
>
> For other events, the matching [`on()`](#on) handler will be called.

#### Value passed to handler
A `Context` object is passed to every handler. See [`Context`](https://github.com/u32i64/vk-chat-bot/wiki/Context) wiki for information about using it.

#### `on()`
> Handles various special events (see [Special events](https://github.com/u32i64/vk-chat-bot/wiki/Special-events) for more information)    
> Does not work for `message_new`, as its handler is defined by `vk-chat-bot` itself.

###### Syntax
```js
core.on(event_name, handler)
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`event_name` | String | **Yes** | Name of the event you want to handle
`handler` | Function | **Yes** | The handler that will handle the event

###### Example
```js
core.on('no_match', $ => {
  $.text('I don\'t know how to respond to your message.')
})
```

#### `payload()`
> Handles payload matches

###### Syntax
```js
core.payload(payload, handler)
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`payload` | Anything | **Yes** | Payload you want to handle
`handler` | Function | **Yes** | The handler that will handle the event

###### Example
```js
// Create a keyboard
var Keyboard = vk.kbd.Keyboard
var Button = vk.kbd.Button
var colors = vk.kbd.colors

var kbd = new Keyboard([[
    // Clicking on this button will send the payload {a: 'b'}
    new Button('Test', colors.default, {a: 'b'})
]], false)

// When asked, send the keyboard
core.regex(/keyboard/i, $ => {
  $.keyboard(kbd)
  $.text('Here it is!')
})

// When button was pressed
core.payload({a: 'b'}, $ => {
  $.text('Received secret payload!')
})
```

#### `cmd()`
> Handler is called if the message begins with `cmd_prefix` (defined in the [parameters](https://github.com/u32i64/vk-chat-bot/wiki/Main#params-object)) **+** `command`

###### Syntax
```js
core.cmd(command_name, handler [, description])
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`command_name` | String | **Yes** | The command you want to handle
`handler` | Function | **Yes** | The handler that will handle messages with the specified command
`description` | String | No | Command description. You can get the complete help message with all commands using the [`help()`](#help) method

###### Example
```js
core.cmd('help', $ => {
  // core.help() returns the help message
  $.text('Test Bot' + core.help())
}, 'shows the help message')
```

#### `regex()`
> Handler is called if the message matches the `regex`

###### Syntax
```js
core.regex(regex, handler)
```

###### Parameters
Name | Type | Required | Description
---|---|---|---
`regex` | String | **Yes** | The regex
`handler` | Function | **Yes** | The handler that will handle a message when it matches the regex

###### Example
```js
core.regex(/h(i|ello|ey)/i, $ => {
  $.text('Hello, I am a test bot. You said: ' + $.msg)
})
```

## Other
#### `noEventWarnings()`
> Do not warn about missing event handlers

###### Syntax
```js
core.noEventWarnings()
```

#### `help()`
> Returns a help message containing all commands' descriptions (defined with [`cmd()`](#cmd))

###### Syntax
```js
core.help()
```
