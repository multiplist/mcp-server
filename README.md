# @multiplist/mcp-server

![Multiplist Portable AI Memory Vault & Workspace Overview](./assets/multiplist-mcp-overview.svg)

[![npm version](https://img.shields.io/npm/v/@multiplist/mcp-server.svg)](https://www.npmjs.com/package/@multiplist/mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-0097b2.svg)](https://opensource.org/licenses/MIT)
[![MCP Spec](https://img.shields.io/badge/MCP-2025--12--11-0097b2.svg)](https://modelcontextprotocol.io)
[![multiplist/mcp-server MCP server](https://glama.ai/mcp/servers/multiplist/mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/multiplist/mcp-server)

> **Portable AI Memory Vault & Workspace**  
> A usable AI second brain needs access to verbatim content to be reliable. Multiplist connects your real Mac folders and AI conversations to Claude, ChatGPT, Cursor, and local models using bounded, line-cited Excerpts — never whole-file dumps.

---

## Don't Want to Touch Terminal or JSON?

If you are on a Mac and want a calm visual interface with 1-click AI setup, start with the free Desktop app instead of manual config files:

- **[Download Multiplist Desktop for Mac (Free Forever)](https://multiplist.ai/download)** — Mount your existing Mac folders read-only on disk, search line-cited Excerpts in under 15ms at `$0` compute, organize work in Studios & Kanban Boards, and connect Claude Desktop, Claude Code, Cursor, ChatGPT Desktop / Codex, or LM Studio in 1 click under **Folders & AI**.
- **Want to inspect the open-source local headless engine?** See [`multiplist/local-mcp`](https://github.com/multiplist/local-mcp).

---

## Two Ways to Run Multiplist

| Surface | Best For | Privacy & Cost |
| :--- | :--- | :--- |
| **[Multiplist Desktop for macOS](https://multiplist.ai/download)** *(Local `stdio` MCP)* | Claude Desktop, Claude Code, ChatGPT Desktop & Codex, Cursor, Antigravity, and LM Studio | **Free forever locally** · Zero Cloud Custody — mounts existing Mac folders in place, sub-15ms local search at `$0` compute, native PDF + Apple Vision OCR, automatic `.env` / `.ssh` shielding. |
| **Hosted Cloud Bridge** *(`https://multiplist.ai/mcp`)* | **Claude.ai Web & Mobile, ChatGPT Web, Gemini Web, Perplexity, and Grok** away from your Mac | **Private Sovereign Vault** — zero third-party telemetry, zero model training on your data, exact line-cited provenance. |

---

## Quick Connect (Pick Your AI)

### 1. Claude.ai (Web & Mobile) — 1-Click Connector
- Click **[Add Multiplist to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Multiplist&connectorUrl=https%3A%2F%2Fmultiplist.ai%2Fmcp)** and sign in via OAuth 2.1 with PKCE. No config files or keys to manage.

### 2. ChatGPT (Web & App)
- **Official ChatGPT App (Plus, Pro & Team · US, GB, CA, AU, DE, FR):** Open **[Multiplist in ChatGPT](https://chatgpt.com/apps/multiplist/asdk_app_6ad0da16b1688191a29a1571fc97825c)**.
- **Manual Custom MCP URL (Worldwide / Developer Mode):** Add `https://multiplist.ai/mcp/chatgpt` under **ChatGPT → Settings → Apps & Connectors** with OAuth.

### 3. Claude Code (1 Command)
```bash
claude mcp add multiplist --transport streamable-http https://multiplist.ai/mcp
```

### 4. Local `stdio` Proxy (`@multiplist/mcp-server` via `npx`)
For MCP hosts that require a local `stdio` bridge to reach `https://multiplist.ai/mcp`:

```json
{
  "mcpServers": {
    "multiplist": {
      "command": "npx",
      "args": ["-y", "@multiplist/mcp-server@latest"],
      "env": {
        "MULTIPLIST_MCP_TOKEN": "mcp_live_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

Generate a live MCP Token in [multiplist.ai](https://multiplist.ai) → **Settings → MCP Tokens** (prefix `mcp_live_`).

<details>
<summary>Direct Streamable HTTP JSON config (for remote MCP clients)</summary>

```json
{
  "mcpServers": {
    "multiplist": {
      "url": "https://multiplist.ai/mcp",
      "headers": {
        "x-mcp-key": "mcp_live_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

</details>

---

## Try These 3 Prompts Right After Connecting

1. **"Show me which Realms I have and give me a quick summary of my active vault."** → runs `list_realms` and `get_vault_summary`.
2. **"Search my Multiplist excerpts for what we decided about pricing and quote the exact lines."** → runs `search_excerpts` and `get_excerpt`.
3. **"Save this conversation into my vault and pin it to a Studio board."** → runs `create_source` (defaults to `autoExtract: false` at `$0` compute) and `pin_source`.

---

## Lean 20-Tool Excerpt-First Default (`https://multiplist.ai/mcp`)

To eliminate context rot and accidental BYOK walls, `https://multiplist.ai/mcp` exposes **20 focused tools** by default (`12` read-only annotated with `readOnlyHint: true` + `8` write tools):

| Group | Mode | Tools |
| :--- | :--- | :--- |
| **Orient & Realms (4)** | 3 Read · 1 Write | `get_capabilities`, `get_vault_summary`, `list_realms`, `switch_realm` |
| **Excerpts & Sources (7)** | 5 Read · 2 Write | `search_excerpts`, `get_excerpt`, `search_sources`, `get_source`, `list_source_assets`, `create_source` *(defaults `autoExtract: false`)*, `update_source` |
| **Historical Seed Recall (1)** | 1 Read | `search_vault` |
| **Containers, Studios & Boards (8)** | 3 Read · 5 Write | `list_containers`, `create_container`, `list_studios`, `create_studio`, `pin_source`, `get_deck_state`, `create_card`, `move_card` |

<details>
<summary>Optional Extended Catalog (?profile=full) — BYOK Extraction, Custom Skills, Briefs & Marginalia</summary>

Power users and Team & Consultancy plans who connect to `https://multiplist.ai/mcp?profile=full` unlock the extended cloud surface:

- **Optional BYOK Seed Extraction:** `trigger_extraction`, `batch_extract`, `batch_status`, `delete_source`
- **Custom Extraction Skills:** `create_skill`, `list_skills`, `get_skill`, `match_skills`, `update_skill`, `delete_skill`
- **Cross-Vault Synthesis & Gap Audits:** `request_brief`, `get_brief_status`, `get_vault_gaps`
- **Author Annotations & Later-Mind Marginalia:** `add_annotation`, `add_marginalia`
- **Full Workspace & Realm Mesh Administration:** `compose_workspace`, `resolve_workspace`, `list_lanes`, `create_lane`, `graduate_card`, `list_pins`, `unpin_source`, `share_source_to_realm`, `move_source_to_realm`

Full parameter schemas and scopes live at **[multiplist.ai/docs/mcp-tools](https://multiplist.ai/docs/mcp-tools)**.

</details>

---

## Plans

| Surface / Plan | Price | What's Included |
| :--- | :--- | :--- |
| **Multiplist Desktop (Local Core)** | **Free Forever** | Full macOS app, unlimited local Realms & read-only folders, sub-15ms `$0` Excerpts, native PDF + Apple Vision OCR, Studios, Kanban Boards, Writer, offline HTML Capsules, and 1-click local `stdio` MCP (`28` tools). |
| **Cloud Bridge** | **$19/mo** | Everything in Desktop Local Core + **1 Personal Cloud Realm** + Hosted HTTPS MCP (`https://multiplist.ai/mcp`, lean 20-tool default) for Claude.ai Web/Mobile, ChatGPT Web, Gemini Web, Perplexity, and Grok. |
| **Team & Consultancy** | **$49/mo** | Everything in Cloud Bridge + **Unlimited Partitioned Cloud Realms**, Client Portals, Scoped Container Agent Tokens, Full Creator & Consultancy `SKILL.md` Pack, and optional `?profile=full` & REST API access. |

---

## Companion Open-Source Repositories & Discovery

- **Documentation:** [multiplist.ai/docs](https://multiplist.ai/docs) · [MCP Tools Reference](https://multiplist.ai/docs/mcp-tools)
- **Headless Local MCP Engine (MIT):** [`github.com/multiplist/local-mcp`](https://github.com/multiplist/local-mcp)
- **Portable Agent Skills (`SKILL.md`, MIT):** [`github.com/multiplist/skills`](https://github.com/multiplist/skills)
- **Hosted Server Card:** [`https://multiplist.ai/.well-known/mcp/server-card.json`](https://multiplist.ai/.well-known/mcp/server-card.json)
- **Official MCP Registry:** `ai.multiplist/mcp-server` (`server.json`) · Glama (`glama.json`) · Smithery (`@multiplist/mcp-server`)

<details>
<summary>Session Cleanup & Development Testing (stdio proxy)</summary>

On stdin EOF, SIGINT, or SIGTERM, the `stdio` bridge stops accepting messages, waits for already-dispatched requests (including initialization), and sends authenticated session termination before closing transports. Draining and termination share a 3-second deadline; local transport closure has a further 1-second deadline.

Run the build and loopback shutdown/capacity regression suite locally:

```bash
npm test
```

</details>

---

## License

MIT © [Multiplist](https://multiplist.ai)
