> Assuming your `Context` object is `$`

### Properties
Name | Description | Notes
---|---|---
`$.msg` | Incoming user message | If `cmd()` handler, contains message without `cmd_prefix` and the command itself
`$.pid` | Current Peer ID | You can change this using [`setPid()`](#setpid) method, the original Peer ID is available in `$.obj.peer_id`
`$.api` | [`API`](https://github.com/u32i64/vk-chat-bot/wiki/API) Object |
`$.obj` | Full object passed by Callback API | If `message_new`, `message_reply`, `message_edit` or `no_match` event, this is a [Private message object](https://vk.com/dev/objects/message). Else, see [Callback API docs](https://vk.com/dev/callback_api) or [Groups Events docs](https://vk.com/dev/groups_events) for more information.
`$.eventType` | Name of the event |
`$.kbd` | Object, contains the [`Keyboard`](https://github.com/u32i64/vk-chat-bot/wiki/Keyboard#keyboard-class) and [`Button`](https://github.com/u32i64/vk-chat-bot/wiki/Keyboard#button-class) classes and `colors` object | See [`keyboard()`](#keyboard) and [`removeKeyboard()`](#removekeyboard) methods or [`Keyboard`](https://github.com/u32i64/vk-chat-bot/wiki/Keyboard) wiki page for more details


### Methods
##### Contents
- [`keyboard()`](#keyboard)
- [`removeKeyboard()`](#removekeyboard)
- [`noAutoSend()`](#noautosend)
- [`text()`](#text)
- [`attach()`](#attach)
- [`setPid()`](#setpid)
- [`send()`](#send)
- [`clear()`](#clear)

#### `keyboard()`
> Attaches a keyboard

###### Syntax
```js
$.keyboard(keyboard)
```

###### Parameters
Name | Required | Description
---|---|---
`keyboard` | **Yes** | [`Keyboard`](https://github.com/u32i64/vk-chat-bot/wiki/Keyboard) object

###### Example
```js
bot.cmd('keyboard', $ => {
  var Keyboard = $.kbd.Keyboard
  var Button = $.kbd.Button
  var colors = $.kbd.colors

  // Set 'true' instead of 'false' to make it disapper after a button was pressed
  var kbd = new Keyboard([
    // Rows
    [
      new Button('Default'),
      new Button('Primary', colors.primary),
      new Button('Negative', colors.negative),
      new Button('Positive', colors.positive)
    ],
    [
      new Button('Maximum rows is 10, columns - 4.')
    ],
  ], false)

  $.text('Here is your keyboard, as promised.')
  $.keyboard(kbd)
}, 'demo keyboard')
```

#### `removeKeyboard()`
> Removes a keyboard (essentially attaches a keyboard with no buttons)    
> A message with a keyboard with no buttons has to be sent in order for the keyboard to disappear

###### Syntax
```js
$.removeKeyboard()
```

#### `noAutoSend()`
> Prevents this handler from sending the message automatically after it finishes

###### Syntax
```js
$.noAutoSend()
```

#### `text()`
> Sets the reply message text

###### Syntax
```js
$.text(txt)
```
###### Parameters
Name | Required | Description
---|---|---
`txt` | **Yes** | the text to set

#### `attach()`
> Adds an attachment to the message

###### Syntax
```js
$.attach(type, ownerId, resId, accessKey)
```
###### Parameters
Name | Required | Description
---|---|---
`type` | **Yes** | the type of attachment
`ownerId` | **Yes** | resource owner ID
`resId` | **Yes** | resource ID
`accessKey` | No | resource access key, if needed. See [Access Key](https://vk.com/dev/access_key) page in API docs for more information

> More information on these parameters can be found in [API docs](https://vk.com/dev/messages.send)

#### `setPid()`
> Sets a new Peer ID

###### Syntax
```js
$.setPid(pid)
```
###### Parameters
Name | Required | Description
---|---|---
`pid` | **Yes** | new Peer ID

#### `send()`
> ***`async`***
>
> Sends the composed message to user    
> After the handler finishes its work, this method is called automatically

###### Syntax
```js
/* Only in async functions *
 * |                       *
-----                      */
await $.send()
```

#### `clear()`
> Clears the buffer and resets the User ID back to original    
> For example, after calling this you can compose another message to the same user

###### Syntax
```js
$.clear()
```
