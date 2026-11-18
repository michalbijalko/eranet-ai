# EP-13747 — eZmluvy: osoba zodpovedná za správu (správca kontraktov) s pravidlami

**Story / Dev:** EP-13747 / EP-13749 · **Epik:** EP-13744 · **Poradie v epiku:** 4. (po EP-13267, z ktorej riešenie preberá)

## Zadanie v skratke

- Rola správcu kontraktov sa nastavuje v **Nastavenia → eZmluvy → Právomoci**.
- Priradenie = používateľ (povinný) + 0..n pravidiel.
- Pravidlo má dva voliteľné filtre: **organizačné zložky** a **druhy zmluvy**.
- Pôvodný checkbox „Správca kontraktov“ (`SystemUser.contractManager`) zostáva funkčný a má prednosť: zaškrtnutý = všetko.
- Migrácia dát sa nerobí.
- Cudzí koncept zostáva skrytý pre každého.
- AC 16: „Zobraziť históriu dokumentu“ len pri eZmluvách v rozsahu (nadväzuje na EP-13269).
- AC 17: eDokumenty sa touto zmenou nemenia. Výnimkou je samostatná oprava dedenia dodatkov, pozri nižšie.

## Stav kódu (zistené)

- **Druh zmluvy** = `Econtract.agreementType1` → číselník `econtract_type`. **Organizačná zložka** = `Econtract.organizationDirectoryId`.
- **Dodatok** = eZmluva s druhom „Dodatok“ a `parentEcontractId`; zložku preberá od rodiča.
- **Zoznam** (`EcontractService.findAllInternal`):
  - Bez filtra: administrátor, nákupca (`buyer`), správca kontraktov a globálny pozorovateľ eZmlúv.
  - Autor: filter `visibleForOrganizationDirectory`.
  - Ostatní: filter `userId`.
  - Archivár: navyše `isSendToCez`.
  - Filter `conceptVisibility` platí vždy.
- **Filtre viditeľnosti sa dajú podvrhnúť.** Filtre viditeľnosti, ktoré pošle klient, majú v DAO prednosť pred serverovými (berie sa prvý filter s daným menom).
- **Export do Excelu** (`exportToExcel`) počíta viditeľnosť inak ako zoznam:
  - správcu aj autora obmedzí na zložky;
  - k tomu sú vždy viditeľné aj zmluvy bez riadku viditeľnosti (`IS NULL`);
  - nemá filter konceptov.
- **`exportToExcelAll`** nemá kontrolu roly.
- **`getContractManager()` v module eZmlúv** povoľuje:
  - update, moveCommenting, moveApproval, moveZfk a cancelActivity;
  - upload a deleteFile;
  - aktivity (create, update, delete) a komentáre;
  - hromadné úpravy predvolieb a kalendár (`findAllEndingInRangeForUser`).
- **Bez kontroly** sú `delete`, `cancel`, `copy`, `start*`, `sendToCez`, `useTemplate`, `saveToProcurement`, PDF, súbory, šablóny a ZFK predvoľby. Predvoľby pripomienkovania a schvaľovania sa pri create, update a delete tiež nekontrolujú.
- **Detail** `getEntityById` nemá kontrolu. Číta ho aj modul Plánovanie:
  - interná, skupinová a prevádzková požiadavka;
  - notifikácie;
  - dodatky;
  - stiahnutie.

  Pozri EP-13269.
- **Checkbox mimo eZmlúv:** `AgreementService:610`, agreementsOverview, ordersOverview, bozp, editAgreement, editExternalAgreement a karta používateľa.
- **Chyba v klientovi:** `addActivityToEcontract.js:319` používa `$root` v JS, kde nie je definovaný.

## Rozhodnutia z brainstormingu

1. **Pravidlo = zoznamy hodnôt**, presne ako v EP-13267.
   - Zmluva patrí do pravidla, ak:
     - jej zložka ∈ zložky pravidla, alebo je zoznam zložiek prázdny;
     - **a zároveň** jej druh ∈ druhy pravidla, alebo je zoznam druhov prázdny.
   - Pravidlo s oboma zoznamami prázdnymi nesprístupní nič.
   - Výsledný rozsah je zjednotenie pravidiel; zložka sa vyhodnocuje plocho.
2. **Dodatok dedí rozsah rodiča.** Dodatok je v rozsahu, ak pravidlo spĺňa on sám alebo jeho rodičovská zmluva. Rovnako sa to doplní aj v eDokumentoch samostatným commitom `fix(EP-13267, EP-13276)`.
3. **Výsledný prístup** = bežná viditeľnosť používateľa ∪ rozsah správcu. Zaškrtnutý checkbox = globálny správca.
4. **Architektúra:** samostatné tabuľky a kód pre eZmluvy (`econtract_manager*`), kópia EP-13267 bez zdieľania kódu s eDokumentmi.
5. **Plné práva v rozsahu (403 pri akcii bez práva):**
   - Všetky miesta, kde v module eZmlúv rozhoduje `getContractManager()`, prejdú na `isManagerOf(econtract)`.
   - Nové kontroly dostanú `delete` a `cancel`, podľa pravidiel z klienta.
6. **404 pre neviditeľnú zmluvu:** história (už je z EP-13269), kópia a PDF (`generatePdf*`, `generateAnnotation`, `generateCoverSheet`). Volá ich len modul eZmlúv.
7. **Detail ostáva bez kontroly** (Plánovanie). Je to známa medzera.
8. **Nastavenia modulu:** predvoľby pripomienkovania, schvaľovania a ZFK a šablóny.
   - Smie ich meniť globálny správca alebo ktokoľvek s priradením.
   - Na serveri sa doplnia chýbajúce kontroly na create, update a delete.
   - Opraví sa NPE pri `null` príznaku.
9. **Filtre viditeľnosti od klienta** server odstráni ešte pred pridaním vlastných:
   - `userId`, `visibleForOrganizationDirectory`, `conceptVisibility`, `isSendToCez`, `includeSoftDeleted` a rozsah správcu.
   - Rozsah správcu ide do DAO cez `@JsonIgnore` pole `FindParameters.managerScopeFilter` z EP-13267.
10. **Export do Excelu:**
    - viditeľnosť rovnaká ako zoznam, vrátane pravidiel správcu;
    - zmizne výnimka „zložka alebo `IS NULL`“;
    - cudzie koncepty sú vylúčené;
    - `exportToExcelAll` je len pre administrátora.
11. **Kalendár** (končiace zmluvy): globálny správca vidí všetko. Ostatní vidia vlastné zmluvy ako autor a k tomu zmluvy vo svojom rozsahu.
    - V eDokumentoch to neriešime, lebo `EdocumentService.findAllEndingInRangeForUser` nikto nevolá.
12. **Mimo modulu eZmlúv** zostáva checkbox bez zmeny: Agreements, BOZP, objednávky a karta používateľa.
13. **UI** sa graficky zhoduje so sekciou a dialógom správcu z EP-13267 (`edocumentSettings.html`, `edocumentManagerDialog.html`).

## Návrh riešenia

### Dáta (Liquibase `2.4.0/db.changelog-EP13747.xml`, author `m.bijalko`)

| Tabuľka | Stĺpce |
|---|---|
| `econtract_manager` | `id`, `system_user_id` (FK `system_user`, unique) |
| `econtract_manager_rule` | `id`, `econtract_manager_id` (FK, cascade) |
| `econtract_manager_rule_organization_directory` | `id`, `econtract_manager_rule_id` (FK, cascade), `organization_directory_id` (FK `organization_directory`, cascade) |
| `econtract_manager_rule_type` | `id`, `econtract_manager_rule_id` (FK, cascade), `econtract_type_id` (FK `econtract_type`, cascade) |

### Server
- **Entity, DAO a služba** `EcontractManager*`. REST `sc/econtractManager` (`query`, `create`, `update`, `delete`) je len pre administrátora.
  - Registrácia v `persistence.xml` a `ApplicationConfig`.
- **`EcontractRoleService`:**
  - `isGlobalManager(user)` = checkbox;
  - `isManagerOf(econtract, user)` = globálny správca, alebo zmluva či jej rodič spĺňa pravidlo;
  - `canManageModuleSettings(user)` = globálny správca alebo existuje priradenie.
- **`EcontractDao`:** predikát rozsahu = OR cez pravidlá, každé (zložka AND druh) nad zmluvou alebo jej rodičom. Prázdne pravidlo dáva `false`.
- **Zoznam** (`findAllInternal`):
  - odstránia sa filtre od klienta;
  - bez filtra ostávajú administrátor, nákupca, globálny správca a globálny pozorovateľ;
  - ostatným sa k ich filtru (autor alebo `userId`, archivár `isSendToCez`) pridá OR na rozsah správcu;
  - koncepty sa filtrujú vždy.
- **Akcie** (`isManagerOf` namiesto `getContractManager()`):
  - `update`, `moveCommenting`, `moveApproval`, `moveZfk`, `cancelActivity`;
  - upload súboru, `deleteFile`, `delete`, `cancel`;
  - `EcontractActivityService` (create, update, delete), `EcontractCommentService.create`.
  - Interné načítanie zmluvy v akciách zostáva cez `getEntityById` (bez kontroly).
- **Kópia a PDF:** kontrola viditeľnosti `checkIfEcontractVisibleForCurrentUser` vráti 404.
- **Nastavenia modulu:** `EcontractCommentingSettingsService`, `EcontractApprovalSettingsService`, `ActivityStepSettingEcontractZfkService` a `EcontractTemplateService`.
  - Create, update, delete a bulkUpdate prejdú na `canManageModuleSettings`.
- **Export do Excelu:** rovnaká viditeľnosť ako zoznam, v SQL cez `PreparedStatement`:
  - bez výnimky `IS NULL`;
  - filter konceptov;
  - rozsah správcu vrátane rodiča dodatku.
  - `exportToExcelAll` dostane kontrolu na administrátora.
- **Kalendár:** `findAllEndingInRangeForUser` = autor OR rozsah správcu; globálny správca vidí všetko.
- **Prechodné polia** (`@Transient`):
  - `Econtract.currentUserIsManager`, naplní sa v zozname aj v detaile;
  - `SystemUser.econtractManagerAssigned`, naplní sa pri načítaní aktuálneho používateľa.

### eDokumenty — samostatný commit `fix(EP-13267, EP-13276)`
- `EdocumentDao` predikát rozsahu, `EdocumentRoleService.isManagerOf` a SQL exportu eDokumentov: dodatok je v rozsahu, ak pravidlo spĺňa on alebo jeho rodič (`parentEdocumentId`).

### Klient
- **Nastavenia → eZmluvy → Právomoci** (`econtractSettings.html`/`.js`): pod globálnymi pozorovateľmi pribudne sekcia „Osoba zodpovedná za správu“.
  - Je to kópia bloku z `edocumentSettings.html`.
  - Vidí ju administrátor a sysadmin.
- **Dialóg `econtractManagerDialog`** je kópia `edocumentManagerDialog` a obsahuje:
  - Používateľ (povinný);
  - pravidlá: Organizačné zložky a Druh zmluvy (`econtract_type`), oba s „+“ / „−“;
  - pridanie a odstránenie pravidla;
  - upozornenie pri prázdnom pravidle (AC 3) a pri používateľovi so zaškrtnutým checkboxom (AC 13).
- **Resource** `econtractManagers.js` (registrácia v `index.html`).
- **Práva ku konkrétnej zmluve:** `isContractManager()` → `econtract.currentUserIsManager` na týchto miestach:
  - `econtractsTable.js`/`.html` (zmazanie, zrušenie, inline úpravy);
  - `editEcontract.js` (`isDeleteDisabled`, `shouldShowMove*`, `shouldShowSave`, `isEditable`, `isEditableOffice`, `canChangeVisibility`, `disableComment`);
  - `addActivityToEcontract.js` (zrušenie aktivity, zároveň oprava `$root`);
  - `editEcontractRedirectController.js`;
  - `planning/editNotificationsEcontract`, keď sa otvára z tabuľky eZmlúv.
- **História (AC 16):** ikonka je naviazaná na `isEditable`, takže sa zúži sama. Server ju vynúti cez `loadVersions`.
- **Nastavenia modulu:** menu Nastavenia aktivít v `econtractsOverview.html`, dialógy predvolieb a šablóny (`econtractTemplateDialog.js`) prejdú na `isContractManager() || econtractManagerAssigned`.
- **Export:** menu exportu uvidí administrátor, globálny správca alebo ten, kto má priradenie. „Exportovať všetko“ ostáva len administrátorovi.
- Nové prekladové kľúče sú v angličtine, slovenské texty len v `sk.js` / `en.js`.

## Mimo rozsahu — známe medzery
- **Detail** `getEntityById` zostáva bez kontroly práv, lebo ho číta Plánovanie. Riešením by bol samostatný endpoint pre Plánovanie.
- **Súborové endpointy a WOPI** (`getFile`, `loadFileDescriptions`, `getVersionFile`) zostávajú bez kontroly.
- **Akcie `start*`, `sendToCez`, `useTemplate`, `saveToProcurement`** zostávajú bez kontroly.
- **Pribúdajúce hodnoty číselníkov** sa do existujúcich pravidiel nedopĺňajú automaticky. Je to vedomé rozhodnutie podľa zadania.
- **Checkbox mimo modulu eZmlúv** sa nemení.
- **Nevolané `EdocumentService.findAllEndingInRangeForUser`** sa nemení.
- **Odstránenie pôvodného checkboxu** rieši EP-13748.
- **Mazanie druhu zmluvy alebo objektu:** FK pravidla na druh má `ON DELETE CASCADE`. Zmazanie posledného druhu v pravidle by pravidlo rozšírilo na „akýkoľvek druh“. Neriešime to, lebo druhy sa nemažú (používateľ, 17.11.2026). Zložky sa mažú len mäkko (soft delete).
- **`econtractManagerAssigned` sa načíta pri prihlásení.** Po odobratí priradenia vidí používateľ nastavenia modulu až do obnovenia stránky. Rovnako je to v eDokumentoch.
- **Sysadmin na zrušenej zmluve (pôvodná chyba klienta):** klient mu ukáže Uložiť a aktivity, server odpovie 403.

## Doplnené počas review
- `update` a `create` vracajú `currentUserIsManager` prepočítaný nad uloženou zmluvou. Zmena druhu alebo zložky tak hneď zúži práva v detaile aj v tabuľke.
- `delete` a `cancel` vrátia pre neviditeľnú zmluvu 404, pre viditeľnú bez práva 403.
- Tlačidlo Uložiť v dialógu notifikácií je len pre správcu v rozsahu.
- **Sprísnenie:** aktivitu cudzej zmluvy už nemôže upraviť ani zmazať používateľ s `contract_manager = NULL`.
- **Sprísnenie:** globálny správca nemôže upraviť cudzí koncept, lebo cudzí koncept je skrytý pre každého.
- **Oprava z testu:** odpoveď na `create` vracala `currentUserIsManager = false`. Čerstvo vytvorená entita ešte nemá naplnené polia iba na čítanie (`creationAuthorId`, `parentEcontract`), preto sa pred vyhodnotením doplnia z uložených hodnôt.
- **Koncept sa určuje dvojako.** V pamäti ho počíta `Econtract.getStatus()` z aktivít, DAO filter konceptov používa stĺpec `status`. Pri bežných dátach sa zhodujú (stĺpec nastavuje spustenie aktivity).
- **`exportToExcelAll`** vráti používateľovi bez roly administrátora 500 (zamietnutie cez `@RolesAllowed`), rovnako ako v eDokumentoch. Klient tlačidlo zobrazí len administrátorovi.

## Testovanie (proporčne k zmene)
1. Správca s pravidlom podľa zložky, podľa druhu a s oboma:
   - zoznam obsahuje presne zmluvy v rozsahu;
   - podriadená zložka sa nezahrnie;
   - prázdne pravidlo nesprístupní nič;
   - dodatok zdedí rozsah rodiča.
2. V rozsahu správca uloží hlavičku, pridá aktivitu a vidí históriu. Mimo rozsahu:
   - akcia vráti 403;
   - kópia, PDF a história vrátia 404.
3. Globálny správca (checkbox) vidí všetko aj s pravidlami a upozornenie v dialógu sa zobrazí. Cudzí koncept nevidí v zozname ani v exporte. Export sedí so zoznamom.
4. Predvoľby cez API bez priradenia vrátia 403. Podvrhnutý filter `userId` server ignoruje. Kalendár sa riadi rozsahom.
5. Regresia:
   - dedenie dodatkov v eDokumentoch;
   - obrazovka Plánovania s naviazanou eZmluvou;
   - Plánovanie → Zmluvy so správcom kontraktov bez zmeny.
