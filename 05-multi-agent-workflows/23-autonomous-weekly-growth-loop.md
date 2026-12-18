# Playbook 23: Autonomous Weekly Growth Loop

## Goal

Run a coordinated Monday-morning full-stack growth review across **Organic Social + Paid Media + Server-Side CAPI + Unified Inbox** in a single multi-agent pass -- surfacing one unified action plan and staging every proposed post, ad edit, and reply safely behind human approvals.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` & `posts_list_failed` | Read (immediate) | `accounts:read`, `posts:read` |
| `call_tool` -> `getAnalyticsDashboard` | Read (immediate) | `posts:read` |
| `call_tool` -> `getAdvertisingInsights` & `listAdsAlerts` | Read (immediate) | `ads:read` |
| `call_tool` -> `getEventsOverview` & `getEventsAccuracy` | Read (immediate) | `events:read` |
| `call_tool` -> `getInboxUnreadCount` & `getInboxResponseTime` | Read (immediate) | `inbox:read` |
| `posts_create` / `posts_retry` / `updateAdSetStatus` | Write (`review_url` / `confirm_action`) | `posts:write`, `ads:write` |
| `confirm_action` | Execute approved drafts | Matching write scope |

---

## Exact Copy-Paste Prompt

```text
Run our Weekly Full-Stack Growth Loop via Zumpo MCP. If your client supports subagents (e.g., Claude Code), parallelize steps 1-4 across 4 read-only specialists, then synthesize step 5:

1. **Organic Specialist:** Call `accounts_list`, `posts_list_failed`, and `getAnalyticsDashboard` (last 7d vs prior 7d). Report top 3 posts, engagement delta, and any failed posts.
2. **Paid Media Specialist:** Call `listAdAccounts`, `getAdvertisingInsights`, and `listAdsAlerts`. Report total spend, blended ROAS, biggest winner, and biggest bleeder.
3. **Tracking / CAPI Specialist:** Call `getEventsOverview` and `getEventsAccuracy`. Report verified conversion count, Event Match Quality, and any deduplication alerts.
4. **Inbox & Pipeline Specialist:** Call `getInboxUnreadCount`, `getInboxResponseTime`, and `listInboxConversations` (top 10 open). Flag hot leads waiting > 1h.
5. **Growth Lead Synthesis:**
   - Produce ONE 1-page Weekly Growth Operating Brief with a unified scorecard.
   - Recommend exactly **3 high-leverage actions** for this week (e.g., retry failed post, pause 1 bleeding ad set, reply to 2 hot leads, and stage 3 posts modeled on last week's winner).
   - Wait for my sign-off before staging any writes via `posts_create`, `posts_retry`, or `updateAdSetStatus`.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All 4 specialist tracks execute **100% read-only** in parallel with zero side effects.
2. Once you pick which of the 3 proposed actions to execute:
   - Publishing actions (`posts_create`, `posts_retry`) generate **panel `review_url`** links in Zumpo.
   - Paid media / inbox / CRM mutations (`updateAdSetStatus`, `sendInboxMessage`) generate **chat draft previews + `confirmation_id`**s.
3. Every single mutation remains blocked server-side until approved and finalized via `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Keep scope tight:** Capping the synthesis at **3 high-leverage actions** prevents "20-item AI laundry lists" that nobody approves.
- **Store institutional memory:** Save each Monday's brief to `growth-logs/YYYY-MM-DD.md` in your repo so next week's agent can check whether last week's actions actually moved MER and engagement.
- **Pair with Claude Code `/schedule`:** You can run the read-only discovery sweep on a Monday morning schedule, leaving the finished brief ready for your 9 AM coffee review.
