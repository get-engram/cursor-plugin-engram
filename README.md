# Engram — Persistent Memory for AI Agents

Give your AI coding agent long-term memory. Engram stores complete conversation transcripts and makes them searchable via semantic search, so your agent remembers decisions, bugs, and context across sessions.

## What it does

- **Search** past conversations with natural language queries
- **Store** decisions, bug investigations, and architecture discussions
- **Recall** context automatically at the start of every session
- **Share** memory across agents and team members

## Setup

The plugin is not in the Cursor Marketplace yet. Install it from this repository:

1. Copy it into Cursor's local plugin folder:

   ```bash
   git clone https://github.com/get-engram/cursor-plugin-engram ~/.cursor/plugins/local/engram
   ```

2. Reload Cursor (Command Palette > "Developer: Reload Window").
3. Sign in when Cursor asks you to connect Engram. You can create a free account on that page. No API key is needed.

### Only the server, or an API key

To use Engram without the plugin's rules and skill, add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "engram": {
      "url": "https://mcp.getengram.app/mcp"
    }
  }
}
```

To use an API key instead of signing in, get one at [getengram.app](https://getengram.app/signup?ref=cursor), put it in the `ENGRAM_API_KEY` environment variable, and add this next to `"url"`:

```json
"headers": { "Authorization": "Bearer ${env:ENGRAM_API_KEY}" }
```

## MCP Tools

| Tool | Description |
|------|-------------|
| `search` | Semantic search across all stored conversations |
| `create_conversation` | Start a new conversation record |
| `append_messages` | Add messages to an existing conversation |
| `list_conversations` | Browse stored conversations |
| `get_conversation` | Retrieve a full conversation with messages |
| `delete_conversation` | Remove a conversation |

## Usage

The plugin automatically instructs your agent to:
- Search Engram for relevant context when you start a task
- Store important decisions and work as you go

You can also invoke `/engram <query>` to manually search your memory.

## Links

- [Website](https://getengram.app)
- [Documentation](https://getengram.app/docs)
- [GitHub](https://github.com/get-engram/engram)
