# Playbook 10: Cross-Channel Budget Reallocation Proposal

## Goal

Rebalance weekly paid media budgets across Meta, Google, and TikTok using marginal ROAS and diminishing-returns guardrails -- proposing exact dollar shifts and staging safe incremental (`<= 20%`) budget edits only after human sign-off.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listAdAccounts` | Read (immediate) | `ads:read` |
| `call_tool` -> `listAdCampaigns` | Read (immediate) | `ads:read` |
| `call_tool` -> `listAdSets` | Read (immediate) | `ads:read` |
| `call_tool` -> `getCampaignAnalytics` | Read (immediate) | `ads:read` |
| `call_tool` -> `updateAdSet` / `updateAdCampaign` | Write (`confirm_action`) | `ads:write` |
| `confirm_action` | Execute approved draft | `ads:write` |

---

## Exact Copy-Paste Prompt

```text
Act as our Head of Paid Acquisition and propose a budget-neutral reallocation across our active ad campaigns using Zumpo MCP:

Constraints:
- Total weekly spend must stay flat (net $0 increase, or cap total increase at [e.g., +$500/week]).
- Never increase any single Meta ad set budget by more than +20% in one edit (to avoid resetting Meta's learning phase).
- Minimum statistical floor: ignore campaigns/ad sets with < $200 spend in the last 7 days.

Steps:
1. Call `listAdAccounts`, `listAdCampaigns`, `listAdSets`, and `getCampaignAnalytics` for the trailing 7 and 14 days.
2. Rank every campaign/ad set by marginal CPA and ROAS efficiency.
3. Produce a **Before -> After Budget Reallocation Table** showing:
   - `Platform`, `Campaign / Ad Set`, `Current Daily Budget`, `Proposed Daily Budget`, `Delta ($ / %)`, `7d ROAS`, `7d CPA`, `Rationale`.
4. Compute expected incremental conversions/revenue under conservative assumptions.
5. STOP and wait for my approval. Once I approve specific rows, call `updateAdSet` or `updateAdCampaign` to generate draft previews (`confirmation_id`s) and wait for my explicit final confirmation before running `confirm_action`.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All inventory and analytics queries run immediately with zero mutations.
2. Each approved budget edit calls `updateAdSet` or `updateAdCampaign`, returning a server-side draft preview (`{ preview: { method, path, body }, confirmation_id, expires_at }`) showing the exact new daily budget in minor/major units as expected by the platform.
3. Verify the currency units (e.g., cents vs dollars on Meta vs Google micros!) directly in the draft JSON preview before authorizing `confirm_action({ confirmation_id })`.

---

## Pro Tips

- **Double-check budget units:** Always ask the agent to display both the raw API payload number and the human-readable dollar amount side-by-side before confirming `updateAdSet` or `updateAdCampaign`.
- **Respect the 20% rule:** Scaling a winning Meta ad set by +100% overnight almost always triggers a learning reset and CPA spike. Step up +15-20% every 48-72 hours instead.
- **Audit past edits:** Use `call_tool` -> `listAdChanges` to inspect recent budget adjustments before stacking another change.
