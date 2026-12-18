# Playbook 13: Live Site CAPI & Ad-Blocker Audit

## Goal

Inspect your live website's first-party tracking tag, proxy DNS CNAME health, Meta CAPI coverage, and ad-blocker signal loss so you recover the 15-35% of conversions invisible to third-party browser pixels.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `call_tool` -> `listTrackingSites` | Read (immediate) | `events:read` |
| `call_tool` -> `checkTrackingSiteTag` | Read (immediate) | `events:read` |
| `call_tool` -> `checkTrackingSiteProxy` | Read (immediate) | `events:read` |
| `call_tool` -> `getTrackingSiteDnsSetup` | Read (immediate) | `events:read` |
| `call_tool` -> `getLatestConversionAudit` / `getMetaConversionAudit` | Read (immediate) | `ads:read` |
| `call_tool` -> `auditConversionTracking` (optional fresh run) | Write (`confirm_action`) | `ads:write` |

---

## Exact Copy-Paste Prompt

```text
Run a Live Site CAPI & Ad-Blocker Signal Loss Audit via Zumpo MCP:

1. Call `listTrackingSites` to inspect all configured domains and first-party tracking sites.
2. For each active site, call `checkTrackingSiteTag`, `checkTrackingSiteProxy`, and `getTrackingSiteDnsSetup` to verify:
   - Whether the tag is firing on production pages
   - Whether our first-party proxy hostname (CNAME) is verified and bypassing Safari ITP / ad blockers
3. Call `getLatestConversionAudit` and `getMetaConversionAudit` to pull current Event Match Quality (EMQ), missing customer parameters (`em`, `ph`, `fbp`, `fbc`, `external_id`), and browser-vs-server coverage gaps.
4. Present a prioritized engineering remediation checklist sorted by **estimated recovered conversions**:
   - **P0 (Broken / High Loss):** Missing CNAME proxy, broken tag, or missing `Purchase` server event.
   - **P1 (EMQ Boost):** Missing hashed email/phone/click ID fields.
   - **P2 (Hardening):** Monitoring alerts via `createConversionAuditMonitor`.
5. If the latest audit is older than 24 hours, ask me before staging a fresh `auditConversionTracking` run.
```

---

## Expected Draft-and-Confirm Safety Flow

1. All site tag checks, proxy checks, DNS inspections, and reading the latest audit results execute immediately (read-only).
2. Triggering a new live crawl (`auditConversionTracking`) or creating a recurring monitor (`createConversionAuditMonitor`) returns a server-side draft preview + `confirmation_id` and executes only after your explicit confirmation via `confirm_action`.

---

## Pro Tips

- **First-party proxy matters most on iOS:** Safari ITP caps client-set cookies at 7 days unless served via a verified first-party subdomain CNAME (`checkTrackingSiteProxy`).
- **Turn audits into continuous alerts:** After fixing P0 issues, register a monitor with `createConversionAuditMonitor` so a frontend deploy never silently breaks checkout tracking again.
- **Check raw hits:** If `checkTrackingSiteTag` flags missing events, inspect `call_tool` -> `listTrackingSiteRecentHits` to see exact payloads arriving from the browser.
