# Playbook 09: TikTok Ads Creative Fatigue Detector

## Goal

Detect creative burnout on TikTok Ads (and Meta Reels) 48 hours *before* CPA blows up by tracking 3-day rolling CTR decay, thumbstop rate drop, and CPM creep across active video creatives, then generating fresh hook briefs for your creative team.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listAdAccounts` | Read (immediate) | `ads:read` |
| `call_tool` -> `queryTikTokAds` | Read (immediate) | `ads:read` |
| `call_tool` -> `getTikTokSmartPlusMaterialReport` | Read (immediate) | `ads:read` |
| `call_tool` -> `listAdsByPerformance` | Read (immediate) | `ads:read` |
| `call_tool` -> `updateAdStatus` (optional) | Write (`confirm_action`) | `ads:write` |
| `confirm_action` | Execute approved draft | `ads:write` |

---

## Exact Copy-Paste Prompt

```text
Run a TikTok Ads Creative Fatigue Audit using Zumpo MCP:

1. Call `listAdAccounts` to locate our TikTok Ads account(s).
2. Use `call_tool` with `queryTikTokAds`, `getTikTokSmartPlusMaterialReport`, and `listAdsByPerformance` to pull ad-level daily metrics for the last 14 days (impressions, spend, CTR, CPC, CPA, video views / completion rate).
3. Compare each active creative's **last 3 days** against its **peak 3-day window**:
   - Flag **Severe Fatigue** if CTR dropped >= 30% AND CPA rose >= 25% on >= $100 spend.
   - Flag **Early Warning** if CTR dropped 15%-29% while CPM increased >= 15%.
4. Rank creatives in a Markdown table (`Ad ID`, `Creative Name`, `Peak CTR -> Current CTR`, `Peak CPA -> Current CPA`, `Status`).
5. For every Severe Fatigue creative, draft 3 fresh 3-second video hook variations modeled on our current top-performing creative's angle.
6. Only if I explicitly ask to pause a fatigued ad, stage `updateAdStatus` (status: PAUSED) as a draft and wait for my approval before calling `confirm_action`.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Discovery and material performance queries (`queryTikTokAds`, `getTikTokSmartPlusMaterialReport`, `listAdsByPerformance`) execute immediately.
2. If you choose to pause any fatigued creative, `call_tool` -> `updateAdStatus` returns `{ status: "draft", preview: { method, path, body }, confirmation_id: "mcpc_...", expires_at }`.
3. Inspect the exact `adId`, account, and new status in the preview. Nothing is paused until you reply `"Approve"` and the agent runs `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Preserve winning social proof:** Instead of deleting a fatigued ad, keep the highest-engagement post ID for retargeting and rotate 3 new opening hooks on the exact same body script.
- **Check material-level breakdown:** Smart+ campaigns hide individual video burnout at the campaign level -- `getTikTokSmartPlusMaterialReport` exposes the exact video asset dragging down delivery.
- **Watch CPA lag:** Never flag a creative with < 48 hours of runtime or < 1,500 impressions as fatigued.
