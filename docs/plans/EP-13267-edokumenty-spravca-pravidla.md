# EP-13267 — eDokumenty: osoba zodpovedná za správu (správca eDokumentov) s pravidlami

**Story / Dev:** EP-13267 / EP-13276 · **Epik:** EP-13744 · **Poradie v epiku:** 3. (pred EP-13747, ktorá riešenie prevezme pre eZmluvy)

## Zadanie v skratke

- Rola správcu eDokumentov sa nastavuje v **Nastavenia → eDokumenty → Právomoci**.
- Priradenie = používateľ (povinný) + 0..n pravidiel.
- Pravidlo má dva voliteľné filtre: **organizačné zložky** a **druhy objektu**.
- Pôvodný checkbox „Správca eDokumentov“ na karte používateľa zostáva funkčný a má prednosť: zaškrtnutý = všetko.
- Migrácia dát sa nerobí.
- Cudzí koncept zostáva skrytý pre každého.

## Stav kódu (zistené)

- Príznak `SystemUser.edocumentManager` (`edocument_manager`).
  - V zozname (`EdocumentService.findAllInternal`) ruší filter, správca vidí všetko okrem cudzích konceptov.
  - Povoľuje presun a zrušenie krokov, nahrávanie a mazanie súborov, komentáre, globálne predvoľby pripomienkovania a schvaľovania a šablóny.
- **Chyba:** `EdocumentService.update` a `EdocumentActivityService` (create, update, delete) kontrolujú `getContractManager()` namiesto `getEdocumentManager()`.
  - Správca eDokumentov tak nevie uložiť hlavičku ani pridať aktivitu (403).
  - Správca kontraktov tieto práva v eDokumentoch naopak má.
- **Druh objektu** = `Edocument.agreementType1` (`agreement_type_1`) → číselník `edocument_type`.
- **Organizačná zložka** = `Edocument.organizationDirectoryId`.
- **Koncepty:** `FILTER_CONCEPT_VISIBILITY` v zozname. Export do Excelu ho **nepoužíva**, takže cudzie koncepty sa dnes dostanú do exportu.
- Detail `getEntityById` nemá kontrolu práv. Mimo modulu ho volajú len skryté dialógy (`planning/showEdocumentAdditions`, `planning/editNotificationsEdocument`, obe s `ng-hide='true'`). WOPI ani `downloadEdocument` detail nevolajú.
- Šablóny (`EdocumentTemplateService`): server kontroluje len prihlásenie, `@RolesAllowed` na administrátora je zakomentovaný. Klient ich sprístupní len správcovi (`edocumentTemplateDialog.js:39`).

## Rozhodnutia z brainstormingu

1. **Pravidlo = zoznamy hodnôt.** Dokument patrí do pravidla, ak sú splnené obe podmienky:
   - jeho zložka ∈ zložky pravidla, alebo je zoznam zložiek prázdny;
   - jeho druh ∈ druhy pravidla, alebo je zoznam druhov prázdny.

   Pravidlo s oboma zoznamami prázdnymi nesprístupní nič. Výsledný rozsah je zjednotenie pravidiel. Zložka sa vyhodnocuje plocho, bez podriadených zložiek.
2. **Výsledný prístup používateľa** = jeho bežná viditeľnosť (autor, vlastník, pozorovateľ, účastník aktivity…) **∪** rozsah správcu.
   - Zaškrtnutý checkbox = globálny správca (všetko, ako dnes).
3. **Plné práva v rozsahu:** všetko, čo sa týka konkrétneho dokumentu.
   - Patrí sem zobrazenie, úprava hlavičky a viditeľnosti, aktivity, presun a zrušenie krokov, súbory, komentáre, zmazanie a zrušenie dokumentu.
   - Kontrola `getContractManager()` v eDokumentoch sa nahradí kontrolou rozsahu správcu eDokumentov. Správca kontraktov tým stratí práva v eDokumentoch, v súlade s AC 17.
4. **Globálne nastavenia modulu** (predvoľby pripomienkovania a schvaľovania a šablóny) smie meniť globálny správca (checkbox) **alebo ktokoľvek s priradením správcu**, bez ohľadu na jeho pravidlá.
   - Rozhodnutie analytika z 17.11.2026 nahrádza pôvodné „len checkbox“.
   - Na serveri sa doplní chýbajúca kontrola pri vytváraní, úprave a mazaní šablón aj predvolieb.
5. **Architektúra:** **samostatné tabuľky a kód pre eDokumenty** (variant B).
   - Logika je dnes rovnaká ako v EP-13747, ale do budúcna sa môže líšiť.
   - EP-13747 riešenie skopíruje pre eZmluvy.
6. **Server vynúti rozsah všade:**
   - zoznam (DAO predikát);
   - každá akcia nad dokumentom z bodu 3;
   - **detail** (kontrola viditeľnosti ako pri histórii v EP-13269: výber zo zoznamu pre jedno ID);
   - **export do Excelu** (rovnaká viditeľnosť ako zoznam).
   - Opraví sa únik cudzích konceptov do exportu.
   - Interné volania detailu (`EdocumentActivityService`, `EdocumentCommentService`) prejdú na `getEntityByIdInternal`.
7. **UI** sa graficky zhoduje s **Externé požiadavky → Nastavenia → Právomoci → Správa zodpovedných osôb** (`externalRequestSettings.html`, `responsiblePersonDialog.html`).

## Návrh riešenia

### Dáta (Liquibase `2.4.0/db.changelog-EP13267.xml`, author `m.bijalko`)

| Tabuľka | Stĺpce |
|---|---|
| `edocument_manager` | `id`, `system_user_id` (FK `system_user`, unique) |
| `edocument_manager_rule` | `id`, `edocument_manager_id` (FK, cascade) |
| `edocument_manager_rule_organization_directory` | `id`, `edocument_manager_rule_id` (FK, cascade), `organization_directory_id` (FK `organization_directory`, cascade) |
| `edocument_manager_rule_type` | `id`, `edocument_manager_rule_id` (FK, cascade), `edocument_type_id` (FK `edocument_type`, cascade) |

### Server
- **Entity, DAO a služba** pre priradenie správcu s pravidlami.
  - REST pod `sc/edocumentManager`: `query`, `create`, `update`, `delete`, len pre administrátora (vzor Externé požiadavky).
  - Uloženie priradenia používateľovi so zaškrtnutým checkboxom nie je chyba; upozornenie rieši klient.
- **Vyhodnotenie rozsahu** sa sústredí na jednom mieste, napríklad v `EdocumentRoleService`:
  - `isGlobalManager(user)` = checkbox;
  - `isManagerOf(edocument, user)` = globálny správca alebo dokument spĺňa niektoré pravidlo;
  - predikát pre `EdocumentDao.getWhere` = OR cez pravidlá zo (zložka AND druh); pri prázdnom pravidle `false`.
- **Zoznam** (`findAllInternal`):
  - globálny správca, administrátor a pozorovateľ eDokumentov ostávajú bez zmeny;
  - pre ostatných sa k existujúcemu filtru (užívateľ alebo autor) pridá OR na rozsah správcu;
  - filter konceptov zostáva vždy.
- **Akcie nad dokumentom:** všetky miesta, kde dnes rozhoduje `getEdocumentManager()` alebo chybne `getContractManager()`, prejdú na `isManagerOf(dokument, user)`. Vymenovanie miest je v pláne.
  - `update`, `moveCommenting`, `moveApproval`, `cancelActivity`, `checkIfEditAvailable`, `deleteFile`, `delete`, `cancel`;
  - `EdocumentActivityService` (create, update, delete), `EdocumentCommentService.create`.
- **Globálne nastavenia:**
  - `EdocumentCommentingSettingsService` a `EdocumentApprovalSettingsService` → `isGlobalManager` (zároveň sa opraví NPE pri `null`);
  - `EdocumentTemplateService` (create, update, delete) → `isGlobalManager`.
- **Detail:** `checkIfEdocumentVisibleForCurrentUser` v `getEntityById`.
- **Export do Excelu:**
  - viditeľnosť rovnaká ako zoznam;
  - doplní sa filter konceptov;
  - `exportToExcelAll` zostáva len pre administrátora.
- **Klient potrebuje vedieť, či prihlásený používateľ spravuje konkrétny dokument.** Riešenie: prechodné pole na `Edocument` (napríklad `currentUserIsManager`), ktoré server naplní v detaile aj v zozname.

### Klient
- **Nastavenia → eDokumenty → Právomoci:** pod pozorovateľmi pribudne sekcia „Osoba zodpovedná za správu“. Je to kópia rozloženia „Správa zodpovedných osôb“ z Externých požiadaviek: popis, tlačidlo Pridať správcu, tabuľka Meno + upraviť a zmazať, text pri prázdnej tabuľke.
- **Dialóg** (vzor `responsiblePersonDialog`):
  - Používateľ (`ui-select`, vyhľadávanie od 3 znakov).
  - Zoznam pravidiel; každé má:
    - Organizačné zložky (multi `ui-select` + `fa-plus-square` / `fa-minus-square`);
    - Druh objektu (multi `ui-select` nad `edocument_type` + „+“ / „−“).
  - „Pridať pravidlo“ a odstránenie pravidla.
  - Upozornenia `help-block text-warning`:
    - prázdne pravidlo (AC 3);
    - používateľ so zaškrtnutým checkboxom (AC 14).
- **Práva v UI:** miesta, ktoré dnes používajú `isEdocumentManager()` pre konkrétny dokument (tabuľka, detail, aktivity), prejdú na `edocument.currentUserIsManager`. Globálne nastavenia a šablóny ostanú na `isEdocumentManager()` (checkbox).
- Nové prekladové kľúče sú v angličtine, slovenské texty len v `sk.js` / `en.js`.

## Doplnené počas implementácie (rozhodnutia používateľa)
- **Detail, kópia, PDF a `saveToProcurement`:** eDokument mimo viditeľnosti vráti **404**, nie 403. Klient pri každej odpovedi 403 používateľa odhlási. Akcie nad viditeľným dokumentom bez oprávnenia vracajú 403.
- **Filtre viditeľnosti od klienta** (`userId`, `visibleForOrganizationDirectory`, `conceptVisibility`, `isSendToCez`, `includeSoftDeleted`, `managerScope*`) server odstráni ešte pred pridaním vlastných. Rozsah správcu ide do DAO cez pole, ktoré sa nedá poslať z JSON.
- **SQL injection v exporte eDokumentov** (`findAllInternalForExcel`) je opravená cez `PreparedStatement`.
- **Nastavenia modulu** (predvoľby a šablóny): globálny správca alebo ktokoľvek s priradením (analytik).

## Mimo rozsahu — známe medzery
- Súborové endpointy (`getFile`, `loadFileDescriptions`, `loadVersions`, `getVersionFile`) zostávajú bez kontroly práv. Používa ich aj `planning/downloadEdocument` a WOPI.
- Denný plánovač `EdocumentScheduleService.everyDay` beží bez prihláseného používateľa a padá na NPE vo viditeľnosti. Ide o pôvodnú chybu.
- `%` a `_` vo filtroch exportu fungujú ako zástupné znaky `LIKE`. Je to pôvodné správanie.
- Mŕtvy kód s `isContractManager()` v `planning/editNotificationsEdocument.html` (skrytý dialóg) sa nemení.
- Pribúdajúce hodnoty číselníkov sa do existujúcich pravidiel nedopĺňajú automaticky. Je to vedomé rozhodnutie podľa zadania.
- Odstránenie pôvodného checkboxu rieši EP-13748.

## Testovanie (proporčne k zmene)
1. Správca s pravidlom podľa zložky, podľa druhu a s oboma:
   - zoznam obsahuje práve dokumenty v rozsahu;
   - podriadená zložka sa nezahrnie;
   - prázdne pravidlo nesprístupní nič.
2. V rozsahu správca uloží hlavičku a pridá aktivitu. Mimo rozsahu dostane 403 a cez priamy detail tiež 403.
3. Globálny správca (checkbox) vidí všetko aj s pravidlami. Upozornenie pri ukladaní sa zobrazí.
4. Cudzí koncept nevidí ani globálny správca, ani v exporte.
5. Šablóny a predvoľby: správca bez checkboxu ich nemení, a to ani cez API.
6. Regresia: správca kontraktov už v eDokumentoch nemá práva navyše. eZmluvy sú bez zmeny.
