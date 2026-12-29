# Starhall Tarot MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-dldkhy-starhall-tarot-mcp-411b50dc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-dldkhy-starhall-tarot-mcp-411b50dc)


Free, zero-auth public **Model Context Protocol (MCP)** server for authentic **1909 Rider-Waite-Smith** 78-card tarot readings, card meanings, 3,003 card combinations, and Mary K. Greer Tarot Birth Card & 2027 Universal Justice Year readings — in **English (`en`)** and **Traditional Chinese (`zh-hant`)**.

- **Remote MCP Endpoint (`streamable-http`)**: `https://starhalltarot.com/api/mcp`
- **Authentication**: None (Public, Free, Zero-Auth)
- **Server Card**: `https://starhalltarot.com/.well-known/mcp/server-card.json`
- **Documentation**: [starhalltarot.com/mcp](https://starhalltarot.com/mcp) · [繁體中文文檔](https://starhalltarot.com/zh-hant/mcp)
- **`llms.txt`**: [starhalltarot.com/llms.txt](https://starhalltarot.com/llms.txt)

> This public repository hosts the MCP connector manifest (`server.json`) and client setup instructions for the hosted Starhall Tarot Streamable HTTP server.

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http starhall-tarot https://starhalltarot.com/api/mcp
```

### Cursor / Windsurf / VS Code / Antigravity (`mcp.json`)
```json
{
  "mcpServers": {
    "starhall-tarot": {
      "url": "https://starhalltarot.com/api/mcp"
    }
  }
}
```

### Claude.ai / ChatGPT Connectors
Add a custom remote MCP connector pointing to:
```text
https://starhalltarot.com/api/mcp
```
No API key, OAuth login, or headers required.

---

## Available Tools (4 Read-Only Tools · EN + 繁體中文)

| Tool | Description |
| :--- | :--- |
| `draw_tarot_cards` | Cryptographically draw 1 or 3 authentic 1909 Rider-Waite-Smith cards (`yes-or-no`, `one-card`, `three-card`) with optional ~30% reversals and `general` / `love` / `career` / `decision` focus. |
| `get_card_meaning` | Look up any of the 78 Rider-Waite-Smith cards by English name, slug, number (e.g. `2 of cups`), or Chinese name (e.g. `戀人`, `聖杯二`). Returns upright & reversed meanings, love/feelings, career, yes/no tendency, and guidance. |
| `analyze_card_combination` | Synthesize any 2 of the 78 tarot cards across all 3,003 unique pairs, with love, career, and reflection advice lenses. |
| `calculate_birth_card` | Calculate Mary K. Greer Tarot Birth Card pair (19 Soul/Personality pairs), 2027 Universal Justice (11) personal year card, and optional two-person couple compatibility archetype. |

---

## Verify Endpoint

```bash
curl -sS https://starhalltarot.com/.well-known/mcp/server-card.json
```

## License

MIT © 2026 [Starhall Tarot](https://starhalltarot.com)
