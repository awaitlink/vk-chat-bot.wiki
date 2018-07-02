Icon | Color | Meaning | Description
--- | --- | --- | ---
`[i]` | Green | Information | Just information
`[!]` | Yellow | Warning | You didn't implement a handler for an event, or other warning
`[!!]` | Red | Error | An error happened
`[<]` | Regular | Response | The bot responded with a confirmation token

Also, the bot logs statistics each **~10s**:

```bash
[up: 70.278s] rx: 10 tx: 5 evt: mn 3 ma 0 md 0 me 1 mr 5 mts 1 nm 0
```

###### General statistics

Statistics | Description
--- | ---
`up` | Process uptime, in seconds
`rx` | Amount of received events from Callback API
`tx` | Amount of sent messages

###### Callback API event statistics
Statistics | Description
--- | ---
`mn` | `message_new` events
`ma` | `message_allow` events
`md` | `message_deny` events
`me` | `message_edit` events
`mr` | `message_reply` events
`mts` | `message_typing_state` events

###### Other event statistics

Statistics | Description
--- | ---
`nm` | `no_match` events
