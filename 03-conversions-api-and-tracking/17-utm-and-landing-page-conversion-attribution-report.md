# Playbook 17: UTM & Landing Page Conversion Attribution Report

## Goal

Trace real multi-touch customer journeys from first click (`utm_source`, `utm_campaign`, tracked short links, and ad clicks) all the way to verified server-side conversions and LTV cohorts -- revealing which landing pages and campaigns generate high-LTV buyers instead of low-value clicks.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listTrackingSites` | Read (immediate) | `events:read` |
| `call_tool` -> `listTrackingSiteAdClicks` | Read (immediate) | `events:read` |
| `call_tool` -> `getConversionPaths` | Read (immediate) | `events:read` |
| `call_tool` -> `getLtvCohorts` | Read (immediate) | `events:read` |
| `call_tool` -> `listTrackingLinks` / `getTrackingLinkStats` | Read (immediate) | `posts:read` |
| `call_tool` -> `queryGoogleAnalytics` (optional) | Read (immediate, whitelisted read-only POST) | `accounts:read` |

---

## Exact Copy-Paste Prompt

```text
Build a 30-day UTM & Landing Page Conversion Attribution Report using Zumpo MCP:

1. Call `listTrackingSites` and `listTrackingSiteAdClicks` to inspect paid + organic click volume by `utm_source`, `utm_medium`, `utm_campaign`, and landing URL.
2. Call `getConversionPaths` and `getLtvCohorts` from Zumpo's Events Hub to measure first-touch vs last-touch paths and 30-day cohort revenue.
3. Call `listTrackingLinks` (and `getTrackingLinkStats` for top active links) to include organic social short-link clicks.
4. If GA4 is connected, call `queryGoogleAnalytics` to cross-check landing page bounce rate and conversion rate.
5. Produce a crisp decision report:
   - **Top 5 Highest-Converting Landing Pages & UTMs** (sessions/clicks, conversion rate, revenue, LTV)
   - **Top 5 Leaky Landing Pages** (high ad-click spend or traffic with < 1% conversion rate)
   - **Multi-Touch Insights:** Channels that look weak on last-click but frequently appear as first-touch assist in `getConversionPaths`
   - **UTM Hygiene Violations:** Inconsistent casing (`Meta` vs `meta`), missing `utm_campaign`, or untagged links.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Every tool in this playbook is **read-only** (`events:read`, `posts:read`, `accounts:read`). Even `queryGoogleAnalytics` is explicitly whitelisted in Zumpo's `READ_ONLY_POST_OPERATIONS` and executes immediately.
2. Safe to delegate to a read-only analyst agent or weekly scheduled digest.

---

## Pro Tips

- **Catch hidden assist channels:** YouTube, LinkedIn organic, and Instagram Reels frequently start the buyer journey while Google Brand Search takes last-click credit -- `getConversionPaths` prevents you from cutting top-of-funnel winners.
- **Standardize UTMs with tracked links:** Mint standardized tracked links with `createTrackingLink` so teammates never invent conflicting `utm_source` strings.
- **Fix leaky pages before buying more clicks:** Improving a landing page from 1.2% to 2.4% CVR cuts CAC in half with zero additional ad spend.
