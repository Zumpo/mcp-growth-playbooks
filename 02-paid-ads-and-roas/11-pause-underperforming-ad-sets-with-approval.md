# Playbook 11: Pause Underperforming Ad Sets with Approval

## Goal

Identify strictly underperforming ad sets that violate hard stop-loss rules (zero conversions above CPA threshold, broken landing page clicks, or runaway CPA) and pause them cleanly through Zumpo's mandatory single-use draft confirmation gate.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listAdAccounts` | Read (immediate) | `ads:read` |
| `call_tool` -> `listAdSets` | Read (immediate) | `ads:read` |
| `call_tool` -> `getAdSetMetrics` | Read (immediate) | `ads:read` |
| `call_tool` -> `updateAdSetStatus` | Write (`confirm_action`) | `ads:write` |
| `confirm_action` | Execute approved draft | `ads:write` |

---

## Exact Copy-Paste Prompt

```text
Check all active ad sets against our stop-loss rules via Zumpo MCP and stage pause drafts for clear violators:

Stop-Loss Rules (trailing 5 days):
- Rule A (Zero-conversion bleeder): Spend >= [e.g., 2.5x target CPA = $125] AND Conversions == 0.
- Rule B (Runaway CPA): Spend >= [e.g., $250] AND CPA >= [e.g., 1.8x target CPA] AND 7-day trend is worsening.
- Exclusions: Never pause retargeting campaigns or any ad set launched < 72 hours ago.

Steps:
1. Call `listAdAccounts`, `listAdSets`, and `getAdSetMetrics` for all active ad sets.
2. List every ad set violating Rule A or Rule B in a Markdown table (`Ad Set Name`, `ID`, `Age`, `5d Spend`, `Conversions`, `CPA`, `Rule Triggered`).
3. For each violating ad set, call `call_tool` -> `updateAdSetStatus` with status `PAUSED` to generate a server-side draft preview (`confirmation_id`).
4. Show me each draft's exact preview (`method`, `path`, `body`) and `confirmation_id`. Do NOT call `confirm_action` until I explicitly list which IDs to execute.
```

---

## Expected Draft-and-Confirm Safety Flow

1. Zumpo enforces **server-side draft-and-confirm** on every `ads:write` mutation -- an AI agent cannot bypass it even if prompted to "just pause them".
2. Each `updateAdSetStatus` call returns `{ status: "draft", preview: { method, path, body }, confirmation_id: "mcpc_...", expires_at }`.
3. Each `confirmation_id` is **single-use**, **bound to your exact MCP connection**, and **expires in 10 minutes**.
4. Reply with `"Confirm mcpc_... and mcpc_...; skip the rest"` -- the agent executes `confirm_action` only for the IDs you approved.

---

## Pro Tips

- **Automate recurring guardrails:** Once your stop-loss thresholds are proven, turn them into an automated monitor using `call_tool` -> `createAdRule` (with `previewAdRule` first!) so alerts fire continuously.
- **Check attribution delay first:** Never run a zero-conversion stop-loss on a 24-hour window if your checkout cycle takes 2-3 days.
- **Log why you paused:** Ask the agent to summarize paused ad sets in a Slack/internal note so teammates do not accidentally re-enable a broken ad set later.
