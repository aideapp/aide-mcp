# Aide MCP

Connect your AI agent to [Aide](https://aide.app), the AI customer service platform: work your
customer service queue across web chat, email, WhatsApp, Instagram, Messenger and your helpdesk,
look up Shopify orders, and set up, test and improve Aide's AI agent, which learns from your
team's replies automatically. Everything runs as yourself and within your role in Aide.

This repository holds install metadata only. The server is hosted by Aide at
`https://app-api.aide.app/mcp` (streamable HTTP). You sign in with your Aide account through
OAuth; there is no API key to configure. Requires an Aide account.

## Cursor

[![Add Aide to Cursor](https://cursor.com/deeplink/mcp-install-dark.png)](https://cursor.com/link/mcp/install?name=aide&config=eyJ1cmwiOiJodHRwczovL2FwcC1hcGkuYWlkZS5hcHAvbWNwIn0=)

Or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "aide": { "url": "https://app-api.aide.app/mcp" } } }
```

## Gemini CLI

```bash
gemini extensions install https://github.com/aideapp/aide-mcp
```

Start `gemini` and sign in when prompted, or run `/mcp auth aide`.

## VS Code

```bash
code --add-mcp '{"name":"aide","type":"http","url":"https://app-api.aide.app/mcp"}'
```

## Claude Code

```bash
claude mcp add --transport http aide https://app-api.aide.app/mcp
```

Then run `/mcp` in Claude Code to sign in.

## Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.aide]
url = "https://app-api.aide.app/mcp"
```

Then run `codex mcp login aide`.

## Claude and ChatGPT

- Claude: add Aide from [Claude's connectors directory](https://claude.ai/directory/aide).
- ChatGPT: install the [Aide plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ad6bbb802e0819184a9d9975664829b)
  from ChatGPT's plugin directory.

Sign in with your Aide account when the app asks. There is no server address to type.

## What the tools can do

The tools act as you, within your role in Aide: an agent can't do what only owners and admins
can. Most of them read: conversations, customers' orders, knowledge, settings and analytics. The
others change things, and some of those can't be undone:

- **Send:** reply to customers on their channel (email, chat, WhatsApp, Instagram, Messenger or
  the helpdesk ticket), send emails from your support mailboxes, and book or cancel meetings on
  your calendar with the customer invited. A message that has gone out can't be unsent.
- **Publish:** deploy or pause the AI agent and choose the inboxes it answers, set procedures
  live, add or change the knowledge articles and instructions it uses, and change the chat widget
  your customers see.
- **Delete:** knowledge articles, sources and collections, procedures, agent instructions, macros,
  topics, teams, routing and SLA rules, email drafts, connections to other apps, and settings
  such as saved views and business hours. Conversations can't be deleted.
- **Pay:** refund or cancel orders on your Shopify store (above your approval limits, they wait
  for an admin), change an order's address or items, send a replacement or start a return. Start
  or change your Aide plan (a new plan opens Stripe Checkout in your browser; an
  upgrade charges the prorated difference), end a trial early (the card is charged that day) or
  cancel the subscription.
- **Change access:** invite teammates, change their roles and teams, remove them or revoke an
  invitation, and, for the owner, transfer ownership of the workspace. Connect or disconnect apps
  such as Shopify or a helpdesk, and rotate the chat widget's secret.

Every tool carries MCP's read-only, destructive and open-world hints, so your AI app can ask you
before it runs one that changes something. Owners and admins can list what connected AI apps
changed.

## Access and data

Connected apps see only what you can see in Aide, and every action is recorded as you. Refunds
and cancellations above your approval limits wait for an admin. Disconnect an app at any time in
Aide under Settings > Developers.

Support: support@aide.app · [Privacy](https://aide.app/privacy) · [Terms](https://aide.app/terms)

## License

The files in this repository are MIT licensed. The Aide service, name and logo are not covered by
this license.
