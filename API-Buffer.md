### Properties
Name | Description | Notes
---|---|---
`msg` | Incoming user message | If `cmd()` handler, contains message without `cmd_prefix` and the command itself
`obj` | Full object passed by Callback API | If `message_new` or `no_match` event, this is a [Private message object](https://vk.com/dev/objects/message). Else, see [Callback API docs](https://vk.com/dev/callback_api) for more information.
`eventType` | Name of the event |

### Methods
Name | Description | Parameters
---|---|---
`text(txt)` | Sets the reply message text | `txt` - the text to set
