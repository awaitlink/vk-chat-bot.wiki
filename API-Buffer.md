> Assuming your `API Buffer` object is `$`

### Properties
Name | Description | Notes
---|---|---
`$.msg` | Incoming user message | If `cmd()` handler, contains message without `cmd_prefix` and the command itself
`$.uid` | Current User ID | You can change this using [`setUid()`](#setuid) method, the original User ID is available in `$.obj.user_id`

`$.api` | [`API`](https://github.com/u32i64/vk-chat-bot/wiki/API) Object |
`$.obj` | Full object passed by Callback API | If `message_new` or `no_match` event, this is a [Private message object](https://vk.com/dev/objects/message). Else, see [Callback API docs](https://vk.com/dev/callback_api) or [Groups Events docs](https://vk.com/dev/groups_events) for more information.
`$.eventType` | Name of the event |

### Methods
##### Contents
- [`text()`](#text)
- [`attach()`](#attach)
- [`setUid()`](#setuid)
- [`send()`](#send)
- [`clear()`](#clear)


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
$.attach(type, ownerId, resId)
```
###### Parameters
Name | Required | Description
---|---|---
`type` | **Yes** | the type of attachment
`ownerId` | **Yes** | resource owner ID
`resId` | **Yes** | resource ID
> More information on these parameters can be found in [API Docs](https://vk.com/dev/messages.send)

#### `setUid()`
> Sets a new User ID

###### Syntax
```js
$.setUid(uid)
```
###### Parameters
Name | Required | Description
---|---|---
`uid` | **Yes** | new User ID

#### `send()`
> Sends the composed message to user

> After the handler finishes its work, this method is called automatically

###### Syntax
```js
$.send()
```

#### `clear()`
> Clears the buffer and resets the User ID back to original

> For example, after calling this you can compose another message to the same user

###### Syntax
```js
$.clear()
```
