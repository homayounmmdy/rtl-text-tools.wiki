
`rtl-text-tools` ships with a **built-in Model Context Protocol (MCP) server** — `rtl-text-tools-mcp` — that exposes all **19 core utilities** as MCP tools. AI agents and AI-powered IDEs can call these tools directly, so you never need to paste text into a prompt and hope the model fixes it correctly.

Supported clients include **Claude Code**, **Claude Desktop**, **Cursor**, **VS Code** (via Continue or Cline), and any other MCP-compatible client.

## 🧭 Why this exists

LLMs are unreliable at RTL text hygiene — they'll happily leave Latin digits in a Persian sentence, or drop the reversed comma. By exposing deterministic tools over MCP, an agent can delegate the actual text-processing work to this library instead of guessing.

The agent just calls `fix_rtl_text` and gets a corrected string back. Deterministic, testable, and language-aware.

## 📋 Requirements

- **Node.js 20+** (the MCP server uses ES modules and the official `@modelcontextprotocol` SDK v2)
- An MCP-compatible client

> The core `rtl-text-tools` library has **no Node.js requirement** — only the MCP entry point does.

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
```

### Where to put it

| Client | Config file |
|---|---|
| **Claude Code** | `~/.claude/mcp.json` (or per-project `.mcp.json`) |
| **Claude Desktop** | `claude_desktop_config.json` (see Claude's docs for your OS path) |
| **Cursor** | `~/.cursor/mcp.json` (or per-project `.cursor/mcp.json`) |
| **VS Code (Continue)** | `~/.continue/config.json` → `experimental.mcpServers` |
| **VS Code (Cline)** | Cline settings → MCP Servers |

Restart your client, and the server will start on demand the first time a tool is called.

## 🛠️ Available Tools

All 19 tools below take a `text` string (except `fix_rtl_text`, which takes an options object) and return a transformed string.

### Main

| Tool | Description |
|---|---|
| `fix_rtl_text` | Comprehensive RTL fixer. Applies digit, punctuation, bracket, and ellipsis corrections. Supports `arabic`, `persian`, `hebrew`, `urdu`. |
| `detect_rtl` | Returns `true` or `false` for RTL character presence. |

### Punctuation, bidi, ellipsis

| Tool | Description |
|---|---|
| `convert_rtl_punctuation` | Converts `, ; ?` → `، ؛ ؟` (skips Hebrew). |
| `move_ellipsis` | Moves trailing `...` or `…` to the start of RTL text. |
| `wrap_rtl` | Wraps text with Unicode bidi control characters to force RTL rendering. |
| `wrap_ltr` | Wraps LTR text (URLs, code) so it stays intact inside RTL paragraphs. |

### Digit conversion

| Tool | Description |
|---|---|
| `to_arabic_digits` | Latin digits → Arabic-Indic (`٠–٩`). |
| `to_persian_digits` | Latin digits → Extended Persian (`۰–۹`). |

### Arabic normalizers

| Tool | Description |
|---|---|
| `normalize_arabic_alef` | Unifies Alef forms (`آ`, `أ`, `إ`, `ٱ`) → `ا`. |
| `normalize_arabic_yeh` | `ى` → `ي`. |
| `expand_arabic_honorifics` | Expands Islamic honorific ligatures (e.g. `ﷺ`) into full text. |
| `to_quranic_brackets` | Converts `( )` → ornate Quranic brackets `﴿ ﴾`. |

### Persian normalizers

| Tool | Description |
|---|---|
| `normalize_persian_chars` | Arabic `ي`/`ك` → Persian `ی`/`ک`. |
| `normalize_teh_marbuta` | `ة` → Persian `ه`. |
| `remove_persian_diacritics` | Strips Arabic Harakat from Persian text. |

### Urdu normalizers

| Tool | Description |
|---|---|
| `normalize_urdu_teh_marbuta` | `ة` → Urdu `ہ`. |
| `expand_urdu_honorifics` | Expands Urdu-specific honorific ligatures. |
| `remove_urdu_diacritics` | Strips Harakat plus the Urdu Ghunna (`٘`). |

### Hebrew

| Tool | Description |
|---|---|
| `fix_hebrew_final_forms` | Corrects Hebrew final letter forms (Sofit) at word boundaries. |

## 💬 Example prompts

Once configured, you can ask your agent:

> *"Use `fix_rtl_text` to normalize this Persian sentence: `سلام, شماره 123...`"*

> *"Convert the digits in this Arabic receipt to Arabic-Indic with `to_arabic_digits`: `Total: 1200`"*

> *"Run `detect_rtl` on the string `שלום עולם` and tell me the result."*

The agent will call the appropriate tool and return the corrected text.

## 🐛 Troubleshooting

**"Server not starting"** — verify Node.js 20+ is installed (`node --version`). The MCP entry requires ES modules, which older Node versions cannot load from `npx`.

**"Tools don't appear in the client"** — restart the client after editing the config. Most clients cache the tools list at startup.

**"npx hangs"** — the first invocation downloads the package. Run `npx rtl-text-tools-mcp --version` once manually to prime the cache.

**"Text is still wrong after calling `fix_rtl_text`"** — make sure you pass the correct `lang` in the tool arguments. Default is `persian`.

## 🔗 See also

- **[API Reference](./API-Reference)** — the same functionality as a JS API
- **[Getting Started](./Getting-Started)** — for direct library usage
- **[FAQ & Troubleshooting](./FAQ-and-Troubleshooting)** — general issues