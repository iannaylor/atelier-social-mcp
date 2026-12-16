# Atelier Social MCP

Plan, schedule and review social posts across your Atelier workspaces.

Manage social posts for the Atelier workspaces you can access. See connected profiles, check the publishing calendar and review per-post performance. You can save drafts, schedule or publish posts, edit or cancel unpublished posts, and retry delivery on failed channels. Your workspace permissions and posting limits apply.

This repository is a listing and connection guide for the hosted Atelier Social MCP server. It contains no application source code.

## Connect

- **Remote MCP URL:** `https://ateliersocial.io/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (authorization code + PKCE) with Dynamic Client Registration. No API key. Sign in with your Atelier Social account when your AI tool asks.
- **Account:** You need an Atelier Social account with access to at least one workspace.
- **Website / docs:** https://ateliersocial.io
- **Privacy:** https://ateliersocial.io/privacy
- **Terms:** https://ateliersocial.io/terms

### Cursor

Add to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`), or install the plugin from this repository:

```json
{
  "mcpServers": {
    "atelier-social": {
      "url": "https://ateliersocial.io/mcp"
    }
  }
}
```

### Grok / Grok Bot

Add a custom MCP connector / plugin with the server URL `https://ateliersocial.io/mcp`, then complete the sign-in prompt.

### ChatGPT

In ChatGPT, add a custom connector (Plugins) with the server URL `https://ateliersocial.io/mcp`, choose OAuth, then sign in and approve access.

## Example prompts

- List the Atelier workspaces I can access.
- List the scheduled posts in my workspace, with the scheduled time and channel status.
- Show the reach and engagement for my latest published post.

## Demo video

https://ateliersocial.io/demo/atelier-social-chatgpt-demo.mp4

## License

MIT. The files in this repository (manifests, configuration and documentation) are MIT licensed. The hosted Atelier Social service itself is a commercial product of BrellaCo and is governed by its own terms.
