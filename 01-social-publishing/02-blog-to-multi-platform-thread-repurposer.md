# Playbook 02: Blog-to-Multi-Platform Thread Repurposer

## Goal

Turn a single long-form blog post, changelog, or technical case study into platform-native distributions across LinkedIn, X, Threads, Bluesky, and Instagram carousel captions -- without generic robotic copy.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `call_tool` -> `validatePostLength` | Read (immediate) | `posts:read` |
| `posts_create` | Write (panel `review_url`) | `posts:write` |
| `confirm_action` | Execute approved draft | `posts:write` |

---

## Exact Copy-Paste Prompt

```text
Repurpose the article below into native social posts using Zumpo MCP:

[PASTE ARTICLE URL OR FULL MARKDOWN HERE]

Steps:
1. Call `accounts_list` to see which channels we have connected.
2. Draft distinct, channel-native versions:
   - LinkedIn: Narrative hook (first 2 lines before "See more"), 3 crisp concrete takeaways with numbers, and a question at the end. Keep link in the first comment or final line.
   - X: 5-post thread where tweet 1 is a standalone insight (NO external link in tweet 1) and tweet 5 links to the full post.
   - Bluesky & Threads: Concise 2-3 post micro-thread under 300 characters per post.
   - Instagram: Slide-by-slide outline (7 slides) + caption with a comment-to-DM call-to-action keyword (e.g., "Comment GUIDE for the link").
3. Use `call_tool` with `validatePostLength` to verify every post fits each platform's character limit.
4. Show me all drafts side-by-side first. Once I edit or approve, call `posts_create` with `scheduledFor` staggered 2 hours apart and share each `review_url`.
```

---

## Expected Draft-and-Confirm Safety Flow

1. `accounts_list` and `validatePostLength` run immediately.
2. Each `posts_create` call creates a 10-minute server-side draft with a `review_url` (mandatory for all `/v1/posts` writes).
3. You inspect every channel's final copy, thread items, and schedule inside Zumpo's review screen, click **Approve**, and then instruct the agent to run `confirm_action`.

---

## Pro Tips

- **Stagger distribution:** Posting across all channels at the exact same minute looks automated. Stagger by 2-4 hours and drop the LinkedIn version at 8:30 AM local time.
- **Pair with Comment-to-DM:** For Instagram, combine the caption CTA with Playbook 19 (`Instagram Comment-to-DM Lead Qualifier`) so every comment sends the article URL automatically.
- **Upload cover media first:** If you want a visual card attached, run `media_upload_link` + `media_complete_upload` before `posts_create`.
