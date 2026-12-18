# Playbook 03: X 13.3x Link-Tax Safe Publisher

## Goal

Eliminate algorithmic reach suppression on X (Twitter) by keeping external URLs completely out of the root post, placing the full insight natively in post #1, and moving the link into a clean self-reply -- verified before a single live post is published.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `call_tool` -> `validatePostLength` | Read (immediate) | `posts:read` |
| `call_tool` -> `createTrackingLink` | Write (`confirm_action`) | `posts:write` |
| `posts_create` | Write (panel `review_url`) | `posts:write` |
| `confirm_action` | Execute approved draft | `posts:write` |

---

## Exact Copy-Paste Prompt

```text
Publish our announcement on X without triggering X's outbound-link reach penalty:

Announcement details:
- Topic: [INSERT LAUNCH / ARTICLE SUMMARY]
- Destination URL: [INSERT URL]
- Campaign UTM tag: [INSERT UTM CAMPAIGN]

Follow these strict rules:
1. Call `accounts_list` and locate our connected X (`twitter`) account.
2. Check with `search_tools` for `createTrackingLink` so we can wrap the destination URL with clean UTM tracking if desired.
3. Structure the X post as a 2-part thread:
   - Root post (Post 1): Zero URLs, zero hashtags, zero "link in bio" filler. Deliver the strongest concrete data point or contrarian insight in <= 260 characters so it earns bookmarks and replies on its own.
   - Reply post (Post 2): Concise CTA + the destination URL.
4. Validate character counts with `validatePostLength`.
5. Stage the thread via `posts_create` targeting our X account and share the `review_url` so I can verify that Post 1 contains no URL before approving.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Account lookup and length validation run immediately.
2. If you opt to mint a tracked short link via `createTrackingLink`, Zumpo returns a draft preview + `confirmation_id` for chat confirmation.
3. `posts_create` returns a `review_url` where you visually verify the root post has zero URLs and the reply carries the tracked link.
4. Once approved in Zumpo, the agent runs `confirm_action` and schedules/publishes the thread.

---

## Pro Tips

- **X billing reminder:** Live X publishing on Zumpo is billed separately based on post volume -- always inspect the target list in `review_url` before approving.
- **Visual hook boost:** Attaching a clean chart or terminal screenshot to Post 1 increases dwell time without triggering link penalties.
- **Measure link clicks:** Check `call_tool` -> `getTrackingLinkStats` 24 hours later to compare reply-link CTR against direct-link posts.
