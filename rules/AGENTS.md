# Nsketch AI

This plugin connects the Nsketch MCP server (`nsketch`), which makes images, video and voice with the user's Nsketch account and credits.

- Use the `nsketch` skill for how the tools fit together.
- The first call needs a sign-in. In Antigravity, ask the user to open `/plugin`, expand nsketch under Installed and choose Sign in. In Gemini CLI, ask them to run `/mcp auth nsketch`. Either way they finish it in the browser.
- Jobs are asynchronous. Poll `get_generation_status` until a job finishes, then give the user the result link.
- Pass public https media links as they are. Upload local files with `upload_media` first.
