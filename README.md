# Nsketch AI for Gemini: Antigravity plugin and Gemini CLI extension

Generate images, video and voice with [Nsketch AI](https://nsketch.ai) from Google's agents. The plugin connects the hosted Nsketch MCP server and adds a skill that teaches the agent how to use it. You sign in with your Nsketch account; there is no API key to copy, and what you make uses your Nsketch credits.

## Install

**Antigravity** (CLI, app and IDE):

```bash
agy plugin install https://github.com/Nsketch-AI/gemini-plugin
```

Then open `/plugin`, expand **nsketch** under Installed, choose **Sign in**, and finish the Nsketch sign-in in your browser. In the app, the same button is under Customizations, in MCP Servers.

**Gemini CLI**:

```bash
gemini extensions install https://github.com/Nsketch-AI/gemini-plugin
```

Start Gemini CLI, run `/mcp auth nsketch`, and finish the Nsketch sign-in in your browser.

**Without the plugin**, add the server to `~/.gemini/config/mcp_config.json` (Antigravity):

```json
{
  "mcpServers": {
    "nsketch": { "serverUrl": "https://nsketch.ai/api/mcp" }
  }
}
```

or run this for Gemini CLI:

```bash
gemini mcp add --transport http nsketch https://nsketch.ai/api/mcp
```

## Use

Just ask:

> Make a 5 second video of a corgi surfing at sunset
>
> Generate a 16:9 product shot of a matte black watch
>
> Turn this image into a slow cinematic clip

## What is inside

| File | For |
|---|---|
| `plugin.json`, `mcp_config.json` | Antigravity |
| `gemini-extension.json` | Gemini CLI |
| `skills/nsketch/SKILL.md`, `rules/AGENTS.md` | both |

Setup guide for every agent: [nsketch.ai/mcp](https://nsketch.ai/mcp). Using Claude Code, Codex or Cursor? See the [Nsketch skills](https://github.com/Nsketch-AI/skills) and the [Cursor plugin](https://github.com/Nsketch-AI/cursor-plugin).
