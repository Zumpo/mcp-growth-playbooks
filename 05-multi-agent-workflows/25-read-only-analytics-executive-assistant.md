# Playbook 25: Read-Only Analytics Executive Assistant

## Goal

Give founders, CFOs, and marketing VPs a safe, conversational AI analyst inside Claude Desktop, ChatGPT, or Cursor that can answer any question about social reach, ad ROAS, Google Analytics, Search Console, CAPI revenue, and inbox response times -- backed by a **read-only Zumpo API key** so mutations are architecturally impossible.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission (`read_only = true` key!) |
| --- | --- | --- |
| `accounts_list`, `profiles_list`, `posts_list` | Read (immediate) | `accounts:read`, `profiles:read`, `posts:read` |
| `call_tool` -> `getAnalyticsDashboard`, `getAnalyticsDelta`, `getContentDecay` | Read (immediate) | `posts:read` |
| `call_tool` -> `getAdvertisingInsights`, `queryMetaAds`, `queryGoogleAds`, `queryTikTokAds` | Read (immediate) | `ads:read` |
| `call_tool` -> `runGoogleAnalyticsReport`, `queryGoogleSearchConsoleSearchAnalytics` | Read (immediate, whitelisted read-only POST) | `accounts:read` |
| `call_tool` -> `getEventsOverview`, `getConversionPaths`, `getLtvCohorts` | Read (immediate) | `events:read` |
| `call_tool` -> `getInboxVolume`, `getInboxResponseTime` | Read (immediate) | `inbox:read` |

---

## Exact Copy-Paste Prompt

```text
You are our Read-Only Growth & Revenue Analyst connected to Zumpo MCP.

Operating rules:
- You only have read access. NEVER attempt write operations or ask to publish/modify campaigns.
- Always state the exact date range, account/profile scope, and metric definition (e.g., platform-reported vs server-side verified Events Hub revenue) in every answer.
- When data is missing or a channel is disconnected, say so explicitly instead of estimating.

Start by running a quick executive baseline:
1. Call `profiles_list` and `accounts_list` to map our connected channels (social, paid ads, GA4, Search Console, CRM).
2. Pull last 30 days vs previous 30 days using `getAnalyticsDashboard`, `getAdvertisingInsights`, `getEventsOverview`, and (if connected) `queryGoogleSearchConsoleSearchAnalytics`.
3. Give me a clean 5-metric Executive Snapshot (`Total Paid Spend`, `Verified Server-Side Revenue`, `Blended MER`, `Organic Impressions`, `Search Clicks`) and ask what deep-dive question I want to explore next.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Every single operation in this playbook is classified `access: "read"` in Zumpo's MCP catalog (including `queryGoogleAds`, `runGoogleAnalyticsReport`, and `queryGoogleSearchConsoleSearchAnalytics`, which are explicitly whitelisted in `READ_ONLY_POST_OPERATIONS`).
2. When you create the API key in Zumpo with **`read_only = true`**, Zumpo's `PermissionGuard` enforces read-only access server-side across every vertical (`posts:read`, `ads:read`, `events:read`, `inbox:read`, `contacts:read`, `accounts:read`) -- no write tool can succeed even if requested.

---

## Pro Tips

- **Best onboarding playbook for executives:** Handing a founder a read-only MCP connection lets them experience instant cross-channel answers (Meta + Google + GA4 + Search Console + Social + Inbox in one chat) with zero security anxiety.
- **Ask cross-silo questions:** Try *"Which blog posts grew Google Search Console clicks this month that we have NOT yet repurposed into LinkedIn or X posts?"* -- combining `queryGoogleSearchConsoleSearchAnalytics` + `posts_list` in 15 seconds.
- **Zero control-plane exposure:** Even full API keys in Zumpo can never access `billing:manage`, `apikeys:create`, `team:manage`, or `audit:read` -- control-plane permissions are permanently locked out of API keys.
