# Playbook 04: GitHub Release Announcer

## Goal

Turn a fresh GitHub tag, `CHANGELOG.md` diff, or release PR into developer-grade launch posts across X, LinkedIn, Bluesky, Discord, and Slack -- directly from Claude Code or Cursor inside your repo.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `call_tool` -> `getDiscordChannels` (if Discord connected) | Read (immediate) | `accounts:read` |
| `posts_create` | Write (panel `review_url`) | `posts:write` |
| `confirm_action` | Execute approved draft | `posts:write` |

---

## Exact Copy-Paste Prompt

```text
Read our latest release notes from git log (between the last two tags) or CHANGELOG.md in this repository, then announce the release via Zumpo MCP:

1. Summarize the 3 most impactful user-facing changes (ignore internal refactors and lockfile bumps). Include exact metrics, breaking changes (if any), and upgrade command.
2. Call `accounts_list` to find our connected X, LinkedIn, Bluesky, and Discord/Slack accounts.
3. Draft tailored release announcements:
   - X: Crisp 3-tweet changelog thread (tweet 1: headline + top 3 bullets; tweet 2: code snippet or before/after; tweet 3: GitHub release URL).
   - LinkedIn: Engineering-focused story explaining *why* we built the flagship feature + link to release notes.
   - Bluesky: Concise developer release summary with tag version and GitHub link.
   - Discord / Slack: Formatted release bulletin for our community `#announcements` channel.
4. Show me every draft in chat first. After I confirm the copy, call `posts_create` for each target and give me all `review_url` links to approve before publishing.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Your coding agent reads your local git history and calls `accounts_list` (read-only).
2. Each `posts_create` call creates a 10-minute server-side draft gated by a `review_url`.
3. You review the exact code snippets, version numbers, and target channels inside Zumpo, click **Approve**, and tell the agent to run `confirm_action`.

---

## Pro Tips

- **Zero accidental pre-launch leaks:** Because `posts_create` cannot publish without your explicit panel approval at `review_url`, you can safely run this playbook on a release branch before tagging `vX.Y.Z` public.
- **Pair with `media_upload_link`:** Ask Claude Code to capture a terminal or UI screenshot, upload it via `media_upload_link` + `media_complete_upload`, and attach the returned media ID to your X and LinkedIn posts.
- **Keep release voice human:** Explicitly tell the agent to avoid words like "thrilled", "game-changing", or "delighted" so developers actually read the changelog.
