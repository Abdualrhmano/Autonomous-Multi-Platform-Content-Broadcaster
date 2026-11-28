# Autonomous Multi-Platform Content Broadcaster

An n8n workflow for collecting news, filtering items by relevance, generating platform-specific text with an AI model, publishing to selected channels, and keeping an activity log in Google Sheets.

## Workflow stages

- Scheduled news ingestion from a configured news provider.
- Priority routing and metadata-based filtering.
- Separate AI generation branches for Telegram, Twitter/X, Facebook, and Instagram.
- Publishing through configured channel integrations.
- Google Sheets logging for workflow runs.

The actual schedule, prompts, accounts, credentials, and publishing settings live in the n8n workflow/environment. The presence of a node does not prove that its provider credentials or account permissions are configured.

## Import and setup

1. Start a compatible n8n instance.
2. Import `my_workflow.json`.
3. Configure NewsAPI, Gemini, Telegram, social-network, and Google Sheets credentials in n8n's credential manager.
4. Replace the workflow's placeholder values for the NewsAPI key and destination identifiers using private configuration.
5. Test manually with sandbox destinations.
6. Enable the schedule only after reviewing all content generation and publishing paths.

```bash
n8n import:workflow --input=my_workflow.json
n8n start
```

## Safety and brand controls

- The committed workflow export has placeholder values in place of the previously embedded provider key and destination IDs. Revoke/rotate any old key if it was active; historical Git commits may still contain it.
- Keep all new API keys and OAuth tokens in n8n credentials or a secret manager, not in workflow JSON or source control.
- Add human approval before publishing breaking news, sensitive topics, political content, or financial claims.
- Retain source links and publication dates; do not present generated copy as independently verified reporting.
- Respect platform automation rules, rate limits, copyright, attribution, and data-protection requirements.
- Use retry limits, duplicate detection, a dead-letter/error path, and a documented pause/rollback procedure.

## Project status

This is an automation workflow definition. It does not include a hosted n8n server, provider credentials, or proof that every publishing integration is authorized or operational.

## License

No license file is currently present.
