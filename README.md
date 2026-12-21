# Validly plugins

Plugins that let your AI coding agent turn its work into a story you can verify
step by step, published in [Validly](https://validly-ai.app).

Works with Claude Code, Codex, Cursor and Gemini CLI. Installing the plugin is
the only setup: the first call to Validly opens a browser window where you
approve the login.

## Install

**Claude Code**

```
/plugin marketplace add stbau04/validly-ai
/plugin install validly@validly
```

**Codex**

```
codex plugin marketplace add stbau04/validly-ai
```

**Cursor**: add the plugin from `https://github.com/stbau04/validly-ai`.

**Gemini CLI**

```
gemini extensions install https://github.com/stbau04/validly-ai
```

## What's inside

| Skill | Purpose |
|---|---|
| `story-reasoning` | Work in story-ready steps while creating a result |
| `story-reverse-engineering` | Turn an existing result into steps |
| `story-creation` | Publish the steps as a story and report the review link |
| `story-results` | Read back a story's checks and flags, and revise it |

The plugin connects to the Validly MCP server at `https://validly-ai.app/mcp`.
To use a self-hosted Validly, set `VALIDLY_URL` (Claude Code and Codex), or edit
the URL in `.mcp.cursor.json` (Cursor) or `gemini-extension.json` (Gemini CLI).

## License

[MIT](LICENSE)
