> You can get the `API` object from `APIBuffer` object:
> ```js
> // Assuming your API Buffer object is $
> var api = $.api
> ```

### Methods
#### Contents
- [`call()`](#call)
- [`scheduleCall()`](#schedulecall)
- [`send()`](#send)

#### `call()`
> Call a VK API Method    
> It is recommended to use [`scheduleCall()`](#schedulecall) instead to not exceed the API quota

###### Syntax
```js
api.call(method, params)
```
###### Parameters
Name | Required | Description
---|---|---
`method` | **Yes** | Name of the method
`params` | **Yes** | Object with required parameters, `access_token` will be added automatically

###### Returns
A Promise returned by [`request-promise`](https://www.npmjs.com/package/request-promise)

###### Example
```js
api.call('users.get', { user_ids: 1 })
    .then((json) => {
      var userInfo = json.response[0]

      var name = userInfo.first_name
      var surname = userInfo.last_name

      // ...
    })
```

#### `scheduleCall()`
> Schedules a call to a VK API Method

###### Syntax
```js
api.scheduleCall(method, params[, callback])
```
###### Parameters
Name | Required | Description
---|---|---
`method` | **Yes** | Name of the method
`params` | **Yes** | Object with required parameters, `access_token` will be added automatically
`callback` | **No** | Will be called when the API request succeeds

###### Example
```js
api.scheduleCall('users.get', { user_ids: 1 }, (json) => {
  var userInfo = json.response[0]

  var name = userInfo.first_name
  var surname = userInfo.last_name

  // ...
})
```

#### `send()`
> Sends a message to a user via User ID

###### Syntax
```js
api.send(uid, msg, attachment)
```
###### Parameters
Name | Required | Description
---|---
`uid` | **Yes** | User ID
`msg` | **Yes** | Message text
`attachment` | **Yes** | List of attachments, comma-separated (see [VK API Docs](https://vk.com/dev/messages.send) for further information)

###### Example
```js
api.send(1, 'Hello!', 'photo6492_456240778')
```
