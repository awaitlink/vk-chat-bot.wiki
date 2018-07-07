> You can get the `API` object from a `Context` object:
> ```js
> // Assuming your Context object is $
> var api = $.api
> ```
> Or from `core` (after initialization with [`vk.bot()`](https://github.com/u32i64/vk-chat-bot/wiki/Main#bot)):
> ```js
> var api = core.api
> ```

### Methods
#### Contents
- [`call()`](#call)
- [`scheduleCall()`](#schedulecall)
- [`send()`](#send)

#### `call()`
> ***`async`***
>
> Call a VK API Method    
> **It is recommended to use [`scheduleCall()`](#schedulecall) instead to not exceed the API quota and to check whether the call was successful or not**

###### Syntax
```js
api.call(method, params)
```
###### Parameters
Name | Required | Description
---|---|---
`method` | **Yes** | Name of the method
`params` | **Yes** | Object with required parameters, `access_token` and `v` will be added automatically

###### Returns
Promise returned by [`request-promise`](https://www.npmjs.com/package/request-promise)

###### Example
```js
core.cmd('info', async $ => {
  var uid = $.obj.from_id

  // Call VK API to get information about the user
  var json = await $.api.call('users.get', { user_ids: uid })
  var userInfo = json.response[0]

  var name = userInfo.first_name
  var surname = userInfo.last_name

  $.text(`User ID: ${uid}\nName: ${name} ${surname}`)
})
```

#### `scheduleCall()`
> ***`async`***
>
> Schedules a call to a VK API Method    
> After the call completes, the bot will check if the call was successful or not

###### Syntax
```js
api.scheduleCall(method, params)
```
###### Parameters
Name | Required | Description
---|---|---
`method` | **Yes** | Name of the method
`params` | **Yes** | Object with required parameters, `access_token` and `v` will be added automatically

###### Returns
Promise, which resolves with `json.response` when the request is completed and a response is given, and rejects if an error happened

###### Example
```js
core.cmd('info', async $ => {
  var uid = $.obj.from_id

  // Call VK API to get information about the user
  var response = await $.api.scheduleCall('users.get', { user_ids: uid })
  var userInfo = response[0]

  var name = userInfo.first_name
  var surname = userInfo.last_name

  $.text(`User ID: ${uid}\nName: ${name} ${surname}`)
})
```

#### `send()`
> ***`async`***
>
> Sends a message to a user via User ID    
> **Note that it is much easier to use the [`Context`](https://github.com/u32i64/vk-chat-bot/wiki/Context) object passed to handlers to compose and send messages, keyboards and attachments**

###### Syntax
```js
api.send(pid, message, attachment [, keyboard])
```
###### Parameters
Name | Required | Description
---|---|---
`pid` | **Yes** | Peer ID
`msg` | **Yes, if no `attachment`** | Message text
`attachment` | **Yes, if no `msg`** | List of attachments, comma-separated (see [VK API Docs](https://vk.com/dev/messages.send) for further information)
`keyboard` | **No** | JSON string of the keyboard

###### Example
```js
await api.send(1, 'Hello!', 'photo6492_456240778')
```
