Event type | When handler is called | Passed to handler | Returned value by handler
--- | --- | --- | ---
`"message_allow"` | When we receive `"message_allow"` from Callback API (User **allowed** sending messages to him/her) | `obj` (object passed by Callback API ([learn more](https://vk.com/dev/callback_api))) | **Sent** to the user
`"message_deny"` | When we receive `"message_deny"` from Callback API (User **disallowed** sending messages to him/her) | `obj` (object passed by Callback API ([learn more](https://vk.com/dev/callback_api))) | **Ignored**
`"message_reply"` | When we receive `"message_reply"` from Callback API (New **message sent** by community (or by the bot itself)) | `obj` ([Private message object](https://vk.com/dev/objects/message)) | **Sent** to the user
`"no_match"` | When no matching `cmd()` or `regex()` handler is found | `obj` ([Private message object](https://vk.com/dev/objects/message)) | **Sent** to the user