# Playbook 26: Launch Day War-Room Orchestrator

## Goal

Orchestrate a full product launch day from T-24h pre-flight checks to T+24h performance wrap-up across **Multi-Channel Publishing + Comment-to-DM Capture + Live Inbox Triage + Launch Ad Boost + Real-Time CAPI Tracking** -- keeping every high-stakes publish and spend action behind human approval gates.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` & `call_tool` -> `getAllAccountsHealth` | Read (immediate) | `accounts:read` |
| `call_tool` -> `checkTrackingSiteTag` & `checkTrackingSiteProxy` | Read (immediate) | `events:read` |
| `posts_create` & `posts_list_failed` & `posts_retry` | Write (`review_url`) / Read | `posts:read`, `posts:write` |
| `call_tool` -> `createCommentAutomation` | Write (`review_url`) | `workflows:write` |
| `call_tool` -> `listInboxConversations` & `listInboxComments` | Read (immediate) | `inbox:read` |
| `call_tool` -> `sendInboxMessage` & `replyToInboxPost` | Write (`confirm_action` / `review_url`) | `inbox:write` |
| `call_tool` -> `boostPost` (optional launch amplification) | Write (`confirm_action`) | `ads:write` |
| `confirm_action` | Execute approved drafts | Matching write scope |

---

## Exact Copy-Paste Prompt

```text
Act as our Launch Day War-Room Orchestrator using Zumpo MCP for [PRODUCT / FEATURE NAME] launching at [EXACT TIMESTAMP + TIMEZONE].

Run this workflow in 3 strict phases -- STOP after each phase and wait for my "Proceed to Phase N":

### Phase 1: T-24h Pre-Flight Readiness (Read-Only)
1. Call `accounts_list` and `getAllAccountsHealth` to verify every launch channel token (X, LinkedIn, Instagram, YouTube, Bluesky, Discord/Slack) is green.
2. Call `listTrackingSites`, `checkTrackingSiteTag`, and `checkTrackingSiteProxy` so our launch landing page captures 100% of signups/purchases via first-party CAPI.
3. Call `posts_list` to check for any conflicting scheduled posts on launch day.
4. Report a Green / Yellow / Red Launch Readiness Checklist.

### Phase 2: Stage Launch Assets (Drafts + Review URLs Only)
1. Stage tailored launch posts via `posts_create` across all approved accounts (respecting X's link-tax rule: no URL in tweet 1, URL in reply 2).
2. Stage an Instagram `createCommentAutomation` rule for keyword `LAUNCH` to DM the launch link to commenters automatically.
3. Return every `review_url` grouped by channel so I can review and approve them in Zumpo before launch hour.

### Phase 3: Live Launch Hour + T+4h War-Room Loop
1. Check `posts_list_failed` immediately at T+10m and stage `posts_retry` if any target had a transient error.
2. Sweep `listInboxComments` and `listInboxConversations` every hour to draft instant founder replies to high-intent questions.
3. At T+4h, pull `getPostMetrics` and `getEventsOverview` to identify our highest-converting organic post and (only if I approve) stage a `boostPost` amplification draft with a capped daily budget.
```

---

## Expected Draft-and-Confirm Safety Flow

1. **Phase 1** runs 100% read-only so you verify account tokens and CAPI tracking tags with zero risk.
2. **Phase 2** generates Zumpo panel **`review_url`** links for every `posts_create` and `createCommentAutomation` call -- giving the launch lead a clean visual checklist in Zumpo to approve before `confirm_action` schedules anything.
3. **Phase 3** gates any live `posts_retry`, public `replyToInboxPost`, DM `sendInboxMessage`, or paid `boostPost` behind Zumpo's server-side draft-and-confirm flow (10-minute single-use `confirmation_id`), ensuring high-velocity launch day automation never publishes an unapproved reply or overspends on a boost.

---

## Pro Tips

- **Pre-approve 30 minutes early:** Remember each `confirmation_id` has a **10-minute TTL**. Open `review_url`, click **Approve**, and let the agent run `confirm_action` immediately to schedule posts for your exact launch timestamp (`scheduledFor`) rather than waiting until the last minute.
- **Pair with `Zumpo/unified-inbox-starter`:** Keep the 3-pane unified inbox open on a second monitor during launch hour so your team can triage incoming DMs with `J`/`K`, AI reply drafts, and 1-click HubSpot sync while Claude monitors posts and CAPI metrics.
- **Post-launch retrospective:** At T+24h, run Playbook 17 (`UTM & Landing Page Conversion Attribution Report`) to see which launch channel drove actual signups and revenue, not just likes.
