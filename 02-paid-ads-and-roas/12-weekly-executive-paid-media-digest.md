# Playbook 12: Weekly Executive Paid Media Digest

## Goal

Generate a board-ready Monday morning Paid Media Executive Brief combining spend, ROAS, CAC, top-3 winning creatives, bottom-3 spend drags, and CAPI signal quality across Meta, Google, and TikTok -- in under 90 seconds.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listAdAccounts` | Read (immediate) | `ads:read` |
| `call_tool` -> `getAdvertisingInsights` | Read (immediate) | `ads:read` |
| `call_tool` -> `listAdsByPerformance` | Read (immediate) | `ads:read` |
| `call_tool` -> `getConversionsQuality` | Read (immediate) | `ads:read` |
| `call_tool` -> `getEventsOverview` | Read (immediate) | `events:read` |

---

## Exact Copy-Paste Prompt

```text
Compile our Weekly Executive Paid Media Digest (Last 7 Days vs Previous 7 Days) using Zumpo MCP:

1. Call `listAdAccounts` and `getAdvertisingInsights` across all connected ad platforms.
2. Call `listAdsByPerformance` to identify the Top 3 winning creatives (by ROAS / volume) and Bottom 3 spend drags.
3. Call `getConversionsQuality` and `getEventsOverview` to report Event Match Quality (EMQ) and server-side conversion health.
4. Format the output as a crisp executive memo (readable in 2 minutes):
   - **TL;DR (3 bullets max):** Biggest win, biggest risk, #1 priority for this week.
   - **Channel Scorecard Table:** `Channel | Spend (WoW%) | Verified Conv | CPA (WoW%) | ROAS (WoW%) | EMQ`.
   - **Creative Leaderboard:** Top 3 winners (why they worked) + Bottom 3 drags (recommended action).
   - **Tracking & Signal Health:** Any CAPI deduplication or pixel warnings.
   - **Decisions Needed From Leadership:** Up to 3 concrete yes/no items.
```

---

## Expected Draft-and-Confirm Safety Flow

1. This playbook is **100% read-only** (`ads:read` + `events:read`). Every tool executes immediately without altering campaigns, budgets, or tracking pipelines.
2. Safe to pair with a **read-only Zumpo API key** for automated weekly executive reporting.

---

## Pro Tips

- **Standardize week boundaries:** Specify `"Monday 00:00 through Sunday 23:59 UTC"` in the prompt so week-over-week comparisons never drift by a day.
- **Pair with Organic Reach:** Add `call_tool` -> `getAnalyticsDashboard` if your executives want organic social impressions and paid media side-by-side in one Monday memo.
- **Deliver to Slack cleanly:** If you want to post the digest to an internal `#growth-weekly` Slack channel, stage it with `posts_create` and approve via `review_url`.
