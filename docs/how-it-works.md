# How it works

`SPEC.md` is addressed to Claude Duet. It is a procedure for the agent, not code, and there is no server to deploy.

```mermaid
flowchart TD
  A[Preflight: user picks a route] --> B[Sign in to Google Chat in the cloud browser]
  A --> M[Official Chat MCP connector]
  B -->|blocked twice| M
  B --> C[Read test and send test]
  C --> D[Scheduled tasks: poll and daily digest]
  M --> D
  D --> E[Report new messages]
  E --> F[Reply only after explicit approval]
```

## Spec layout

| Section | Content |
|---|---|
| 1-3 | Execution contract, config, hard constraints |
| 4-7 | Preflight, sign-in, read test, send test |
| 8 | Scheduled monitoring and the two stored task prompts |
| 9-10 | Reply procedure and acceptance tests |
| 11-12 | Official connector and email fallback |
| 13-15 | Failures, commands, disconnect |

## Scheduled tasks

- `chat-poll`: read-only, every 60 minutes by default. Reports only new messages.
- `chat-digest`: read-only, daily at 08:00. Reports health, missed messages and who is waiting.

Neither task may send anything.

## Changing defaults

Section 2 of the spec holds the config. Tell Duet the value you want, for example `interval 30`.
