# Zumpo MCP Growth Playbooks

**26 battle-tested, copy-paste AI agent growth playbooks** for **Claude Code, Cursor, Claude Desktop, Windsurf, and ChatGPT** -- powered by the hosted [Zumpo MCP Server](https://api.zumpo.io/mcp).

Every playbook specifies the exact **verified MCP tools**, **required permissions**, **copy-paste prompt**, and **server-side Draft-and-Confirm (`review_url`) safety flow** so your AI agents can operate across **Social Publishing, Paid Ads & ROAS, Conversions API (CAPI), Unified Inbox & CRM, and Multi-Agent Agency Workflows** without ever publishing a post, pausing an ad set, or messaging a customer behind your back.

---

## 1-Line Setup (Claude Code)

Connect the hosted Zumpo MCP server in one command:

```bash
claude mcp add --transport http zumpo https://api.zumpo.io/mcp
```

Using **Cursor, Claude Desktop, Windsurf, VS Code, or ChatGPT**? Generate your ready-to-paste client config in 10 seconds with the **[Zumpo MCP Config Generator](https://zumpo.io/tools/mcp-config-generator)**.

Want reusable installable skills for your coding agents too? Pair this repository with **[`Zumpo/agent-skills`](https://github.com/Zumpo/agent-skills)** and our open-source Next.js 15 shared inbox **[`Zumpo/unified-inbox-starter`](https://github.com/Zumpo/unified-inbox-starter)**.

---

## How Zumpo's Draft-and-Confirm Safety Gate Works

Unlike raw API wrappers where a hallucinating agent can accidentally blast a live tweet or nuke an ad campaign, Zumpo enforces **two layers of server-side safety** on every MCP call:

1. **Reads run immediately:** `GET` operations (plus explicitly whitelisted read-only analytics queries like `queryGoogleAds`, `runGoogleAnalyticsReport`, and `queryGoogleSearchConsoleSearchAnalytics`) execute instantly.
2. **All writes draft first (10-minute single-use TTL):** Every mutation returns `{ status: "draft", preview: { method, path, body }, confirmation_id: "mcpc_...", expires_at, review_url? }`. Nothing executes until `confirm_action({ confirmation_id })` is called.
3. **Mandatory Panel `review_url` for Publishing & Automations:** Writes hitting `/v1/posts*`, `/v1/inbox/comments*`, `/v1/inbox/posts*`, `/v1/rss-feeds*`, `/v1/automations*`, `/v1/comment-automations*`, `/v1/workflows*`, or YouTube operations return a `review_url` in Zumpo. Only the human who connected the MCP client can approve the exact payload in the Zumpo panel before `confirm_action` unlocks.

---

## Complete Catalog of 26 Playbooks

### 01. Social Publishing (`01-social-publishing/`)

| # | Playbook | Primary Outcome | Safety Gate |
| --- | --- | --- | --- |
| 01 | [Weekly Content Calendar](./01-social-publishing/01-weekly-content-calendar.md) | Audit 30d engagement + stage a 7-day multi-platform schedule | Panel `review_url` |
| 02 | [Blog-to-Multi-Platform Thread Repurposer](./01-social-publishing/02-blog-to-multi-platform-thread-repurposer.md) | Turn 1 article into native LinkedIn, X, Threads, Bluesky & IG posts | Panel `review_url` |
| 03 | [X 13.3x Link-Tax Safe Publisher](./01-social-publishing/03-x-link-tax-safe-publisher.md) | Zero-URL root post + tracked reply link to avoid X reach suppression | Panel `review_url` |
| 04 | [GitHub Release Announcer](./01-social-publishing/04-github-release-announcer.md) | Convert git tags / `CHANGELOG.md` into multi-channel release posts | Panel `review_url` |
| 05 | [Competitor Launch Counter-Thread](./01-social-publishing/05-competitor-launch-counter-thread.md) | Rapid fact-based counter-positioning thread across X & LinkedIn | Panel `review_url` |
| 06 | [Failed Post Triage & Retry](./01-social-publishing/06-failed-post-triage-and-retry.md) | Diagnose failed targets, check OAuth health, and retry without duplicates | Panel `review_url` |

### 02. Paid Ads & ROAS (`02-paid-ads-and-roas/`)

| # | Playbook | Primary Outcome | Safety Gate |
| --- | --- | --- | --- |
| 07 | [Daily Meta & Google ROAS Watchdog](./02-paid-ads-and-roas/07-daily-meta-and-google-roas-watchdog.md) | Morning bleeder/winner sweep across Meta & Google Ads | Read-only |
| 08 | [Blended CAC Anomaly Auditor](./02-paid-ads-and-roas/08-blended-cac-anomaly-auditor.md) | Reconcile ad spend vs verified server-side CAPI revenue & MER | Read-only |
| 09 | [TikTok Ads Creative Fatigue Detector](./02-paid-ads-and-roas/09-tiktok-ads-creative-fatigue-detector.md) | Catch 3-day CTR decay early + generate fresh 3-second video hooks | Draft + `confirm_action` |
| 10 | [Budget Reallocation Proposal](./02-paid-ads-and-roas/10-budget-reallocation-proposal.md) | Budget-neutral shifts respecting Meta's <=20% learning-phase cap | Draft + `confirm_action` |
| 11 | [Pause Underperforming Ad Sets with Approval](./02-paid-ads-and-roas/11-pause-underperforming-ad-sets-with-approval.md) | Enforce hard CPA stop-loss rules via single-use draft previews | Draft + `confirm_action` |
| 12 | [Weekly Executive Paid Media Digest](./02-paid-ads-and-roas/12-weekly-executive-paid-media-digest.md) | 2-minute Monday leadership scorecard with ROAS, EMQ & winners | Read-only |

### 03. Conversions API & Tracking (`03-conversions-api-and-tracking/`)

| # | Playbook | Primary Outcome | Safety Gate |
| --- | --- | --- | --- |
| 13 | [Live Site CAPI & Ad-Blocker Audit](./03-conversions-api-and-tracking/13-live-site-capi-and-ad-blocker-audit.md) | Verify first-party tag, proxy CNAME, EMQ & signal loss fixes | Read-only / `confirm_action` |
| 14 | [Browser/Server `event_id` Deduplication Check](./03-conversions-api-and-tracking/14-browser-server-event-id-deduplication-check.md) | Audit pixel vs CAPI `event_id` matching to stop double-counting | Read-only |
| 15 | [Offline CRM Deal -> Meta/Google CAPI Sync](./03-conversions-api-and-tracking/15-offline-crm-deal-to-meta-google-capi-sync.md) | Send Closed-Won HubSpot/Pipedrive/Salesforce deals back to CAPI | Draft + `confirm_action` |
| 16 | [Click-to-WhatsApp Attribution Audit](./03-conversions-api-and-tracking/16-click-to-whatsapp-attribution-audit.md) | Measure `ctwa_clid` leakage and send verified WhatsApp conversions | Draft + `confirm_action` |
| 17 | [UTM & Landing Page Conversion Attribution Report](./03-conversions-api-and-tracking/17-utm-and-landing-page-conversion-attribution-report.md) | Multi-touch conversion paths, LTV cohorts & leaky landing pages | Read-only |

### 04. Inbox, Comments & CRM (`04-inbox-comments-and-crm/`)

| # | Playbook | Primary Outcome | Safety Gate |
| --- | --- | --- | --- |
| 18 | [Morning Multi-Channel DM Triage](./04-inbox-comments-and-crm/18-morning-multi-channel-dm-triage.md) | Prioritize P0 buyers & P1 support threads across all DM channels | Draft + `confirm_action` |
| 19 | [Instagram Comment-to-DM Lead Qualifier](./04-inbox-comments-and-crm/19-instagram-comment-to-dm-lead-qualifier.md) | Turn keyword Reel comments into qualified DMs & automation rules | Panel `review_url` |
| 20 | [Google Business Review Response Drafter](./04-inbox-comments-and-crm/20-google-business-review-response-drafter.md) | Draft tailored public replies to unanswered 1-5 star GBP reviews | Draft + `confirm_action` |
| 21 | [Angry Customer Escalation & Sentiment Triage](./04-inbox-comments-and-crm/21-angry-customer-escalation-and-sentiment-triage.md) | Separate real churn escalations from spam across DMs, comments & reviews | Panel `review_url` / `confirm_action` |
| 22 | [Inbound DM -> HubSpot/Pipedrive Deal Creator](./04-inbox-comments-and-crm/22-inbound-dm-to-hubspot-pipedrive-deal-creator.md) | Deduplicate and sync qualified social leads + `ctwa_clid` to CRM | Draft + `confirm_action` |

### 05. Multi-Agent Workflows (`05-multi-agent-workflows/`)

| # | Playbook | Primary Outcome | Safety Gate |
| --- | --- | --- | --- |
| 23 | [Autonomous Weekly Growth Loop](./05-multi-agent-workflows/23-autonomous-weekly-growth-loop.md) | Parallel 4-specialist audit (Organic + Ads + CAPI + Inbox) -> 3 actions | Mixed (`review_url` / `confirm_action`) |
| 24 | [Agency Multi-Client Profile Switcher Audit](./05-multi-agent-workflows/24-agency-multi-client-profile-switcher-audit.md) | Audit 10-50+ isolated client Profiles for tokens, failed posts & SLAs | Read-only |
| 25 | [Read-Only Analytics Executive Assistant](./05-multi-agent-workflows/25-read-only-analytics-executive-assistant.md) | Safe founder/CFO conversational analyst backed by a `read_only` API key | Read-only (enforced server-side) |
| 26 | [Launch Day War-Room Orchestrator](./05-multi-agent-workflows/26-launch-day-war-room-orchestrator.md) | 3-phase launch orchestration from T-24h pre-flight to T+4h boost | Panel `review_url` + `confirm_action` |

---

## Pricing & Account Limits

- **First 2 connected accounts are free permanently** on [Zumpo](https://zumpo.io) -- enough to run these playbooks on your core brand channels at $0/mo.
- **Live X (Twitter) publishing is billed separately** based on X API volume.
- Paid plans add unlimited agency client profiles, additional connected accounts, and higher API throughput.

---

## Contributing

Have a high-converting growth workflow that saved your team hours? Open a pull request adding a new Markdown playbook following the 5-section template (`Goal`, `Required MCP Tools & Permissions`, `Exact Copy-Paste Prompt`, `Expected Draft-and-Confirm Safety Flow`, `Pro Tips`).

## License

MIT -- see [LICENSE](./LICENSE).
