# EP-13684 — Export of procurement and application attachments to ZIP (system administrator)

**Story:** `EP-13684` · **Dev sub-task:** `EP-13685` · **Epic:** `EP-13683` (ZSD - PQQ - export)
**Commit format:** `feat(EP-13684, EP-13685): <description>`
**Status:** design approved in brainstorming with the user (2026-10-28), revised 2026-10-29 after implementation planning.
**Implementation plan:** `docs/plans/2026-10-28-EP-13684-applications-export-plan.md`

## Goal

On the "Prihláška a žiadosti" screen add an **"Export prihlášok"** button, visible only to the
system administrator and active only after the offer deadline. One click synchronously streams a
single ZIP with the procurement's published tender documents and every applicant's application
attachments, in the folder structure defined in the ticket.

```
ID_<procurementId>_export_prihlasky.zip
├── parovanie.csv
├── Sutazne podklady_ID_<procurementId>/        flat, published buyer documents
└── Uchadzaci_ID_<procurementId>/
    └── <supplier business name>/
        ├── 1/ … N/                              one folder per application requirement (also when empty)
```

## Decisions

| Topic | Decision |
|---|---|
| "Superadmin" | Does not exist as a role. Use `SystemUserGroupType.systemAdministrator` (DB group). Client: `$root.isSystemAdmin()`. Server: `getCurrentUser().isInRole(...)` in the method body (role annotations cannot express it). |
| Tender documents | All buyer-owned attachments of the procurement (main tender documents, requests, per-requirement buyer documents, item attachments, `ParticipantCondition` attachments) where `publicSharing`, `sharing` or `sharingForInviting` equals **1** at export time. Value 2 is ignored (never auto-converted). Soft-deleted files are excluded. `Addendum` files are **not** exported (uploaded by suppliers only). |
| Where the export applies | Procurements whose basic setting "Účasť dodávateľa v súťaži len na základe podania prihlášky" (`Procurement.askForParticipationApplication`) is on, not a list of procurement types. In ZSD that setting exists only for IRA and Obchodná verejná súťaž (not for Užšia súťaž / Rokovacie konanie / Priame rokovacie konanie, Verejná súťaž, Dopyt, Prieskum trhu, Opätovné otváranie). The server enforces the same condition. |
| "After the deadline" | Harmonogram identificator `OfferReceiving` (`HarmonogramInProcurement.deadlineDatetime`) is in the past by **server time**, checked on the server as well as in the UI. Both ZSD types with the setting have this deadline. If the procurement has no `OfferReceiving` entry the export is refused (fail closed). No per-type deadline mapping. |
| Applicants | Every application the screen lists: delivered (`deliveryDatetime != null`) **or** entered by the buyer (`type = TYPE_BY_BUYER`). Supplier drafts without a delivery date are excluded. Same rule as `ParticipationApplicationService.java:426` and the on-screen filter (confirmed by the user). |
| Audit | New table `audit_log`, ported **identically from `origin/master`** (see below). One row per started export. |
| Approach | One synchronous endpoint streaming the ZIP (no prepare/download two-step, no background job). |
| Transport (client) | Raw `XMLHttpRequest` with the Bearer token, not `$http`: the global interceptor would log the user out on a 403 and show a generic error on a blob 400. |
| `ID_XXXX` | The plain procurement id (e.g. `ID_5464`), not `fileNumber`, not the client's `ID-0123` format. |
| `parovanie.csv` | UTF-8 with BOM, `;` delimiter, CRLF, **with a header row** `cislo;nazov_poziadavky`. Written even when there are no requirements. A requirement text starting with `=`, `+`, `-`, `@`, TAB or CR gets a leading `'` so Excel does not evaluate it as a formula. |
| Empty folders | Written as ZIP directory entries. **No `.keep` files** (AC 14 says the folder stays empty). |
| Button | Visible and disabled with a tooltip before the deadline (not hidden). Texts: button "Export prihlášok", tooltip "Export je dostupný až po uplynutí lehoty na predkladanie ponúk.", empty-export message from the ticket. |

## Server design

New class `ParticipationApplicationExportService` (`@Stateless` REST resource following the
`CompanyStarredProcurementService` pattern: `BaseService` subclass, `getSecurityContext()` override),
registered in `ApplicationConfig.addRestResources`. Not added to `ProcurementService`.

`GET sc/participationApplicationExport/{procurementId}`, `@OauthSecured`, `@TransactionTimeout(3600)`.

Order of work before any byte is streamed:

1. Current user is `systemAdministrator`, else `403`.
2. Procurement exists, else `404`.
3. `askForParticipationApplication` is on, else `400`.
4. `OfferReceiving` deadline exists and has passed (server time), else `400`.
5. At least one applicant or one published document exists, else `400` (message in the ticket, shown via a translation key).
6. Write the `audit_log` row (`entity = "Procurement"`, `entityId = procurementId`, new `AuditLogAction` value, author = current user, English `description`).
7. Return `StreamingOutput` with `application/zip`, `Content-Disposition` and `XXX-Eranet-FileName` headers.

Error responses carry a machine-readable code; the client translates it. The exact error body shape
and codes are defined in the plan.

File bytes are read one file at a time through `FileService.getDirectFileAsStreamById` (no direct DAO
calls) and copied in 256 kB chunks (same constant as `FileDownloadService`). All lists (applications,
requirements, file ids and names) are collected before streaming starts.

### ZIP content rules

- Write order: `parovanie.csv` → `Sutazne podklady_ID_X/` → `Uchadzaci_ID_X/`. Both folders always exist, even when empty (AC 15, 16).
- **Applicants:** `ParticipationApplication` of the procurement with `deliveryDatetime != null` or `type = TYPE_BY_BUYER`, regardless of acceptance.
- **Requirements:** `OfferConditionInProcurement` with `domain = 0` (application) and `inUse`, ordered by `orderNumber`. The folder number is the position 1..N (same as "P.č." in generated documents). A folder is created for every requirement.
- **Files per requirement:** `FileDescription` with `referencedType = ParticipationApplicationOfferConditionInProcurement` and domain `SupplierInput` or `SupplierInputRepair`, both into the same numbered folder.
- **Supplier folder name:** `Company.name` (fallback `ParticipationApplication.companyName` for buyer-entered applications). Characters `/ \ : * ? " < > |` → `_`, trailing dots/spaces trimmed, max ~120 chars, diacritics kept. Equal names get `(2)`, `(3)`. Empty result → `neznamy_dodavatel`.
- **File names:** `FileDescription.name` with the same sanitising. Collisions get `name (2).pdf`; comparison is case-insensitive (Windows/macOS extraction would merge them).
- Trimming trailing dots turns `..` into an empty name, which gets the fallback — no path traversal.
- A file whose content cannot be found is skipped with a warning in the server log.

### Pure helper classes (unit-testable with plain JUnit)

`ExportNameSanitizer`, `ZipEntryNameRegistry` (collision suffixes), `RequirementMappingCsvWriter`
(BOM, `;`, quoting of `;`, `"` and line breaks, formula-prefix neutralising). Exact package decided in the plan.

### `audit_log` port

Port **identically** from `origin/master` (the seas variant commit `a0c65eb87` has the same code in the
single-module layout this branch uses):

- `AuditLog`, `AuditLogDao`, `AuditLogService`, `AuditLogServiceImpl` (Slovak log line kept verbatim); `<class>` entry in `persistence.xml`.
- Liquibase changeset `src/main/sql/2.6.0/db.changelog-EP9790.xml`, **unchanged** (`id=create_audit_log_table`, `author=s.kacmarik`), plus the same `include` line in `db.changelog-master.xml`. Identity (id + author + path) must stay equal to `master` so merging never creates a second changeset. This is a deliberate exception to the `m.bijalko` author rule: it is a port, not a new changeset.
- Only addition: a new `AuditLogAction` value at the end of the enum (stored by name, so ordinal order only affects JSON). The seas variant also adds `PUBLISHED_ADDITIONALLY` as the 4th value, so a later merge has a trivial enum conflict.
- The existing mapping `@JoinColumn(name = "action_author")` (column is `action_author_id`) is **not** changed. Inserts work; reads through JPA likely fail. Report it as a separate bug.
- Before deployment check that the ZSD database does not already contain `audit_log`.

The audit row means "export started", not "export completed". It is written before the response, in a
transaction that commits when the endpoint method returns, so a failure while streaming does not remove it.
Denied attempts (steps 1–5) are not logged.

## Client design (AngularJS 1.5, ES5)

- `participationApplication.html` renders toolbar and table in two branches. The branch used for IRA and Obchodná verejná súťaž is the second one (the first is for types waiting for application opening, which do not have the setting in ZSD). Add the button inline in that branch (no partial: it is a single place), in the same row as "add application", in its own right-aligned `col-8` section (`btn btn-default pull-right`, as in `harmonogram.html`). The `shouldBeDisabled()` hide is moved from the whole row to the left section only, so the export button does not depend on it.
- `ng-if="$root.isSystemAdmin() && currentProcurement.askForParticipationApplication"`; `ng-disabled` until `offerReceivingDate.deadlineDatetime <= Clocks.getServerTime()` (both already available in `ParticipationApplicationController`), with a tooltip while disabled. The existing `isDayToOpen()` is left untouched (it uses another deadline).
- New method in `ParticipationApplications` service: raw `XMLHttpRequest` GET with `responseType = 'blob'` and the Bearer header, file name from `XXX-Eranet-FileName`, download through a hidden `<a download>` as in `exportExcelOnUrl`.
- While waiting set `$rootScope.fileDownloadInProgress = true` (existing "preparing" modal); clear it on success or error; keep the button disabled meanwhile. Do not touch `archiveDownloadRequestId`.
- Error bodies arrive as blobs: read them with `FileReader`, map the error code to a translation key and show it through the existing alert mechanism.
- New translation keys (English keys, Slovak values) in `scripts.no.min/langs/sk.js` and `en.js` together. No new JS files, so no `index.html`/Gruntfile registration.

## Acceptance criteria coverage

| AC | Where |
|---|---|
| 1–3 | Client button placement, role + setting check, deadline-based enabling |
| 4, 5 | Synchronous streaming endpoint, file name header |
| 6 | `RequirementMappingCsvWriter` |
| 7–10 | Tender document selection, flag check at export time, collision registry |
| 11–16 | Applicant folders, sanitising, per-requirement folders as directory entries, empty scenarios |
| 17 | Check 5 + error code + translation |
| 18 | `audit_log` row |

## Risks and items to verify

- Confirm in the ZSD database that `audit_log` does not exist yet and that no files exist in the unused free-form domain `ParticipantConditionSupplierInput` (SQL queries are in the plan; the user runs them).
- Memory/time: each BLOB is materialised by the MySQL driver, so peak memory is the largest single file. Measure on the largest real procurement. Undertow/proxy timeouts are not in the repo and must be checked on the environment. If it fails, background generation is a separate ticket.
- Verify by test that the audit row survives an exception thrown in the middle of streaming.
- Server has only JUnit 4.6 (no Mockito); the assembled ZIP is tested manually, helpers with JUnit.

## Out of scope

Background/asynchronous generation, a UI for reading the audit log, fixing the `AuditLog` author mapping,
`CompanyParticipantConditionInProcurement` files (offer, not application), per-type deadline mapping,
and any non-superadmin access.

## Delivery

One commit per repo with the same message `feat(EP-13684, EP-13685): …` (`publicERANET-server`,
`publicERANET-client`; checked-out branch confirmed before committing), and docs commits in the umbrella
repo. Every commit only after the user verified the behaviour in the running app (docs commits after the user's OK).
