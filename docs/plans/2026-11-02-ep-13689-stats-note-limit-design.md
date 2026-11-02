# EP-13689 — Raise the "Poznámka" limit on Zmluva a štatistiky to 10 000 characters

- **Story:** EP-13689 — *SEAS - Zákazky - Zväčšenie limitu poľa „Poznámka" v Zmluva a štatistiky (5000 → 10000 znakov)*
- **Dev Sub-task:** EP-13692
- **Test Sub-task:** EP-13693
- **Epic:** EP-11898 (SEAS - SLA_26)

## Problem

The *Poznámka* field in *Zákazky → Zmluva → Zmluva a štatistiky → Demand management* is
capped at 5000 characters and the business needs 10 000.

The 5000 limit exists only as the database column `procurement.stats_note VARCHAR(5000)`
(changesets EP-4717 and EP-4760). The textarea in `agreementAndStatistics.html` has no
`maxlength` and `Procurement.statsNote` has no length or `@Size` — so today an over-long text
is stopped by the database, not by the UI.

## Changes

### 1. Widen the column

New changeset file `src/main/sql/2.11.0/db.changelog-EP13692.xml`, included from
`db.changelog-master.xml`. Author `m.bijalko`, one `modifyDataType` on
`procurement.stats_note` to `VARCHAR(10000)` — the same shape as the earlier EP-4717 /
EP-4760 widenings.

Widening is non-destructive, so notes saved before the change stay intact.

### 2. Cap the textarea

`maxlength="10000"` on the *Poznámka* textarea in
`app/views/procurement/contractPhase/agreementAndStatistics.html`. The browser then stops
accepting text at the limit, so an over-long note never reaches the database.

## Not changed

- The entity, services and REST layer — the field is a plain `String`, nothing validates it.
- `finalStatistics.html` has the same textarea, but no route or script references it (only the
  language files do), so it is left alone.
- No new UI: no counter, no message.

## Risk

`VARCHAR(10000)` is up to ~40 KB per row at 4 bytes per character, and MySQL limits the whole
row to 65 535 bytes. `procurement` is a wide table, so the migration may fail with
*Row size too large*. This cannot be checked without database access.

If it fails on the test environment, the fallback is `TEXT`: the column no longer counts
toward the row limit, and the 10 000 limit is then held by the textarea only.

## Verification

On the test environment, in *Zmluva a štatistiky*:

1. The migration runs without error.
2. Paste 10 000 characters into *Poznámka*, save, reload the screen — the full text is shown.
3. Paste more than 10 000 characters — the extra text is not added.
4. A tender with a note saved before the change still shows and edits it without loss.
