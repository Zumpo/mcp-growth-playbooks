# Playbook 16: Click-to-WhatsApp (`ctwa_clid`) Attribution Audit

## Goal

Audit every inbound Click-to-WhatsApp (CTWA) ad conversation, verify that `ctwa_clid` click identifiers are being captured and matched to real sales outcomes, and send verified WhatsApp Business Messaging conversions back to Meta so your CTWA campaigns stop optimizing for tire-kickers.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `call_tool` -> `listInboxConversations` | Read (immediate) | `inbox:read` |
| `call_tool` -> `listWhatsAppConversions` | Read (immediate) | `whatsapp:read` |
| `call_tool` -> `getInboxSourceBreakdown` | Read (immediate) | `inbox:read` |
| `call_tool` -> `sendWhatsAppConversion` (for unattributed wins) | Write (`confirm_action`) | `whatsapp:write` |
| `confirm_action` | Execute approved draft | `whatsapp:write` |

---

## Exact Copy-Paste Prompt

```text
Audit our Click-to-WhatsApp (CTWA) ad attribution funnel over the last 14 days using Zumpo MCP:

1. Call `accounts_list` to locate our connected WhatsApp Business account(s).
2. Call `listInboxConversations` (platform: `whatsapp`), `getInboxSourceBreakdown`, and `listWhatsAppConversions` to compare:
   - Total inbound WhatsApp conversations initiated from Meta CTWA ads (`ctwa_clid` present)
   - Conversations that progressed to a qualified lead or confirmed order
   - Conversions actually transmitted via `listWhatsAppConversions`
3. Compute the **Attribution Leakage Rate**: `% of qualified/won CTWA chats missing a Meta conversion event`.
4. List any qualified/won CTWA conversations that have NOT yet fired a conversion event (`Conversation ID`, `Contact`, `ctwa_clid`, `Estimated Value`).
5. STOP and show me the table first. Only for rows I approve, stage `call_tool` -> `sendWhatsAppConversion` drafts (`confirmation_id`s) and wait for my explicit confirmation before running `confirm_action`.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All conversation, source breakdown, and historical WhatsApp conversion reads execute immediately.
2. Any call to `sendWhatsAppConversion` produces a server-side draft preview (`{ preview: { method, path, body }, confirmation_id, expires_at }`) showing the exact `ctwa_clid`, event name (`Purchase` or `LeadSubmitted`), value, and currency.
3. Nothing is sent to Meta until you confirm and the agent executes `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Track mid-funnel events if deal volume is low:** If you close fewer than 50 WhatsApp purchases per week, also send `LeadSubmitted` (qualified chat) events so Meta's delivery algorithm exits the learning phase faster.
- **Pair with `Zumpo/unified-inbox-starter`:** Our open-source unified inbox automatically surfaces the `Ad Lead / ctwa_clid` badge and campaign attribution card right inside each WhatsApp thread.
- **Watch the 24-hour messaging window:** Check `windowExpiresAt` on CTWA threads when prioritizing follow-ups so agents reply while free-form session messages are open.
