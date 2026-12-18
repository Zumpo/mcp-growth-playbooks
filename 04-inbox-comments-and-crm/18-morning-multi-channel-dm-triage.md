# Playbook 18: Morning Multi-Channel DM Triage

## Goal

Clear an overnight backlog of Instagram, WhatsApp, Telegram, Messenger, X, and LinkedIn DMs in 5 minutes -- prioritizing revenue-bearing leads and SLA-breaching support threads, drafting tone-matched replies, and sending only after your approval.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `getInboxUnreadCount` | Read (immediate) | `inbox:read` |
| `call_tool` -> `listInboxConversations` | Read (immediate) | `inbox:read` |
| `call_tool` -> `getInboxConversationMessages` | Read (immediate) | `inbox:read` |
| `call_tool` -> `suggestInboxReply` | Write (`confirm_action`) | `inbox:write` |
| `call_tool` -> `sendInboxMessage` | Write (`confirm_action`) | `inbox:write` |
| `call_tool` -> `markConversationRead` | Write (`confirm_action`) | `inbox:write` |
| `confirm_action` | Execute approved draft | `inbox:write` |

---

## Exact Copy-Paste Prompt

```text
Run our Morning Multi-Channel DM Triage via Zumpo MCP:

1. Call `getInboxUnreadCount` and `listInboxConversations` (`limit: 30`, `sortOrder: "desc"`).
2. For every conversation with unread messages or waiting > 30 minutes, call `getInboxConversationMessages` (last 10 messages) to read full context.
3. Rank all threads into 3 priority tiers in a Markdown table (`Priority`, `Channel`, `Contact`, `Wait Time`, `Intent`, `Proposed Reply`):
   - **P0 - Hot Buyer / Ad Lead:** Pricing, demo, enterprise quote, or Click-to-WhatsApp (`ctwa_clid`) inquiry.
   - **P1 - Active Customer Support:** Billing, integration bug, or urgent account question.
   - **P2 - General / Low-Urgency:** Partnership pitches, thank-yous, or casual comments.
4. Draft a crisp, human reply for every P0 and P1 thread right in the table (zero corporate fluff).
5. STOP and let me review or edit each reply. For every reply I approve, call `call_tool` -> `sendInboxMessage` to generate a draft preview (`confirmation_id`), then execute `confirm_action` only after my final confirmation.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Reading unread counts, conversation lists, and thread histories (`getInboxUnreadCount`, `listInboxConversations`, `getInboxConversationMessages`) executes immediately with zero external messages sent.
2. Each `sendInboxMessage` call produces a server-side draft preview (`{ status: "draft", preview: { method, path, body }, confirmation_id, expires_at }`) showing the exact `conversationId`, `accountId`, and outbound text.
3. No DM is ever sent to a customer until you explicitly approve and the agent runs `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Protect WhatsApp 24h windows:** Ask the agent to highlight any WhatsApp thread whose `windowExpiresAt` is under 4 hours away so you reply before template messaging restrictions kick in.
- **Need a visual team UI?** Run [`Zumpo/unified-inbox-starter`](https://github.com/Zumpo/unified-inbox-starter) alongside this MCP playbook for keyboard-driven triage (`J`/`K`, AI reply suggestions, and 1-click CRM sync).
- **Track SLA improvement:** Compare weekly response speeds with `call_tool` -> `getInboxResponseTime`.
