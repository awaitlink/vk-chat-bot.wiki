### Callback API Events
Event | Description
---|---
`message_allow` | User **allowed** sending messages to him/her
`message_deny` | User **disallowed** sending messages to him/her
`message_reply` | New **message sent** by community administrator (or by the bot itself)
`message_edit` | **Message edited** by user
`message_typing_state` | **User is typing** a message

### Other Events
Event type | When handler is called
---|---
`start` | If the message's payload is `{"command": "start"}` (when user presses the `Start` button)
`service_action` | Service action message received
`no_match` | When no matching [`cmd()`](https://github.com/u32i64/vk-chat-bot/wiki/Core#cmd) or [`regex()`](https://github.com/u32i64/vk-chat-bot/wiki/Core#regex) handler is found
`handler_error` | If an error is thrown in a handler

##### The `service_action` event
> The `$.obj.action` object contains information about the service action.    
> It contains the following fields:

```
type (string) — action type, one of:
    `chat_photo_update` — chat photo updated
    `chat_photo_remove` — chat photo removed
    `chat_create` — chat created
    `chat_title_update` — chat title updated
    `chat_invite_user` — user was invited to chat
    `chat_kick_user` — user was kicked from the chat
    `chat_pin_message` — a message was pinned
    `chat_unpin_message` — a message was unpinned
    `chat_invite_user_by_link` — user joined the chat by link

member_id (integer):
  user id (if > 0), which was invited or kicked (if < 0, see `email` field)
    (`chat_invite_user`, `chat_invite_user_by_link`,  `chat_kick_user`)
  user id, which pinned or unpinned a message
    (`chat_pin_message`, `chat_unpin_message`)

text (string):
  chat name
    (`chat_create`, `chat_title_update`)

email (string):
  email, which was invited or kicked
    (`chat_invite_user`, `chat_kick_user`, member_id < 0)

photo (object) — chat picture, contains:
    photo_50 (string): URL of image 50 x 50 px
    photo_100 (string): URL of image 100 x 100 px
    photo_200 (string): URL of image 200 x 200 px
```
