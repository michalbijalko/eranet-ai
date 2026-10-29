# EP-13684 Applications export to ZIP (system administrator) - Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task
> (`executor-backend` takes section B, `executor-frontend` takes section F; they only share the API contract in section 2).

**Goal:** On the "Prihlaska a ziadosti" screen a system administrator can, after the offer deadline, click "Export prihlasok"
and receive one synchronously streamed ZIP with the published tender documents and every applicant's application attachments.

**Architecture:** One new REST resource streams the ZIP (`GET sc/participationApplicationExport/{procurementId}`). All lists are
collected into a plain `ExportPlan` before the first byte is written; file bytes are then read one file at a time through
`FileService`. Pure helpers (name sanitiser, entry-name registry, CSV writer) are unit-tested with JUnit 4.6. An `audit_log` table
ported unchanged from `origin/master` records every started export.

**Tech Stack:** Java 8 / Java EE 7 / EclipseLink / RESTEasy / WildFly / MySQL / Liquibase; AngularJS 1.5 (ES5), Bootstrap 3, angular-translate.

**Ticket:** story `EP-13684`, dev sub-task `EP-13685` (pair already in `docs/TICKETS.md:28`), epic `EP-13683` (never used in the commit).
**Commit string (one per nested repo, same text):** `feat(EP-13684, EP-13685): add system administrator export of applications to ZIP`
**Design (approved, decisions final; revised 2026-10-29 to match the decisions in section 8):** `docs/plans/2026-10-28-EP-13684-applications-export-design.md`

> **Source of requirements caveat.** The Atlassian MCP tools were not available in the planning session, so the Jira ticket itself
> was NOT read. Acceptance-criteria numbering below is taken from the design's "Acceptance criteria coverage" table (AC 1-18); align the
> numbering inside the ranges with the ticket when the acceptance checklist is generated. The Slovak wording of the button, the disabled
> tooltip and the AC 17 message was supplied by the user (section 8, decision 7).
> Updated 2026-10-29 with the user's decisions (section 8); the design document is already in sync.

Path shorthand used below:
`SRV/` = `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/`, `SQL/` = `publicERANET-server/src/main/sql/`,
`TST/` = `publicERANET-server/src/test/java/sk/innovis/eranetpublic/server/`, `CLI/` = `publicERANET-client/app/`.

---

## 1. Scope recap (from the design, updated 2026-10-29)

- Available only to `$root.isSystemAdmin()` (DB group `systemAdministrator`) for procurements whose basic setting "Účasť dodávateľa v súťaži len na základe podania prihlášky"
  (`Procurement.askForParticipationApplication`) is on. This is a setting, not a list of procurement types; in ZSD only IRA and Obchodná verejná súťaž have it. Enabled when the `OfferReceiving` deadline <= server time; no `OfferReceiving` entry means refused (fail closed); no per-type deadline mapping.
- Applicants = applications that are delivered (`deliveryDatetime != null`) or entered by the buyer (`type = TYPE_BY_BUYER`); supplier drafts without a delivery date are excluded (user-confirmed).
- ZIP: `ID_<id>_export_prihlasky.zip` containing `parovanie.csv`, `Sutazne podklady_ID_<id>/` (flat), `Uchadzaci_ID_<id>/<supplier>/<1..N>/`.
- Empty folders are ZIP directory entries (no `.keep`). Both top folders always exist.
- One `audit_log` row per started export (denied attempts are not logged).
- Out of scope: background generation, audit-log UI, fixing the `AuditLog.actionAuthor` mapping, `CompanyParticipantConditionInProcurement` files, per-type deadline mapping, `Addendum` files (uploaded by suppliers only).

---

## 2. API contract (the only coupling between B and F)

**Request:** `GET webresources/sc/participationApplicationExport/{procurementId}` with `Authorization: Bearer <token>`.
No body, no query parameters. `procurementId` is an Integer path parameter.

**Success (HTTP 200):**

| Header | Value |
|---|---|
| `Content-Type` | `application/zip` |
| `Content-Disposition` | `attachment; filename="ID_<procurementId>_export_prihlasky.zip"` |
| `XXX-Eranet-FileName` | `ID_<procurementId>_export_prihlasky.zip` (constant `FileService.HEADER_PROPERTY_FILENAME`, `FileService.java:86`) |

The body is streamed (chunked, no `Content-Length`). The audit row is already committed when the response starts.

**Errors** (body is JSON `{"content":"<code>"}`, i.e. `StringResponse`, `Content-Type: application/json`; the same `content` shape the
client `mainInterceptor` already reads for 400s, `mainInterceptor.js:67-79`):

| HTTP | `content` code | Condition |
|---|---|---|
| 403 | `not_system_administrator` | current user cannot be resolved or is not in group `systemAdministrator` |
| 404 | `procurement_not_found` | no such procurement or it is soft-deleted |
| 400 | `participation_application_not_required` | `Procurement.askForParticipationApplication` is not true (basic setting "Účasť dodávateľa v súťaži len na základe podania prihlášky" is off) |
| 400 | `application_deadline_not_passed` | no `OfferReceiving` harmonogram entry (fail closed, same code), entry without a deadline, or deadline > now (server time) |
| 400 | `nothing_to_export` | zero applicants (delivered or buyer-entered) AND zero shared tender documents (AC 17) |

Other failures: invalid/missing token -> `BearerFilter` returns an empty-body 403; unexpected error before streaming -> 500 (empty/other
body); failure while streaming -> aborted connection. The client treats any of these as the generic error.

**Client translation keys** (English keys, Slovak values; add to both `sk.js` and `en.js`, section F6):

| Key | Used for |
|---|---|
| `PARTICIPATION_APPLICATION_EXPORT_BUTTON` | button label |
| `PARTICIPATION_APPLICATION_EXPORT_BUTTON_DISABLED_TOOLTIP` | tooltip before the deadline |
| `PARTICIPATION_APPLICATION_EXPORT_ERROR_NOT_SYSTEM_ADMINISTRATOR` | `not_system_administrator` |
| `PARTICIPATION_APPLICATION_EXPORT_ERROR_PROCUREMENT_NOT_FOUND` | `procurement_not_found` |
| `PARTICIPATION_APPLICATION_EXPORT_ERROR_APPLICATION_NOT_REQUIRED` | `participation_application_not_required` |
| `PARTICIPATION_APPLICATION_EXPORT_ERROR_DEADLINE_NOT_PASSED` | `application_deadline_not_passed` |
| `PARTICIPATION_APPLICATION_EXPORT_ERROR_NOTHING_TO_EXPORT` | `nothing_to_export` (AC 17, text supplied by the user) |

The generic fallback reuses the existing key `ERROR_CTRL_F5_DEFAULT` (`sk.js:3225`, `en.js:3066`); no new generic key.
Verified: none of the new keys exist yet (grep `PARTICIPATION_APPLICATION_EXPORT` returns nothing in either file).

---

## 3. Resolved open items (with evidence)

**1. Buyer-owned tender documents (flat `Sutazne podklady_ID_X`).** No existing collector method returns the right set, so one new
method is added to `FileDescriptionCollector`, reusing its private builders.
- `getFindParamsForDefinition` non-supplier branch limits `Procurement` files to domain `Request` only (`FileDescriptionCollector.java:731`,
  supplier-only wider list at 733-738), so it misses `DocumentDefinition` (the main "Dokument - specifikacia od obstaravatela").
- `getFindParamsForParticipationPromptSending` (625-662) is closest but also includes `Procurement/ParticipantionApplication` (637), which is the
  internal "Priloha k zoznamu ziadosti o ucast" appendix / generated applications list (`codebookGenerator.js:525`, `context.js:378`,
  `participationApplications.js:306`) - not a tender document.
- `getByProcurementId` (245-415) additionally pulls supplier files, committee records, evaluation outputs - far too wide.
- Evidence of buyer-owned types: `FileService` supplier map marks read-only-for-supplier types with `false`
  (`FileService.java:168-190` Procurement, `215-217` OfferCondition/BuyerDocument, `159-166` ParticipantCondition/*).
  Precedent for "published tender docs" = `SharedDocumentsField.java:20` (`Procurement` + `DocumentDefinition` + sharing/public_sharing).

  **Exact set (all with `softDeleted = false`, procurementId = X):**

  | referencedType | referencedId | domain |
  |---|---|---|
  | `Procurement` | X | `DocumentDefinition`, `Request` |
  | `OfferCondition` (all `OfferConditionInProcurement` rows of X) | their ids | any (only `BuyerDocument` exists) |
  | `ProcurementItem` (all items of X) | their ids | any (`Attachment`) |
  | `ParticipantCondition` (all `ParticipantConditionInProcurement` rows of X) | their ids | any (Personal/Technical/Affirmation/Financial/Exclude) - included (user decision 5) |

  **AND** (`sharing = 1` OR `publicSharing = 1` OR `sharingForInviting = 1`). Value 2 ("when in process") never qualifies.
  Soft-delete exclusion is automatic: `FileService.findAllInternal` adds `softDeleted = false` when no soft-delete filter is present
  (`FileService.java:1231-1235`, `handleSoftDeletedFilter` 1733-1751). Do NOT use `findAllInternalWithSoftDeleted`.
  Excluded on purpose (user decision 5: addenda are uploaded only by suppliers, so they are not buyer-owned): `Addendum` files, `Procurement/AddendumDocument`, every other `Procurement` domain.

**2. `OfferConditionInProcurement.offerText` content.** Plain text, never HTML: DB `@Lob`/65535 (`OfferConditionInProcurement.java:62-65`); created
via `<input type="text">` (`offerConditions.html:186-193`), edited via `<textarea>` dialog (`changeOfferConditionText.html:11-15`), rendered with
`{{condition.offerText}}` (escaped, `offerConditions.html:109`), bulk-imported from Excel string cells (`OfferConditionInProcurementService.java:678-685`).
No server-side sanitising anywhere. It CAN contain line breaks (textarea, Excel), `;` and `"`.
Decision for `parovanie.csv`: write the text as-is; quote the field when it contains `;`, `"`, CR or LF; double inner quotes; keep embedded
line breaks inside the quotes (matches the design's writer spec). No HTML stripping.

**3. Server error convention and client display.**
- Server: no error-code DTO exists. Closest precedents: `WebApplicationException(Response.status(..).entity("ImportKzmNotFound").type("text/plain").build())`
  (`ProcurementItemService.java:614`) and the header warning `XXX-Eranet-Warning` (`HarmonogramInProcurementService.java:84,289`). The client
  `mainInterceptor` (400 branch, `mainInterceptor.js:67-79`) already expects JSON `{content: <code>}` and maps it through the codebook
  `errorCodeTranslations` (`codebookGenerator.js:283-289`, codes in `codebook.js:1459-1461`). Plan: throw
  `WebApplicationException` with `StringResponse(code)` (`dao/helpDto/StringResponse.java`) as JSON entity; extend the same codebook.
- **Trap found:** if the client used `$http`, the interceptor would (a) turn any 403 into `$rootScope.logged = false; $location.url('/')`
  (log the user out, `mainInterceptor.js:83-102`), (b) show the generic "Ctrl+F5" alert for a 400 because a blob body has no `.content`
  (`mainInterceptor.js:68`), (c) show "object not found" for 404. All three existing blob downloads in the client use a raw
  `XMLHttpRequest` for exactly this reason (`main.js:393-423` `exportExcelOnUrl`, `main.js:1017-1053`). The plan therefore uses raw XHR (approved by the user, decision 4).
- Codes and keys: see section 2.

**4. Where the export applies (setting, not type) and `OfferReceiving`.** The condition is the basic setting "Účasť dodávateľa v súťaži len na základe podania prihlášky",
`Procurement.askForParticipationApplication` (field `Procurement.java:768`, getter `getAskForParticipationApplication()` at 1707), not a procurement type. User-confirmed: in ZSD
the setting exists only for IRA (complex type 14) and Obchodná verejná súťaž (8); Užšia súťaž / Rokovacie konanie so zverejnením / Priame rokovacie konanie (complex type 15 in the
2019 list), Verejná súťaž (16), Dopyt, Prieskum trhu and Opätovné otváranie (RD) do not have it (the 2019 type list is the seven dropdown entries, `codebookGenerator.js:46-54`).
Code evidence: `participationApplication.js:110` hides the whole list for IRA/OVS when the setting is off, and `participationApplication.js:211` (`showParticipationNotification`) already reads the same flag.
Note: the reset logic in `basicSettings.js:457-461` only clears the flag for types outside {hearing with publishing, dialog/narrow/proposal competition, IRA/Business Public, one-round public
competition after 2019}, so the code itself does not forbid the flag elsewhere; ZSD's UI does not offer it there. That is why both sides test the flag value, not the type.
- Client button condition: `$root.isSystemAdmin()` and `$rootScope.currentProcurement.askForParticipationApplication` truthy (controller method `shouldShowApplicationsExport()`, F3); No procurement-type check is part of the condition.
- Server: `Boolean.TRUE.equals(procurement.getAskForParticipationApplication())`, otherwise 400 `participation_application_not_required` (check 3, before the deadline check).
- Deadline (user decision 3): `OfferReceiving` only, no per-type mapping. It is seeded for harmonogram domains 7 (Business Public: `2.0.6/db.changelog-EP1509.xml:5`, `Harmonogram.java:67`) and
  9 (IRA: `2.0.6/db.changelog-EP1459.xml:14`, `Harmonogram.java:68`); constant `HarmonogramInProcurement.HARMONOGRAM_IDENTIFICATOR_OFFER_RECEIVING` (`HarmonogramInProcurement.java:54`).
  If the procurement has no `OfferReceiving` entry the server fails closed with the existing 400 `application_deadline_not_passed` (no extra code or key). The client enables the button only when
  `$scope.offerReceivingDate` exists (`participationApplication.js:113-116`) and `deadlineDatetime <= Clocks.getServerTime()`.
- **View branch (user decision 2):** the first branch of the view (`participationApplication.html:29-151`) is wrapped in `shouldShowWaitForParticipationApplicationOpening()`
  (`participationApplication.js:102-107`), i.e. types waiting for application opening, which do not carry the setting in ZSD. IRA and Obchodná verejná súťaž render the second branch
  (`participationApplication.html:153+`). The partial is therefore included once, in the second branch; it is an `ng-include`, so adding it to the first branch later is a one-line change.

**5. `getCurrentUser()` with class-level `@OauthSecured` only.** Valid. `BearerFilter.filter` runs `checkTokenEranet` when
`classType.isAnnotationPresent(OauthSecured.class)` (`BearerFilter.java:140-146`) and installs a `SecurityContext` whose principal is the token's
`user_name` (`BearerFilter.java:214-258`). `BaseService.getCurrentUser()` (`BaseService.java:797-808`) reads `getSecurityContext()`, which returns
`null` unless the subclass overrides it (`BaseService.java:658-660`), so the `@Context SecurityContext` override from
`CompanyStarredProcurementService.java:37-48` is mandatory. `getCurrentUser()` returns `null` on any lookup failure, so null-check -> 403.
Groups: `SystemUser.systemUserGroupList` is a lazy `@OneToMany` (`SystemUser.java:117-119`); `isInRole` iterates it (`SystemUser.java:410`) and works because the
endpoint runs in a container transaction; same usage in `FileService.java:1719` and `BaseService.java:816`. The authority claim in the token
(`ROLE_*`) is not used; the DB group decides. The class-level annotation only proves a valid token, so every authenticated user reaches the method
body - the in-body check is the only gate.

**6. `FileService.getDirectFileAsStreamById`.** `public InputStream getDirectFileAsStreamById(final Integer id)`, `@PermitAll`, no explicit
`@TransactionAttribute` (REQUIRED) (`FileService.java:1317-1322`). Behaviour: `super.getEntityById(id)` -> `dao.find` (null if the description row is gone) ->
`checkIfFileSoftDeleted(null)` -> **NullPointerException** (`FileService.java:1719`), surfaced as `EJBException`; for a soft-deleted file it throws
`WebApplicationException(400)` for everyone except `systemAdministrator`, who passes (so soft-delete exclusion MUST come from the query, item 1). Then
`FileDao.getStreamById` (`FileDao.java:80-99`): `SELECT data FROM file WHERE id = ?`, returns `Blob.getBinaryStream()`, returns **null** when no row,
NPE-prone when the `data` column is NULL (`data.getBinaryStream()` on null), `WebApplicationException` on SQL error.
Transactions: the endpoint's transaction commits when the resource method returns, before `StreamingOutput.write` runs (this is also why the audit row
survives a mid-stream failure). Each call from `write` starts and commits its own short transaction; precedent: `FileDownloadService.writeFileToOutputStream`
calls the stateless `fileDao.getStreamById` inside `StreamingOutput.write` (`FileDownloadService.java:363-381, 466-492`). The Connector/J `Blob` is fully
in memory, so the stream stays readable after that transaction ends. `getCurrentUser()` inside `FileService` uses its own `@Context SecurityContext`, which
is still bound during `write`; if it were not, `getCurrentUser()` swallows the error and the check short-circuits for non-deleted files (only log noise,
"Chyba pri citani pouzivatela"). Handling in the streamer: wrap each file in `try/catch (RuntimeException)`, treat a null stream as missing,
call `putNextEntry` only after a stream was obtained, log a warning and skip. Fallback if the log noise is a problem: `getDirectFileAsStreamByIdSoftDeleted`
(`FileService.java:1324-1327`, no description lookup) is safe because the id list is already filtered; not used by default (design says the non-"SoftDeleted" one).

**7. Download-progress modal.** `index.html:50` shows `#downloadProgress` while `$root.fileDownloadInProgress || $root.fileDownloadInProgressInPublic`.
`downloadProgress.html` shows "preparing" (striped bar) while `$root.archiveDownloadRequestId === undefined` and "prepared + Download button" otherwise.
`archiveDownloadRequestId` is set only in `fileDescriptions.js:1002` and `publicLists.js:126`, and reset only in `cleanupAfterZipDownload`
(`main.js:1051`) / the public variant (`main.js:1012`); the prepare error path also calls `cleanupAfterZipDownload()` (`fileDescriptions.js:1007-1010`).
So after any completed earlier ZIP download the id is `undefined` and our use shows "preparing". The only stale state is an abandoned "prepared"
modal (flag true, id defined); the export button is disabled while `$root.fileDownloadInProgress` is true, so we never start in that state. The export code
must never touch `archiveDownloadRequestId` and must set `fileDownloadInProgress = false` in every end path. Text: `DOWNLOAD_FILE_PREPARING` = "Subor sa pripravuje..." (`sk.js:3154`).

**8. ZSD database check (`audit_log`, `ParticipantConditionSupplierInput`).** NOT performed: it would require reading `configS.bat`, which holds the DB
credentials, into tool output. Left as a user/deploy step. Read-only queries to run before deployment:
```sql
SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name = 'audit_log';
SELECT id, author, filename FROM DATABASECHANGELOG WHERE id = 'create_audit_log_table';
SELECT COUNT(*) FROM file_description WHERE referenced_type = 'ParticipationApplication'
  AND domain = 'ParticipantConditionSupplierInput' AND soft_deleted = 0;
```
If `audit_log` or the changelog row already exists, stop and decide before deploying (the Liquibase run would fail on "table exists"). A non-zero count in the last
query means applicants have files in the unused free-form domain that this export does not include (design, risk list).

---

## B. Backend slice (`publicERANET-server`, executor-backend)

Build and test with **JDK 8** (`JAVA_HOME` at JDK 8; JDK 21 crashes the EclipseLink static weaver). 11 steps.

### B1. Port the `audit_log` table, entity, DAO and service (identical to `origin/master`)
Run inside `publicERANET-server` (do not run `git add/commit`):
```bash
mkdir -p src/main/sql/2.6.0
git show origin/master:src/main/sql/2.6.0/db.changelog-EP9790.xml > src/main/sql/2.6.0/db.changelog-EP9790.xml
git show origin/master:eranet-dao/src/main/java/sk/innovis/eranetpublic/server/dao/AuditLogDao.java > src/main/java/sk/innovis/eranetpublic/server/dao/AuditLogDao.java
git show origin/master:eranet-domain/src/main/java/sk/innovis/eranetpublic/server/dto/AuditLog.java > src/main/java/sk/innovis/eranetpublic/server/dto/AuditLog.java
git show origin/master:public-eranet-api/src/main/java/sk/innovis/eranetpublic/server/service/AuditLogService.java > src/main/java/sk/innovis/eranetpublic/server/service/AuditLogService.java
git show origin/master:public-eranet/src/main/java/sk/innovis/eranetpublic/server/service/AuditLogServiceImpl.java > src/main/java/sk/innovis/eranetpublic/server/service/AuditLogServiceImpl.java
```
Master is multi-module (`eranet-dao`, `eranet-domain`, `public-eranet-api`, `public-eranet`); our branch is single-module, so only the destination changes. Package
names are identical. The seas commit `a0c65eb87` carries the same code (whitespace differs, plus `PUBLISHED_ADDITIONALLY`); use master's text.

- **Changeset unchanged:** `id=create_audit_log_table`, `author=s.kacmarik` (deliberate exception to the `m.bijalko` rule - this is a port).
  Verify byte identity: `git rev-parse origin/master:src/main/sql/2.6.0/db.changelog-EP9790.xml` must equal `git hash-object src/main/sql/2.6.0/db.changelog-EP9790.xml`.
- **Include line** in `SQL/db.changelog-master.xml`: append **at the end, immediately after**
  `<include file=".\2.4.0\db.changelog-EP9719.xml" relativeToChangelogFile="true"/>` and before `</databaseChangeLog>` (our file has no 2.5/2.6 entries; changesets run in file
  order and this one only needs `system_user`, which exists):
  `	<include file=".\2.6.0\db.changelog-EP9790.xml" relativeToChangelogFile="true"/>` (tab-indented, backslash style like the neighbours; master's line at `db.changelog-master.xml:766`).
  Note: `a0c65eb87` used path `2.8.0/`, master uses `2.6.0/`. We follow master (the identity the user asked for).
- **`persistence.xml`:** add `<class>sk.innovis.eranetpublic.server.dto.AuditLog</class>` after the `...dto.JmsMessage</class>` line (`META-INF/persistence.xml`, just before `<validation-mode>`).
  An unlisted entity only fails at deploy (`app-foundation`).
- Keep master's Slovak log string in `AuditLogServiceImpl` verbatim (port; user decision 9).
- **Verify:** compile; hash check above; `git diff --stat` shows 5 new files + 2 edited (changelog-master, persistence.xml).

### B2. New `AuditLogAction` value
Edit `SRV/dto/AuditLog.java`: append one constant at the **end** of the nested enum `AuditLog.AuditLogAction`
(`DELETE, SOFT_DELETE, RECOVER_SOFT_DELETE` -> add `, APPLICATIONS_EXPORT_STARTED`). Stored by name (`@Enumerated(EnumType.STRING)`), so ordinal only affects the
`@JsonValue`. The seas variant adds `PUBLISHED_ADDITIONALLY` as 4th, so a later merge is a trivial enum conflict. Do not touch the `action_author` mapping (separate bug).
**Verify:** `git diff` of this file against master is exactly that one line.

### B3. Pure helpers with tests first (TDD) - package `sk.innovis.eranetpublic.server.service.export`
Create tests under `TST/service/export/` first, see them fail, then implement in `SRV/service/export/`. JUnit 4.6 (`org.junit.Test`, `org.junit.Assert`); no Mockito.

**`ExportNameSanitizer`** (final class, static methods)
- `String sanitizeFolderName(String raw, String fallback)` and `String sanitizeFileName(String raw, String fallback)`.
- Rules: null/blank -> fallback; replace `/ \ : * ? " < >` `|` and control chars (< 0x20) with `_`; trim whitespace; strip trailing dots and spaces; result empty -> fallback (this
  alone neutralises `.`/`..`); keep diacritics; max length 120 (`MAX_NAME_LENGTH`). For file names, truncate the base name and keep the extension (last `.` within the final 10 chars). Re-strip trailing dots/spaces after truncation.
- Tests (`ExportNameSanitizerTest`): each illegal char -> `_`; diacritics kept (`"Ludovit Stur s.r.o."` with Slovak letters keeps letters, trailing `.` removed); `null`, `""`, `"   "`, `"."`, `".."`, `"..."` -> fallback;
  `"../../etc"` contains no `/` or `\`; 200-char folder name -> length 120; 200-char base + `.pdf` -> length <= 120 and ends with `.pdf`; control char/newline -> `_`.

**`ZipEntryNameRegistry`** (instance, one per export)
- `String uniqueFolderName(String parentPath, String name)` and `String uniqueFileName(String parentPath, String name)`; internal `Set<String>` of
  `(parentPath + name).toLowerCase(Locale.ROOT)`; one set for files and folders so they cannot collide.
- First use returns the name unchanged; collision -> `name (2)`, `name (3)`... For files the suffix goes before the extension (`report (2).pdf`); loop until the candidate itself is free (handles a pre-existing `a (2).pdf`).
- Tests (`ZipEntryNameRegistryTest`): first unchanged; second `(2)`, third `(3)`; case-insensitive (`A.pdf` then `a.PDF` -> `a (2).PDF`); diacritic case (`Sastny` vs lower-case Slovak `s`-caron variant collide); no extension (`report` -> `report (2)`);
  pre-registered `a (2).pdf` then two `a.pdf` -> `a.pdf`, `a (3).pdf`; same name in different parent paths is not suffixed; folder vs file with the same name collide.
- Existing collision code to NOT copy: `FileDownloadService.resolveNameConflict` (505-523) is case-sensitive and path-keyed on `HashMap`; ours must be case-insensitive (Windows/macOS extraction merges names).

**`RequirementMappingCsvWriter`** (final class, static)
- `byte[] toBytes(List<String> requirementTexts)` = UTF-8 BOM (`EF BB BF`) + `toText(...)` encoded as UTF-8; `String toText(List<String>)` for tests.
- Format: header `cislo;nazov_poziadavky` + CRLF; then one `N;text` row per requirement (N = 1..), each ending CRLF; delimiter `;`; null text -> empty field; header written even for an empty list.
  Each text field goes through two steps in this order: (1) formula neutralisation (user decision 8): if the text starts with `=`, `+`, `-`, `@`, TAB or CR, prefix a single `'`; (2) quoting: the field is quoted when it contains `;`, `"`, `\r` or `\n`, inner `"` doubled. The generated number column and the header are never prefixed.
- Tests (`RequirementMappingCsvWriterTest`): first three bytes are the BOM; header line exact; numbering from 1; CRLF after every row; plain text unquoted; `a;b` -> `"a;b"`; `say "hi"` -> `"say ""hi"""`; LF and CRLF inside text stay inside quotes; empty list -> BOM + header only; non-ASCII round-trips as UTF-8; null -> empty field.
  Formula cases: one test per trigger character (`=a`, `+a`, `-a`, `@a`, TAB + `a`, CR + `a`) -> field starts with `'` (the CR case is also quoted afterwards); the prefix is added only for the first character (`a=b`, `a-b`, a leading space are unchanged); normal text gets no `'`; neutralisation then quoting (`=a;b` -> `"'=a;b"`); text already starting with `'` is not prefixed twice; the number column is never prefixed.

**Run:** `mvn -q -DfailIfNoTests=false -Dtest=ExportNameSanitizerTest,ZipEntryNameRegistryTest,RequirementMappingCsvWriterTest test` (restrict with `-Dtest`:
the existing `src/test/java/test/TestWs.java` matches surefire's default `Test*.java` pattern and has two `@Test` methods that must not run). Expected: all green.

### B4. Value classes `ExportEntry` and `ExportPlan` (`SRV/service/export/`)
- `ExportEntry` (immutable): `String path` (ZIP entry name; ends with `/` for a directory), `Integer fileDescriptionId` (null for directories); factories `directory(path)`, `file(path, id)`, `isDirectory()`.
- `ExportPlan` (immutable): `byte[] mappingCsv`, `List<ExportEntry> entries` (write order), `int applicantsCount`, `int tenderDocumentsCount`, `boolean isEmpty()` (both counts 0), `int fileCount()`.
- No JPA entities inside (the plan is consumed after the transaction has ended). **Verify:** compiles; no unit test needed (data holders).

### B5. New collector method for the tender-document set (`SRV/service/logic/FileDescriptionCollector.java`)
Add `@PermitAll public FindResult<FileDescription> getSharedTenderDocumentsByProcurementId(final Integer procurementId)`, modelled on
`getFindParamsForParticipationPromptSending` (`FileDescriptionCollector.java:625-662`) and reusing the private builders `getQueryFoProcurementItems` (883),
`getQueryForParticipantConditionInProcurements` (891), `getQueryForOfferConditionInProcurements` (899):
1. `ids = Arrays.asList(procurementId.toString())`.
2. OR of: items filter, participant-condition filter, offer-condition filter (any may be `null`; skip nulls like lines 646-651), and a new
   `Procurement` filter: `QueryFilter.getAnd(getEqual(referencedType, Procurement.FILE_REFERENCED_TYPE_NAME), getIn(referencedId, ids), getIn(domain, Arrays.asList(Procurement.FILE_DOMAIN_DOCUMENT_DEFINITION, Procurement.FILE_DOMAIN_REQUEST)))` (pattern of lines 635-640).
3. AND `QueryFilter.getOr(getEqual(PROPERTY_NAME_SHARING, FileDescription.SHARING_TURNED_ON), getEqual(PROPERTY_NAME_PUBLIC_SHARING, FileDescription.PUBLIC_SHARING_TURN_ON), getEqual(PROPERTY_NAME_SHARING_FOR_INVITING, FileDescription.SHARING_FOR_INVITING_TURN_ON))`
   (overloads: `Integer`, `Short`, `Short`; existing usage at lines 759/763).
4. `return fileService.findAllInternal(FindParameters.getWithFilter(anyDefinitionDocument, sharedInAnyWay));` (adds `softDeleted = false`; no paging -> all rows).
Keep a one-line comment stating the intent (buyer-owned tender documents, shared in at least one way). **Verify:** compiles; manual check in B10 against a procurement with known shared/unshared/soft-deleted files.

### B6. Planner EJB `ParticipationApplicationExportPlanner` (`SRV/service/export/`)
`@Stateless` plain EJB (no `@Path`), method `ExportPlan buildPlan(Procurement procurement)` split into small named methods. Uses only service-layer calls (no DAO):
- `loadApplicants(id)`: `participationApplicationService.findAllInternal(FindParameters.getWithFilter(getEqual(PROPERTY_NAME_PROCUREMENT_ID, id), QueryFilter.getOr(getNonNull(PROPERTY_NAME_DELIVERY_DATETIME), getEqual(PROPERTY_NAME_TYPE, ParticipationApplication.TYPE_BY_BUYER))).withoutFiles())`
  = delivered OR entered by the buyer: the rule at `ParticipationApplicationService.java:426` and the on-screen filter `participationApplications.js:78-98` (confirmed by the user). Supplier drafts without a delivery date are excluded. Sort by application id in Java.
  **Executor warning (swapped names):** in that client filter the local variables `typeByBuyer` / `typeBySupplier` are SWAPPED relative to the server constants (server `TYPE_BY_SUPPLIER = 0`, `TYPE_BY_BUYER = 1`;
  client `Codebook.PARTICIPATION_APPLICATION_DOMAIN_FIRST = 0` is assigned to `typeByBuyer`). Use the server constants only; do not copy the client variable names or values.
- `loadApplicationRequirements(id)`: `offerConditionInProcurementService.findAllInternalSimple(...)` with `procurementId = id`, `domain = OfferConditionInProcurement.DOMAIN_APPLICATION` (0), `inUse = true`
  (filters as in `CompanyInProcurementService.java:2374-2377`); sort by `orderNumber`, then id (the UI order, `offerConditionInProcurements.js:67`). Folder number = 1-based position.
- `loadApplicationFiles(applications)`: (a) `participationApplicationOfferConditionInProcurementService.findAllInternal(<participationApplicationId IN appIds>.withoutFiles())` to map `paocipId -> (applicationId, offerConditionInProcurementId)`
  (`ParticipationApplicationOfferConditionInProcurement.java:29-30`); (b) `fileService.findAllInternal` with `referencedType = ParticipationApplicationOfferConditionInProcurement.FILE_REFERENCED_TYPE_NAME`, `referencedId IN paocipIds`,
  `domain IN (SupplierInput, SupplierInputRepair)` (constants lines 26-27); build the IN lists with `QueryFilter.getIn(field)` + `addFilterValue` (as `createInFilter`, `FileDescriptionCollector.java:1024-1040`).
  Group by (applicationId, requirementId); sort files by file id.
- `loadTenderDocuments(id)`: `fileDescriptionCollector.getSharedTenderDocumentsByProcurementId(id).getItems()`, sort by file id.
- Naming: supplier folder = `application.getCompany() != null ? company.getName() : application.getCompanyName()` -> `ExportNameSanitizer.sanitizeFolderName(name, "neznamy_dodavatel")`;
  file name = `name`, else `caption`, with `.html` appended for `FileDescription.TYPE_INTERNAL` (mirrors `FileDownloadService.getFileName`, 494-503, but WITHOUT `TextNormalizerService`, which strips diacritics) -> `sanitizeFileName(..., "subor")`.
  All uniqueness through one `ZipEntryNameRegistry`.
- Layout constants (Slovak literals are ticket-mandated): `"parovanie.csv"`, `"Sutazne podklady_ID_" + id + "/"`, `"Uchadzaci_ID_" + id + "/"`, supplier `<name>/`, requirement `<N>/`.
- Entry order: mapping csv (kept as `ExportPlan.mappingCsv`) -> directory `Sutazne podklady_ID_X/` -> its files -> directory `Uchadzaci_ID_X/` -> per supplier: directory `<supplier>/`, then per requirement directory `<N>/` (written even when empty) followed by its files.
- `applicantsCount` = applicants size; `tenderDocumentsCount` = tender document list size.
- Annotate nothing with a transaction timeout here; it runs inside the resource transaction.
**Verify:** compiles; covered end-to-end in B10.

### B7. `ExportZipStreamer implements StreamingOutput` (`SRV/service/export/`)
Constructor `(ExportPlan plan, FileService fileService, org.slf4j.Logger logger)`; constant `COPY_BUFFER_SIZE_BYTES = 262144` (same 256 kB value as `FileDownloadService.java:47`, which is private).
`write(OutputStream)` pattern from `FileDownloadService.getStreamingOutputForArchive` (363-381): `try (ZipOutputStream zip = new ZipOutputStream(output))`, write the csv entry, then iterate entries:
- directory: `putNextEntry(new ZipEntry(path))` + `closeEntry()` (precedent 443-462; no `.keep` files).
- file: `try { in = fileService.getDirectFileAsStreamById(id) } catch (RuntimeException e) { warn; continue }`; `in == null` -> `logger.warn("Skipping file {}: content not found")`, `continue`; only then `putNextEntry`, copy in 256 kB chunks (loop of `FileDownloadService.java:482-484`), `closeEntry()`; close `in` with try-with-resources.
- `IOException` from the response stream (client abort) propagates. Finish with `zip.flush()`.
Short comments only. **Verify:** compiles; exercised in B10.

### B8. REST resource `ParticipationApplicationExportService` (`SRV/service/ParticipationApplicationExportService.java`)
Pattern: `CompanyStarredProcurementService.java:27-48` (class annotations `@Path("sc/participationApplicationExport")`, `@Produces(MediaType.APPLICATION_JSON)`, `@OauthSecured`, `@Stateless`, `extends BaseService<ParticipationApplication>`,
`@Context SecurityContext sessionContext`, `getSecurityContext()` override). No DAO is injected and `setDao` is not called (precedent for a DAO-less subclass: `FileDescriptionCollector extends BaseService`).
Inject via `@EJB`: `ProcurementService`, `HarmonogramInProcurementService`, `ParticipationApplicationExportPlanner`, `FileService`, `AuditLogServiceImpl` (same injection type as the seas precedent in `ProcurementService`, commit `a0c65eb87`).
Do NOT add a role annotation (design: the group is checked in the body).

```java
@GET
@Path("{procurementId}")
@TransactionTimeout(value = 3600, unit = TimeUnit.SECONDS)   // covers plan building only; streaming runs after the tx
public Response exportApplications(@PathParam("procurementId") final Integer procurementId)
```
Order (must match the contract): (1) `requireSystemAdministrator()` -> 403; (2) `requireProcurement(id)` (`procurementService.getEntityByIdInternal`, `ProcurementService.java:584-588`; null or `isSoftDeleted()` -> 404);
(3) `requireParticipationApplicationRequired(procurement)`: `Boolean.TRUE.equals(procurement.getAskForParticipationApplication())` (`Procurement.java:1707`), else 400 `participation_application_not_required`; (4) `requireDeadlinePassed(id)`: `harmonogramInProcurementService.findByProcurementIdAndIdentificatorInternal(id, HarmonogramInProcurement.HARMONOGRAM_IDENTIFICATOR_OFFER_RECEIVING)`
(`HarmonogramInProcurementService.java:958-969`); no entry (null, fail closed), deadline null or `deadline.getTime() > System.currentTimeMillis()` -> 400 `application_deadline_not_passed`; (5) `plan = planner.buildPlan(procurement)`; `plan.isEmpty()` -> 400 `nothing_to_export`;
(6) `writeAuditLog(currentUser, id)`: `auditLogService.createAuditLog(new AuditLog("Procurement" /* Procurement.class.getSimpleName() */, id, AuditLog.AuditLogAction.APPLICATIONS_EXPORT_STARTED, currentUser.getId(), description))`,
English description, e.g. `String.format("Applications export started for procurement [id: %d] by user [id: %d, name: %s]", ...)` (`SystemUser.getFormattedName()` exists); (7) build the response:
`Response.ok(new ExportZipStreamer(plan, fileService, logger)).type("application/zip").header("Content-Disposition", "attachment; filename=\"" + zipName + "\"").header(FileService.HEADER_PROPERTY_FILENAME, zipName).build()`
with `zipName = String.format("ID_%d_export_prihlasky.zip", id)` (headers pattern: `FileDownloadService.applyFileHeaders`, 295-303).
Errors: one private helper `error(Status, String code)` returning `new WebApplicationException(Response.status(status).type(MediaType.APPLICATION_JSON).entity(new StringResponse(code)).build())`; code constants `ERROR_NOT_SYSTEM_ADMINISTRATOR = "not_system_administrator"` etc. (section 2) as `public static final String` in this class. `logger.warn(...)` on 403 attempts (`coding-conventions`). Keep every check a small well-named method.
**Verify:** compiles; unit-level not possible (no Mockito); covered in B10.

### B9. Register the resource
`SRV/service/ApplicationConfig.java`, `addRestResources` (46-342): add `resources.add(sk.innovis.eranetpublic.server.service.ParticipationApplicationExportService.class);` right after the
`CompanyStarredProcurementService.class` line (141). The planner, streamer and helpers are not REST resources and are not registered. **Verify:** line present, exactly once.

### B10. Build, deploy-level checks and manual endpoint tests
1. `mvn -q -DskipTests package` under JDK 8 (static weaving + compile).
2. Run the B3 unit tests (command in B3).
3. Apply Liquibase (`configS.bat`, run by the user) and confirm `audit_log` exists with the FK (item 8 queries first).
4. With WildFly running and a valid token for a system administrator (never paste or log a token), exercise: success on a procurement past `OfferReceiving` (unzip and compare to the contract), each error code in section 2 (non-admin user, bad id, procurement with the setting off, procurement without an `OfferReceiving` entry, future deadline, empty procurement).
   Example: `curl -sS -D - -H "Authorization: Bearer $TOKEN" -o out.zip "<host>/public_zsd/webresources/sc/participationApplicationExport/<id>"`.
5. Check the server log during a successful export contains no "Chyba pri citani pouzivatela" (item 6 context check) and no stack traces; one `audit_log` row per started export, none for denied calls.
6. Mid-stream failure: abort the download client-side and confirm the audit row is still present.

### B11. Server-side done checklist
English identifiers only (Slovak only in the ticket-mandated ZIP literals); no direct DAO calls from the new service; no secrets/tokens logged; no `System.out`; `git status` shows only the files in B1-B9 (+ tests);
hand the diff to `code-reviewer-backend`.

---

## F. Frontend slice (`publicERANET-client`, executor-frontend)

ES5, tabs, single quotes, array DI (`coding-conventions`); JSHint (`undef`, `unused`, `latedef`) must stay clean (`grunt jshint`). No new JS files, so no `index.html`/`Gruntfile.js` registration. 8 steps.

### F1. Error-code constants and codebook entries
- `CLI/scripts/service/codebook.js`, inside the `//error codes` block (lines 1459-1461) add:
  `ERROR_CODE_EXPORT_NOT_SYSTEM_ADMINISTRATOR: 'not_system_administrator'`, `ERROR_CODE_EXPORT_PROCUREMENT_NOT_FOUND: 'procurement_not_found'`,
  `ERROR_CODE_EXPORT_APPLICATION_NOT_REQUIRED: 'participation_application_not_required'`, `ERROR_CODE_EXPORT_DEADLINE_NOT_PASSED: 'application_deadline_not_passed'`,
  `ERROR_CODE_EXPORT_NOTHING_TO_EXPORT: 'nothing_to_export'`.
- `CLI/scripts/service/codebookGenerator.js`, array `errorCodeTranslations` (283-289): add five `{id: Codebook.ERROR_CODE_EXPORT_..., name: 'PARTICIPATION_APPLICATION_EXPORT_ERROR_...'}` entries (section 2 table).
**Verify:** `grunt jshint` clean; codes match section 2 character for character.

### F2. Service method with raw XHR (`CLI/scripts/service/resources/participationApplications.js`)
Add `'$timeout'` to the `ParticipationApplications` factory dependency list and parameters (lines 50-73, keep the array/arguments order aligned). Add
`serviceResult.exportApplicationsToZip = function (procurementId, onSuccess, onError)`:
- Guard: if `$rootScope.fileDownloadInProgress` is already true, return (never start while another download/prepare is active, item 7).
- `$rootScope.fileDownloadInProgress = true;` (shows the existing "preparing" modal).
- `var httpRequest = new XMLHttpRequest(); httpRequest.open('GET', 'webresources/sc/participationApplicationExport/' + procurementId, true); httpRequest.responseType = 'blob';`
  `setRequestHeader('Authorization', 'Bearer ' + window.localStorage.getItem('accesstoken'));` and `X-Requested-By: Eranet-Client-Request` - exactly the pattern of `exportExcelOnUrl` / `cleanupAfterZipDownload` (`main.js:393-423`, `1017-1053`; relative URL like `exportExcelOnUrl`).
- `onload`: status 200 -> file name from `httpRequest.getResponseHeader('XXX-Eranet-FileName')` (fallback `'export_prihlasky.zip'`); download via `navigator.msSaveOrOpenBlob` (IE branch) or hidden `<a download>` + `window.URL.createObjectURL`, remove the anchor right after `click()` and `revokeObjectURL` after a short timeout; then `finish` -> `$rootScope.fileDownloadInProgress = false` and `onSuccess()`.
  Other status -> `readErrorCode(this.response, function (code) { finish; onError(code); })`.
- `readErrorCode(blob, callback)`: `FileReader.readAsText`, `JSON.parse(reader.result).content` inside try/catch, `callback(undefined)` when unparsable; `reader.onerror` -> `callback(undefined)`.
- `onerror` / `ontimeout` -> finish + `onError(undefined)`.
- Every callback that changes scope/rootScope state is wrapped in `$timeout(function () { ... })` because XHR callbacks run outside the digest (unlike the existing click-driven code). `finish` always resets `fileDownloadInProgress = false`; never touch `archiveDownloadRequestId`.
Do not use `$http` (reason: section 3 item 3). **Verify:** `grunt jshint`; behaviour in F8.

### F3. Controller (`CLI/scripts/controllers/procurement/proposalPresentation/informationSupply/participationApplication.js`)
`Alerts`, `Clocks`, `CodebookGenerator`, `$translate`, `ParticipationApplications` are already injected (lines 4-37); nothing to add to the DI list. Add (named like the surrounding methods):
- `$scope.isApplicationsExportAvailable = function () { ... }`: true when `$scope.offerReceivingDate && $scope.offerReceivingDate.deadlineDatetime` is set, `Clocks.getServerTime()` is a number (before the first sync it is a string, `clocks.js:40-52`), `deadlineDatetime <= Clocks.getServerTime()`, and `!$rootScope.fileDownloadInProgress`; no `OfferReceiving` entry -> disabled (matches the server fail-closed rule). Leave `isDayToOpen()` (195-200, uses `participationApplicationTermEnd`) untouched.
- `$scope.shouldShowApplicationsExport = function () { return $rootScope.isSystemAdmin() && !!($rootScope.currentProcurement && $rootScope.currentProcurement.askForParticipationApplication); };` (the same flag expression as `showParticipationNotification()`, `participationApplication.js:210-212`, which is not reused because of its name). No procurement-type check is part of the condition.
- `$scope.exportApplications = function () { if (!$scope.isApplicationsExportAvailable()) { return; } ParticipationApplications.exportApplicationsToZip($rootScope.procurementId, undefined, showApplicationsExportError); };`
- private `showApplicationsExportError(code)`: `_.find(CodebookGenerator[CodebookGenerator.NAME_ERROR_CODE_TRANSLATIONS], {id: code})` -> `Alerts.longError($translate.instant(found.name))`, else `Alerts.longError($translate.instant('ERROR_CTRL_F5_DEFAULT'))` (same call the interceptor uses, `mainInterceptor.js:69-75`).
**Verify:** `grunt jshint`.

### F4. New partial (`CLI/views/procurement/proposalPresentation/informationSupply/exportApplicationsButton.html`)
One row on the right above the table, same visual pattern as `harmonogram.html:15-17` (`btn btn-default pull-right`). The tooltip sits on a wrapper because a disabled `<button>` swallows mouse events:
```html
<div class='row' data-ng-if='shouldShowApplicationsExport()'>
	<section class='col col-12'>
		<span class='pull-right' data-uib-tooltip='{{"PARTICIPATION_APPLICATION_EXPORT_BUTTON_DISABLED_TOOLTIP"|translate}}'
			data-tooltip-enable='!isApplicationsExportAvailable()'>
			<button class='btn btn-default' data-ng-click='exportApplications()' data-ng-disabled='!isApplicationsExportAvailable()'>
				{{'PARTICIPATION_APPLICATION_EXPORT_BUTTON'|translate}}
			</button>
		</span>
	</section>
</div>
```
(`uib-tooltip` is already used in `offerConditions.html:189`; angular-bootstrap ~1.3.3 supports `tooltip-enable`. Verify the SmartAdmin grid class renders full width; adjust to the grid used by neighbours if not.) Not in the "add application" row: that row is hidden by `shouldBeDisabled()`.

### F5. Include the partial in the view (`CLI/views/procurement/proposalPresentation/informationSupply/participationApplication.html`)
Insert one line between the add-application row (164-172) and the table row (173) of the **second branch**:
`<div data-ng-include="'views/procurement/proposalPresentation/informationSupply/exportApplicationsButton.html'"></div>`.
The first branch (29-151) is for types waiting for application opening, which do not carry the setting in ZSD, so the partial is not added there (section 3 item 4). The block is inside the `ng-hide` that hides the section when applications are not required (line 161), which is the desired behaviour.
**Verify:** screen renders unchanged for non-admin users; no console errors (`ng-include` has its own child scope, so the partial's expressions resolve through scope inheritance to the controller).

### F6. Translation keys (BOTH `CLI/scripts.no.min/langs/sk.js` and `en.js`)
Append the seven keys of section 2 immediately **before** the sentinel line `"":""` at the end of each file (after `SEND_TASK_TO_OUTLOOK_ERROR`, `sk.js:3858`, `en.js:3640`), same style (tab + `"KEY": "value",`). English keys, Slovak values in `sk.js`, English values in `en.js`.
sk.js is known to contain duplicate keys elsewhere (e.g. `PARTICIPATION_APPLICATION_CONTACT_PERSON` x2): before adding, `grep -c '"PARTICIPATION_APPLICATION_EXPORT' ` must be 0 in both files, and after adding each new key must appear exactly once per file.
Final values: button, tooltip and AC 17 text were supplied by the user; the other error texts are proposed in the same style. Write the Slovak values exactly as shown (UTF-8, with diacritics).

| Key | sk | en |
|---|---|---|
| `..._BUTTON` | Export prihlášok | Export applications |
| `..._BUTTON_DISABLED_TOOLTIP` | Export je dostupný až po uplynutí lehoty na predkladanie ponúk. | The export is available after the offer deadline has passed. |
| `..._ERROR_NOT_SYSTEM_ADMINISTRATOR` | Export prihlášok môže spustiť iba systémový administrátor. | Only a system administrator can export applications. |
| `..._ERROR_PROCUREMENT_NOT_FOUND` | Zákazka sa nenašla. | The procurement was not found. |
| `..._ERROR_APPLICATION_NOT_REQUIRED` | Export prihlášok je dostupný iba pre zákazky, v ktorých sa dodávateľ zúčastňuje len na základe podania prihlášky. | The export is available only for procurements where suppliers take part only by submitting an application. |
| `..._ERROR_DEADLINE_NOT_PASSED` | Export prihlášok nie je možné spustiť: lehota na predkladanie ponúk ešte neuplynula alebo nie je určená. | The export cannot be started: the offer deadline has not passed yet or is not set. |
| `..._ERROR_NOTHING_TO_EXPORT` | Zákazka neobsahuje žiadne prihlášky ani súťažné podklady na export. | The procurement contains no applications or tender documents to export. |

Use the `ui-design`/existing wording style of neighbouring keys. `hr.js` is not touched (`fallbackLanguage('sk')`, `ng.app.js:646`).

### F7. Wiring check and cleanup of states
Confirm the modal flow in code review: `fileDownloadInProgress` is set true once (F2), reset in every end path, `archiveDownloadRequestId` untouched; the button is disabled while the flag is true (F3).

### F8. Client done checklist
`grunt jshint` clean on the touched files; English identifiers and keys; no new libraries; no new CSS; hand the diff to `code-reviewer-frontend`.
Karma is not usable (Karma 0.12 does not start on current Node and `karma-jasmine` is not declared - `docs/codebase/TESTING.md`); no new Karma spec is planned. Verification is manual.

---

## 4. Verification summary (before claiming done; user verifies in the running app before any commit)

Backend: B3 unit tests green; `mvn package` on JDK 8; B10 manual endpoint matrix; audit row behaviour; server log clean.
Frontend: `grunt jshint`; manual browser matrix below.

### Manual test points mapped to the design's AC table (use `acceptance-test-checklist` later; align sub-numbers with the ticket)

| AC | Check |
|---|---|
| 1-3 | Procurement with the basic setting "Účasť dodávateľa v súťaži len na základe podania prihlášky" on (IRA / Obchodná verejná súťaž in ZSD), screen "Prihláška a žiadosti": button "Export prihlášok" visible and right-aligned only for a system administrator; hidden for a normal procurer and for a supplier; not shown when the setting is off (for IRA/OVS the list itself is hidden then) and not shown for types that do not carry the setting. Before the `OfferReceiving` deadline it is disabled with the tooltip on hover; after the deadline it is enabled; also disabled when the procurement has no `OfferReceiving` entry. Disabled/enabled follows server time (change the harmonogram date). |
| 4, 5 | One click downloads `ID_<id>_export_prihlasky.zip` (plain procurement id) after the "preparing" modal; the modal disappears afterwards and a second export works; a later ordinary ZIP download still shows the "prepared" step normally. |
| 6 | `parovanie.csv` opens in Excel with Slovak characters (BOM), `;` columns, header `cislo;nazov_poziadavky`, rows numbered 1..N in the order of the requirements screen; a requirement text containing `;`, `"` and a line break stays in one cell; a procurement without requirements still has the file with the header only. |
| 7-10 | `Sutazne podklady_ID_<id>/` is flat and contains exactly the shared tender documents: a file with sharing, public sharing or sharing-for-inviting = 1 is included; a file with all three at 0 or 2 is not; unsharing a file after publishing removes it on the next export; soft-deleted files are absent; two files with the same name (also differing only in case) come out as `name.pdf` and `name (2).pdf`; documents of types excluded in section 3 item 1 (addendum files, other `Procurement` domains) are absent; `ParticipantCondition` attachments with a flag at 1 are included. |
| 11-16 | `Uchadzaci_ID_<id>/<supplier>/1..N/` for every applicant (accepted or not): delivered applications and buyer-entered applications (the latter also without a delivery date); supplier drafts without a delivery date are excluded; folder per requirement also when empty (directory entry, no `.keep`); both `SupplierInput` and `SupplierInputRepair` files land in the same numbered folder; supplier names with `/ \ : * ? " < > |`, trailing dots, 200+ characters and duplicates are sanitised and suffixed `(2)`; an empty name gives `neznamy_dodavatel`; a procurement with documents but no applicants has an empty `Uchadzaci_ID_<id>/`; one with applicants but no shared documents has an empty `Sutazne podklady_ID_<id>/`. Extract on Windows and check diacritics in names. |
| 17 | Procurement with neither applicants nor shared documents: no download, the message "Zákazka neobsahuje žiadne prihlášky ani súťažné podklady na export." is shown. Also check the other error messages by calling the endpoint as a non-admin, for a procurement with the setting off, before the deadline and for a procurement without an `OfferReceiving` entry. |
| 18 | One new `audit_log` row per started export (entity `Procurement`, entity_id = procurement id, action `APPLICATIONS_EXPORT_STARTED`, author = the administrator, English description); none for denied/failed pre-checks; row survives an aborted download. |

---

## 5. Risks

1. **Memory/time** (design risk): each BLOB is materialised by the MySQL driver, so server peak is the largest single file; the whole ZIP is also buffered by the browser as one `Blob` (XHR blob). Measure on the largest real procurement. Undertow/reverse-proxy timeouts and buffering are not in the repo; check on the environment. If it fails, background generation is a separate ticket.
2. **Transaction scope**: the resource transaction ends before `StreamingOutput.write`, so `@TransactionTimeout(3600)` only covers plan building; the audit row means "export started". Verify by the abort test (B10.6).
3. **`$http` trap avoided**: using `$http` would log the user out on 403 (`mainInterceptor.js:83-102`). The raw XHR must stay; reviewers should not "simplify" it to `$http`.
4. **`audit_log` port**: `AuditLog.actionAuthor` maps `@JoinColumn(name = "action_author")` while the column is `action_author_id`: inserts work, reads through JPA likely fail (report as a separate bug, do not fix). The changeset identity is id + author + file path: master uses `2.6.0/`, the seas commit `a0c65eb87` used `2.8.0/`; if both ever merge into one branch Liquibase would try to create the table twice. Check the ZSD DB first (item 8). `AuditLogServiceImpl` keeps master's Slovak log text.
5. **Applicants rule (confirmed by the user)**: delivered (`deliveryDatetime != null`) OR entered by the buyer (`type = TYPE_BY_BUYER = 1`), the same rule as `ParticipationApplicationService.java:426` and the on-screen filter `participationApplications.js:78-98`. A buyer-entered application is exported even without a delivery date; supplier drafts without one are not. **Executors:** in the client filter the local variables `typeByBuyer` / `typeBySupplier` are swapped relative to the server constants (server `TYPE_BY_SUPPLIER = 0`, `TYPE_BY_BUYER = 1`; client `Codebook.PARTICIPATION_APPLICATION_DOMAIN_FIRST = 0` is assigned to `typeByBuyer`); use the server constants.
6. **Windows extraction**: entry names are UTF-8 (EFS flag set by `ZipOutputStream`); very old Windows Explorer versions may garble diacritics. Windows reserved device names (`CON`, `NUL`) as a supplier folder are not handled (out of scope).
7. **CSV formula injection (mitigated, user decision 8)**: a requirement text starting with `=`, `+`, `-`, `@`, TAB or CR gets a leading `'` before quoting. Side effect: a text that legitimately starts with `-` or `+` (for example a negative number) shows an apostrophe in the CSV.
8. **No role annotation** on the endpoint (design): any authenticated user reaches the method body, the in-body group check is the only gate. Denied calls get a log warning but no audit row.
9. `AccessLocalExceptionHandler` actually maps to 500 (`AccessLocalExceptionHandler.java:13`), unlike the docs; irrelevant here (no EJB security annotations).
10. The Jira ticket was not read directly (tooling); AC numbering comes from the design table. The button, tooltip and AC 17 texts were supplied by the user.
11. **Setting versus type**: the export condition is the flag value (user decision 1). `basicSettings.js:457-461` does not forbid the flag for some other types, and ZSD's UI does not offer it there (user-confirmed). A legacy row of another type with the flag true would pass the server check, and `OfferReceiving` would then be that type's proposal deadline. The button would also only render if that type uses the second view branch. Accepted; revisit if such data exists.

---

## 6. Delivery

- Nothing is committed until the user has verified the behaviour in the running app (`CLAUDE.md`).
- Then **one commit per nested repo**, same message, on the already checked-out branch `zsd_wildfly` (confirm with `git branch --show-current` first):
  `publicERANET-server`: `feat(EP-13684, EP-13685): add system administrator export of applications to ZIP`
  `publicERANET-client`: `feat(EP-13684, EP-13685): add system administrator export of applications to ZIP`
- Never rewrite a pushed commit; never `git add` the nested directories from the umbrella.
- Umbrella: `docs/TICKETS.md` already has the row (line 28, no change). The design and this plan are committed separately in the umbrella as `docs(EP-13684): ...`, scoped with `git commit -- <path>`.

## 7. Execution order and parallelism

B and F are independent after section 2 is agreed: run `executor-backend` (B1-B11) and `executor-frontend` (F1-F8) in parallel. Inside B: B1-B2 and B3-B4 can run in parallel; B5 after B4; B6 after B3-B5; B7 after B4; B8 after B6-B7; B9 after B8; B10-B11 last. Inside F: F1, F4 and F6 are independent; F2 and F3 depend on F1; F5 depends on F3-F4. Then `code-reviewer-backend` and `code-reviewer-frontend`.

## 8. Decisions (resolved with the user, 2026-10-29)

1. **Where the export applies:** the basic setting "Účasť dodávateľa v súťaži len na základe podania prihlášky" (`Procurement.askForParticipationApplication`), not a procurement type. Client: `$root.isSystemAdmin()` and the flag; server: 400 `participation_application_not_required` when the flag is not true. The earlier procurement-type guard on the server is dropped.
2. **View branch:** the partial goes only into the second branch of `participationApplication.html` (the one IRA/OVS use); the first branch is for types waiting for application opening, which do not carry the setting in ZSD.
3. **Deadline:** `OfferReceiving` only, no per-type mapping; a missing entry fails closed with 400 `application_deadline_not_passed` (no extra code or key). The client enables the button only when `offerReceivingDate` exists and `deadlineDatetime <= Clocks.getServerTime()`.
4. **Transport:** raw `XMLHttpRequest` with `responseType = 'blob'` instead of `$http` (approved).
5. **Tender documents:** `Addendum` / `AddendumDocument` files and every other `Procurement` domain are excluded (addenda are uploaded only by suppliers); `ParticipantCondition` attachments are included.
6. **Applicants rule (confirmed):** `deliveryDatetime != null` OR `type == TYPE_BY_BUYER` (=1), the same as `ParticipationApplicationService.java:426` and `participationApplications.js:78-98`. Supplier drafts without a delivery date are excluded. Executors must mind the swapped client variable names (B6, risk 5).
7. **Texts:** button "Export prihlášok"; tooltip "Export je dostupný až po uplynutí lehoty na predkladanie ponúk."; AC 17 message "Zákazka neobsahuje žiadne prihlášky ani súťažné podklady na export."; other error texts proposed in F6.
8. **CSV formulas:** a requirement text starting with `=`, `+`, `-`, `@`, TAB or CR gets a leading `'` (B3, with JUnit cases).
9. **Audit log port:** the Slovak log line in the ported `AuditLogServiceImpl` stays verbatim (identical to master).

**Remaining before deployment (user action, not a planning question):** run the three read-only SQL checks from section 3 item 8 (does `audit_log` / the `create_audit_log_table` changelog row already exist; are there files in the free-form domain `ParticipantConditionSupplierInput`).

## 9. Changes after the independent reviews (2026-10-29)

These notes supersede the older wording in sections B6-B8, F2 and F3.

- **Streamer content access:** file bytes are read through `FileService.getDirectFileAsStreamByIdSoftDeleted` (no per-file user lookup or soft-delete check; the id list already comes from a `softDeleted = false` query). A new one-method interface `ExportFileContentSource` decouples the streamer from the EJB.
- **Pure assembly:** moved into `ExportPlanAssembler`; `ParticipationApplicationExportPlanner` only loads data and delegates. The applicants rule is applied in Java (`selectApplicants`): all applications of the procurement are loaded and filtered by `deliveryDatetime != null` OR `type == TYPE_BY_BUYER`.
- **Supplier folder name:** `Company.name` unless it is blank after cleaning, then `ParticipationApplication.companyName`, then `neznamy_dodavatel`.
- **Sanitiser:** also removes Unicode format characters (`\p{Cf}`, incl. U+200B, U+200C, U+200D, U+202E) and treats `\p{Z}` (e.g. NBSP) as whitespace.
- **Tests:** 101 JUnit 4.6 tests in five classes (sanitiser 26, assembler 30, streamer 11, CSV writer 21, registry 13), also mutation-checked by the executor. Re-run by the main session on JDK 8: 101 run, 0 failures, 0 errors.
- **Frontend:** request set-up wrapped in try/catch so the busy flag is always reset; `isApplicationsExportDeadlinePassed()` drives the tooltip; `ontimeout` removed and `onabort` added; object URL revoked after 40 s.

Known and accepted:

- A file soft-deleted between plan building and streaming is still exported.
- The `(2)` suffix can push a name up to 4 characters past the 120 cap.
- The Windows 260-character path limit is not handled.
- Missing files are skipped silently (server log only).
- Removing U+200C/U+200D can alter names in some scripts.
- The client keeps a pre-existing stale-state risk if a regular ZIP "prepare" is started while an export runs (not fixed in this ticket).

Before or at deployment (user): run the three SQL checks from section 3 item 8, and make sure Liquibase has run before the first export (otherwise the export does its planning and then fails with 500 on the audit insert).

- **Button markup (user decision during manual testing):** the button is written inline in the second branch of `participationApplication.html`; the partial `exportApplicationsButton.html` and its `ng-include` were dropped, because only one place needs it (supersedes F4/F5 and the "partial must be committed" note).
- **Button placement (user decision during manual testing):** the button sits in the same row as "add application", in a right-aligned `col-8` section; the `shouldBeDisabled()` hide was moved from the whole row to the left `col-4` section only (supersedes the "own row" wording in F5).
