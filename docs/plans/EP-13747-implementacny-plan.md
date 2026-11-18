# EP-13747 — Implementačný plán: eZmluvy – osoba zodpovedná za správu (správca kontraktov) s pravidlami

**Story:** [EP-13747](https://innovis.atlassian.net/browse/EP-13747) · **Dev:** EP-13749 · **Epik:** EP-13744 (4. v poradí, po EP-13269, EP-13612 a EP-13267)
**Pár v `docs/TICKETS.md`:** riadok 36 (`EP-13747` → `EP-13749`). Riadok je v umbrella repozitári zatiaľ **necommitnutý** (`M docs/TICKETS.md`), commitne sa spolu s dokumentmi plánu.
**Záväzný vstup:** schválený návrh `docs/plans/EP-13747-ezmluvy-spravca-pravidla.md`. Rozhodnutia návrhu sa nemenia:
- pravidlo = zoznamy, v rámci pravidla (zložka AND druh), medzi pravidlami zjednotenie, zložka plocho;
- prázdne pravidlo nesprístupní nič;
- **dodatok dedí rozsah rodiča** (pravidlo spĺňa dodatok alebo jeho rodičovská zmluva);
- checkbox `contractManager` = globálny správca, má prednosť;
- výsledný prístup = bežná viditeľnosť ∪ rozsah správcu, cudzí koncept skrytý pre každého;
- všetky miesta s `getContractManager()` v module eZmlúv → `isManagerOf(econtract)`, nové kontroly `delete` a `cancel`, pri akcii bez práva 403;
- kópia a PDF mimo viditeľnosti 404, **detail `getEntityById` ostáva bez kontroly** (Plánovanie);
- nastavenia modulu mení globálny správca alebo ktokoľvek s priradením;
- filtre viditeľnosti od klienta server odstráni, rozsah ide cez `FindParameters.managerScopeFilter`;
- export = rovnaká viditeľnosť ako zoznam, `exportToExcelAll` len pre administrátora;
- kalendár: globálny správca všetko, ostatní autor ∪ rozsah;
- mimo modulu eZmlúv sa checkbox nemení;
- vlastné tabuľky a kód `econtract_manager*`, kópia EP-13267, nič sa nezdieľa s eDokumentmi.

**Dátum plánu:** 2026-11-17 · **Stav repozitárov pri plánovaní:** server `faa7ae6ea`, klient `ad8805f46`, oba čisté, vetva `feat/EP-13744`.

> **Pre agentov:** vykonávať podľa `superpowers:executing-plans` (backend `executor-backend`, frontend `executor-frontend`). Pred tvrdením „hotovo" použiť `superpowers:verification-before-completion`.
>
> **Plán má tri samostatné časti:**
> - **A — Backend EP-13747** (`publicERANET-server`), commit `feat(EP-13747, EP-13749): …`;
> - **B — Frontend EP-13747** (`publicERANET-client`), commit `feat(EP-13747, EP-13749): …`;
> - **C — Oprava eDokumentov** (`publicERANET-server`, len server), samostatný commit `fix(EP-13267, EP-13276): …`.
>
> A a B bežia paralelne podľa kontraktu v sekcii 2. A a C menia **disjunktné súbory** (sekcia 7), dajú sa implementovať aj commitnúť nezávisle.
>
> **Vzor (priama šablóna):** EP-13267, server commit `faa7ae6ea`, klient commit `ad8805f46` (`git show` v príslušnom repozitári). Kód eZmlúv kopíruje ich štruktúru 1:1, mení sa len `Edocument` → `Econtract`, `edocumentManager` (checkbox) → `contractManager`, `EdocumentType` → `EcontractType` a pridáva sa dedenie dodatku.
>
> **Stack:** Java 8 / Java EE 7 / EclipseLink Criteria API / RESTEasy / Liquibase; AngularJS 1.5 ES5 + `ui-select`. Nič nové sa nepridáva.

> **Stav vstupov.** Atlassian MCP v tejto relácii nebol dostupný (`getJiraIssue` sa nenačítal). Tiket som nečítal, plán stojí na schválenom návrhu. Pred implementáciou overiť, že sa tiket nezmenil a že texty AC 3, AC 13 a AC 16 sedia s B9 (**O1**).

Cesty na serveri sú relatívne k `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/`, na klientovi k `publicERANET-client/app/`.

---

## 0. Rozsah a čo sa NEMENÍ

- **Detail `GET sc/econtract/{id}`** (`EcontractService.getEntityById:909-915`) **nedostane kontrolu viditeľnosti**. Číta ho Plánovanie (interná/skupinová/prevádzková požiadavka, notifikácie, dodatky, stiahnutie) a interné volania `InternalRequestService:1910`, `OperatingRequestService:1896`. Detail iba doplní príznak `currentUserIsManager` (A6).
- **Akcie v `EcontractService` načítavajú zmluvu ďalej cez `getEntityById`** (bez kontroly viditeľnosti). `EcontractActivityService` a `EcontractCommentService` ostávajú pri `econtractService.getEntityById` (návrh, bod 5). Na rozdiel od EP-13267 sa **nezavádza** `getEcontractForAction`.
- **Bez zmeny ostávajú (známe medzery z návrhu):**
  - `getFile`, `loadFileDescriptions`, `getVersionFile`, WOPI (`loadVersions` už má kontrolu z EP-13269);
  - `start*`, `sendToCez`, `useTemplate`, `saveToProcurement`, `confirmZfk`, `rejectZfk`, `finish*`, `rejectApproval`;
  - `create` (vrátane dodatku, `:268`);
  - `findAllArchive` (`:930-945`), ktorý skladá nové objekty bez príznaku;
  - `findAllInternalSchedule` (`:982-985`, interné počítanie čísel zmlúv s `includeSoftDeleted`, `:314-316`).
- **Checkbox `SystemUser.contractManager` mimo modulu eZmlúv sa nemení:** `AgreementService:610`, `planning/agreementsOverview`, `planning/eContractsOverview.js:51` (Plánovanie → Zmluvy), `ordersOverview`, `supplierSection/bozp`, `editAgreement`, `editExternalAgreement`, karta používateľa, `planning/editNotificationsAgreement.html`, `planning/editNotificationsEdocument.html`.
- **eDokumenty sa v časti A ani B nemenia** (AC 17). Jediná zmena eDokumentov je časť C.
- **Migrácia dát sa nerobí.** Odstránenie checkboxu rieši EP-13748.
- **Na serveri pribudne (A):**
  - Liquibase `2.4.0/db.changelog-EP13747.xml`;
  - 4 entity, 1 DAO, 1 REST služba `EcontractManagerService`;
  - registrácia v `persistence.xml` a `ApplicationConfig.java`;
  - 3 testy.
- **Na serveri sa mení (A):** `dto/Econtract.java`, `dto/SystemUser.java`, `dao/EcontractDao.java`, `dao/helpDto/FindParameters.java` (len komentár), `service/EcontractRoleService.java`, `service/EcontractService.java`, `service/EcontractActivityService.java`, `service/EcontractCommentService.java`, `service/EcontractCommentingSettingsService.java`, `service/EcontractApprovalSettingsService.java`, `service/EcontractTemplateService.java`, `service/ActivityStepSettingEcontractZfkService.java`, `service/SystemUserService.java`, `src/main/sql/db.changelog-master.xml`.
- **Na klientovi pribudne (B):** `scripts/service/resources/econtractManagers.js`, `scripts/controllers/econtracts/econtractManagerDialog.js`, `views/econtracts/econtractManagerDialog.html`.
- **Na klientovi sa mení (B):** `index.html`, `scripts/controllers/main.js`, `views/econtracts/econtractSettings.html`, `scripts/controllers/econtracts/econtractSettings.js`, `scripts/controllers/econtracts/editEcontract.js`, `scripts/controllers/econtracts/editEcontractRedirectController.js`, `scripts/controllers/econtracts/addActivityToEcontract.js`, `scripts/directives/econtractsTable.js`, `views/directives/econtractsTable.html`, `views/planning/editNotificationsEcontract.html`, `views/econtracts/econtractsOverview.html`, `scripts/controllers/econtracts/econtractsOverview.js`, `scripts/controllers/econtracts/approvalSettingsDialog.js` + `.html`, `scripts/controllers/econtracts/commentingSettingsDialog.js` + `.html`, `scripts/controllers/econtracts/econtractTemplateDialog.js`, `scripts.no.min/langs/sk.js` a `en.js`.

  `Gruntfile.js` sa nemení. Skripty sa zbierajú z `index.html` (rovnako ako v EP-13267).
- **Časť C mení len:** `dao/EdocumentDao.java`, `service/EdocumentRoleService.java` a testy `EdocumentDaoManagerScopeTest`, `EdocumentRoleServiceManagerScopeTest`.

## 1. Zistenia z kódu (doplnky k návrhu, nič z návrhu nevyvracajú)

| # | Zistenie | Dôsledok pre plán |
|---|---|---|
| Z1 | **`getContractManager()` v module eZmlúv:** `EcontractService.update:393`, `moveCommenting:548`, `moveApproval:597`, `cancelActivity:652`, `moveZfk:849`, `checkIfEditAvailable:1887` (upload, `useTemplate` aj WOPI cez `addDocumentToNode:1906`), `deleteFile:2174, :2178` (`!currentUser.getContractManager()` → NPE pri `null`), `exportToExcel:3367`, `findAllEndingInRangeForUser:3444`, `findAllInternal:952`; `EcontractActivityService.create:69`, `update:102`, `delete:141`; `EcontractCommentService.create:69`; `EcontractCommentingSettingsService.bulkUpdate:50` a `EcontractApprovalSettingsService.bulkUpdate:50` (`== true` → NPE pri `null`). | A6–A10 nahradia každé miesto. |
| Z2 | `EcontractActivityService.update:102` a `delete:141` majú `Boolean.FALSE.equals(currentUser.getContractManager())`. Používateľ s `contractManager = null` prejde kontrolou, aj keď nie je vlastník. | A8: `!isOwner && !isManagerOf`. Zámerná zmena správania (R3), rovnako ako EP-13267. |
| Z3 | `delete:1688-1700`, `cancel:1703-1716` a `copy:1718-1723` nemajú serverovú kontrolu. Klient povolí zmazanie správcovi, alebo autorovi pri koncepte (`econtractsTable.js:128-136`). Zrušenie povolí autorovi alebo správcovi (`:138-143`). Administrátor tu výnimku nemá. `editEcontract.js:851` (`isDeleteDisabled`) sa týka **mazania súboru** (`deleteFile`), nie zmluvy. | A7: `canDeleteEcontract` / `canCancelEcontract` v zrkadle tabuľky. Ďalšie volania `Econtracts.delete` (`econtractsOverview.js:137`, `procurement/contractPhase/econtractPreparation.js:36`) nemajú tlačidlo v žiadnom view (grep `views/`), sú mŕtve. |
| Z4 | `checkIfEcontractVisibleForCurrentUser(String):2046-2060` (EP-13269) robí `findAllInternal` s filtrom ID a hodí 404. Volá ho len `loadVersions:2065`. `generatePdf:2385`, `generatePdfCheckListSK:2394`, `generatePdfCheckListEN:2403`, `generateAnnotationDocx:2412`, `generateCoverSheet:2421` volajú `super.getEntityById`. | A7: preťaženie s `Integer`, volať v kópii a 5 generovaniach. |
| Z5 | **Viditeľnosť zoznamu** (`findAllInternal:947-979`):<br>• bez filtra: administrátor, `getBuyer()`, checkbox `contractManager`, rola `econtractObserver`;<br>• `getContractAuthor()` → `FILTER_VISIBLE_FOR_ORGANIZATION_DIRECTORY` (DAO `:236-275`);<br>• ostatní → `FILTER_USER_ID` (DAO `:107-136`);<br>• `getEcontractKeeper()` navyše `FILTER_IS_SEND_TO_CEZ` (v DAO sa pridá do OR oboch blokov, `:129-133`, `:268-272`);<br>• vždy `FILTER_CONCEPT_VISIBILITY` (DAO `:290-297`). | A5: predikát rozsahu cez `OR` k `finalPredicate` v blokoch `:135` a `:274`. Filter konceptov ostáva samostatný `AND`. |
| Z6 | **Filtre od klienta majú prednosť:** `tryGetFilterByNameAndMarkAsNotEntityFilter` (`EcontractDao:37-48`) berie prvý filter s menom v strome. Klient filtre viditeľnosti neposiela (grep `scripts/` na `isSendToCez`, `includeSoftDeleted`, `conceptVisibility`, `visibleForOrganizationDirectory` nenašiel nič). Interne ich posiela len `create:314` cez `findAllInternalSchedule` (bez viditeľnosti). | A6: `parameters.removeFiltersByName(SERVER_ONLY_VISIBILITY_FILTERS)` na začiatku pridania viditeľnosti. `findAllInternalSchedule` sa nemení. |
| Z7 | **Export** `exportToExcel:3350-3409`:<br>• výnimka pre administrátora a `getBuyer()` (`:3366`);<br>• checkbox správca aj autor dostanú len filter autora podľa zložky (`:3367-3379`);<br>• raw SQL `findAllInternalForExcel:1175-1203` má k tomu `t7.organization_directory_id IS NULL OR … IN (…)` (`:1195`);<br>• raw SQL nepozná filter konceptov.<br>`exportToExcelAll:3412-3438` nemá kontrolu roly, klient ho ukáže len `isAdministrator()` (`econtractsOverview.html:16-18`). Raw SQL už používa `PreparedStatement` (`findIdsByQuery:1665-1679`, `inPlaceholders:1682-1684`). | A9: ako EP-13267 — viditeľné ID cez Criteria (`EcontractDao.findIds`) a prienik v `findAllInternalForExcel`. Bloky `userId` / `visibleForOrganizationDirectory` v raw SQL (`:1135-1203`) sa po odstránení filtrov nikdy nespustia, ostávajú bez zmeny (rovnako v šablóne, **O6**). |
| Z8 | `findAllInternalForExcel` skladá `ids` a potom `IN (#)` (`:1349-1365`). Prázdny zoznam dá SQL chybu. Celé telo je v `try { … } finally { connection.close(); }` (`:1038-1663`). | A9: prienik tesne pred `:1349`, pri prázdnom výsledku `return new ArrayList<>()` (finally sa vykoná). |
| Z9 | `EcontractTemplateService` (`:17-75`) **nemá `SessionContext`**, `getCurrentUser()` by vrátil `null`. `@RolesAllowed` admin je zakomentovaný (`:38, :46, :68`). | A10: doplniť `@Resource SessionContext` + `getSessionContext()` ako šablóna. |
| Z10 | Klient pri predvoľbách volá aj `save` / `delete` (pripomienkovanie, schvaľovanie). `ActivityStepSettingEcontractZfkService` má len `query` (`:52`) a `bulkUpdate` (`:59-63`), bez kontroly. Ostatné obrazovky predvoľby len čítajú (`addActivityToEcontract.js:95, :122, :145`, `moveZfkDialog.js:29`). | A10: kontrola v `create`, `update`, `delete`, `bulkUpdate` (pripomienkovanie, schvaľovanie, šablóny) a v ZFK `bulkUpdate`. `query` sa nemení. |
| Z11 | `EcontractRoleService` (`:1-79`) je `@Stateless` bez `BaseService`, používateľa dostáva ako parameter. | A4: rozsah sa pridá sem, `@EJB EcontractManagerService`. |
| Z12 | **Dodatok:** `Econtract.parentEcontractId` (`:334`) + `@ManyToOne parentEcontract` (`:476-478`, predvolene EAGER). Metamodel má `Econtract_.parentEcontract` (`target/generated-sources/annotations/…/Econtract_.java:80`). | A4 (v pamäti cez `getParentEcontract()`), A5 (`LEFT JOIN` na rodiča). |
| Z13 | **Kalendár** `findAllEndingInRangeForUser:3441-3470` volá `findAll` → `findAllInternal`, takže na výsledok už platí viditeľnosť. Volá ho len `CalendarEventService:132` s `getCurrentUser()`. | A11: bez pravidiel ostáva filter autora. Správca s pravidlami: bez filtra autora a výsledok sa v pamäti zúži na autor ∪ `isManagerOf`. Zoznam je malý (mesiac, dva stavy). |
| Z14 | `SystemUserService.getCurrentUser:139-150` už nastavuje `edocumentManagerAssigned` (`:148`). REST `GET webresources/sc/user`. | A3: rovnaký riadok pre `econtractManagerAssigned`. |
| Z15 | **Klient 403 = odhlásenie** (`service/mainInterceptor.js:82-90`). | Každá nová serverová 403 musí sedieť s tým, čo UI povolí (B5–B8). |
| Z16 | **Klient, `isContractManager()` v module eZmlúv:**<br>• **pre konkrétnu zmluvu → `currentUserIsManager`:** `editEcontract.js:852, :973, :979, :985, :990, :996, :1053, :1057, :1061, :1067, :1072, :1082, :1484`; `editEcontractRedirectController.js:79`; `addActivityToEcontract.js:319` (`$root` v JS); `econtractsTable.js:129, :139, :377`; `econtractsTable.html:78, :90, :108, :164, :180, :196, :211, :229, :245, :266`; `planning/editNotificationsEcontract.html:20, :35, :51` (otvára ho len `econtractsTable.js:205-219`).<br>• **nastavenia modulu → `canManageEcontractSettings()`:** `econtractsOverview.html:22`; `approvalSettingsDialog.js:63` + `.html:22, :34, :54, :80, :92, :109`; `commentingSettingsDialog.js:63` + `.html` (rovnaké riadky); `econtractTemplateDialog.js:39`.<br>• **export:** `econtractsOverview.html:11-12` (`shouldDisableEcontractEdit`, `econtractsOverview.js:216-218`). | B4–B8. `zfkSettingsDialog` nemá vlastnú kontrolu, gate je menu `:22`. |
| Z17 | História dokumentu (`editEcontract.html:1205-1206`) je viazaná na `isEditable()`. Server ju vynúti cez `loadVersions` (EP-13269). | AC 16 splní B5 automaticky. |
| Z18 | Detail na klientovi: `Econtracts.loadById` → `GET sc/econtract/{id}` (`service/resources/econtracts.js:216-227`). Uloženie `Econtracts.save` → `POST sc/econtract/{id}` → `updateWithReturnObjectAsResponse`, ktorý príznak nevráti. | B5: po uložení zachovať príznak z načítania (vzor šablóny `editEdocument.js`). |
| Z19 | Nastavenia eZmlúv: sekcia Právomoci `econtractSettings.html:91-142` (fieldset `:94-142`). `DialogConfirmer` nie je v DI (`econtractSettings.js:4-31`). Init `:348-353`. | B3: nová sekcia pred `</fieldset>` na `:142`. |
| Z20 | Druhy zmluvy: `EcontractTypes.loadEcontractTypes(undefined, undefined, undefined, cb)` → `getEcontractTypes().items` s `active` (`service/resources/econtractTypes.js:37-49`, použité v `econtractsTable.js:616-617`). Popis poľa v eZmluvách: `ECONTRACT_CONTRACT_TYPE` („Typ / Druh zmluvy"). Checkbox na karte: `COMPANY_PROFILE_EDIT_USER_CONTRACT_MANAGER` („Správca kontraktov"). | B2, B9. |
| Z21 | JSHint (namerané 2026-11-17, `node node_modules/jshint/bin/jshint --config .jshintrc <súbor> \| grep -c "line "`): `editEcontract.js` 51, `econtractsTable.js` 51, `main.js` 51 (51 = strop JSHint „Too many errors"), `editEcontractRedirectController.js` 5, `econtractSettings.js` 17, `addActivityToEcontract.js` 21, `econtractsOverview.js` 14, `approvalSettingsDialog.js` 10, `commentingSettingsDialog.js` 10, `econtractTemplateDialog.js` 12. | B10: počty nesmú stúpnuť. Pri súboroch so stropom 51 porovnať celý výstup pred a po (žiadna nová hláška na zmenených riadkoch). Nové súbory 0. |
| Z22 | **eDokumenty (časť C):** `Edocument.parentEdocumentId` (`:275`) + `@ManyToOne parentEdocument` (`:419-421`), metamodel `Edocument_.parentEdocument` (`Edocument_.java:62`). Export eDokumentov počíta viditeľnosť cez `findVisibleEdocumentIds:2877-2882` → `EdocumentDao.findIds:396` → `getWhere` → `buildManagerScopePredicate:359`. | C: oprava predikátu v DAO pokryje zoznam **aj export**. Raw SQL exportu (`EdocumentService`) sa netreba dotknúť. |

## 2. Kontrakt FE ↔ BE (A a B bežia paralelne)

### 2.1 Nový REST `webresources/sc/econtractManager` (len `administrator`, `systemAdministrator`)

| Metóda | Cesta | Telo | Odpoveď |
|---|---|---|---|
| POST | `/query` | `FindParameters` (klient posiela prázdne `{}`) | `{items: [EcontractManager], totalCount}` |
| POST | `/` | `EcontractManager` bez `id` | `200` + uložený objekt; `400` bez `systemUserId`; `409` + `{"content": "ECONTRACT_MANAGER_ALREADY_ASSIGNED"}` (`StringResponse`), ak používateľ už priradenie má |
| POST | `/{id}` | `EcontractManager` s `id` | `200` + uložený objekt; `404` pre neexistujúce `id`. `systemUserId` sa nemení, server berie hodnotu z DB. |
| DELETE | `/{id}` | — | `200` |
| (všetky) | | ako neadministrátor | `403` |

```json
{
  "id": 3,
  "systemUserId": 42,
  "systemUser": { "id": 42, "formattedName": "Novák Ján", "contractManager": false, "...": "..." },
  "rules": [
    {
      "id": 7,
      "organizationDirectories": [ { "id": 11, "organizationDirectoryId": 5, "organizationDirectory": { "id": 5, "name": "Odbor A" } } ],
      "econtractTypes":          [ { "id": 12, "econtractTypeId": 2, "econtractType": { "id": 2, "name": "Nájomná zmluva", "active": true } } ]
    },
    { "id": 8, "organizationDirectories": [], "econtractTypes": [ { "econtractTypeId": 4 } ] }
  ]
}
```

- `systemUser`, `organizationDirectory` a `econtractType` sú len na čítanie (`insertable = false, updatable = false`). Klient posiela len ID.
- Pri uložení klient posiela **celý strom**. Pravidlá a položky **bez `id`**, server nahradí zoznam (`orphanRemoval` + `@PrivateOwned`). `id` priradenia sa posiela.
- Spätné väzby (`rule.econtractManager`, `item.econtractManagerRule`) sa do JSON neposielajú (`@JsonIgnore` na getteri).

### 2.2 Nové prechodné polia

| Pole | Kde v odpovedi | Význam |
|---|---|---|
| `Econtract.currentUserIsManager` (boolean) | `GET sc/econtract/{id}`, `POST sc/econtract/query`, `POST sc/econtract/queryAll` (nie `queryAllArchive`) | `true` pre globálneho správcu a pre správcu, ktorého pravidlo pokrýva zmluvu **alebo jej rodiča** (dodatok). Cudzí koncept vždy `false`. Na vstupe sa ignoruje (`@Transient`). Odpoveď `POST sc/econtract/{id}` (uloženie) ho môže mať `null`. |
| `SystemUser.econtractManagerAssigned` (boolean) | `GET sc/user` (aktuálny používateľ) | Používateľ má priradenie v `econtract_manager` (aj bez pravidiel). |

### 2.3 Zmeny existujúcich endpointov

- `query` / `queryAll`: správca s pravidlami vidí navyše zmluvy v rozsahu. Ostatní rovnako ako doteraz. Filtre viditeľnosti poslané klientom (`userId`, `visibleForOrganizationDirectory`, `conceptVisibility`, `isSendToCez`, `includeSoftDeleted`, `managerScope*`) server ignoruje.
- **Nové `403`** (bez práva = ani vlastník, ani správca v rozsahu):
  - `POST sc/econtract/{id}` — ako doteraz, len podmienka je `isOwner || isManagerOf` (archivár bez zmeny);
  - `DELETE sc/econtract/{id}` (nie správca v rozsahu a nie autor konceptu), `GET sc/econtract/cancel/{id}` (nie správca v rozsahu a nie autor);
  - `sc/econtract/{econtractId}/econtractActivity` (create, update, delete), `POST sc/econtract/{econtractId}/econtractComment` — bez vlastníctva, rozsahu (a pri komentári bez ostatných doterajších rolí);
  - `sc/econtractCommentingSettings`, `sc/econtractApprovalSettings` (create, update, delete, bulkUpdate), `sc/econtractTemplate` (create, update, delete), `POST sc/activityStepSetting/econtractZfk/bulkUpdate` — bez checkboxu a bez priradenia;
  - `GET sc/econtract/exportToExcelAll` pre neadministrátora.
- **`400` ako doteraz:** `moveCommenting`, `moveApproval`, `moveZfk`, `cancelActivity`, `deleteFile`, upload (`checkIfEditAvailable`) — len podmienka správcu je `isManagerOf`.
- **Nové `404`:** `PUT sc/econtract/copy` (niektoré `sourceIds` mimo viditeľnosti), `generatePdf*`, `generateAnnotation`, `generateCoverSheet` mimo viditeľnosti.
- `POST sc/econtract/exportToExcel`: požiadavka rovnaká, obsah = viditeľnosť zoznamu (bez výnimky `IS NULL`, bez cudzích konceptov, s rozsahom správcu).

---

## 3. ČASŤ A — BACKEND EP-13747 (`publicERANET-server`, agent `executor-backend`)

Poradie: A1 → A2 → A3 → A4 → A5 → A6. Potom A7, A8, A9, A10, A11 (A7, A9, A11 sú v `EcontractService`, za sebou; A8 a A10 v iných súboroch, súbežne). A12 na konci. Komentáre v kóde anglické, jednoriadkové, len zámer. Odsadenie podľa súboru: `EcontractService`, `EcontractDao`, `EcontractRoleService` a nové služby majú tabulátory (miestami 4 medzery, rešpektovať okolie), nové entity 4 medzery ako šablóna.

### A1 — Liquibase (`src/main/sql/2.4.0/db.changelog-EP13747.xml`, author `m.bijalko`)

- Kópia `2.4.0/db.changelog-EP13267.xml` (hlavička xsd 3.1, každý changeset `preConditions onFail="MARK_RAN"` + `<not><tableExists …/></not>`, `rollback` `dropTable`, stĺpce `INT(10)`, FK `CASCADE`/`CASCADE`, `deferrable="false" initiallyDeferred="false"`).

| changeSet id | Obsah |
|---|---|
| `create-econtract-manager-EP-13747` | `econtract_manager`: `id` (autoIncrement, PK), `system_user_id` (NOT NULL). `addUniqueConstraint` `UQ_econtract_manager_system_user`. FK `FK_econtract_manager_to_system_user` → `system_user.id`. |
| `create-econtract-manager-rule-EP-13747` | `econtract_manager_rule`: `id`, `econtract_manager_id` (NOT NULL). FK `FK_econtract_manager_rule_to_manager` → `econtract_manager.id`. |
| `create-econtract-manager-rule-organization-directory-EP-13747` | `econtract_manager_rule_organization_directory`: `id`, `econtract_manager_rule_id`, `organization_directory_id` (oba NOT NULL). FK `FK_econ_manager_rule_org_dir_to_rule` → `econtract_manager_rule.id`, `FK_econ_manager_rule_org_dir_to_org_dir` → `organization_directory.id`. |
| `create-econtract-manager-rule-type-EP-13747` | `econtract_manager_rule_type`: `id`, `econtract_manager_rule_id`, `econtract_type_id` (oba NOT NULL). FK `FK_econ_manager_rule_type_to_rule` → `econtract_manager_rule.id`, `FK_econ_manager_rule_type_to_econtract_type` → `econtract_type.id`. |

- `src/main/sql/db.changelog-master.xml`: za `include` `EP13267` (posledný riadok pred `</databaseChangeLog>`) pridať `<include file=".\2.4.0\db.changelog-EP13747.xml" relativeToChangelogFile="true"/>`.
- Žiadne INSERT, migrácia sa nerobí.
- **Verifikácia:** migrácia lokálnej DB prebehne bez chyby, `SHOW CREATE TABLE` 4 tabuliek ukáže FK a unikátny kľúč, druhý beh = `MARK_RAN`. `LiquibaseMasterChangelogTest` (A12) prejde.

### A2 — Entity (`dto/`), `Econtract`, `SystemUser`, registrácia

- **Nové entity** = kópia súborov šablóny `dto/EdocumentManager*.java` (`git show faa7ae6ea -- src/main/java/sk/innovis/eranetpublic/server/dto/EdocumentManager*.java`):
  - `dto/EcontractManager.java` — `@Table(name = "econtract_manager")`, `ENTITY_NAME = "EcontractManager"`, `PROPERTY_NAME_SYSTEM_USER_ID = "systemUserId"`, `id`, `systemUserId`, read-only `@ManyToOne SystemUser systemUser`, `@OneToMany(cascade = ALL, mappedBy = "econtractManager", orphanRemoval = true) @PrivateOwned List<EcontractManagerRule> rules`;
  - `dto/EcontractManagerRule.java` — `econtract_manager_rule`, `@ManyToOne EcontractManager econtractManager` (`@JoinColumn(name = "econtract_manager_id")`, getter `@JsonIgnore`), `List<EcontractManagerRuleOrganizationDirectory> organizationDirectories`, `List<EcontractManagerRuleType> econtractTypes` (oba `mappedBy = "econtractManagerRule"`, `@PrivateOwned`). **Bez `isX()`/`getX()` s logikou.**
  - `dto/EcontractManagerRuleOrganizationDirectory.java` — `econtract_manager_rule_organization_directory`, `econtractManagerRule` (`@JsonIgnore` getter), `organizationDirectoryId`, read-only `OrganizationDirectory organizationDirectory`;
  - `dto/EcontractManagerRuleType.java` — `econtract_manager_rule_type`, `econtractManagerRule` (`@JsonIgnore` getter), `@Column(name = "econtract_type_id") Integer econtractTypeId`, read-only `@ManyToOne EcontractType econtractType`.
- **`src/main/resources/META-INF/persistence.xml`:** za `…dto.EdocumentManagerRuleType` (`:299`) pridať 4× `<class>sk.innovis.eranetpublic.server.dto.EcontractManager…</class>`.
- **`dto/Econtract.java`:**
  - konštanty za `FILTER_AVAILABILITY` (`:57`):

    ```java
    public final static String FILTER_MANAGER_SCOPE = "managerScope";
    public final static String FILTER_MANAGER_SCOPE_ORGANIZATION_DIRECTORIES = "managerScopeOrganizationDirectories";
    public final static String FILTER_MANAGER_SCOPE_TYPES = "managerScopeTypes";
    ```
  - prechodné pole za `organizationDirectory` (`:423-425`), `javax.persistence.*` je už importované (`:13`):

    ```java
    // Computed per request: the current user may manage this econtract (global manager or matching rule); never persisted.
    @Transient
    private Boolean currentUserIsManager;
    ```
    + `getCurrentUserIsManager()` / `setCurrentUserIsManager(Boolean)` pri getteroch `organizationDirectory` (`:1382-1395`).
- **`dto/SystemUser.java`:** za `edocumentManagerAssigned` (`:272-274`) pridať

  ```java
  // Computed for the current user only: has an econtract manager assignment (rules); never persisted.
  @Transient
  private Boolean econtractManagerAssigned;
  ```
  + getter/setter za `setEdocumentManagerAssigned` (`:509-511`).
- **`dao/helpDto/FindParameters.java:35`:** komentár `// Set only on the server (edocument manager scope); …` → `// Set only on the server (edocument and econtract manager scope); never read from or written to JSON.` Nič iné sa v súbore nemení (časť C ho nemení vôbec).
- **Verifikácia:** build (A12). Po nasadení WildFly naštartuje bez chyby EclipseLink.

### A3 — DAO, REST služba priradenia, aktuálny používateľ

- **`dao/EcontractManagerDao.java`:** kópia `dao/EdocumentManagerDao.java` (`super(EcontractManager.class)`, `getFieldsForSearch()` → `new String[0]`).
- **`service/EcontractManagerService.java`:** kópia `service/EdocumentManagerService.java`:
  - `@Path("sc/econtractManager")`, `@RolesAllowed({SystemUserGroup.ROLE_NAME_SYSTEM_ADMINISTRATOR, SystemUserGroup.ROLE_NAME_ADMINISTRATOR})`;
  - `private static final String ECONTRACT_MANAGER_ALREADY_ASSIGNED = "ECONTRACT_MANAGER_ALREADY_ASSIGNED";`
  - `create` (400 bez `systemUserId`, 409 + `StringResponse`), `update` (404, `systemUserId` z DB), `delete`, `findAll` (`/query`), `@PermitAll findAllInternal`, `@PermitAll findByUserIdInternal(Integer)`, `setupWithReferences` (spätné väzby pravidiel a položiek, null-safe);
  - **nevstrekuje** `EcontractRoleService` ani `EcontractService` (žiadny cyklus).
- **`service/ApplicationConfig.java`:** za `EdocumentManagerService` (`:243`) pridať `resources.add(sk.innovis.eranetpublic.server.service.EcontractManagerService.class);`.
- **`service/SystemUserService.java`:**
  - za `@EJB private EdocumentManagerService edocumentManagerService;` (`:131-132`) pridať `@EJB private EcontractManagerService econtractManagerService;`;
  - za `:148` pridať `result.setEcontractManagerAssigned(econtractManagerService.findByUserIdInternal(result.getId()) != null);`.
- **Verifikácia:** ako admin `POST /query`, create, update so zmenou pravidiel (staré riadky v DB zmiznú), delete (DB prázdna vrátane detí). Druhý create pre toho istého používateľa = 409. Bežný používateľ `/query` = 403. `GET sc/user` má `econtractManagerAssigned`.

### A4 — Vyhodnotenie rozsahu (`service/EcontractRoleService.java`)

- Importy: `sk.innovis.eranetpublic.server.dao.helpDto.QueryFilter`, `javax.ejb.EJB` (`dto.*`, `java.util.*`, `Collectors` už sú).
- `@EJB private EcontractManagerService econtractManagerService;`
- Metódy = kópia `EdocumentRoleService:85-195` (stav po `faa7ae6ea`) s týmito rozdielmi:
  - `isGlobalManager(user)` = `user != null && Boolean.TRUE.equals(user.getContractManager())`;
  - typy: `EcontractManager`, `EcontractManagerRule`, `getEcontractTypes()`, `EcontractManagerRuleType::getEcontractTypeId`, `Econtract.FILTER_MANAGER_SCOPE*`;
  - `isForeignConcept` = `Econtract.Status.Concept.equals(econtract.getStatus()) && !Objects.equals(econtract.getCreationAuthorId(), user.getId())`;
  - **dedenie dodatku:**

    ```java
    // A rule covers the econtract itself or, for an addendum, its parent econtract.
    private boolean ruleCovers(final EcontractManagerRule rule, final Econtract econtract) {
    	return ruleMatches(rule, econtract)
    		|| (econtract.getParentEcontract() != null && ruleMatches(rule, econtract.getParentEcontract()));
    }

    // Inside a rule organization directory AND econtract type of the given econtract; an empty list does not restrict.
    private boolean ruleMatches(final EcontractManagerRule rule, final Econtract econtract) {
    	// body of EdocumentRoleService.ruleCovers (isRuleEmpty → false, directory and type check)
    }
    ```
- Verejné API (rovnaké mená ako šablóna): `isGlobalManager(SystemUser)`, `canManageModuleSettings(SystemUser)`, `getEffectiveManagerRules(SystemUser)`, `isManagerOf(Econtract, SystemUser)`, `isManagerOf(Econtract, SystemUser, List<EcontractManagerRule>)`, `buildManagerScopeFilter(List<EcontractManagerRule>)`.
- **Sémantika musí sedieť s A5:** `null` hodnota pri neprázdnom zozname = nepokryté; zložka plocho; `isManagerOf` = `false` pre `null` zmluvu/používateľa a pre cudzí koncept, inak `isGlobalManager || rules.anyMatch(ruleCovers)`.
- **Verifikácia:** test A12.

### A5 — Predikát rozsahu a výber ID (`dao/EcontractDao.java`)

- V `getWhere` za `includeSoftDeletedFilter` (`:48`):

  ```java
  // Manager scope comes only from the server; filters with these names sent by the client are dropped
  findParameters.removeFiltersByName(Econtract.FILTER_MANAGER_SCOPE, Econtract.FILTER_MANAGER_SCOPE_ORGANIZATION_DIRECTORIES, Econtract.FILTER_MANAGER_SCOPE_TYPES);
  final Predicate managerScope = buildManagerScopePredicate(findParameters.getManagerScopeFilter(), criteriaBuilder, from);
  ```
- `:135` a `:274`: `result.add(finalPredicate)` → `result.add(orWithManagerScope(finalPredicate, managerScope, criteriaBuilder));`. Bloky `:211`, `:232`, `:296` sa nemenia.
- Nové metódy za `getWhere` (pred `getFieldsForSearch`, `:352`). `orWithManagerScope`, `toIntegers` a `findIds` sú kópia `EdocumentDao:383-406` (s `Econtract`, `Econtract_`). Rozdiel je dedenie dodatku:

  ```java
  // OR of the user's rules; a rule (organization directory AND econtract type) is met by the econtract or by its parent; null without scope.
  private Predicate buildManagerScopePredicate(final QueryFilter managerScopeFilter, final CriteriaBuilder criteriaBuilder, final From from) {
  	if (managerScopeFilter == null || managerScopeFilter.getQueryFilters() == null) {
  		return null;
  	}
  	From parent = null;
  	final List<Predicate> rules = new ArrayList<>();
  	for (QueryFilter ruleFilter : managerScopeFilter.getQueryFilters()) {
  		final Predicate ownMatch = buildRulePredicate(ruleFilter, criteriaBuilder, from);
  		// a rule without conditions grants nothing
  		if (ownMatch == null) {
  			continue;
  		}
  		if (parent == null) {
  			parent = from.join(Econtract_.parentEcontract, JoinType.LEFT);
  		}
  		rules.add(criteriaBuilder.or(ownMatch, buildRulePredicate(ruleFilter, criteriaBuilder, parent)));
  	}
  	return rules.isEmpty() ? null : criteriaBuilder.or(rules.toArray(new Predicate[rules.size()]));
  }

  // Organization directory AND econtract type of one rule on the given econtract; null for a rule without conditions.
  private Predicate buildRulePredicate(final QueryFilter ruleFilter, final CriteriaBuilder criteriaBuilder, final From econtract) {
  	// loop of EdocumentDao.buildManagerScopePredicate:366-375 over ruleFilter.getQueryFilters():
  	//   FILTER_MANAGER_SCOPE_ORGANIZATION_DIRECTORIES -> econtract.get(Econtract_.organizationDirectoryId).in(toIntegers(values))
  	//   FILTER_MANAGER_SCOPE_TYPES                   -> econtract.get(Econtract_.agreementType1).in(toIntegers(values))
  	// return conditions.isEmpty() ? null : criteriaBuilder.and(conditions)
  }
  ```
  `LEFT JOIN` na `@ManyToOne` nenásobí riadky. Join vznikne len pri neprázdnom rozsahu, iným používateľom sa SQL nemení.
- `findIds(FindParameters)` (kópia `EdocumentDao.findIds:395-406`, `Root<Econtract>`, `Econtract_.id`).
- **Verifikácia:** build. T1 overí SQL v `server.log`: `OR` s `IN` za existujúcou viditeľnosťou a `LEFT OUTER JOIN econtract` na `parent_econtract_id`.

### A6 — Zoznam a detail (`service/EcontractService.java`)

- Pod deklaráciu triedy (`:89`) konštanta (kópia šablóny `EdocumentService:76-86`):

  ```java
  // Visibility filters only the server may add; the same names sent by the client are dropped.
  private static final String[] SERVER_ONLY_VISIBILITY_FILTERS = {
  	Econtract.FILTER_USER_ID,
  	Econtract.FILTER_VISIBLE_FOR_ORGANIZATION_DIRECTORY,
  	Econtract.FILTER_CONCEPT_VISIBILITY,
  	Econtract.FILTER_IS_SEND_TO_CEZ,
  	Econtract.FILTER_INCLUDE_SOFT_DELETED,
  	Econtract.FILTER_MANAGER_SCOPE,
  	Econtract.FILTER_MANAGER_SCOPE_ORGANIZATION_DIRECTORIES,
  	Econtract.FILTER_MANAGER_SCOPE_TYPES
  };
  ```
- **`findAllInternal` (`:947-979`)** sa rozdelí ako v šablóne (`EdocumentService.findAllInternal` po `faa7ae6ea`). Výsledok je pre doterajšie roly rovnaký:

  ```java
  @PermitAll
  public FindResult findAllInternal(final FindParameters parameters) {
  	final SystemUser user = getCurrentUser();
  	final List<EcontractManagerRule> managerRules = getManagerRules(user);
  	addVisibilityFilters(parameters, user, managerRules);
  	final FindResult<Econtract> result = findAllAndSort(parameters);
  	markManagedEcontracts(result.getItems(), user, managerRules);
  	return result;
  }

  // Rules of a manager with an assignment; a global manager manages everything without them.
  private List<EcontractManagerRule> getManagerRules(final SystemUser user) { … }

  // Same visibility for the list, the copy/PDF check and the Excel export.
  private void addVisibilityFilters(final FindParameters parameters, final SystemUser user, final List<EcontractManagerRule> managerRules) {
  	parameters.removeFiltersByName(SERVER_ONLY_VISIBILITY_FILTERS);
  	if (!seesAllEcontracts(user)) {
  		// existing author (:953-965) / user (:966-969) / keeper (:970-973) branches, unchanged
  		parameters.setManagerScopeFilter(econtractRoleService.buildManagerScopeFilter(managerRules));
  	}
  	// existing concept filter (:976-977), always
  }

  // Administrator, buyer, global manager and econtract observer see every econtract except foreign concepts.
  private boolean seesAllEcontracts(final SystemUser user) {
  	return Boolean.TRUE.equals(user.isInRole(SystemUserGroupType.administrator)) || Boolean.TRUE.equals(user.getBuyer())
  		|| econtractRoleService.isGlobalManager(user) || user.isInRole(SystemUserGroupType.econtractObserver);
  }

  private void markManagedEcontracts(final List<Econtract> econtracts, final SystemUser user, final List<EcontractManagerRule> managerRules) { … }
  ```
- **`getEntityById` (`:909-915`)** — bez kontroly viditeľnosti, len príznak:

  ```java
  @GET
  @Path("{id}")
  @Override
  public Econtract getEntityById(@PathParam("id") final Integer id) {
  	// Not restricted on purpose: the planning module reads econtracts the user does not see in the list
  	final Econtract econtract = getEntityByIdInternal(id);
  	if (econtract != null) {
  		econtract.setCurrentUserIsManager(econtractRoleService.isManagerOf(econtract, getCurrentUser()));
  	}
  	return econtract;
  }
  ```
  `getEntityByIdInternal` (`:917-919`) sa nemení.
- **Verifikácia:** build. Podvrhnutý filter `userId` v `POST sc/econtract/query` sa ignoruje (test A12). `GET sc/econtract/{id}` vráti `currentUserIsManager`.

### A7 — Akcie nad zmluvou, kópia, PDF (`service/EcontractService.java`)

| Metóda (riadok) | Zmena |
|---|---|
| `update` (`:393`) | `Boolean.TRUE.equals(currentUser.getContractManager())` → `econtractRoleService.isManagerOf(existingEcontract, currentUser)`. Komentár `:394` → `// owner, author or econtract manager in scope may edit`. Vetva archivára `:400-407` bez zmeny. |
| `moveCommenting` (`:548`), `moveApproval` (`:597`), `moveZfk` (`:849`) | `Boolean.TRUE.equals(currentUser.getContractManager())` → `econtractRoleService.isManagerOf(econtract, currentUser)` |
| `cancelActivity` (`:652`) | `!Boolean.TRUE.equals(currentUser.getContractManager())` → `!econtractRoleService.isManagerOf(econtract, currentUser)`. `BAD_REQUEST` ostáva. |
| `checkIfEditAvailable` (`:1887`) | `(currentUser.getContractManager() != null && Boolean.TRUE.equals(…))` → `econtractRoleService.isManagerOf(econtract, currentUser)`. Kontrola pozorovateľa (`:1882-1886`) ostáva prvá (ako šablóna O7). |
| `deleteFile` (`:2170-2183`) | `final boolean isManager = econtractRoleService.isManagerOf(econtract, currentUser);`, oba `!currentUser.getContractManager()` → `!isManager` (odstráni NPE). |
| `delete` (`:1690`) | Po načítaní: `if (source == null) { return Response.status(Response.Status.NOT_FOUND).build(); }` a `if (!canDeleteEcontract(source, getCurrentUser())) { return Response.status(Response.Status.FORBIDDEN).build(); }` |
| `cancel` (`:1705`) | Rovnako s `canCancelEcontract`. |
| `copy` (`:1721`) | Pred `super.copy`: pre každé `copyParameters.getSourceIds()` (null-safe) `checkIfEcontractVisibleForCurrentUser(sourceId)` s komentárom `// only econtracts the current user can see may be copied`. |
| `generatePdf` (`:2384`), `generatePdfCheckListSK` (`:2393`), `generatePdfCheckListEN` (`:2402`), `generateAnnotationDocx` (`:2411`), `generateCoverSheet` (`:2420`) | Prvý riadok `checkIfEcontractVisibleForCurrentUser(econtractId);`, potom pôvodné `super.getEntityById`. `saveToProcurement` (`:2429`) bez zmeny (§0). |

```java
// Mirrors the list actions: manager in scope, or the author while the econtract is a concept.
private boolean canDeleteEcontract(final Econtract econtract, final SystemUser user) {
	return econtractRoleService.isManagerOf(econtract, user)
		|| (Objects.equals(econtract.getCreationAuthorId(), user.getId()) && Econtract.Status.Concept.equals(econtract.getStatus()));
}

// Mirrors the list actions: manager in scope or the author.
private boolean canCancelEcontract(final Econtract econtract, final SystemUser user) {
	return econtractRoleService.isManagerOf(econtract, user) || Objects.equals(econtract.getCreationAuthorId(), user.getId());
}
```

- **`checkIfEcontractVisibleForCurrentUser` (`:2046-2060`)** sa rozdelí, správanie `loadVersions` ostáva:

  ```java
  // Same visibility as the econtract list; not found if the current user cannot see the econtract
  private void checkIfEcontractVisibleForCurrentUser(final String econtractId) {
  	final Integer id;
  	try { id = Integer.valueOf(econtractId); } catch (NumberFormatException ex) { throw new WebApplicationException(Response.Status.BAD_REQUEST); }
  	checkIfEcontractVisibleForCurrentUser(id);
  }

  private void checkIfEcontractVisibleForCurrentUser(final Integer id) {
  	// body :2053-2059 (findAllInternal with id filter, distinct, 404 + logger.warn)
  }
  ```
- **Verifikácia:** `grep -n "getContractManager" service/EcontractService.java` nenájde nič.

### A8 — Aktivity a komentáre

- **`service/EcontractActivityService.java`:** `:69`, `:102`, `:141`: podmienka → `if (!econtractRoleService.isOwner(econtract, currentUser) && !econtractRoleService.isManagerOf(econtract, currentUser))`. Tým zmizne chyba `FALSE.equals` (Z2). Načítanie `econtractService.getEntityById` (`:62, :95, :139`) a `null` kontroly ostávajú.
- **`service/EcontractCommentService.java:69`:** `!Boolean.TRUE.equals(currentUser.getContractManager())` → `!econtractRoleService.isManagerOf(econtract, currentUser)`. Ostatné podmienky `:68-73` ostávajú.
- **Verifikácia:** `grep -n "getContractManager" service/EcontractActivityService.java service/EcontractCommentService.java` nič nenájde.

### A9 — Export do Excelu (`service/EcontractService.java`)

- **`findAllInternalForExcel` (`:998-999`):** podpis `(final FindParameters parameters, final Set<Integer> visibleIds)`; prvý riadok `parameters.removeFiltersByName(SERVER_ONLY_VISIBILITY_FILTERS);` (pred `entityManager.unwrap`).
- Tesne pred `final StringBuilder idListBuilder` (`:1349`), vnútri `try`:

  ```java
  // Only econtracts the current user may see in the list (also drops foreign concepts)
  ids.retainAll(visibleIds);
  if (ids.isEmpty()) {
  	return new ArrayList<>();
  }
  ```
- **Nová metóda** (za `exportToExcelAll`):

  ```java
  // Ids visible in the econtract list for the current user, without loading the entities.
  private Set<Integer> findVisibleEcontractIds() {
  	final SystemUser user = getCurrentUser();
  	final FindParameters parameters = new FindParameters();
  	addVisibilityFilters(parameters, user, getManagerRules(user));
  	return new HashSet<>(econtractDao.findIds(parameters));
  }
  ```
- **`exportToExcel` (`:3363-3388`):** zmazať `SystemUser user = getCurrentUser();` a celý blok filtrov podľa používateľa (vrátane výnimky `getBuyer()` — nákupca vidí v exporte to isté ako v zozname, teda všetko). `:3393` → `findAllInternalForExcel(findTaskByEcontract, findVisibleEcontractIds())`.
- **`exportToExcelAll` (`:3412-3414`):** pridať `@RolesAllowed({SystemUserGroup.ROLE_NAME_SYSTEM_ADMINISTRATOR, SystemUserGroup.ROLE_NAME_ADMINISTRATOR})`, `:3420` → `findAllInternalForExcel(parameters, findVisibleEcontractIds())` (admin dostane všetko okrem cudzích konceptov).
- Bloky `userIdFilter` a `visibleForOrganizationDirectoryFilter` v raw SQL (`:1135-1203`) **sa nemenia**. Po `removeFiltersByName` sa nespustia (Z7, **O6**).
- **Verifikácia:** T4. V `server.log` je jeden `SELECT DISTINCT t0.ID …` s viditeľnosťou a potom existujúce raw dotazy.

### A10 — Nastavenia modulu (predvoľby, šablóny, ZFK)

- **`service/EcontractCommentingSettingsService.java` a `service/EcontractApprovalSettingsService.java`** (kópia zmien šablóny v `EdocumentCommentingSettingsService` / `EdocumentApprovalSettingsService`):
  - `@EJB private EcontractRoleService econtractRoleService;`
  - `private void checkIfCanManageModuleSettings()` — `canManageModuleSettings(getCurrentUser())`, inak `logger.warn("User {} is not an econtract manager and tried to change econtract presets", …)` + `WebApplicationException(FORBIDDEN)`;
  - `create` (`:41`), `update` (`:89`), `delete` (`:82`): `checkIfCanManageModuleSettings();` na začiatok;
  - `bulkUpdate` (`:48-58`): telo → `checkIfCanManageModuleSettings(); return super.bulkUpdate(…);` (zmizne NPE `== true`). Ak potom ostane nepoužitý import `SystemUser`, nechať (používa ho nová metóda).
  - `query` / `findAllInternal` sa nemenia (aktivity čítajú predvoľby, Z10).
- **`service/EcontractTemplateService.java`:**
  - `@Resource private SessionContext sessionContext;` + `@Override protected SessionContext getSessionContext()` (Z9), importy `javax.annotation.Resource`, `javax.ejb.SessionContext`, `dto.SystemUser`;
  - `@EJB EcontractRoleService`, rovnaká `checkIfCanManageModuleSettings()` (text `…econtract templates`);
  - volať na začiatku `create` (`:40`), `update` (`:48`), `delete` (`:70`);
  - zakomentované `@RolesAllowed` (`:38, :46, :68`) zmazať;
  - `getEntityById` a `query` bez kontroly.
- **`service/ActivityStepSettingEcontractZfkService.java`:** `@EJB private EcontractRoleService econtractRoleService;`, rovnaká `checkIfCanManageModuleSettings()` (text `…econtract ZFK presets`), volať na začiatku `bulkUpdate` (`:62`). Import `javax.ws.rs.WebApplicationException`, `dto.SystemUser`. `findAll` / `findAllInternal` bez zmeny.
- **Verifikácia:** ako používateľ bez checkboxu a bez priradenia `POST sc/econtractTemplate`, `POST sc/econtractCommentingSettings/bulkUpdate`, `POST sc/activityStepSetting/econtractZfk/bulkUpdate` = 403, aj pri `contractManager = null` (nie 500). S priradením bez pravidiel = 200.

### A11 — Kalendár končiacich zmlúv (`EcontractService.findAllEndingInRangeForUser:3441-3470`)

```java
public FindResult<Econtract> findAllEndingInRangeForUser(Long startDate, Long endDate, SystemUser systemUser){
	List<QueryFilter> queryFilters = new ArrayList<>();
	final List<EcontractManagerRule> managerRules = getManagerRules(systemUser);
	final boolean isGlobalManager = econtractRoleService.isGlobalManager(systemUser);

	// global manager sees all; others their own econtracts as author, managers with rules also the ones in scope
	if (!isGlobalManager && managerRules.isEmpty()) {
		// existing byAuthorId filter (:3445-3446)
	}
	// existing date range, statuses and findParameters (:3448-3469), unchanged
	final FindResult<Econtract> found = findAll(findParameters);
	return managerRules.isEmpty() ? found : keepAuthoredOrManaged(found, systemUser, managerRules);
}

// Ending econtracts of a manager with rules: the ones the user authored and the ones in the manager scope.
private FindResult<Econtract> keepAuthoredOrManaged(final FindResult<Econtract> found, final SystemUser user, final List<EcontractManagerRule> managerRules) {
	// new FindResult, addItem for each item with Objects.equals(creationAuthorId, user.getId()) || econtractRoleService.isManagerOf(item, user, managerRules)
	// setTotalCount(number of kept items) — same API as findAllArchive (:937-944)
}
```

- `getManagerRules` pre globálneho správcu vráti prázdny zoznam, takže vetva globálneho správcu nefiltruje nič.
- Pre používateľa bez checkboxu a bez pravidiel je správanie rovnaké ako doteraz.
- **Verifikácia:** T5 (kalendár správcu s pravidlom ukáže končiacu zmluvu v rozsahu, ktorej nie je autorom).

### A12 — Testy, build, záverečná kontrola

- **Nové testy** (JUnit 4 + Mockito, vzory sú testy šablóny):
  1. `src/test/java/sk/innovis/eranetpublic/server/dao/EcontractDaoManagerScopeTest.java` — kópia `EdocumentDaoManagerScopeTest` (filter od klienta zahodený aj vnorený, serverový sa použije, `managerScopeFilter` sa nedá nastaviť ani zapísať cez JSON). Navyše: pri serverovom rozsahu sa zavolá `from.join(nullable(SingularAttribute.class), eq(JoinType.LEFT))` (rodič dodatku). Bez rozsahu sa `join` na rodiča nezavolá.
  2. `src/test/java/sk/innovis/eranetpublic/server/service/EcontractRoleServiceManagerScopeTest.java` — kópia `EdocumentRoleServiceManagerScopeTest` (pravidlo podľa zložky, druhu, oboch, dve pravidlá, prázdne pravidlo, bez priradenia, checkbox, `null` checkbox, nastavenia modulu, cudzí/vlastný koncept, tvar filtra). Navyše **dodatok:**
     - dodatok (vlastná zložka 6, druh „Dodatok" 9) s rodičom (5, 2), pravidlo (5) → spravovaný; pravidlo (druh 2) → spravovaný; pravidlo (6, 2) → nie (ani on, ani rodič nespĺňa obe);
     - zmluva bez rodiča a mimo pravidla → nie;
     - cudzí koncept-dodatok s rodičom v rozsahu → nie.
  3. `src/test/java/sk/innovis/eranetpublic/server/service/EcontractServiceVisibilityTest.java` — kópia `EdocumentServiceVisibilityTest` s rozdielmi:
     - podvrhnuté `userId`, `conceptVisibility`, `includeSoftDeleted`, `isSendToCez`, `visibleForOrganizationDirectory` sa nahradia serverovými; archivár (`econtractKeeper = true`) dostane práve jeden serverový `isSendToCez`;
     - **detail skrytej zmluvy nie je 404:** `dao.getEntityById(5)` vráti zmluvu → `getEntityById(5)` ju vráti s `currentUserIsManager = false`;
     - `copy`, `generatePdf`, `generateCoverSheet` skrytej zmluvy = 404;
     - `delete` a `cancel` viditeľnej zmluvy iného autora (nie koncept) bez rozsahu = `Response` 403;
     - `exportToExcelAll` má `@RolesAllowed` s administrátorom (reflexia na metóde);
     - `findAllEndingInRangeForUser` so správcom s pravidlom: bez filtra autora a výsledok obsahuje len vlastné + spravované zmluvy.
- **Build:** `JAVA_HOME="/c/Program Files/Java/jdk1.8.0_351" mvn -q -DskipTests clean package` v `publicERANET-server/`. Pod JDK 21 padá statický weaver. (Šablóna `-o` nepoužila. Ak nie je sieť, dá sa pridať `-o`, lokálne `.m2` stačí.)
- **Testy:** `JAVA_HOME="/c/Program Files/Java/jdk1.8.0_351" mvn -q test`, všetky prejdú (vrátane testov EP-13267 a `LiquibaseMasterChangelogTest`). Jednotlivo `-Dtest=EcontractRoleServiceManagerScopeTest`.
- **Grepy:**
  - `grep -rn "getContractManager" src/main/java/sk/innovis/eranetpublic/server/service/Econtract*.java src/main/java/sk/innovis/eranetpublic/server/service/ActivityStepSettingEcontractZfkService.java` nájde len `EcontractRoleService.isGlobalManager`;
  - `grep -rn "getContractManager" src/main/java` mimo týchto súborov ukáže len pôvodné miesta mimo eZmlúv (`AgreementService:610`, `SystemUserService` …), nič nové.
- `git diff --stat` = súbory zo sekcie 0 (časť A), žiadny súbor `Edocument*`.

---

## 4. ČASŤ B — FRONTEND EP-13747 (`publicERANET-client`, agent `executor-frontend`)

ES5, tabulátory, jednoduché úvodzovky, array DI, JSHint. Komentáre anglické, jednoriadkové. UI je kópia sekcie a dialógu správcu z EP-13267 (`views/edocuments/edocumentSettings.html:143-197`, `views/edocuments/edocumentManagerDialog.html`, `controllers/edocuments/edocumentManagerDialog.js`), žiadne nové komponenty ani CSS. Diff šablóny: `git show ad8805f46` v `publicERANET-client`.

### B1 — Resource (`scripts/service/resources/econtractManagers.js`)

- Kópia `scripts/service/resources/edocumentManagers.js`: `EcontractManagersResource` (`webresources/sc/econtractManager/:id`, `query` POST `…/query`, `update` POST `…/:id`) a wrapper `EcontractManagers` s `loadAll`, `getEcontractManagers`, `create`, `update`, `delete`.
- `index.html`: za `<script src='scripts/service/resources/econtractTypes.js'></script>` (`:336`) pridať `<script src="scripts/service/resources/econtractManagers.js"></script>`.
- **Verifikácia:** JSHint 0.

### B2 — Dialóg správcu (`scripts/controllers/econtracts/econtractManagerDialog.js`, `views/econtracts/econtractManagerDialog.html`)

- **Controller `EcontractManagerDialogController`** = kópia `EdocumentManagerDialogController`:
  - DI: `$scope`, `$uibModalInstance`, `OrganizationDirectories`, `EcontractTypes`, `EcontractManagers`, `Users`, `Alerts`, `$translate`, `FormUnsavedChecker`, `econtractManager`, `assignedUserIds`;
  - pravidlo v UI = `{organizationDirectories: [], econtractTypes: []}`; `toRuleModel` mapuje `rule.econtractTypes` → `'econtractType'`; `toRulePayload` → `{econtractTypeId: t.id}` (bez `id`, `_.uniqBy`);
  - načítanie druhov: `EcontractTypes.loadEcontractTypes(undefined, undefined, undefined, cb)` → `EcontractTypes.getEcontractTypes().items` (Z20), `useLoadedEcontractTypesInRules`;
  - `addAll(rule, 1)` = `_.filter($scope.econtractTypes, {active: true})`;
  - `isGlobalManagerSelected()` = `!!(user && user.contractManager)` (AC 13);
  - nové priradenie začína jedným prázdnym pravidlom; prázdne pravidlo uloženie **neblokuje**, len upozorní (AC 3).
- **View** = kópia `edocumentManagerDialog.html`, len:
  - kľúče `EDOCUMENT_MANAGER_*` → `ECONTRACT_MANAGER_*` (B9);
  - riadok druhu: popis `ECONTRACT_CONTRACT_TYPE`, `name="ruleEcontractTypes"`, `data-ng-model="rule.econtractTypes"`, `repeat="econtractType in econtractTypes | filter: {active: true} | filter: {name: $select.search} | orderBy:'name'"`;
  - `edocumentManager.id` / `.systemUser` → `econtractManager.*`.
- `index.html`: za `<script src="scripts/controllers/econtracts/econtractSettings.js"></script>` (`:901`) pridať `<script src="scripts/controllers/econtracts/econtractManagerDialog.js"></script>`.
- **Verifikácia:** JSHint 0. Ručne T3.

### B3 — Sekcia v Nastavenia → eZmluvy → Právomoci

- **`views/econtracts/econtractSettings.html`:** pred `</fieldset>` (`:142`, za tabuľkou pozorovateľov) vložiť kópiu bloku `edocumentSettings.html:143-197` (`<div data-ng-if="canManageEcontractManagers()">` … ) s kľúčmi `ECONTRACT_MANAGERS_MANAGEMENT`, `ECONTRACT_MANAGER_ADD`, `ECONTRACT_MANAGERS_EMPTY_STATE`, funkciami `addOrEditEcontractManager`, `deleteEcontractManager` a `help.econtractManagers`.
- **`scripts/controllers/econtracts/econtractSettings.js`:**
  - DI: za `'Users'` pridať `'EcontractManagers'`, `'DialogConfirmer'` (aj do parametrov funkcie, `:14-31`);
  - za `removeDeletedEcontractObserver` (`:206-208`) vložiť kópiu `edocumentSettings.js:214-248` (`canManageEcontractManagers` = `isAdministrator() || isSystemAdmin()`, `reloadEcontractManagers`, `addOrEditEcontractManager` → `views/econtracts/econtractManagerDialog.html`, `EcontractManagerDialogController`, `size: 'md'`, `backdrop: 'static'`, `resolve` `econtractManager` a `assignedUserIds`, `deleteEcontractManager` cez `DialogConfirmer.confirmDelete`);
  - za `reloadObserverTablesData();` (`:353`) pridať `reloadEcontractManagers();`.
- Ukladanie celej karty sa nemení, priradenie sa ukladá hneď v dialógu.
- **Verifikácia:** JSHint `econtractSettings.js` ≤ 17. Ručne T3.

### B4 — Globálne príznaky (`scripts/controllers/main.js`)

- Za `$rootScope.isContractManager` (`:93-98`):

  ```js
  // Module-wide econtract settings: the global manager (checkbox) or any user with an econtract manager assignment
  $rootScope.canManageEcontractSettings = function () {
  	return !!($rootScope.isContractManager() || ($rootScope.currentUser && $rootScope.currentUser.econtractManagerAssigned === true));
  };
  ```
- `isContractManager` sa nemení (používajú ho moduly mimo eZmlúv, §0).

### B5 — Práva k zmluve v detaile (`scripts/controllers/econtracts/editEcontract.js`)

- Pred `$scope.isDeleteDisabled` (`:851`):

  ```js
  // Server-computed: the current user manages this econtract (global manager or matching rule)
  var isCurrentUserManager = function () {
  	return !!($scope.econtract && $scope.econtract.currentUserIsManager);
  };
  ```
- `$rootScope.isContractManager()` → `isCurrentUserManager()` na `:852, :973, :979, :985, :990, :996, :1053, :1057, :1061, :1067, :1072, :1082, :1484`. Ostatné časti podmienok ostávajú.
- **Nová zmluva** (`:306-309`): do objektu pridať `currentUserIsManager: $rootScope.isContractManager()` s komentárom `// No server flag before the first save; the global manager keeps its rights while creating` (vzor šablóny).
- **Po uložení** (`Econtracts.save` callback, pred `$scope.econtract = econtract;` na `:717`):

  ```js
  // The save response may lack the server-computed manager flag; keep the one already loaded
  if (econtract.currentUserIsManager === undefined || econtract.currentUserIsManager === null) {
  	econtract.currentUserIsManager = $scope.econtract.currentUserIsManager;
  }
  ```
- História (AC 16) sa zúži sama cez `isEditable()` (Z17).
- **Verifikácia:** `grep -n "isContractManager" scripts/controllers/econtracts/editEcontract.js` nájde len riadok novej zmluvy. JSHint bez novej hlášky (strop 51).

### B6 — Presmerovanie do Office a dialóg aktivity

- `scripts/controllers/econtracts/editEcontractRedirectController.js:79`: `$rootScope.isContractManager()` → `($scope.econtract && $scope.econtract.currentUserIsManager)`. JSHint ≤ 5.
- `scripts/controllers/econtracts/addActivityToEcontract.js:319` (zároveň oprava `$root` v JS):

  ```js
  return $scope.econtractActivity.approvalStatus === 1 && ($rootScope.isEcontractOwner || !!($scope.econtract && $scope.econtract.currentUserIsManager));
  ```
  `$rootScope` je v DI (`:5, :31`), `$scope.econtract` je zmluva z detailu (`:58`, `resolve` v `editEcontract.js:881-883`). JSHint ≤ 21.

### B7 — Zoznam eZmlúv a notifikácie

- `scripts/directives/econtractsTable.js`:
  - `:129` `if (!$rootScope.isContractManager())` → `if (!econtract.currentUserIsManager)`;
  - `:139` `!$rootScope.isContractManager()` → `!econtract.currentUserIsManager`;
  - `:377` `if($rootScope.isContractManager())` → `if (econtract.currentUserIsManager)`.
- `views/directives/econtractsTable.html`: `!$root.isContractManager()` → `!econtract.currentUserIsManager` na `:78, :90` (časť `|| isAddendum(econtract)` ostáva), `:108, :164, :180, :196, :211, :229, :245, :266`. Na `:229` a `:245` je atribút `disabled` direktívy `datetime-cell`, mení sa len výraz.
- `views/planning/editNotificationsEcontract.html:20, :35, :51`: `!$root.isContractManager()` → `!econtract.currentUserIsManager` (`$scope.econtract` načíta `Econtracts.loadById` = detail s príznakom, `planning/editNotificationsEcontract.js:22-24`; dialóg otvára len `econtractsTable.js:205-219`).
- **Verifikácia:** `grep -n "isContractManager" scripts/directives/econtractsTable.js views/directives/econtractsTable.html views/planning/editNotificationsEcontract.html` nič nenájde. JSHint `econtractsTable.js` bez novej hlášky.

### B8 — Nastavenia modulu a export

- `views/econtracts/econtractsOverview.html:22`: `data-ng-if="$root.isContractManager()"` → `data-ng-if="$root.canManageEcontractSettings()"`.
- `views/econtracts/econtractsOverview.html:11-12`: `data-ng-show="!shouldDisableEcontractEdit()"` → `data-ng-show="canExportEcontracts()"`, `data-ng-disabled="shouldDisableEcontractEdit()"` → `data-ng-disabled="!canExportEcontracts()"`. „Exportovať všetko" (`:16-18`, `isAdministrator()`) a tlačidlo Vytvoriť (`:10`) bez zmeny.
- `scripts/controllers/econtracts/econtractsOverview.js`: za `shouldDisableEcontractEdit` (`:216-218`):

  ```js
  // A user with an econtract manager assignment may export too; the server limits the export to what the user sees
  $scope.canExportEcontracts = function () {
  	return !$scope.shouldDisableEcontractEdit() || !!($rootScope.currentUser && $rootScope.currentUser.econtractManagerAssigned);
  };
  ```
- `scripts/controllers/econtracts/approvalSettingsDialog.js:63` a `commentingSettingsDialog.js:63`: `$rootScope.isContractManager()` → `$rootScope.canManageEcontractSettings()`.
- `views/econtracts/approvalSettingsDialog.html` a `commentingSettingsDialog.html`, riadky `:22, :34, :54, :80, :92, :109`: `$root.isContractManager()` → `$root.canManageEcontractSettings()`.
- `scripts/controllers/econtracts/econtractTemplateDialog.js:39`: `$scope.isAdmin = $rootScope.canManageEcontractSettings();`.
- **Verifikácia:** `grep -rn "isContractManager" scripts/controllers/econtracts scripts/directives/econtractsTable.js views/econtracts views/directives/econtractsTable.html views/planning/editNotificationsEcontract.html` nájde len `editEcontract.js` (nová zmluva). JSHint `econtractsOverview.js` ≤ 14, `approvalSettingsDialog.js` ≤ 10, `commentingSettingsDialog.js` ≤ 10, `econtractTemplateDialog.js` ≤ 12.

### B9 — Preklady (`scripts.no.min/langs/sk.js`, `en.js`)

- Pridať pred záverečný `"":""` v oboch súboroch (za `EDOCUMENT_MANAGER_ALREADY_ASSIGNED`). Kľúče anglické, hodnoty ako v EP-13267, prispôsobené eZmluvám (**O8**):

| Kľúč | sk | en |
|---|---|---|
| `ECONTRACT_MANAGERS_MANAGEMENT` | Osoba zodpovedná za správu | Person responsible for management |
| `ECONTRACT_MANAGER_ADD` | Pridať správcu | Add manager |
| `ECONTRACT_MANAGERS_EMPTY_STATE` | Žiadni správcovia eZmlúv | No eContract managers |
| `ECONTRACT_MANAGER_ADD_DIALOG_TITLE` | Pridať správcu eZmlúv | Add eContract manager |
| `ECONTRACT_MANAGER_EDIT_DIALOG_TITLE` | Zmeniť správcu eZmlúv | Edit eContract manager |
| `ECONTRACT_MANAGER_RULE` | Pravidlo | Rule |
| `ECONTRACT_MANAGER_ADD_RULE` | Pridať pravidlo | Add rule |
| `ECONTRACT_MANAGER_EMPTY_RULE_HINT` | Pravidlo bez organizačných zložiek a druhov zmluvy nesprístupní žiadne eZmluvy. | A rule without organization units and contract types grants access to no eContracts. |
| `ECONTRACT_MANAGER_NO_RULES_HINT` | Bez pravidiel táto osoba nespravuje žiadne eZmluvy. | Without rules this person manages no eContracts. |
| `ECONTRACT_MANAGER_GLOBAL_MANAGER_WARNING` | Používateľ má zaškrtnuté ‚Správca kontraktov‘. Pravidlá sa prejavia až po jeho odškrtnutí. | The user has 'Contract manager' checked. The rules take effect only after it is unchecked. |
| `ECONTRACT_MANAGER_ALREADY_ASSIGNED` | Tento používateľ už je priradený ako správca eZmlúv. | This user is already assigned as an eContract manager. |

- Znova použité kľúče: `COMPANY_PROFILE_EDIT_USER_ORGANIZATION_DIRECTORY`, `ECONTRACT_CONTRACT_TYPE`, `EDIT_ADMIN_USER_PERSON`, `SEARCH_MIN_3_CHARS`, `ADD_ALL`, `REMOVE_ALL`, `COMPANY_PROFILE_SYSTEM_PERMISSIONS_NAME`, `EDIT`, `DELETE`, `SAVE`, `CANCEL`, `CLOSE_DIALOG`, `FORM_HAS_MISTAKES_ERROR`.
- **Verifikácia:** prehliadač nehlási syntaktickú chybu, kľúče sa v UI preložia.

### B10 — Lint a záverečná kontrola klienta

- `node node_modules/jshint/bin/jshint --config .jshintrc <súbor>` pre každý zmenený a nový súbor; limity zo Z21, nové súbory 0. Pri súboroch so stropom 51 (`editEcontract.js`, `econtractsTable.js`, `main.js`) uložiť výstup pred zmenou a po nej a porovnať.
- Karma/Jasmine sa nepíše ani nespúšťa. Karma 0.12 na súčasnom Node nebeží (`docs/codebase/TESTING.md`, rovnako ako EP-13267).
- `git diff --stat` = súbory zo sekcie 0 (časť B), žiadny súbor `edocument*`.

---

## 5. ČASŤ C — OPRAVA eDOKUMENTOV `fix(EP-13267, EP-13276)` (`publicERANET-server`, agent `executor-backend`)

**Cieľ:** eDokument-dodatok (`parentEdocumentId`) je v rozsahu správcu, ak pravidlo spĺňa on sám **alebo** jeho rodičovský eDokument. Platí pre zoznam, `currentUserIsManager`, akcie aj export. **Klient sa nemení** (príznak počíta server).

### C1 — Predikát (`dao/EdocumentDao.java`)

- Mení sa **len** `buildManagerScopePredicate` (`:358-381`). Vnútro cyklu (`:363-375`) sa presunie do novej súkromnej metódy `buildRulePredicate(ruleFilter, criteriaBuilder, from)` a pravidlo sa vyhodnotí nad dokumentom aj nad rodičom — rovnaký kód ako A5:
  - `parent = from.join(Edocument_.parentEdocument, JoinType.LEFT)` (len raz, len pri neprázdnom pravidle);
  - `rules.add(criteriaBuilder.or(ownMatch, buildRulePredicate(ruleFilter, criteriaBuilder, parent)))`;
  - komentár metódy: `// OR of the user's rules; a rule (organization directory AND edocument type) is met by the edocument or by its parent; null without scope.`
- `getWhere`, `orWithManagerScope`, `toIntegers`, `findIds` sa nemenia.

### C2 — Vyhodnotenie v pamäti (`service/EdocumentRoleService.java`)

- `ruleCovers` (`:161-171`) premenovať na `ruleMatches(rule, edocument)` (telo bez zmeny) a pridať nové `ruleCovers`:

  ```java
  // A rule covers the edocument itself or, for an addendum, its parent edocument.
  private boolean ruleCovers(final EdocumentManagerRule rule, final Edocument edocument) {
      return ruleMatches(rule, edocument)
          || (edocument.getParentEdocument() != null && ruleMatches(rule, edocument.getParentEdocument()));
  }
  ```
- `isManagerOf` (`:110-123`) sa nemení, cudzí koncept sa posudzuje na samotnom dodatku.

### C3 — Export eDokumentov

- **Bez zmeny kódu.** Export počíta viditeľné ID cez `findVisibleEdocumentIds` (`EdocumentService:2877-2882`) → `EdocumentDao.findIds` → `getWhere` → C1 (Z22). Raw SQL v `findAllInternalForExcel` rozsah správcu nepozná a nemá poznať.
- **Verifikácia:** T6 (export správcu s pravidlom obsahuje dodatok, ktorého rodič je v rozsahu).

### C4 — Testy a build

- `src/test/java/.../service/EdocumentRoleServiceManagerScopeTest.java`: nové prípady ako v A12 bod 2 (dodatok s rodičom v rozsahu podľa zložky / podľa druhu → spravovaný; pravidlo (zložka + druh), ktoré nespĺňa ani dodatok, ani rodič → nie; cudzí koncept-dodatok → nie).
- `src/test/java/.../dao/EdocumentDaoManagerScopeTest.java`: `serverManagerScopeFilter_isUsed` doplniť o overenie `from.join(nullable(SingularAttribute.class), eq(JoinType.LEFT))`. Pri filtri od klienta sa `join` nezavolá.
- Build a testy ako A12 (`JAVA_HOME="/c/Program Files/Java/jdk1.8.0_351" mvn -q -DskipTests clean package`, `… mvn -q test`).
- `git diff --stat` = presne 4 súbory: `EdocumentDao.java`, `EdocumentRoleService.java`, 2 testy.

---

## 6. Verifikácia

- **V1 Dáta na test** (lokálna DB, pred testom; stav po teste vrátiť):
  - organizačné zložky A, B a podriadená A1; druhy zmluvy X, Y a „Dodatok" D;
  - eZmluvy (A, X), (A, Y), (B, X), (A1, X) od rôznych autorov; dodatok (B, D) k zmluve (A, X); 1 cudzí koncept (A, X);
  - používateľ S bez checkboxu, nie je vlastník ani pozorovateľ; archivár, ak je na DB;
  - to isté v eDokumentoch pre časť C (dodatok k dokumentu v rozsahu).
- **V2 Build a testy:** A12, C4 (`mvn package`, `mvn test`), B10 (JSHint). Po nasadení cez Network: `GET sc/econtract/{id}` má `currentUserIsManager`, `POST sc/econtractManager/query` vráti strom podľa §2.1, `GET sc/user` má `econtractManagerAssigned`.
- **V3 Ručný test:** zoznam nižšie, proporčne k zmene. Pred testom vygenerovať checklist skillom `acceptance-test-checklist`.
- **V4 Review:** `code-reviewer-backend` (A a C zvlášť) a `code-reviewer-frontend` (B). Review kontroluje hlavne:
  - každé miesto zo Z1/Z2 je nahradené;
  - sémantika A4 = A5 (v pamäti aj v SQL, vrátane rodiča);
  - detail ostal bez kontroly viditeľnosti;
  - export dostáva viditeľné ID, nie filter rozsahu;
  - `persistence.xml`, `ApplicationConfig.java`, `db.changelog-master.xml`.

### Testy

| Test | Čo overiť | Očakávanie |
|---|---|---|
| T1 | Správca S s pravidlami: (A), potom (X), potom (A + X), potom (A) + (Y), raz aj s prázdnym pravidlom. Pri (A) aj dodatok (B, D). | Zoznam má presne zmluvy v rozsahu. A1 sa nezahrnie, prázdne pravidlo nepridá nič, dodatok (B, D) je viditeľný a spravovaný. Cudzí koncept nie je viditeľný. |
| T2 | S v rozsahu: uloží hlavičku (detail aj inline v zozname), pridá a zmaže aktivitu, nahrá a zmaže súbor, zruší zmluvu, otvorí históriu dokumentu. S mimo rozsahu cez API: `POST sc/econtract/{id}`, `DELETE sc/econtract/{id}`, `PUT sc/econtract/copy`, `POST sc/econtract/generatePdf/{id}/x`, `GET sc/econtract/loadVersions/{id}/x`. | V rozsahu všetko prejde. Mimo rozsahu: akcie 403, kópia/PDF/história 404, `GET sc/econtract/{id}` 200 (Plánovanie). V UI sú akcie mimo rozsahu zakázané. |
| T3 | Admin v Nastavenia → eZmluvy → Právomoci pridá S, upraví pravidlá, odoberie pravidlo a zmaže priradenie. Potom pridá používateľa so zaškrtnutým „Správca kontraktov". | Sekcia a dialóg vyzerajú ako v eDokumentoch. Upozornenie pri prázdnom pravidle (AC 3) a pri checkboxe (AC 13) sa zobrazí, uloženie prejde. Globálny správca vidí všetko aj s pravidlami. |
| T4 | Export: ako S (tlačidlo Export je viditeľné vďaka priradeniu), ako globálny správca, ako nákupca a ako admin (aj „Exportovať všetko"). | Export sedí so zoznamom. Nikto nedostane cudzí koncept. `exportToExcelAll` ako neadmin = 403. |
| T5 | S bez checkboxu a bez priradenia cez API: `POST sc/econtractTemplate`, `POST sc/econtractCommentingSettings/bulkUpdate`, `DELETE sc/econtractApprovalSettings/{id}`, `POST sc/activityStepSetting/econtractZfk/bulkUpdate`. Potom S s priradením v UI otvorí menu Nastavenia aktivít. Kalendár S s pravidlom. Podvrhnutý `userId` v `query`. | 403 (nie 500), s priradením 200 a menu je viditeľné. Kalendár ukáže vlastné zmluvy a zmluvy v rozsahu. Podvrhnutý filter nemá vplyv. |
| T6 (C) | eDokumenty: správca s pravidlom podľa zložky rodiča. Zoznam, detail, uloženie hlavičky dodatku, export. | Dodatok je viditeľný a spravovaný, export ho obsahuje. Dokumenty mimo rozsahu sa nezmenili. |
| T7 regresia | Obrazovka Plánovania s naviazanou eZmluvou (detail sa načíta). Plánovanie → Zmluvy so správcom kontraktov. Vlastník bez práv správcu spustí pripomienkovanie, pripomienkujúci pridá komentár. | Bez zmeny oproti dnešku. |

## 7. Poradie krokov, paralelizmus a prekryv súborov

- **A a B paralelne**, kontrakt je v sekcii 2. Pred nasadením servera klient funguje bez práv správcu pre konkrétnu zmluvu (`currentUserIsManager` je `undefined`), testovať treba spolu.
- **Server A:** A1 → A2 → A3 → A4 → A5 → A6 → (A7, A9, A11 za sebou v `EcontractService`; A8 a A10 súbežne) → A12.
- **Klient B:** B1 → B2 → B3 (nastavenia); B4 pred B8; B5, B6, B7 súbežne; B9 kedykoľvek; B10 na konci.
- **Časť C** je nezávislá od A aj B. Odporúčané poradie: C pred A (malý commit, ľahšie regresné overenie). Dá sa urobiť aj po A.
- **Prekryv súborov A ↔ C: žiadny.**

| Súbor | A | C |
|---|---|---|
| `dao/EdocumentDao.java` | — | `buildManagerScopePredicate` + nová `buildRulePredicate` |
| `service/EdocumentRoleService.java` | — | `ruleCovers` → `ruleMatches` + nové `ruleCovers` |
| `EdocumentDaoManagerScopeTest`, `EdocumentRoleServiceManagerScopeTest` | — | nové prípady |
| `dao/helpDto/FindParameters.java` | len komentár `:35` | — |
| `dao/EcontractDao.java`, `service/EcontractRoleService.java`, `service/EcontractService.java`, ostatné `Econtract*` | áno | — |
| `dto/SystemUser.java`, `service/SystemUserService.java`, `ApplicationConfig.java`, `persistence.xml`, `db.changelog-master.xml` | áno | — |

  A kopíruje kód z C-súborov (`EdocumentDao`, `EdocumentRoleService`), ale nemení ich. Ak C prebehne prvé, A kopíruje už opravenú verziu s `buildRulePredicate` / `ruleMatches` (mená sú v pláne zvolené rovnako, A tak vyzerá ako C).

## 8. Riziká

| # | Riziko | Zmiernenie |
|---|---|---|
| R1 | Klient pri každej 403 odhlási používateľa (Z15). Nové 403 v `delete`, `cancel`, aktivitách a nastaveniach by odhlásili, ak by UI ponúklo akciu bez práva. | B5–B8 používajú ten istý príznak, ktorý server počíta (`currentUserIsManager`, `canManageEcontractSettings`). T2/T5 overia, že UI ponúka len povolené akcie. |
| R2 | Oprava `FALSE.equals` (Z2): používatelia s `contractManager = null` mohli upravovať a mazať aktivity cudzích zmlúv, po zmene nemôžu. | Zámerné, rovnako ako EP-13267. Vlastníkov a správcov sa to netýka. |
| R3 | `getEntityById` robí navyše dotaz na priradenie (aj pri interných volaniach z akcií, `InternalRequestService:1910`, `OperatingRequestService:1896`). | Malý dotaz nad unikátnym `system_user_id`. Pravidlá sú v jednotkách riadkov. |
| R4 | Správca v rozsahu zmení zložku alebo druh mimo svojho rozsahu a stratí prístup. | Vyplýva z pravidiel návrhu, nerieši sa. |
| R5 | Zlúčenie dvojúrovňového stromu s `orphanRemoval` v EclipseLink nezmaže staré deti. | V EP-13267 fungovalo (rovnaký kód). A3 verifikácia kontroluje DB po úprave. |
| R6 | `EcontractScheduleService:99`, `OpenTaskService:281`, `InternalRequestService:676`, `OperatingRequestService:678` volajú `findAllInternal`. | Ostatné filtre sú `AND`, rozsah rozširuje len viditeľnosť používateľa. Pri `null` používateľovi plánovač padal už predtým (`user.isInRole`), A6 nepridáva nové miesto pádu (`getManagerRules(null)` = `[]`). |
| R7 | `LEFT JOIN` na rodiča v Criteria spolu s ďalšími joinmi a `distinct`. | `@ManyToOne` nenásobí riadky, join vzniká len pri rozsahu. T1 overí SQL a počty. |
| R8 | Dodatok, ktorého rodič je mimo rozsahu, ale sám pravidlo spĺňa, je spravovaný. | Zhoduje sa s návrhom („on sám alebo rodič"). |
| R9 | Kalendár (A11) filtruje v pamäti, `totalCount` sa prepočíta. | Zoznam je obmedzený mesiacom a dvoma stavmi. |
| R10 | Prázdny export pri prázdnom prieniku namiesto doterajšej SQL chyby (Z8). | Zlepšenie. |

## 9. Otvorené otázky

Nič neblokuje implementáciu. Body nižšie sú predvolené podľa návrhu a šablóny, len ich treba potvrdiť pri teste.

| # | Otázka | Stav / predvolené |
|---|---|---|
| O1 | Je tiket EP-13747 v Jira bez zmeny oproti návrhu? Sedia texty AC 3, AC 13 a AC 16 s B9? (MCP nebol v tejto relácii dostupný.) | Overiť v hlavnej relácii pred implementáciou. |
| O2 | Zmazanie a zrušenie zmluvy: má mať administrátor (bez checkboxu) výnimku? | **Predvolené: nie**, zrkadlo klienta (Z3), rovnako ako EP-13267. |
| O3 | Kalendár: implementácia filtrom v pamäti (A11) namiesto nového DAO filtra. | **Predvolené: v pamäti** (menší zásah). Výsledok zodpovedá návrhu, bod 11. |
| O4 | `GET sc/econtract/{id}` pri neexistujúcom ID ostáva `null`/`204` ako doteraz. `delete`/`cancel` neexistujúcej zmluvy vráti nově 404 namiesto NPE. | **Predvolené: áno.** |
| O5 | Popis poľa druhu v dialógu: `ECONTRACT_CONTRACT_TYPE` („Typ / Druh zmluvy"), rovnaký ako vo formulári eZmluvy. | **Predvolené: áno.** Alternatíva je `INTERNAL_REQUEST_TYPE_OF_CONTRACT` („Druh zmluvy"). |
| O6 | Nedosiahnuteľné bloky `userId` / `visibleForOrganizationDirectory` (s `IS NULL`) v raw SQL exportu zmazať? | **Predvolené: nechať** ako šablóna (menší diff). Výnimka `IS NULL` sa už nikdy neuplatní. |
| O7 | Pozorovateľ zmluvy, ktorý je zároveň správcom v rozsahu, nesmie nahrávať súbory (`checkIfEditAvailable:1882` kontroluje pozorovateľa ako prvého). | **Predvolené: bez zmeny** (rovnako dnes pre globálneho správcu). |
| O8 | Texty v B9 a to, či nové priradenie začína jedným prázdnym pravidlom. | **Predvolené podľa B2/B9** (zhodné s eDokumentmi). |

## 10. Odovzdanie a commity

1. Implementácia podľa krokov (backend `executor-backend` pre A a C, frontend `executor-frontend` pre B), potom verifikácia podľa sekcie 6 a review.
2. Používateľovi predložiť výsledok `mvn test`, JSHint a checklist T1–T7. **Commit až po jeho potvrdení**, bez miešania tiketov:
   - `publicERANET-server` (vetva `feat/EP-13744`), časť C — **samostatný commit**, len 4 súbory z §5: `fix(EP-13267, EP-13276): let edocument addendum inherit parent manager scope`
   - `publicERANET-server` (vetva `feat/EP-13744`), časť A vrátane `2.4.0/db.changelog-EP13747.xml` a `db.changelog-master.xml`: `feat(EP-13747, EP-13749): add econtract manager with rules`
   - `publicERANET-client` (vetva `feat/EP-13744`), časť B: `feat(EP-13747, EP-13749): add econtract manager with rules`
3. Nespúšťať `git add` na adresáre `publicERANET-*` z umbrella repozitára. Tento plán, návrh a riadok 36 v `docs/TICKETS.md` sa commitnú v umbrella repozitári ako `docs(EP-13747, EP-13749): …` len na pokyn používateľa.
