# TokPortal extension for Gemini CLI

TokPortal is the managed social infrastructure API: real TikTok, Instagram and YouTube accounts created, warmed and operated by human account managers in 16+ countries — exposed as a REST API and an MCP server. No OAuth per account, no 25-posts/day cap, no app review.

## Install

```bash
gemini extensions install https://github.com/tokportal/gemini-cli-extension
```

You will be prompted for your TokPortal API key (create one at https://app.tokportal.com/developer/api-keys). The extension connects Gemini CLI to the remote TokPortal MCP server (`https://app.tokportal.com/api/ext/mcp`, 91 tools).

Try: *"Create a TikTok bundle in the US with 3 accounts and 10 videos, then show my credit balance."*

- Docs: https://developers.tokportal.com/mcp
- API reference: https://developers.tokportal.com · OpenAPI: https://developers.tokportal.com/openapi.json
- Other clients (Claude, Cursor, VS Code, ChatGPT, OpenClaw…): https://developers.tokportal.com/mcp
- Source of the MCP server: https://github.com/tokportal/tokportal-mcp

MIT © TokPortal
