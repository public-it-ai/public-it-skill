---
name: setup
description: Connect public-it's remote MCP server through OAuth and verify its publishing tools. Use when the user installs public-it, asks to connect or authenticate it, sees unavailable public-it tools, or wants to verify the integration. Never ask for an API key in the conversation.
---

# Set up public-it

1. Check whether the `public-it` MCP server is connected and whether its tools are available.
2. If authentication is required, direct the user to `/mcp`, select `public-it`, and complete OAuth in the browser.
3. Never ask the user to paste an API key, OAuth token, password, or other credential into the conversation.
4. After authentication, confirm that `list_sites` and the publishing tools are available. Use `get_usage` only if a live tool call is useful to verify access.
5. Report that setup is complete and suggest a concrete next prompt, such as “Publish this page with public-it.”

If OAuth is cancelled or fails, preserve the error message, suggest retrying from `/mcp`, and link to `https://public-it.com/support` when it persists.
