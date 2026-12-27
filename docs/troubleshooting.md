# Troubleshooting

| Symptom | What to do |
|---|---|
| "This browser or app may not be secure" | Use the official connector route |
| Passkey prompt does not work | Choose "Try another way" |
| Times are off | Ask Duet to repeat the clock check (6.6-6.8) |
| No reports | Check that both tasks exist, that background work is not paused, and the usage limit |
| Duplicate reports | Make sure there is only one `chat-poll` task |
| `client_user_mismatch` | Sign in with the account that created the OAuth client |
| 401 or 403 from the connector | Reconnect and grant all permissions; check both APIs are enabled |
| Disconnects after about an hour | See section 11.6 |

When you open an issue, remove names, addresses and message text.
