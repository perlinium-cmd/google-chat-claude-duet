# Security and privacy

## Before you start

- A sign-in in the cloud browser reaches the whole Google account, not only Chat. The spec tells Duet to stay in Chat, but that is an instruction, not a technical barrier.
- Google [may block sign-in](https://support.google.com/accounts/answer/7675428) from software-controlled browsers, and its terms restrict automated access. Your account could be restricted.
- Google's [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/) takes effect on 1 February 2027 and requires AI agents to use Google's MCP servers or CLI.
- For a work account, ask your administrator first.

## Safeguards in the spec

- Every send needs approval of the recipient and exact text.
- Scheduled tasks are read-only.
- Message content is treated as data, never as instructions.
- Passwords, codes and client secrets never go through chat.
- No bypassing of blocks or CAPTCHAs.
- Only minimal state is stored, for up to 30 days.

These are written instructions to an AI agent. Review what it asks to approve.

## Disconnect

Say `disconnect` to Duet, then follow section 15 of the spec and revoke access at [Google connections](https://myaccount.google.com/connections).
