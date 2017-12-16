Event type | When handler is called |
---|---|
`message_allow` | When we receive `"message_allow"` from Callback API (User **allowed** sending messages to him/her)
`message_deny` | When we receive `"message_deny"` from Callback API (User **disallowed** sending messages to him/her)
`message_reply` | When we receive `"message_reply"` from Callback API (New **message sent** by community (or by the bot itself))
`no_match` | When no matching `cmd()` or `regex()` handler is found
