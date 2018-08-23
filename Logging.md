The bot logs statistics each **~10s** (if they changed):

```console
 stat info [12y 34d 12h 34m 56s] rx:32 tx:16 | allow/deny:5/0 typing:3 new:7(start:2 action:1) edit:1 | reply:16 | no_match:0 err:0
```

###### General statistics

Statistics | Description
--- | ---
`[...]` | Process uptime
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
`action` | `service_action` events
`no_match` | `no_match` events
`err` | `handler_error` events
