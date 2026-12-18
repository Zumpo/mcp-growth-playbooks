# Playbook 08: Blended CAC Anomaly Auditor

## Goal

Stop trusting inflated platform-reported ROAS in isolation: combine total paid spend across Meta, Google, and TikTok with server-side verified Purchase events in Zumpo's Events Hub (and GA4) to compute true **Blended CAC / MER** and pinpoint which channel caused a sudden CAC spike.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listAdAccounts` | Read (immediate) | `ads:read` |
| `call_tool` -> `getAdvertisingInsights` | Read (immediate) | `ads:read` |
| `call_tool` -> `getEventsOverviewDaily` | Read (immediate) | `events:read` |
| `call_tool` -> `getEventsAccuracy` | Read (immediate) | `events:read` |
| `call_tool` -> `runGoogleAnalyticsReport` (optional) | Read (immediate, whitelisted read-only POST) | `accounts:read` |

---

## Exact Copy-Paste Prompt

```text
Audit our Blended CAC and Marketing Efficiency Ratio (MER) over the last 14 days vs the prior 14 days using Zumpo MCP:

1. Call `listAdAccounts` and `getAdvertisingInsights` across all connected ad platforms (Meta, Google, TikTok) to sum daily total ad spend and platform-reported conversions.
2. Call `getEventsOverviewDaily` and `getEventsAccuracy` from Zumpo's server-side Events Hub to pull verified `Purchase` (or `Lead`) counts and revenue.
3. If a Google Analytics 4 account is connected, call `runGoogleAnalyticsReport` for sessions and purchase revenue by `sessionSourceMedium`.
4. Calculate day-by-day and 14-day period deltas for:
   - Total Paid Spend
   - Platform-Reported Revenue vs Verified Server-Side Revenue (flag attribution double-counting %)
   - Blended MER (`Verified Revenue / Total Paid Spend`)
   - Blended CAC (`Total Paid Spend / Verified New Customers`)
5. Identify the top 2 anomalies (e.g., CPM surge, conversion rate drop on landing page, or CAPI event drop) and output a crisp root-cause table.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All calls in this audit are strictly read-only (`ads:read`, `events:read`, `accounts:read`). No ad spend, tracking config, or event pipeline is modified.
2. If the audit uncovers a tracking accuracy drop in `getEventsAccuracy`, follow up with Playbook 13 (`Live Site CAPI & Ad-Blocker Audit`) before making media buying cuts.

---

## Pro Tips

- **Separate tracking bugs from media decay:** Many teams pause winning campaigns when Blended CAC spikes, only to discover a broken checkout pixel or tag proxy. Checking `getEventsAccuracy` first prevents false pauses.
- **Spot double-counting:** When Meta + Google combined reported conversions exceed verified server-side conversions by > 30%, tighten view-through attribution windows and align budgets to Blended MER.
- **Export cleanly:** Ask the agent to emit a CSV block alongside the Markdown summary so finance can paste it straight into the weekly board sheet.
