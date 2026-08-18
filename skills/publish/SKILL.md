---
name: publish
description: Publish or update an AI-generated website with public-it and return its live URL. Use for HTML artifacts, landing pages, dashboards, or multi-file web projects; also use for public-it version rollback or site deletion requests. Protect secrets and require confirmation for sensitive or destructive actions.
---

# Publish with public-it

1. Inspect the artifact before calling a tool. Exclude `.env` files, credentials, tokens, private keys, source maps containing secrets, and unrelated private files.
2. If the content includes personal, confidential, regulated, or otherwise sensitive data, explain that public-it sites are public and obtain explicit confirmation before publishing.
3. Call `list_sites`. Reuse the matching site for updates so its URL remains stable; call `create_site` only when no appropriate site exists.
4. Choose the publication tool:
   - Use `publish_html` for one complete, self-contained HTML document.
   - Use `publish_files` for projects with separate HTML, CSS, JavaScript, SVG, or nested paths.
5. Keep paths relative, use `index.html` as the default entry file, and do not invent omitted binary content.
6. Return the public URL, live version, and file count when available. Make the URL easy to copy.

Before `rollback_site`, show the target version and obtain explicit confirmation. Before `delete_site`, name the exact site, state that deletion is permanent, and obtain explicit confirmation. Never infer either action from a vague cleanup request.
