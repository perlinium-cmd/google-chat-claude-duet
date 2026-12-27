# Official connector setup

Endpoint: `https://chatmcp.googleapis.com/mcp/v1`

Reading works on personal and Workspace accounts. Sending needs a Workspace account and a configured Chat app.

1. Turn on [2-Step Verification](https://myaccount.google.com/signinoptions/two-step-verification).
2. Open [personal mode setup](https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=web&isAgent=true) with the account whose Chat you are connecting.
3. Create a project. Choose application type **Web application**.
4. Add the redirect URI `https://claude.ai/api/mcp/auth_callback`.
5. Keep **Use this client for an AI-powered agent** selected, accept the policy, and continue.
6. In Claude, open [connectors](https://claude.ai/customize/connectors), add a custom connector with the endpoint above.
7. Choose **Your own OAuth client** and paste the Client ID and Client Secret. Never paste the secret into a chat or commit it.
8. Connect with the same Google account.
9. Set read tools to *Always allow*, `send_message` and `create_conversation` to *Always ask*, and block the rest.

For Workspace sending, configuration errors and the one-hour disconnect check, see section 11 of [`SPEC.md`](../SPEC.md).
