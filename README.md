# Google Chat for Claude Duet

A single instruction file that asks Claude Duet to connect Google Chat: read incoming messages, report who wrote and what they want, send replies you approve, and keep checking on a schedule. It runs in the cloud. No computer of yours has to stay on.

[תיעוד בעברית](README.he.md)

> **Status: untested on a live Claude Duet.** The steps were written from public Google and Anthropic documentation. Nobody has run this spec end to end yet.
>
> Unofficial project. Not affiliated with, or endorsed by, Anthropic or Google.

## Quick start

1. Open [`SPEC.md`](SPEC.md) and copy all of it.
2. Paste it into [Claude Duet](https://claude.ai/duet), or attach the file.
3. Choose a Google account, sign in when asked, and approve.

## What you need

- A Claude plan that includes Claude Duet (Pro, Max, Ultra or Team), in a supported country.
- A Google account that uses Google Chat.
- For the official-connector route only: a Google Cloud project, 2-Step Verification, and about 10 one-time steps.

## Connection routes

| Route | Reading | Sending | Setup | Main drawback |
|---|---|---|---|---|
| A. Cloud browser (default) | Yes | Yes, after approval | Sign in once | Google may block automated sign-in |
| B. Google's official Chat MCP server | Yes | Workspace accounts only | About 10 steps | The connection may need reconnecting (not verified) |
| C. Email notifications | Partial | No | Gmail connector | Only unread mentions and direct messages, after 12+ hours |

## Known limits

- Checks run on a schedule (hourly by default), so reports are not instant.
- Background checks count against your plan's weekly usage limit.
- Route A can show the other side that a message was read.
- Automated access may break Google's terms. Read [Security and privacy](docs/security-and-privacy.md) first.

## Documentation

- [How it works](docs/how-it-works.md)
- [Official connector setup](docs/official-connector-setup.md)
- [Security and privacy](docs/security-and-privacy.md)
- [Troubleshooting](docs/troubleshooting.md)
- [References](docs/references.md)

## License

[MIT](LICENSE). Use it at your own risk.
