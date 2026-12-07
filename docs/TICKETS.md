# Jira Ticket Mapping

**Project key:** `EP` (commit ticket prefix `EP-XXXX`)

This file is the source of truth for the **Story → Dev ticket pairing** used in commits.
Look up the correct pair here **before every code commit**. Referenced from `CLAUDE.md`.

## Commit Rules (quick reference)

- Format: `feat|fix(STORY, DEV): description`
  - **Story ticket first**, **Dev ticket second**.
  - **Never** put the Epic in the first slot.
- One ticket's work per commit — never mix tickets.
- Simple, human-readable messages — no phase numbers or internal codes.

Example:
```
feat(EP-12688, EP-12689): add contract type enum to procurement form
fix(EP-13001, EP-13002): correct supplier qualification date validation
```

## Story → Dev ticket mapping

| Feature | Story | Dev |
|---|---|---|
| New predefined offer requirement "Informačný list" for IRA and OVS | `EP-13669` | `EP-13670` |
| Bug: deadlines and declaration not saved when sending the Outlook task fails | `EP-13669` | `EP-13672` |
| Export of procurement and application attachments to ZIP (system administrator) | `EP-13684` | `EP-13685` |
| Applications export opened to internal users with access to the procurement | `EP-13870` | `EP-13872` |
| Support: send the Dopyt result also to suppliers who submitted an offer without receiving a call (single ticket, no Dev sub-task — commit as `fix(EP-13731): ...`) | `EP-13731` | — |

<!-- Add a row per ticket pair as work arrives. -->

---
*Maintained as new EP tickets are picked up.*
