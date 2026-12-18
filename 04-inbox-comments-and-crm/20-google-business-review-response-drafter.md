# Playbook 20: Google Business Review Response Drafter

## Goal

Pull all unanswered Google Business Profile reviews across every location, draft genuinely personal public responses (warm gratitude for 4-5 star reviews; calm, accountable de-escalation + offline resolution path for 1-3 star reviews), and publish only after human sign-off.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listInboxReviews` | Read (immediate) | `inbox:read` |
| `call_tool` -> `replyToInboxReview` | Write (`confirm_action`) | `inbox:write` |
| `confirm_action` | Execute approved draft | `inbox:write` |

---

## Exact Copy-Paste Prompt

```text
Fetch and draft responses for all unanswered Google Business Profile reviews via Zumpo MCP:

Brand voice & policy:
- Sign-off name: [e.g., Maya, General Manager]
- Support email for 1-3 star resolution: [e.g., care@yourbrand.com]
- Never copy-paste identical thank-you replies; reference a specific detail the reviewer mentioned.

Steps:
1. Call `listInboxReviews` with `platform: "google_business"` and `hasReply: false` (`sortOrder: "desc"`).
2. Group results by rating:
   - **Urgent (1-3 stars):** Calm, non-defensive acknowledgement, apologize for the exact friction mentioned, and invite them to email our support contact directly so we make it right.
   - **Promoters (4-5 stars):** Specific, warm thank-you referencing what they praised (naturally incorporating location/service context without keyword stuffing).
3. Present every review alongside your drafted public reply in a Markdown table.
4. Wait for my edits and approval. For approved rows, stage `call_tool` -> `replyToInboxReview` drafts (`confirmation_id`s) and run `confirm_action` only after my final confirmation.
```

---

## Expected Draft-and-Confirm Safety Flow

1. `listInboxReviews` runs immediately and returns every unanswered review along with reviewer name, star rating, location, and comment body.
2. Each `replyToInboxReview` call creates a 10-minute server-side draft preview (`{ status: "draft", preview: { method, path, body }, confirmation_id, expires_at }`).
3. Verify every word of the public Google Business reply before authorizing `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Prioritize 1-3 star reviews first:** Fast, empathetic public responses within 2 hours frequently convert 2-star reviews into updated 4- or 5-star reviews -- and reassure every future prospect reading your profile.
- **Harvest 5-star quotes for social proof:** Ask the agent to pull the top three 5-star quotes from `listInboxReviews` and stage a weekly testimonial post via Playbook 01.
- **Multi-location filtering:** Pass `accountId` or `profileId` to `listInboxReviews` when managing regional franchise locations separately.
