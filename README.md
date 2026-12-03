# TokPortal extension for Gemini CLI

Schedule posts and track results on TikTok and Instagram accounts operated by human managers. [MCP manifest](https://github.com/tokportal/tokportal-mcp/blob/main/server.json).

## Install

```bash
gemini extensions install https://github.com/tokportal/gemini-cli-extension
```

You will be prompted for your TokPortal API key (create one at https://app.tokportal.com/developer/api-keys). The extension connects Gemini CLI to the remote TokPortal MCP server (`https://app.tokportal.com/api/ext/mcp`).

Try: *"Create a TikTok bundle in the US with 3 accounts and 10 videos, then show my credit balance."*

- Docs: https://developers.tokportal.com/mcp
- API reference: https://developers.tokportal.com · OpenAPI: https://developers.tokportal.com/openapi.json
- Other clients (Claude, Cursor, VS Code, ChatGPT, OpenClaw…): https://developers.tokportal.com/mcp
- Source of the MCP server: https://github.com/tokportal/tokportal-mcp

MIT © TokPortal
