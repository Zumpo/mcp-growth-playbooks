# Playbook 06: Failed Post Triage & Safe Retry

## Goal

Detect every failed or partially-failed scheduled post across your workspace, diagnose the exact root cause (expired OAuth token, invalid aspect ratio, rate limit, or character overflow), fix the underlying payload if needed, and retry safely without creating duplicate live posts.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `posts_list_failed` | Read (immediate) | `posts:read` |
| `posts_get` | Read (immediate) | `posts:read` |
| `call_tool` -> `getAllAccountsHealth` | Read (immediate) | `accounts:read` |
| `call_tool` -> `listPostLogs` | Read (immediate) | `logs:read` |
| `posts_update` | Write (panel `review_url`) | `posts:write` |
| `posts_retry` | Write (panel `review_url`) | `posts:write` |
| `confirm_action` | Execute approved draft | `posts:write` |

---

## Exact Copy-Paste Prompt

```text
Audit and recover all failed social posts in our Zumpo workspace:

1. Call `posts_list_failed` to pull every post in `failed` status.
2. For each failed post, call `posts_get` and use `call_tool` -> `listPostLogs` plus `getAllAccountsHealth` to diagnose *why* each platform target failed.
3. Group the failures into three buckets:
   - **Transient platform error (safe to retry directly):** 5xx / temporary rate limit where account health is green.
   - **Payload issue (needs edit first):** Text too long, unsupported media ratio, or invalid mention. Suggest the exact fix.
   - **Auth/Token issue (do NOT retry yet):** Disconnected or expired OAuth token -- flag the exact account so I can reconnect it first.
4. Present the triage table first. For the transient bucket, wait for my go-ahead, then call `posts_retry` (which retries ONLY failed targets without duplicating already-succeeded platforms) and return the `review_url` links.
```

---

## Expected Draft-and-Confirm Safety Flow

1. `posts_list_failed`, `posts_get`, `listPostLogs`, and `getAllAccountsHealth` are read-only and execute immediately.
2. Both `posts_update` and `posts_retry` target `/v1/posts/{postId}*`, so Zumpo generates a draft + `review_url` showing the exact saved post snapshot (ensuring nothing changed underneath since review).
3. You approve each retry in Zumpo's panel, then instruct the agent to run `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Never blind-retry auth errors:** Retrying against an expired OAuth token wastes attempts and hides the real fix; always cross-check `getAllAccountsHealth` first.
- **No duplicate cross-posts:** `posts_retry` specifically retries only failed targets on a multi-platform post, leaving already-published targets untouched.
- **Schedule a daily sweep:** Run this playbook every morning as part of Playbook 23 (`Autonomous Weekly Growth Loop`).
