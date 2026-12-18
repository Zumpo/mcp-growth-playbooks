# Playbook 24: Agency Multi-Client Profile Switcher Audit

## Goal

Audit an entire agency workspace spanning 10-50+ isolated client **Profiles** in one pass -- checking OAuth connection health, failed posts, unanswered inbox SLA breaches, and active ad alerts per client profile while strictly preserving client data isolation.

---

## Required MCP Tools & Permissions

| MCP Tool / Operation | Access | Permission |
| --- | --- | --- |
| `profiles_list` | Read (immediate) | `profiles:read` |
| `accounts_list` (scoped by `profileId`) | Read (immediate) | `accounts:read` |
| `call_tool` -> `getAllAccountsHealth` | Read (immediate) | `accounts:read` |
| `posts_list_failed` (scoped by `profileId`) | Read (immediate) | `posts:read` |
| `call_tool` -> `getInboxUnreadCount` (scoped by `profileId`) | Read (immediate) | `inbox:read` |
| `call_tool` -> `listAdsAlerts` | Read (immediate) | `ads:read` |

---

## Exact Copy-Paste Prompt

```text
Run an Agency Multi-Client Health Audit across every Zumpo Profile in our workspace:

1. Call `profiles_list` to enumerate every client profile (`id`, `name`, `timezone`).
2. Call `getAllAccountsHealth` to detect expiring/broken OAuth tokens across all connected accounts.
3. For each client profile (pass `profileId` explicitly on every call -- NEVER mix client data):
   - Call `accounts_list` (`profileId`) to count active vs disconnected accounts.
   - Call `posts_list_failed` (`profileId`) to count failed scheduled posts.
   - Call `getInboxUnreadCount` (`profileId`) to flag inbox backlogs.
4. Call `listAdsAlerts` to catch billing or policy disapprovals on client ad accounts.
5. Output a **Client Health Matrix** sorted from most urgent (Red) to healthy (Green):
   `| Client Profile | Accounts (Healthy/Total) | Failed Posts | Unread Inbox | Ad Alerts | Status | Recommended Owner Action |`
6. Never write, publish, or reply across client profiles during this audit. Ask me which single client `profileId` we should drill into next.
```

---

## Expected Draft-and-Confirm Safety Flow

1. This audit is **strictly read-only** across all profiles.
2. For agencies that want hard technical isolation per client engagement, generate **profile-scoped Zumpo API keys** (`scope: profile_ids`) so an agent assigned to Client A physically cannot read or mutate Client B -- enforced at the API auth layer, not just in the prompt!
3. Any subsequent remediation (e.g., retrying a failed post on one client) triggers Zumpo's `review_url` panel approval showing the exact target client account before execution.

---

## Pro Tips

- **Enforce profile-scoped keys for client-facing agents:** Never hand an agency-wide key to a single-client automation; scope keys to the exact client `profileId`.
- **Prevent silent token expiration:** Flag accounts whose OAuth token expires within 7 days from `getAllAccountsHealth` so account managers send a fresh Zumpo connect link before a Friday campaign fails.
- **Standardize client naming:** Prefix profiles consistently (e.g., `[Retainer] Acme Corp`) so sorting and grouping work cleanly across 50+ accounts.
