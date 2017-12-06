> Only one handler will be called for a message.    
> Handlers will be searched in this order: `on()`, `cmd()`, `regex()`.

Method | Description | Passed to handler | Returned value by handler
--- | --- | --- | ---
`on(event, handler)` | Handles various special events (see [Special events](https://github.com/sudoio/vk-chat-bot/wiki/Special-events) for more information) | **Depends** on event type | **Depends** on event type
`cmd(command, handler)` | Handler is called only if the **first word** in the message is `cmd_prefix` **+** `command` | `msg` (user message, excluding the `cmd_prefix` and `command`), `obj` ([Private message object](https://vk.com/dev/objects/message)) |  **Sent** to the user
`regex(regex, handler)` | Handler is called if the message matches the `regex` | `msg` (full user message), `obj` ([Private message object](https://vk.com/dev/objects/message)) | **Sent** to the user