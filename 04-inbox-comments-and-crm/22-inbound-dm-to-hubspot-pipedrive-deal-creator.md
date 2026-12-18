# Playbook 22: Inbound DM -> HubSpot / Pipedrive Deal Creator

## Goal

Convert qualified Instagram, WhatsApp, and LinkedIn DM conversations into clean, deduplicated CRM contacts, logged conversation notes, and pipeline records in HubSpot, Pipedrive, Salesforce, or GoHighLevel -- preserving `ctwa_clid`, UTMs, and full thread context with zero manual copy-pasting.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `call_tool` -> `getInboxConversation` / `getInboxConversationMessages` | Read (immediate) | `inbox:read` |
| `call_tool` -> `searchCrmContacts` | Read (immediate) | `contacts:read` |
| `call_tool` -> `createContact` | Write (`confirm_action`) | `contacts:write` |
| `call_tool` -> `createCrmContact` / `updateCrmContact` | Write (`confirm_action`) | `contacts:write` |
| `call_tool` -> `createCrmActivity` | Write (`confirm_action`) | `contacts:write` |
| `confirm_action` | Execute approved draft | `contacts:write` |

---

## Exact Copy-Paste Prompt

```text
Qualify and sync this inbound social DM thread into our CRM using Zumpo MCP:

Conversation ID (or contact name): [INSERT CONVERSATION ID OR NAME]

Steps:
1. Call `accounts_list` to identify our connected CRM account (HubSpot, Pipedrive, Salesforce, or GoHighLevel).
2. Read the full thread via `getInboxConversation` and `getInboxConversationMessages` to extract:
   - Contact name, email, phone, company, role
   - Stated need, seat count / budget estimate, timeline
   - Attribution context (`platform`, `ctwa_clid`, UTM tags, or source post)
3. Call `searchCrmContacts` (by email, phone, and name) FIRST so we NEVER create a duplicate CRM record.
4. Show me a structured **CRM Sync Preview**:
   - Action: `Create new CRM contact` vs `Update existing CRM contact (<id>)`
   - Fields to write + concise 4-bullet activity note summarizing the DM thread for the AE
   - Optional Zumpo Contact tag updates (`qualified-dm`, channel tag)
5. Wait for my approval, then stage `createCrmContact` (or `updateCrmContact`) + `createCrmActivity` + `createContact` drafts (`confirmation_id`s) and execute `confirm_action` only after I confirm.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Reading the conversation history and searching existing CRM contacts (`searchCrmContacts`) run immediately so deduplication happens before any write.
2. Every CRM mutation (`createCrmContact`, `updateCrmContact`, `createCrmActivity`, `createContact`) returns a server-side draft preview (`{ status: "draft", preview: { method, path, body }, confirmation_id, expires_at }`).
3. Verify the contact properties, owner assignment, and note content before authorizing `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Always deduplicate first:** Requiring `searchCrmContacts` before `createCrmContact` keeps HubSpot and Pipedrive clean even when the same buyer reaches out on both Instagram and WhatsApp.
- **Preserve click IDs on the CRM contact:** Storing `ctwa_clid` / `fbc` / `gclid` in CRM custom properties unlocks Playbook 15 (`Offline CRM Deal -> Meta & Google CAPI Sync`) automatically when the deal closes.
- **Want 1-click UI sync too?** [`Zumpo/unified-inbox-starter`](https://github.com/Zumpo/unified-inbox-starter) includes a built-in **Sync to CRM** button right in the Contact Inspector drawer backed by `contacts.createContact` and `crm.createCrmContact`.
