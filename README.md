# EKKOZULU for Antigravity

Connect [EKKOZULU](https://ekkozulu.com) to Antigravity to search team conversations, read existing meeting summaries and transcripts, and send user-approved messages or replies.

## What this plugin includes

- **Remote MCP server (`ekkozulu`)**: Connects over Streamable HTTP to `https://ekkozulu.com/api/mcp` with OAuth 2.0 (PKCE `S256` + Dynamic Client Registration).
- **Skill (`team-work`)**: Guides safe channel discovery, message search, meeting record retrieval, and explicit message/reply posting within granted team permissions.

## Capabilities & boundaries

- **Supported**: Connected identity/team check, channel listing, message search, paginated messages and thread replies, explicit message/reply posting, recorded meeting lists, and existing summaries/transcripts.
- **Not supported**: Personal DMs, message editing or deletion, starting calls or recordings, cross-team administration, or purchases.

## Installation

### Antigravity CLI

```bash
agy plugin install https://github.com/undermilli/ekkozulu-antigravity-plugin
```

After installation, open **Customizations → Installed** in Antigravity and click **Authenticate** next to the `ekkozulu` MCP server to choose a team, conversations, and permissions in EKKOZULU.

## Links

- [Setup & Integrations](https://ekkozulu.com/integrations)
- [Privacy Policy](https://ekkozulu.com/privacy)
- [Terms of Service](https://ekkozulu.com/terms)
- [Support](https://ekkozulu.com/support)

## License

The static plugin wrapper files in this repository are licensed under the [MIT License](LICENSE). This license applies only to the plugin wrapper files and does not cover the hosted EKKOZULU service, applications, or APIs, which remain governed by the EKKOZULU [Terms of Service](https://ekkozulu.com/terms) and [Privacy Policy](https://ekkozulu.com/privacy).
