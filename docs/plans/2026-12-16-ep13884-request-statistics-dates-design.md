# EP-13884 — Termín spracovania a Dátum vybavenia v štatistikách požiadaviek

**Story:** EP-13884 · **Dev Sub-task:** EP-13886 · **Test Sub-task:** EP-13887
**Commit pair:** `feat(EP-13884, EP-13886): …`

## Goal

Add two new variables to the **Identifikačné premenné** group of the request ("Požiadavky",
CPS domain = 9) statistics: **Termín spracovania** (processing deadline) and
**Dátum vybavenia** (resolution date). They behave like every other identification variable —
selectable, movable between chosen variables, reorderable, rendered as their own output column.

## Decisions

- **Dátum vybavenia is derived read-only from the activity log** (approach A) — no new column,
  no Liquibase. The ticket names the source as "z aktivít".
- ZFK requests already appear as their own rows in the domain-9 report (row query
  `SELECT id … FROM external_request` has no `kind`/`status` filter), so **AC 13 needs no
  row-population change** — only correct per-row value derivation.

## Server design

### Termín spracovania (plain date column)
`external_request.processing_deadline` (entity `ExternalRequest.processingDeadline`).
```sql
SELECT id, processing_deadline FROM external_request WHERE id IN (#);
```

### Dátum vybavenia (state-transition date, gated on current status)
No `resolved_date` column exists. The resolution timestamp lives only in
`external_request_activity`, whose `type` column stores the raw status code of the transition
(103 = Vybavená CPS/OvZP, 203 = Vybavená ZFK). `last_status_change` is overwritten on every
transition and must NOT be used.
```sql
SELECT er.id,
       (SELECT MAX(a.creation_datetime)
          FROM external_request_activity a
         WHERE a.external_request_id = er.id
           AND a.type = er.status)
  FROM external_request er
 WHERE er.id IN (#)
   AND er.status IN (103, 203);
```
- `er.status IN (103,203)` → value only for currently-resolved requests; not-resolved /
  cancelled rows drop out → empty cell (AC 7, 9, 14).
- `a.type = er.status` → the resolution activity matching the row's current resolved status;
  ZFK (own row, status 203) gets its own date, the original (status 103) keeps its own (AC 13).
- `MAX(...)` is a safety net; a request reaches Vybavená at most once, and a return-for-completion
  does not add a resolution activity, so the resolve date is unaffected (AC 8).

## Files to change (6; no new file, no Liquibase, no sk/en/hr)

**Server**
1. `StatisticsField.java` — two new `Identificator` enum values:
   `externalRequestCpsProcessingDeadline`, `externalRequestCpsResolvedDate`.
2. `StatisticsService.initializeExternalRequestCpsFieldList()` — two entries appended to the
   `identificators` group, `readableName` = "Termín spracovania" / "Dátum vybavenia".
3. `StatisticsService.getFormattedValue(...)` — add both identifiers to the date `case` block.

**Client**
4. `constants.js` (CPS identification block) — two identifier strings, exactly matching the
   server enum names.
5. `codebookGenerator.js` (`statisticsField` CPS block) — two labels: `'Termín spracovania'`,
   `'Dátum vybavenia'`.

Identifiers are English-only; the Slovak strings are label/header values only.

## Verify first during implementation

- Confirm the ZFK → Vybavená transition writes an activity row with `type = 203` (103 is already
  confirmed via `ExternalRequestDao.RP_DECISION_ACTIVITY_TYPES`). Linchpin for AC 13.
- Confirm the CPS sqlQuery-field dispatch (`getExternalRequestCpsStatisticsFieldByIdentificator`
  / sqlFields path) picks up the two new sqlQuery fields.

## Testing (performed by Claude in the running app)

Generate the Slovak acceptance checklist (`acceptance-test-checklist`) and drive it in the
built-in browser against the running app, with seeded requests covering: empty deadline;
never-resolved; returned-then-resolved; resolved-then-cancelled; a ZFK request resolved and in
mid-states; plus untouched existing reports, the Filtrované roky filter, and the other stats tabs
(AC 1–14).
