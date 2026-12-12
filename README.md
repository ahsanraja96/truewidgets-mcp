# Truewidgets MCP server

Truewidgets puts a business's Google reviews on its own website, in a review widget that keeps itself up to date. This remote MCP server lets AI apps such as Claude, Claude Code, Cursor and VS Code look after those widgets for you, in plain words.

This repository only holds the connector's settings and documentation. Truewidgets hosts the server, so there is nothing to install or run.

- **Server URL:** `https://app.truewidgets.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration. You sign in with your Truewidgets account. There's no API key.
- **About, and steps for each app:** https://www.truewidgets.com/mcp

## Tools

| Tool | What it does | Changes anything? |
|---|---|---|
| `list_businesses` | Lists your businesses | No |
| `list_widgets` | Lists your review widgets and the pages each one is live on | No |
| `get_widget_stats` | Shows how often visitors saw and tapped your widgets, and on which pages | No |
| `get_widget_code` | Gives the one line of code that puts a widget on a website, with steps for WordPress, Wix, Squarespace, Shopify, Webflow, Framer and others | No |
| `show_widget_preview` | Draws a widget in the chat with sample reviews, to try a layout, style or colour | No |
| `get_review_link` | Gives your review link and QR code | No |
| `create_widget` | Makes a review widget | Yes: adds a widget |
| `update_widget` | Changes how a widget looks: layout, colours, font, corners | Yes: a widget already on a website shows the change within minutes |

It never connects to Google or changes anything there. It never brings your reviews or rating into the chat, and it never deletes anything.

## Connect

You need a Truewidgets account. The first time an AI app uses the connector, it opens the Truewidgets sign-in.

**Claude** (claude.ai or Claude Desktop): Settings → Connectors → Add custom connector, then paste `https://app.truewidgets.com/mcp`.

**Claude Code:**

```
claude mcp add --transport http truewidgets https://app.truewidgets.com/mcp
```

**Cursor, Grok Build, Windsurf, Cline and most other apps** (`mcp.json`):

```json
{
  "mcpServers": {
    "truewidgets": {
      "url": "https://app.truewidgets.com/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "truewidgets": {
      "type": "http",
      "url": "https://app.truewidgets.com/mcp"
    }
  }
}
```

**ChatGPT:** we're waiting for ChatGPT's app directory to approve Truewidgets.

More about the connector: https://www.truewidgets.com/mcp.

## Privacy and security

- Privacy policy: https://www.truewidgets.com/privacy (see "AI apps you connect")
- Terms: https://www.truewidgets.com/terms
- You can disconnect any AI app at any time in Truewidgets under Settings → Connected AI tools. That page also lists everything an AI app changed in the last 30 days.
- To report a security issue, email hello@truewidgets.com.

## Support

Email hello@truewidgets.com. Truewidgets is run by Loom Factor Limited (UK).
