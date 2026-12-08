# Installing the College Sports API MCP server

College Sports API is a hosted (remote) MCP server over Streamable HTTP. There is nothing to clone, build or run locally.

## 1. Get an API key

Ask the user for their College Sports API key. If they do not have one, they can create one free (500 credits a month, no card) at https://app.collegesportsapi.com/signup. Connecting and listing tools works without a key; calling a tool needs one.

## 2. Add the server

For Cline, add this to `cline_mcp_settings.json`, replacing YOUR_API_KEY:

```json
{
  "mcpServers": {
    "college-sports-api": {
      "type": "streamableHttp",
      "url": "https://mcp.collegesportsapi.com/mcp",
      "headers": { "x-api-key": "YOUR_API_KEY" },
      "disabled": false
    }
  }
}
```

For clients that use a `type: "http"` entry (Claude Code, Cursor), use the same URL and header.

## 3. Check it

Call `list_sports`. It is free and returns the five leagues: football (FBS), football (FCS), men's basketball, women's basketball and baseball.
