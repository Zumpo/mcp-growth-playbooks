# Playbook 15: Offline CRM Deal -> Meta & Google CAPI Sync

## Goal

Close the loop for B2B and high-ticket sales teams by pulling newly Closed-Won CRM deals (HubSpot, Salesforce, Pipedrive, GoHighLevel), matching them to stored click IDs (`fbc`, `gclid`, `ttclid`), and sending verified offline `Purchase` / `QualifiedLead` conversion events back to Meta and Google CAPI so ad algorithms optimize for real revenue instead of junk leads.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `call_tool` -> `listCrmDeals` | Read (immediate) | `contacts:read` |
| `call_tool` -> `getCrmContact` / `searchCrmContacts` | Read (immediate) | `contacts:read` |
| `call_tool` -> `listEventDestinations` | Read (immediate) | `events:read` |
| `call_tool` -> `sendEvents` | Write (`confirm_action`) | `events:write` |
| `confirm_action` | Execute approved draft | `events:write` |

---

## Exact Copy-Paste Prompt

```text
Sync our recently Closed-Won CRM deals to Meta CAPI and Google Enhanced Conversions via Zumpo MCP:

1. Call `accounts_list` to find our connected CRM account (HubSpot, Salesforce, Pipedrive, or GoHighLevel).
2. Call `listCrmDeals` for deals moved to `Closed Won` (or `won`) in the last 7 days.
3. For each won deal, inspect the associated contact via `getCrmContact` / `searchCrmContacts` to retrieve hashed-ready identifiers (`email`, `phone`, `firstName`, `lastName`) and any stored click IDs (`gclid`, `fbc`, `fbp`, `ctwa_clid`).
4. Call `listEventDestinations` to confirm which server-side ad destinations are active in Zumpo's Events Hub.
5. Prepare a deduplicated batch of `Purchase` events with deterministic `eventId` = `crm_deal_<dealId>`, exact deal `value`, `currency`, and `eventTime` = deal close timestamp.
6. Display a summary table (`Deal ID`, `Value`, `Currency`, `Click IDs Found`, `Destinations`) first. After I review, call `call_tool` -> `sendEvents` to create the draft preview (`confirmation_id`), and wait for my explicit confirmation before running `confirm_action`.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Reading CRM deals, contacts, and active event destinations runs immediately with zero mutations.
2. Calling `sendEvents` hits `POST /v1/events`, which returns a server-side draft preview (`{ status: "draft", preview: { method: "POST", path: "/v1/events", body }, confirmation_id, expires_at }`).
3. Inspect the deal values, currency codes, and deterministic `eventId` keys in the preview before authorizing `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Use deterministic `eventId`s:** Naming every offline conversion `crm_deal_<dealId>` guarantees re-running this playbook will never double-count the same closed deal.
- **Respect attribution windows:** Meta CAPI accepts offline conversions up to 7 days old for optimization (and up to 28-62 days depending on dataset); Google Offline Conversions accept up to 90 days post-click.
- **Normalize PII cleanly:** Zumpo handles SHA-256 hashing and formatting normalization server-side, so pass clean lowercase emails and E.164 phone numbers.
