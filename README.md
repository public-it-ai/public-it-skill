# public-it for Claude

Publish AI-generated websites directly from Claude and receive a live public URL. The plugin connects to public-it's remote MCP server through OAuth and adds focused setup and publishing workflows.

## Install

After approval in the Claude community directory:

```text
/plugin install public-it@claude-plugins-community
/public-it:setup
```

Claude opens public-it OAuth in your browser. Do not paste API keys or tokens into a conversation.

To test a local clone before directory approval:

```bash
git clone https://github.com/public-it-ai/public-it-skill.git
claude --plugin-dir ./public-it-skill
```

Then run `/public-it:setup` in Claude.

## Publish

Run `/public-it:publish` with an HTML artifact or a multi-file project. The workflow reuses an existing site when possible, selects `publish_html` or `publish_files`, and returns the public URL.

Example prompts:

```text
Publish this landing page with public-it and return the live URL.
Publique este dashboard no meu site demo e mantenha a mesma URL.
Publica este proyecto con sus archivos HTML, CSS y JavaScript.
```

The connector provides nine tools for listing, creating, publishing, inspecting, restoring and deleting sites, plus account usage. Rollback and deletion require explicit confirmation. Sites are public by design, so the workflow blocks credentials and asks before publishing sensitive content.

## Links

- Product: https://public-it.com
- MCP documentation: https://public-it.com/docs/mcp
- Support: support@public-it.com
- Privacy: https://public-it.com/privacy
- Terms: https://public-it.com/terms

## License

MIT
