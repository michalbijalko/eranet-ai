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
| Equal approve/reject button width in request notification emails | EP-13282 | EP-13283 |
| Processing deadline and resolution date in request statistics | EP-13884 | EP-13886 |
| Fix: format processing deadline / resolution date as dates in statistics Excel export | EP-13884 | EP-13889 |
| Financial limit for sub-threshold contract attribute on external requests | EP-13566 | EP-13567 |

<!-- Add a row per ticket pair as work arrives. -->

---
*Maintained as new EP tickets are picked up.*
