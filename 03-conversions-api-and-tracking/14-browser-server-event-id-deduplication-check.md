# Playbook 14: Browser/Server `event_id` Deduplication Check

## Goal

Verify that browser pixel events and server-side Conversions API events share identical `event_id` values and event names so Meta, Google, and TikTok deduplicate cleanly instead of double-counting revenue or dropping attributed conversions.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listTrackingSites` | Read (immediate) | `events:read` |
| `call_tool` -> `listTrackingSiteSeenEvents` | Read (immediate) | `events:read` |
| `call_tool` -> `listEvents` | Read (immediate) | `events:read` |
| `call_tool` -> `getEventsAccuracy` | Read (immediate) | `events:read` |
| `call_tool` -> `getConversionsQuality` | Read (immediate) | `ads:read` |

---

## Exact Copy-Paste Prompt

```text
Audit browser vs server-side `event_id` deduplication across our tracking pipeline via Zumpo MCP:

1. Call `listTrackingSites` and `listTrackingSiteSeenEvents` to list every browser-side event name firing on our site.
2. Call `listEvents` (last 50 events) and `getEventsAccuracy` to inspect server-side events in Zumpo's Events Hub.
3. Call `getConversionsQuality` to inspect ad-platform deduplication rate and match quality per event type (`PageView`, `ViewContent`, `AddToCart`, `InitiateCheckout`, `Lead`, `Purchase`).
4. Cross-check and report:
   - Events firing ONLY in browser (vulnerable to ad blockers)
   - Events firing ONLY on server (missing browser context like `fbp`)
   - Any `event_id` format mismatch, missing `event_id`, or timestamp skew (> 48h) causing duplicate conversions
   - Exact code snippet fix (using `@zumpo/sdk`'s `zumpo.track(...)` with matching client `eventId`) for any broken event.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All 5 operations (`listTrackingSites`, `listTrackingSiteSeenEvents`, `listEvents`, `getEventsAccuracy`, `getConversionsQuality`) are read-only and execute immediately with zero risk of sending synthetic test events into production ad pixels.
2. If you need to retract a corrupted event discovered during the audit, `call_tool` -> `retractEvent` or `restateEvent` will stage a draft preview + `confirmation_id` requiring explicit approval before running `confirm_action`.

---

## Pro Tips

- **One `event_id` generator:** Generate a deterministic UUID or `order_<orderId>` once at checkout, pass it to both the browser pixel and `zumpo.track('Purchase', { eventId, ... })`.
- **Event names must match case-sensitively:** `purchase` (lowercase) vs `Purchase` (PascalCase) will NOT deduplicate on Meta even if `event_id` is identical.
- **Check `value` and `currency` parity:** Deduplication succeeds on `event_name` + `event_id`, but mismatched currency codes across browser and server skew ROAS reporting.
