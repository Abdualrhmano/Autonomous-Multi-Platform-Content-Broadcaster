Autonomous Multi-Platform Content Broadcaster

Overview
Autonomous Multi-Platform Content Broadcaster is an n8n-based automation that ingests news, filters for relevance, generates platform-optimized content using Google Gemini (Gemini / PaLM) models, and publishes to Telegram, Twitter, Facebook, Instagram, while logging every item to Google Sheets. The workflow is fully scheduled and designed for reliable, repeatable content distribution across multiple social channels.

> From the workflow: “The workflow schedules news fetch every 12 hours.” and “It branches to AI agents that generate platform-specific posts and posts to Telegram, Twitter, Facebook, Instagram, and appends rows to Google Sheets.” 

---

Key Features
- Scheduled ingestion of top headlines from NewsAPI (every 12 hours).  
- Priority routing by category (technology, business, sports).  
- Relevance filtering (image presence, known source).  
- Multi-format AI generation: long Telegram posts, short tweets (<280 chars), Facebook posts, Instagram captions with hashtags.  
- Multi-channel publishing: Telegram bot, Twitter API, Facebook Graph API, Instagram Graph API.  
- Audit trail: append each published item to Google Sheets (title, category, generated text, timestamp, source).  
- Extensible: add more channels, enrichers, or moderation steps.

---

Architecture (visual)
`mermaid
flowchart LR
  A[Schedule Trigger<br/>every 12 hours] --> B[HTTP Request<br/>NewsAPI]
  B --> C[Priority Filter<br/>(technology/business/sports)]
  C --> D[Filter Important News<br/>(image + known source)]
  D --> E1[Gemini: Telegram Post]
  D --> E2[Gemini: Twitter Post]
  D --> E3[Gemini: Facebook Post]
  D --> E4[Gemini: Instagram Caption]
  E1 --> F1[Send Telegram Message]
  E2 --> F2[Post Tweet (Twitter API)]
  E3 --> F3[Post to Facebook Page]
  E4 --> F4[Post to Instagram]
  E1 --> G[Append Row in Google Sheet]
  E2 --> G
  E3 --> G
  E4 --> G
`

---

Quick Start — Deployment & Configuration
1. Import workflow into your n8n instance (use the provided my_workflow.json).  
2. Set credentials in n8n:
   - NewsAPI key (used by HTTP Request node).  
   - Google Gemini / PaLM API credentials (used by OpenAI/Gemini nodes).  
   - Telegram Bot token and target chatId.  
   - Twitter OAuth2 credentials (v2 API).  
   - Facebook / Instagram Graph API credentials and page/user IDs.  
   - Google Sheets OAuth2 and target sheetId.  
3. Adjust schedule if needed (default: every 12 hours).  
4. Test with a single run: enable workflow, trigger manually, inspect node outputs and Google Sheet row.

Example import command (n8n CLI):
`bash
n8n import:workflow --input=my_workflow.json
`

---

Nodes Summary
| Node | Purpose | Key config |
|---|---:|---|
| Schedule Trigger | Periodic start | every 12 hours |
| HTTP Request - NewsAPI | Fetch headlines | top-headlines, categories, language |
| Priority Filter (Switch) | Route by category | technology/business/sports |
| Filter Important News (If) | Drop low-quality items | urlToImage not empty; source != Unknown |
| Gemini AI nodes | Generate platform text | model: gemini-2.5-flash |
| Telegram / HTTP Request nodes | Publish | chatId; API endpoints |
| Google Sheets | Audit log | append row to Sheet1!A:E |

---

Content Generation Rules & Safety
- Platform-specific prompts are used to ensure tone and length (long-form for Telegram, concise for Twitter).  
- Filtering reduces low-value or duplicate posts (image presence + known source).  
- Moderation: add a human-review node or a toxicity filter before publishing if required for brand safety.  
- Rate limits & quotas: ensure API quotas for NewsAPI, Gemini, Twitter, Facebook, and Google Sheets are provisioned.

---

Operational Considerations
- Secrets management: store API keys in n8n credentials; rotate regularly.  
- Error handling: enable node retry policies and add a dead-letter path for failed items.  
- Monitoring: use n8n execution logs and a simple health-check workflow to alert on failures.  
- Scaling: if volume grows, split ingestion and generation into separate workflows or use batching to respect API limits.  
- Localization: current workflow fetches English headlines; adapt query parameters for other languages.

---

Testing & Validation
- Unit test approach: run the HTTP Request node with a saved sample response and validate downstream nodes produce expected outputs.  
- Staging: publish to a private/test Telegram chat and a test Google Sheet before enabling production channels.  
- Audit: keep a status column in the sheet for publish success/failure and a publishedAt timestamp.

---

Extensibility Ideas
- Add sentiment analysis and engagement prediction to prioritize posts.  
- Integrate image generation (for Instagram) and upload media via Graph API.  
- Add A/B variants for tweets and measure engagement to auto-optimize prompts.  
- Add translation step to support multilingual audiences.

---

Contributing
- Fork the repo, create a feature branch, and open a PR with a clear description.  
- Keep changes modular: new channels or enrichers should be separate nodes/workflows.  
- Add tests or a sample dataset for new features.

---

Example Google Sheets Row Schema
| Column A | Column B | Column C | Column D | Column E |
|---|---|---|---|---|
| Title | Category | Generated Text | PublishedAt | Source |

---

License
MIT License — free to use, modify, and distribute.

---
