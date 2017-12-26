> You can get the `API` object from `APIBuffer` object:
> ```js
> // Assuming your API Buffer object is $
> var api = $.api
> ```

### Methods
#### Contents
- [`call()`](#call)
- [`send()`](#send)

#### `call()`
> Call a VK API Method
###### Syntax
```js
api.call(methodName, params)
```
###### Parameters
Name | Description
---|---
`methodName` | Name of the method
`params` | Object with required parameters, `access_token` will be added automatically

###### Returns
A Promise returned by [`request-promise`](https://www.npmjs.com/package/request-promise)

###### Example
```js
api.call('users.get', { user_ids: 1 })
    .then(body => {
      var userInfo = body.response[0]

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
Name | Description
---|---
`uid` | User ID
`msg` | Message text
`attachment` | List of attachments, comma-separated (see [VK API Docs](https://vk.com/dev/messages.send) for further information)

###### Example
```js
api.send(1, 'Hello!', 'photo6492_456240778')
```