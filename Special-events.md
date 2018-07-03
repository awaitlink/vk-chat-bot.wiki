### Callback API Events
Event | Description
---|---
`message_allow` | User **allowed** sending messages to him/her
`message_deny` | User **disallowed** sending messages to him/her
`message_reply` | New **message sent** by community (or by the bot itself)
`message_edit` | **Message edited** by user
`message_typing_state` | **User is typing** a message

### Other Events
Event type | When handler is called
---|---
`no_match` | When no matching `cmd()` or `regex()` handler is found
`handler_error` | If an error is thrown in a handler
