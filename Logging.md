The bot logs statistics each **~10s** (if they changed):

```console
[up:70.425s] rx:32 tx:16 | allow/deny:5/0 typing:3 new:7(start:2) edit:1 | reply:16 | no_match:0 err:0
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
`new` | `message_new` events
`allow` | `message_allow` events
`deny` | `message_deny` events
`edit` | `message_edit` events
`reply` | `message_reply` events
`typing` | `message_typing_state` events

###### Other event statistics

Statistics | Description
--- | ---
`start` | `start` events
`no_match` | `no_match` events
`err` | `handler_error` events
