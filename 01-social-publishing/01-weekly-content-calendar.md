# Playbook 01: Weekly Content Calendar Generator

## Goal

Audit the last 30 days of engagement across every connected social account, identify top-performing formats and peak audience windows, and stage a balanced 7-day multi-platform content calendar as reviewable drafts.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `posts_list` | Read (immediate) | `posts:read` |
| `call_tool` -> `getBestTimeToPost` | Read (immediate) | `posts:read` |
| `call_tool` -> `getContentFormatBreakdown` | Read (immediate) | `posts:read` |
| `posts_create` | Write (panel `review_url`) | `posts:write` |
| `confirm_action` | Execute approved draft | `posts:write` |

---

## Exact Copy-Paste Prompt

```text
Use the Zumpo MCP server to build next week's content calendar for our brand:

1. Call `accounts_list` to see all active social accounts and their platforms.
2. Call `posts_list` for the last 30 days, then use `search_tools` + `call_tool` to fetch `getBestTimeToPost` and `getContentFormatBreakdown`.
3. Propose a 7-day schedule (Monday through Sunday) with:
   - 2 educational posts, 2 product/customer proof posts, 2 short-form discussion hooks, and 1 weekend recap.
   - Native copy tailored to each platform's length and formatting norms (never identical copy-paste across LinkedIn, X, and Instagram).
   - Scheduled timestamps aligned with our highest-engagement hours from `getBestTimeToPost`.
4. Present the proposed calendar in a Markdown table first.
5. Only after I say "stage it", call `posts_create` for each scheduled post and return each `review_url` so I can approve them in Zumpo before anything is scheduled.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All analytics and account discovery calls (`accounts_list`, `posts_list`, `getBestTimeToPost`, `getContentFormatBreakdown`) execute immediately with zero side effects.
2. When you approve staging, each `posts_create` call hits `/v1/posts`, which triggers Zumpo's mandatory panel review gate:
   - The MCP server returns `{ status: "draft", confirmation_id: "mcpc_...", expires_at: "...", review_url: "https://.../oauth/review?id=mcpc_..." }`.
   - Nothing is created or scheduled yet.
3. Open each `review_url` within the 10-minute TTL, inspect the exact platform targets, copy, and `scheduledFor` timestamps, and click **Approve**.
4. Tell your agent `"Approved -- confirm all drafts"` so it executes `confirm_action({ confirmation_id })` once per draft.

---

## Pro Tips

- **Protect your posting cadence:** Pair this playbook with `call_tool` -> `previewQueue` if you already maintain recurring queue slots.
- **Avoid X API surprises:** Live X publishing is billed separately on Zumpo; ask the agent to confirm X targets explicitly before staging high-frequency X threads.
- **Reuse your winning pillars:** Tell the agent to exclude topics from `posts_list` that appeared in the last 14 days so the calendar never feels repetitive.
