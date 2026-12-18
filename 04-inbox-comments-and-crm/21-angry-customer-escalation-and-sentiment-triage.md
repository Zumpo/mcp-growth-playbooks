# Playbook 21: Angry Customer Escalation & Sentiment Triage

## Goal

Scan DMs, public post comments, and reviews for high-risk negative sentiment (churn threats, billing disputes, outage complaints, or public PR risk), separate legitimate complaints from spam/trolls, hide abusive spam safely if needed, and escalate real customer issues with ready-to-send de-escalation drafts.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listInboxConversations` | Read (immediate) | `inbox:read` |
| `call_tool` -> `getInboxConversationMessages` | Read (immediate) | `inbox:read` |
| `call_tool` -> `listInboxComments` / `getInboxPostComments` | Read (immediate) | `inbox:read` |
| `call_tool` -> `listInboxReviews` (`maxRating: 3`) | Read (immediate) | `inbox:read` |
| `call_tool` -> `hideInboxComment` (spam/abuse only) | Write (panel `review_url`) | `inbox:write` |
| `call_tool` -> `sendInboxMessage` / `replyToInboxPost` | Write (`confirm_action` / `review_url`) | `inbox:write` |
| `confirm_action` | Execute approved draft | `inbox:write` |

---

## Exact Copy-Paste Prompt

```text
Run an Escalation & Negative Sentiment Sweep across all our social channels via Zumpo MCP:

1. Pull recent activity from:
   - `listInboxConversations` + `getInboxConversationMessages` (last 20 active threads)
   - `listInboxComments` + `getInboxPostComments` (last 48 hours)
   - `listInboxReviews` (`maxRating: 3`, `hasReply: false`)
2. Classify every negative item into:
   - **Severity 1 - Churn / Billing / Outage Escalation:** Real customer experiencing pain. Summarize root issue, pull their contact handle, and draft a calm, ownership-first response + an internal escalation summary for engineering/support.
   - **Severity 2 - Public Product Objection:** Honest skepticism on a public post. Draft a transparent, data-backed public reply.
   - **Severity 3 - Obvious Spam / Phishing / Abusive Troll:** Recommend `hideInboxComment` (never hide legitimate customer criticism!).
3. Present the Severity 1-3 escalation board first. Do NOT reply to or hide anything until I explicitly approve each action.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All cross-channel reads (DMs, comments, low-star reviews) execute immediately.
2. Public comment actions (`replyToInboxPost`, `hideInboxComment`) hit `/v1/inbox/comments*` and require **Zumpo panel approval (`review_url`)** so no public moderation mistake can happen autonomously.
3. Direct DM de-escalations (`sendInboxMessage`) return a server-side draft preview + `confirmation_id` and run only after your explicit confirmation via `confirm_action`.

---

## Pro Tips

- **Never hide legitimate criticism:** Hiding real customer complaints backfires publicly (the Streisand effect). Reserve `hideInboxComment` strictly for crypto scams, phishing links, and hate speech.
- **Move complex billing disputes to DM:** Reply publicly once ("Sorry for the frustration -- checking your account right now and sending you a DM so we fix this today") and resolve sensitive account details privately.
- **Close the CRM loop:** Log Severity 1 escalations against the customer's CRM record using `call_tool` -> `createCrmActivity` so account managers never walk into a renewal call blind.
