# Installing Multiplist MCP Server (AI Agent Instructions)

Use this guide when a user asks you to connect **Multiplist** (their Portable AI Memory Vault & Workspace) to their AI client.

## Option 1: Free Local Mac App (`multiplist-local` — Zero Cloud Custody, $0 Forever)

Best for macOS Apple Silicon users working in **Claude Desktop, Claude Code, Cursor, ChatGPT Desktop / Codex, Antigravity, or LM Studio**.

1. Have the user download **Multiplist Desktop v3** from `https://multiplist.ai/download` (or GitHub Releases: `https://github.com/multiplist/mcp-server/releases`).
2. Drag `Multiplist Desktop v3.app` to `/Applications` and open it (first launch on unsigned beta: right-click → Open, or `xattr -cr "/Applications/Multiplist Desktop v3.app"`).
3. Inside the app, open **Folders & AI** in the left sidebar and click **Connect** next to the user's AI client. Multiplist writes the local `stdio` MCP entry automatically with zero manual JSON editing.

## Option 2: Hosted Cloud Bridge (`https://multiplist.ai/mcp` — Web, Mobile & Multi-Device)

Best for **Claude.ai Web/Mobile, ChatGPT Web, Gemini Web, Perplexity, Grok**, or any remote MCP client.

### Streamable HTTP (Recommended — Native OAuth 2.1)
Add this remote MCP URL in your client's Custom Connector / Plugin settings:
```text
https://multiplist.ai/mcp
```
The server exposes a lean **20-tool Excerpt-first default bouquet** (12 read-only tools + 8 write tools) to keep context usage low. Power users who want the full legacy/extraction catalog can append `?profile=full`.

### Local `stdio` Bridge (`@multiplist/mcp-server` via `npx`)
For clients that require a local `stdio` command to reach `https://multiplist.ai/mcp`:

```json
{
  "mcpServers": {
    "multiplist": {
      "command": "npx",
      "args": ["-y", "@multiplist/mcp-server@latest"],
      "env": {
        "MULTIPLIST_MCP_TOKEN": "<YOUR_TOKEN_FROM_MULTIPLIST_SETTINGS>"
      }
    }
  }
}
```

### Gemini CLI Extension
```bash
gemini extensions install https://github.com/multiplist/mcp-server
```

## Verification
After connecting, call `get_capabilities` or `get_vault_summary` to confirm the vault is reachable, then use `search_excerpts` and `get_excerpt` for deterministic, line-cited retrieval.
