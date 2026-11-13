# 🤖 MCP Server (AI Agents)

`rtl-text-tools` ships with a **built-in Model Context Protocol (MCP) server**  `rtl-text-tools-mcp` that exposes all **19 core utilities** as MCP tools. AI agents and AI-powered IDEs can call these tools directly, so you never need to paste text into a prompt and hope the model fixes it correctly.

Supported clients include **Claude Code**, **Claude Desktop**, **Cursor**, **VS Code** (via Continue or Cline), and any other MCP-compatible client.

## 🧭 Why this exists

LLMs are unreliable at RTL text hygiene , they'll happily leave Latin digits in a Persian sentence, or drop the reversed comma. By exposing deterministic tools over MCP, an agent can delegate the actual text-processing work to this library instead of guessing.

The agent just calls `fix_rtl_text` and gets a corrected string back. Deterministic, testable, and language-aware.

## 📋 Requirements

- **Node.js 20+** (the MCP server uses ES modules and the official `@modelcontextprotocol` SDK v2)
- An MCP-compatible client

> The core `rtl-text-tools` library has **no Node.js requirement** only the MCP entry point does.

## ⚙️ Configuration

The config shape is identical across clients. Add this block to your client's MCP config file:

```json
{
  "mcpServers": {
    "rtl-text-tools": {
      "command": "npx",
      "args": ["-y", "rtl-text-tools-mcp"]
    }
  }
}