# Mindmetrics MCP server

[Mindmetrics](https://mindmetrics.ai) unifies marketing and advertising data from more than 30 connected
platforms (Google Ads, Meta, DV360, TikTok, LinkedIn, Amazon DSP, GA4, Search Console, Merchant Center and
more). This is its official remote [Model Context Protocol](https://modelcontextprotocol.io/) server: your
assistant can answer questions from your own live accounts, without exports or copy-pasting.

| | |
| --- | --- |
| Server URL | `https://app.mindmetrics.ai/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with dynamic client registration and PKCE. No API key to copy or store. |
| Registry name | `ai.mindmetrics/mindmetrics` |

## Before you connect

You need a [Mindmetrics](https://mindmetrics.ai) account with at least one connected advertising or
analytics source.

## Configure

The first connection opens a Mindmetrics sign-in page, where you choose the projects the connection may
reach and whether it may write.

### VS Code and GitHub Copilot

Add this to `.vscode/mcp.json`, or to your user MCP configuration:

```json
{
  "servers": {
    "mindmetrics": {
      "type": "http",
      "url": "https://app.mindmetrics.ai/api/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http --scope user mindmetrics https://app.mindmetrics.ai/api/mcp
```

### Cursor and other clients

```json
{
  "mcpServers": {
    "mindmetrics": {
      "type": "http",
      "url": "https://app.mindmetrics.ai/api/mcp"
    }
  }
}
```

## What your assistant can do

| Category | Capabilities |
| --- | --- |
| Query | Spend and performance across channels, per campaign, audience or creative, over any period. Metrics and dimensions are resolved against each platform's real schema. |
| Diagnose | Find which campaigns explain a drop in spend, conversions or ROAS. |
| Build | Saved queries, workbooks and reports. |
| Monitor | Create and review alerts on marketing metrics. |
| Act | Where the account owner has enabled it, prepare changes to live campaigns through the advertiser's own authorised platform connections. |

Example questions:

- "How much did we spend per channel last month, and how does it compare to the month before?"
- "Which campaigns explain the drop in conversions last week?"
- "Build a monthly report of spend, conversions and ROAS by platform."

The server is the source of truth for tool names and schemas.

## Permissions and safety

- Access follows the workspace's existing permissions: tools are filtered by the user's role, the plan's
  entitlements and the features enabled on each project.
- A connection only reaches the projects chosen when it was authorised.
- Write access is off unless the user allows it when connecting.
- Changes to live campaigns are laid out as a plan and checked before anything is sent, are applied only
  after the user confirms, and anything that cannot be undone is flagged first.

## Docs and support

- Connector documentation: https://app.mindmetrics.ai/docs/mcp-connector
- Privacy policy: https://mindmetrics.ai/privacy
- Terms of service: https://mindmetrics.ai/terms
- Support: contact@mindmetrics.ai

Mindmetrics is a hosted commercial product. Its source code is not part of this repository, which only
documents how to connect to the server.
