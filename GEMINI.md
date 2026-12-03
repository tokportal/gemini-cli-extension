# TokPortal extension

Schedule posts and track results on TikTok and Instagram accounts operated by human managers.

Use the `tokportal` MCP tools to:
- create bundles (campaigns) of accounts + videos in a target country/platform (`tokportal_create_bundle`, `tokportal_create_bundles_bulk`), configure accounts and videos, publish (`tokportal_publish_bundle`);
- upload media (`tokportal_upload_video`, `tokportal_upload_video_from_url`) and schedule videos;
- retrieve delivered accounts, credentials (two-step 428 confirmation — always show the policy preview and ask the human first) and verification codes;
- read analytics (`tokportal_get_account_analytics`, `tokportal_get_analytics_dashboard`), list bans, manage webhooks;
- check credit balance and costs before spending (`tokportal_get_credit_balance`, `tokportal_get_credit_costs`).

Tools are annotated: prefer read-only tools for exploration; confirm with the user before destructive ones (unpublish, cancel, delete, reset). Start with `tokportal_get_current_user`.

Docs: https://developers.tokportal.com/mcp · llms.txt: https://developers.tokportal.com/llms.txt
