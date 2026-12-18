# Playbook 19: Instagram Comment-to-DM Lead Qualifier

## Goal

Monitor high-intent comments on recent Instagram Reels and posts (e.g., `"PRICING"`, `"DEMO"`, `"GUIDE"`), send contextual private replies into DMs, optionally configure an always-on comment automation rule, and tag qualified leads in Zumpo Contacts.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listInboxComments` | Read (immediate) | `inbox:read` |
| `call_tool` -> `getInboxPostComments` | Read (immediate) | `inbox:read` |
| `call_tool` -> `listCommentAutomations` | Read (immediate) | `workflows:read` |
| `call_tool` -> `sendPrivateReplyToComment` | Write (panel `review_url`) | `inbox:write` |
| `call_tool` -> `replyToInboxPost` | Write (panel `review_url`) | `inbox:write` |
| `call_tool` -> `createCommentAutomation` (optional) | Write (panel `review_url`) | `workflows:write` |
| `confirm_action` | Execute approved draft | `inbox:write` / `workflows:write` |

---

## Exact Copy-Paste Prompt

```text
Qualify all high-intent Instagram comments from the last 48 hours using Zumpo MCP:

Trigger keywords: [e.g., PRICING, DEMO, GUIDE, LINK, AGENCY]

Steps:
1. Call `listInboxComments` (platform: `instagram`) to find our most commented posts from the last 48 hours.
2. For each active post, call `getInboxPostComments` and identify every unanswered comment that matches our trigger keywords or asks a buying question.
3. Also call `listCommentAutomations` so we don't duplicate DMs already sent by an active automation rule.
4. For each qualified commenter, propose:
   - A short, natural public comment reply (e.g., "Just sent the breakdown to your DMs!")
   - A tailored private DM via `sendPrivateReplyToComment` answering their exact question + 1 qualifying question (e.g., team size or stack).
5. Show me the full list in a table first. Once I approve, stage `sendPrivateReplyToComment` (and optional `replyToInboxPost` / `createCommentAutomation`) drafts and share every `review_url` so I can approve them in Zumpo.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Reading commented posts, comment threads, and existing comment automations runs immediately.
2. Writes under `/v1/inbox/comments*` (`sendPrivateReplyToComment`, `replyToInboxPost`) AND `/v1/comment-automations*` (`createCommentAutomation`) require **Zumpo panel approval (`review_url`)**.
3. Open each `review_url` within 10 minutes, verify the exact commenter, public reply, and DM copy, click **Approve**, and let the agent call `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Vary public replies:** Instagram rate-limits identical public comment replies -- ask the agent to rotate 4-5 natural phrasing variations.
- **Scale winners into rules:** When a Reel goes viral, ask the agent to stage a `createCommentAutomation` rule for that specific post ID so future commenters receive the link within seconds 24/7.
- **Capture lead tags immediately:** Chain qualified commenters into Playbook 22 (`Inbound DM -> HubSpot/Pipedrive Deal Creator`) with `source: instagram_comment_to_dm`.
