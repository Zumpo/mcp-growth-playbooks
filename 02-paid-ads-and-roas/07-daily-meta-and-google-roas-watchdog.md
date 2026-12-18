# Playbook 07: Daily Meta & Google ROAS Watchdog

## Goal

Run a 60-second morning performance sweep across all connected Meta Ads and Google Ads accounts, flag any campaign spending above budget with ROAS below your target threshold, and surface concrete next actions without touching live spend.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listAdAccounts` | Read (immediate) | `ads:read` |
| `call_tool` -> `queryMetaAds` | Read (immediate) | `ads:read` |
| `call_tool` -> `queryGoogleAds` | Read (immediate, whitelisted read-only POST) | `ads:read` |
| `call_tool` -> `listAdsAlerts` | Read (immediate) | `ads:read` |
| `call_tool` -> `getAdAccountHealth` | Read (immediate) | `ads:read` |

---

## Exact Copy-Paste Prompt

```text
Run our Daily Meta & Google ROAS Watchdog via Zumpo MCP:

Targets:
- Minimum acceptable 7-day ROAS: [e.g., 2.5x]
- Max daily CPA: [e.g., $45]
- Minimum spend filter before flagging: [e.g., $150 over last 3 days]

Steps:
1. Use `search_tools` to confirm parameter schemas, then call `listAdAccounts` to identify all active Meta and Google Ads accounts.
2. Query last 24h vs last 7-day performance using `queryMetaAds` and `queryGoogleAds` (campaign level: spend, impressions, clicks, CTR, conversions, conversion_value, ROAS, CPA).
3. Call `listAdsAlerts` and `getAdAccountHealth` to catch disapproved ads, billing limits, or learning-limited ad sets.
4. Output an executive triage report with 3 sections:
   - **Red Alerts (Bleeders):** Spend >= threshold AND ROAS < target (show exact wasted spend and suggested pause/cap).
   - **Green Winners (Scale Candidates):** ROAS >= 1.4x target AND impression share / budget capped.
   - **Account Health Warnings:** Disapprovals, tracking drops, or spend pacing anomalies.
5. Do NOT mutate any campaign or budget automatically. Ask me which items I want to stage as drafts.
```

---

## Expected Draft-and-Confirm Safety Flow

1. This watchdog is **100% read-only** by default: `listAdAccounts`, `queryMetaAds`, `queryGoogleAds` (explicitly whitelisted in Zumpo's `READ_ONLY_POST_OPERATIONS`), `listAdsAlerts`, and `getAdAccountHealth` run immediately with zero risk to live ad spend.
2. You can even run this playbook with a **read-only API key** (`ads:read` without `ads:write`).
3. If you decide to act on a Red Alert, chain directly into Playbook 11 (`Pause Underperforming Ad Sets with Approval`), which requires explicit draft preview + `confirm_action`.

---

## Pro Tips

- **Compare 24h vs 7d windows:** Attribution lag on Meta (1-3 days) makes 24h ROAS look artificially low -- always instruct the agent to compare yesterday against trailing 7-day and 14-day baselines before pausing.
- **Watch frequency alongside ROAS:** Ask the agent to pull `frequency` on Meta ad sets; ROAS drops with frequency > 3.5 point to creative fatigue rather than offer weakness.
- **Zero wasted budget over weekends:** Run this watchdog Monday 8:00 AM and Friday 4:00 PM before weekend spend spikes.
