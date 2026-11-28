# Autonomous Multi-Platform Content Broadcaster

An n8n workflow for collecting news, filtering items by relevance, generating platform-specific text with an AI model, distributing content to configured channels, and keeping a Google Sheets activity log.

## Workflow stages

- Scheduled news ingestion from a configured news provider.
- Priority routing for selected news categories.
- Filtering based on article/source metadata.
- Separate AI generation branches for Telegram, Twitter/X, Facebook, and Instagram copy.
- Publishing through the configured channel integrations.
- Logging of published items to Google Sheets.

The actual channels, destination accounts, credentials, prompts, and schedule are defined by the workflow export and the n8n environment. Confirm those settings in your own instance rather than relying on this descriptive overview as a guarantee of active integrations.

## Import and setup

1. Create or access an n8n instance compatible with the workflow's node versions.
2. Import `my_workflow.json`.
3. Configure the NewsAPI, Gemini, Telegram, social-network, and Google Sheets credentials in n8n's credential manager.
4. Select destination accounts and confirm all account/page permissions.
5. Run a manual test with private or sandbox destinations.
6. Enable the schedule only after reviewing all generated content and publishing paths.

```bash
n8n import:workflow --input=my_workflow.json
n8n start
```

## Safety and brand controls

- Add human approval before external publication, especially for breaking news, sensitive topics, political content, and financial claims.
- Retain source links and publication dates; do not present generated copy as independently verified reporting.
- Respect platform automation rules, rate limits, copyright, attribution, and data-protection requirements.
- Use duplicate detection, retry limits, a dead-letter/error path, and a documented pause/rollback procedure.
- Keep API keys and OAuth tokens in n8n credentials. Do not store them in exported workflow JSON or source control.

## Project status

This is an automation workflow definition. It does not include a hosted n8n server, platform credentials, or proof that every publishing integration is currently authorized or operational. Review and test the workflow before enabling autonomous publishing.

## License

No license file is currently present.