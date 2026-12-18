# Playbook 05: Competitor Launch Counter-Thread

## Goal

Respond constructively and rapidly when a competitor announces a major pricing hike, sunset, or product shift -- positioning your differentiated strengths with verifiable facts and staging a clean multi-channel thread in under 5 minutes.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `accounts_list` | Read (immediate) | `accounts:read` |
| `posts_list` | Read (immediate) | `posts:read` |
| `call_tool` -> `validatePostLength` | Read (immediate) | `posts:read` |
| `posts_create` | Write (panel `review_url`) | `posts:write` |
| `confirm_action` | Execute approved draft | `posts:write` |

---

## Exact Copy-Paste Prompt

```text
A competitor just announced a change that affects our shared market:
- Competitor news: [PASTE SUMMARY OR URL]
- Our differentiated facts: [e.g., transparent pricing, first 2 accounts free permanently, open-source SDK, zero lock-in]
- Migration resource URL: [INSERT MIGRATION GUIDE URL]

Execute this counter-positioning workflow via Zumpo MCP:
1. Call `accounts_list` and `posts_list` (last 10 posts) so our tone matches our recent brand voice.
2. Draft a high-signal, non-petty response across X and LinkedIn:
   - Never trash-talk the competitor; focus 100% on buyer pain points (predictable pricing, API ergonomics, migration time).
   - Provide a concrete 3-step migration checklist and exact time-to-switch.
   - Keep external links out of X Post 1 (put migration link in Post 2).
3. Validate post lengths using `validatePostLength`.
4. Present the drafts for my editorial sign-off. When I approve, call `posts_create` and provide the `review_url` links so I can approve publication in Zumpo.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Account and recent post checks run immediately.
2. Competitive messaging is high-stakes -- Zumpo's server-side `review_url` gate guarantees no counter-thread can EVER go live without a human founder or marketing lead reading the exact payload in Zumpo and clicking **Approve**.
3. After approval, the agent invokes `confirm_action({ confirmation_id })` to publish or schedule.

---

## Pro Tips

- **Lead with empathy + proof:** Posts that offer a free migration script or side-by-side OpenAPI benchmark convert 3-5x better than pure positioning threads.
- **Watch the comments live:** Immediately follow up with Playbook 21 (`Angry Customer Escalation & Sentiment Triage`) or Playbook 18 (`Morning Multi-Channel DM Triage`) to answer inbound switchers within 10 minutes.
- **Save as a reusable template:** If migration questions recur, persist the best replies using `call_tool` -> `createPostTemplate`.
