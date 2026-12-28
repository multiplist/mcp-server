# @multiplist/mcp-server

> **Portable AI Memory Vault & Workspace**  
> The Shared Office for Human and AI — continuous, line-cited memory across Claude, ChatGPT, Cursor, LM Studio, and terminal agents.

[![npm version](https://img.shields.io/npm/v/@multiplist/mcp-server.svg)](https://www.npmjs.com/package/@multiplist/mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![MCP Spec](https://img.shields.io/badge/MCP-2025--12--11-green.svg)](https://modelcontextprotocol.io)
[![multiplist/mcp-server MCP server](https://glama.ai/mcp/servers/multiplist/mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/multiplist/mcp-server)

---

## 💻 Two Ways to Run Multiplist

| Surface | Best For | Privacy & Cost |
| :--- | :--- | :--- |
| **[Multiplist Desktop for macOS](https://multiplist.ai/download)** *(Local `stdio` MCP)* | Claude Desktop, Claude Code, ChatGPT Desktop &amp; Codex, Cursor, Antigravity, and **LM Studio** | **Free forever locally** · Zero Cloud Custody — mounts existing Mac folders in place, searches **125,000+ line-cited excerpts in &lt;15ms at $0 compute**, native PDF + Apple Vision OCR, automatic `.env`/`.ssh` shielding. |
| **Hosted Cloud MCP** *(`https://multiplist.ai/mcp` via this package or Streamable HTTP)* | **Claude.ai web/mobile, ChatGPT web, Gemini web, Perplexity, and Grok** away from your Mac | **Private Sovereign Vault** — zero third-party telemetry, zero model training on your data, exact line-cited provenance. |

> **Want the free local Mac app?** Download the Apple Silicon `.dmg` with zero signup wall at **[multiplist.ai/download](https://multiplist.ai/download)**.

---

## 🌟 What is Multiplist?

Most MCP servers either dump whole files into your context window (burning tokens and degrading answers) or lock your notes inside a proprietary cloud database. Multiplist indexes your real documents and AI transcripts into **deterministic, line-cited Excerpts** first ($0 compute), with optional 8-category Seed extraction when you want deeper semantic synthesis:

1. **Anti-Context-Rot Retrieval:** Return bounded, line-cited Excerpts (`Lines X–Y`) instead of raw whole-file dumps—annotated with `readOnlyHint: true` for smooth tool loops across frontier and local models.
2. **Zero Migration on Mac:** Mount existing folders—including an active Obsidian vault, `~/Downloads` PDFs/DOCX, HTML capsules, and AI chat exports—without copying or altering originals.
3. **Calm Shared Studios &amp; Portable HTML Capsules:** Pin sources into focused Studios with Kanban citations, a visual Writer, and self-contained offline `.html` Capsule exports.
4. **8 Canonical Categories (Optional Cloud/BYOK Extraction):** Decisions, frameworks, golden passages, definitions, actions, questions, offers, and emergence with exact character boundaries.

---

## 🚀 Quickstart

### 1. Claude Desktop (stdio Proxy)

Add Multiplist to your `claude_desktop_config.json`:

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

> 🔑 **Get your MCP Token:** Log in to [multiplist.ai](https://multiplist.ai) ➔ **Settings** ➔ **MCP Tokens** ➔ Generate a live token (prefix `mcp_live_`).

### 2. Direct Hosted StreamableHTTP

For remote agents or clients supporting StreamableHTTP:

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

---

## 🛠️ Tool Bouquet & Plans

Multiplist exposes a lean **20-tool Excerpt-first default bouquet** (12 read-only + 8 write tools) on `https://multiplist.ai/mcp` to keep context windows fast and focused (append `?profile=full` for the full legacy & extraction catalog):

| Surface / Plan | Price | Capabilities |
| :--- | :--- | :--- |
| **Multiplist Desktop for Mac** | **Free Forever** | Local-first Mac app (`multiplist-local` MCP), zero cloud custody, read-only folder & Obsidian mounting, bounded line-cited Excerpts, Studios & Boards, HTML Capsules |
| **Cloud Bridge** | **$19/mo** | Hosted HTTPS MCP (`https://multiplist.ai/mcp`) for Claude.ai Web/Mobile, ChatGPT Web, Gemini Web, Perplexity, Grok, and multi-device sync |
| **Team & Consultancy** | **$49/mo** | Shared client Realms, Studio Decks, custom skills, and autonomous runway workflows |

### 🟢 Core Tools (12 Free / BYOK)
- `create_source`: Save a conversation, document, or transcript to the vault with automatic extraction.
- `update_source`: Append or update saved conversations with incremental extraction.
- `delete_source`: Soft-delete a source while preserving extracted seed provenance.
- `trigger_extraction`: Run single-source extraction across the 8 canonical categories.
- `get_source`: Retrieve a complete source with its abstract, seeds, and character citations.
- `search_vault`: Semantic recall for extracted seeds across all conversations.
- `search_sources`: Browse the catalog of sources by title, date, or keyword.
- `get_vault_summary`: Vault-wide overview of sources, seed counts, and category clusters.
- `get_vault_gaps`: Surface unextracted areas, sparse categories, and missing knowledge.
- `get_capabilities`: Session orientation and progressive disclosure introspection.
- `list_local_models`: Discover locally available Ollama models at $0 compute.
- `query_local_model`: Execute zero-cost local LLM inference against local models.

### 🔵 Plus Tools (48 Workspace Tools)
- **Spatial Workstations:** `compose_workspace`, `resolve_workspace`, `list_containers`, `create_container`, `update_container`, `delete_container`, `get_container`, `get_container_structure`, `get_container_stats`
- **Studios & Pins:** `list_studios`, `create_studio`, `update_studio`, `delete_studio`, `get_deck_state`, `pin_source`, `unpin_source`, `list_pins`
- **Decks, Lanes & Cards:** `list_lanes`, `create_lane`, `update_lane`, `delete_lane`, `get_lane_contents`, `list_cards`, `get_card`, `create_card`, `update_card`, `move_card`, `delete_card`, `graduate_card`
- **Research & Folders:** `request_brief`, `get_brief_status`, `create_vault_folder`, `delete_vault_folder`, `rename_vault_folder`, `add_sources_to_folder`, `remove_source_from_folder`, `batch_extract`, `batch_status`
- **Custom Domain Skills:** `create_skill`, `list_skills`, `get_skill`, `match_skills`, `update_skill`, `delete_skill`
- **Living Marginalia & Assets:** `add_annotation`, `add_marginalia`, `list_source_assets`, `rescue_excerpt`

### 🟣 Pro Tools (6 Autonomy Tools)
- `create_default_studio_lanes`: Create standard workflow lanes (Intake, Doing, Needs Context, Review, Shipped) for a studio workspace. Idempotent — will not duplicate existing lanes.
- `get_desk_state`: Inspect active desk cards, agent configs, and tool bouquets.
- `query_agent_log`: Audit autonomous agent execution history and tool invocations.
- `list_production_skills`: Discover Assemblist production deliverable templates.
- `produce_deliverable`: Generate holographic capsules, executive briefs, and deliverables.
- `get_context`: Fetch full context capsule snapshots for high-reasoning tasks.

### 🌐 Realm Tools (5 Mesh Tools)
- `list_realms`, `get_current_realm`, `switch_realm`, `share_source_to_realm`, `move_source_to_realm`: Sovereign domain isolation and zero-token cross-vault asset sharing.

---

## 💬 18 Interactive MCP Prompts

Multiplist exports 18 interactive prompt templates with typed arguments for 1-click execution in Claude Desktop, Cursor, and any MCP host:

| Category | Prompt | Arguments | Description |
| :--- | :--- | :--- | :--- |
| **Core Flow** | `/save-conversation` | — | Save current session to vault with automatic 8-category extraction |
| | `/show-seed-doc` | — | Render full structured Seed Doc of current conversation |
| **Extraction** | `/show-decisions` | `topic?` | Recall locked decisions with exact source provenance |
| | `/show-frameworks` | `topic?` | Surface mental models and structured frameworks |
| | `/show-golden-passages` | `topic?` | Find memorable verbatim insights and quotes |
| | `/show-definitions` | `term?` | Recall defined terms and coinages across past sessions |
| | `/show-actions` | `topic?` | Find open tasks, commitments, and follow-ups |
| | `/show-questions` | `topic?` | Surface unresolved inquiries and open loops |
| | `/show-offers` | `topic?` | Recall action opportunities and invitations |
| | `/show-emergence` | `topic?` | Discover nascent patterns forming across topics |
| **Research** | `/research-topic` | `topic` (req) | Synthesize a multi-source citable research document |
| | `/browse-recent` | `timeframe?` | Browse recently saved sources by time horizon |
| | `/vault-summary` | — | Full high-level overview of vault landscape & coverage |
| **Workspaces** | `/compose-workspace` | `goal` (req) | Talk a complete container, studios, and lanes into being |
| | `/desk-orientation` | `studio` (req) | Inspect desk state, resident agent, tool bouquet & active cards |
| | `/scaffold-runway` | `studio` (req) | Scaffold canonical 5-lane agent runway for a studio |
| **Marginalia** | `/add-marginalia` | `source`, `note` (req) | Attach commentary, corrections, or tension flags with scribe provenance |
| **Local Models** | `/query-local-model` | `prompt` (req), `model?` | Execute inference on a local language model via the configured local inference runtime |

---

## 🧬 Provenance & 8 Canonical Categories

When you save content, Multiplist extracts 8 canonical categories:
- **Decisions:** Commitments made, positions locked, rationale cited.
- **Frameworks:** Mental models, named structures, repeatable systems.
- **Golden Passages:** Key quotes and phrasing worth preserving verbatim.
- **Definitions:** Terminology and domain definitions established in context.
- **Actions:** Concrete deliverables and commitments with owners.
- **Questions:** Unresolved inquiry vectors and deliberate open loops.
- **Offers:** High-leverage candidate actions and propositions.
- **Emergence:** Nascent concepts forming in dialogue.

---

## 📜 Public Discovery & Directory Specifications

- **Hosted Server Card:** `https://multiplist.ai/.well-known/mcp/server-card.json`
- **Glama Manifest:** `glama.json` (root)
- **MCP Registry Manifest:** `server.json` (root)
- **Smithery Registry:** `@multiplist/mcp-server`

---

## 📄 License

MIT © [Multiplist](https://multiplist.ai) & Mystic Quarterly


### Session cleanup

On stdin EOF, SIGINT, or SIGTERM, the bridge stops accepting messages, waits for
already dispatched requests (including initialization), and requests authenticated
session termination before closing its transports. Repeated shutdown events share
one shutdown operation. Draining and termination have a combined 3-second deadline;
local transport closure has a further 1-second deadline.

A failed or timed-out termination produces a short stderr warning and the process
still exits. Capacity is only released if the host accepts termination. Unsupported
DELETE responses, lost responses, forced process kills, and network failures can
leave a session for the host's existing retention/reaping policy. The bridge does
not change that policy or the host's security limits.

Run `npm test` for the build and loopback-only shutdown/capacity regression suite.
