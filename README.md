# WhatsApp MCP server for Claude, ChatGPT, Cursor, Gemini CLI and any AI agent

[![WappMCP: your AI agent, on your WhatsApp](share.png)](https://wappmcp.com)

Connect your AI agent to **your own WhatsApp number**. It reads your chats and groups, searches them, answers, and sends messages, files, voice notes, polls and statuses. Nothing to install: it is a hosted [MCP](https://modelcontextprotocol.io) server.

```
https://wappmcp.com/mcp
```

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WhatsApp&connectorUrl=https%3A%2F%2Fwappmcp.com%2Fmcp)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000)](https://cursor.com/en/install-mcp?name=whatsapp&config=eyJ1cmwiOiAiaHR0cHM6Ly93YXBwbWNwLmNvbS9tY3AifQ%3D%3D)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0098FF)](https://insiders.vscode.dev/redirect/mcp/install?name=whatsapp&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//wappmcp.com/mcp%22%7D)
[![WappMCP MCP connector](https://glama.ai/mcp/connectors/com.wappmcp/whatsapp/badges/score.svg)](https://glama.ai/mcp/connectors/com.wappmcp/whatsapp)

> **Good to know first.** [WappMCP](https://wappmcp.com) is a paid service: $19.99 a month for each WhatsApp number. It links to your number as a linked device, like WhatsApp Web does. It is not made or approved by WhatsApp or Meta. This repository holds the setup files, the agent skill and these instructions. The server itself is hosted and its code is not here.

## Start

1. Add the address above to your agent (steps below).
2. Sign in when it asks. Sign up, and connect your number with a QR code or your phone number.
3. Press **Allow**.

## Add it to your agent

### Claude (web, desktop and phone)

Press **Add to Claude** above, or add a custom connector with the address. [All the steps](https://wappmcp.com/connect-claude-to-whatsapp).

### Claude Code

```bash
claude mcp add --transport http --scope user whatsapp https://wappmcp.com/mcp
```

Then type `/mcp`, pick `whatsapp` and sign in. Or install it as a plugin, together with the skill:

```
/plugin marketplace add Automate-Anything/whatsapp-mcp
/plugin install whatsapp@wappmcp
```

### ChatGPT and Codex

ChatGPT: [which plans can do it, and the steps](https://wappmcp.com/connect-chatgpt-to-whatsapp). Codex:

```bash
codex mcp add whatsapp --url https://wappmcp.com/mcp
codex mcp login whatsapp
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Automate-Anything/whatsapp-mcp
```

Then type `/mcp auth whatsapp` and sign in.

### Cursor

Press **Add to Cursor** above, or put this in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "whatsapp": { "url": "https://wappmcp.com/mcp" }
  }
}
```

### VS Code (GitHub Copilot)

Press **Add to VS Code** above, or put this in `.vscode/mcp.json`:

```json
{
  "servers": {
    "whatsapp": { "type": "http", "url": "https://wappmcp.com/mcp" }
  }
}
```

### Grok, Grok Bot, Muse and others

[The steps for each one](https://wappmcp.com/connect-grok-muse-instinct-to-whatsapp). Any client that takes a remote MCP server (streamable HTTP) with OAuth, or with a key in an `Authorization: Bearer` header, can use it. You make a key on [your page](https://wappmcp.com/app).

## Ask it

- "Who is still waiting for an answer from me?"
- "Sum up the building group from this week in five lines."
- "Find the address Sarah sent me last month."
- "Answer Sarah that Tuesday at 4 works."
- "Ask the family group which night is good for dinner, with a poll."
- "When my wife writes, tell me what she needs."

## What it can do

| | Tools |
|---|---|
| Read | `list_numbers` `list_chats` `read_chat` `search_messages` `get_group` `list_contacts` `get_contact` `get_file` |
| Send | `send_message` `send_file` `send_location` `send_contact` `send_poll` `forward_message` `react` `show_typing` `broadcast` |
| Change | `edit_message` `delete_message` `pin_message` `mark_read` |
| Status | `post_status` `list_scheduled_statuses` `cancel_scheduled_status` |
| Groups | `create_group` `change_group` `change_group_members` `group_invite_link` `leave_group` |
| Wake up | `set_wake_ups` `get_wake_ups` `get_new_messages` `set_up_wake_program`: you pick whose messages wake your agent |

It cannot make or answer calls, join groups by a link, archive chats, or send messages with buttons.

## It never writes to strangers

Writing to people who do not know you is what gets numbers blocked. So the server refuses, whatever the agent is told: it writes only to people who were in touch with you in the last 7 days, and to your groups. It sends slowly, and each number has its own private connection. WhatsApp alone decides whom it blocks, so nobody can promise that it never happens.

## Your messages

Messages are kept on our server so your agent can search them, and deleted when a number you cancel reaches its last day. No ads, no selling, no training. [Privacy](https://wappmcp.com/privacy)

## API

The same price includes a REST API with webhooks: [docs](https://wappmcp.com/docs), [OpenAPI](https://wappmcp.com/openapi.yaml), [llms.txt](https://wappmcp.com/llms.txt).

## Looking for a free one?

Run one yourself: [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) is the best known. [How the ways compare](https://wappmcp.com/whatsapp-mcp-compared).

## Help

Write to [support@wappmcp.com](mailto:support@wappmcp.com), or open an issue here. Never put chats, phone numbers or keys in an issue.

WhatsApp is a trademark of its owner. WappMCP is made by Automate Anything and has nothing to do with the npm package named `wappmcp`.
