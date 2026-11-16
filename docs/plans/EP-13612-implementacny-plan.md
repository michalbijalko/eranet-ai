# EP-13612 — Implementačný plán: eZmluvy – atribúty v Štatistikách a v exporte

**Story:** [EP-13612](https://innovis.atlassian.net/browse/EP-13612) · **Dev:** EP-13751 · **Epik:** EP-13744 (2. v poradí, po EP-13269)
**Pár v `docs/TICKETS.md`:** riadok 34 (`EP-13612` → `EP-13751`) — už existuje, súbor sa nemení.
**Commit (jeden na repozitár, obe vetvy `feat/EP-13744`):** `feat(EP-13612, EP-13751): add econtract attributes to statistics and export`
**Záväzný vstup:** schválený návrh `docs/plans/EP-13612-ezmluvy-statistiky-export-atributy.md`. Rozhodnutia návrhu sa nemenia. Atribúty sa pridávajú ako **stĺpce**, nie ako filtre, a tým návrh prebíja AC o filtrovaní. Zistenia z kódu sú v sekcii 1.
**Dátum plánu:** 2026-11-16 · **Stav repozitárov pri plánovaní:** server `2ba9a2065`, klient `6a9948334`, oba čisté, vetva `feat/EP-13744`.

> **Pre agentov:** vykonávať podľa `superpowers:executing-plans` (backend `executor-backend`, frontend `executor-frontend`). Pred tvrdením „hotovo" použiť `superpowers:verification-before-completion`.
>
> **Cieľ:** (A) v Štatistikách nad eZmluvami pribudne 21 premenných vrátane dynamických zaškrtávacích polí, premenovanie „Hodnota zmluvy s DPH" a oprava „Zmluva pre VO". (B) Export z eZmlúv dostane 10 nových stĺpcov na konci. (C) `findAllInternalForExcel` prejde na `PreparedStatement`.
>
> **Architektúra:** `StatisticsField` dostane voliteľný kľúč (`key`, predvolene `identificator.name()`). Nové premenné sú podtriedy `StatisticsField` podľa vzoru `ContractBoundToStatisticsField` / `ConfirmancePersonsField`. Kategória zaškrtávacích polí sa skladá pri každej požiadavke z `econtract_checkboxes`. Slovenské popisy stavov a krokov pribudnú do `CodebookService`. Export z eZmlúv načíta 12 stĺpcov navyše v existujúcom hlavnom SQL a zapíše ich za stĺpce zaškrtávacích polí.
>
> **Stack:** Java 8 / Java EE 7 / JDBC v `StatisticsService` a `EcontractService`, Apache POI (export eZmlúv), Aspose Cells (export Štatistík); AngularJS 1.5 ES5. Nič nové sa nepridáva.

> **Stav vstupov.** Atlassian MCP v tejto relácii nebol dostupný (`getJiraIssue` sa nenačítal), tiket som znova nečítal. Plán stojí na schválenom návrhu, ktorý z tiketu vznikol. Pred implementáciou treba overiť, že sa tiket odvtedy nezmenil (O7).

---

## 0. Rozsah a čo sa NEMENÍ

- **Žiadna Liquibase zmena.** Všetky stĺpce už existujú (`Econtract.java:248, 366, 370, 420, 430-445, 490-494, 514-518`, `econtract_checkboxes.active`). **Žiadny nový REST servis** → `ApplicationConfig.java` sa nemení. Mapovanie entít sa nemení, pribudnú len konštanty a jeden setter (B2, B7).
- **Ostatné domény Štatistík sa správajú rovnako.** Kľúč sa pre všetky existujúce polia rovná `identificator.name()`, takže `report_field.name`, JSON dát aj Excel ostanú rovnaké. V JSON zoznamov premenných pribudne nová vlastnosť `key`, čo je spätne kompatibilné.
- **Existujúce stĺpce exportu z eZmlúv** si ponechajú poradie, hlavičky aj hodnoty (AC 19). Platí to aj pre stĺpec „Stav" (`EcontractService.java:3653-3659`), ktorý ostáva so starou logikou. Nový presný stav ide len do Štatistík.
- **Viditeľnosť a oprávnenia** sa nemenia (AC 21). Štatistiky ostávajú obmedzené rolou, export z eZmlúv si ponecháva filtre podľa používateľa (`EcontractService.java:3394-3418`).
- Mimo rozsahu (návrh): export ignoruje filter `signingDatetime`, prienik zahodí filter bez výsledku, ďalšie `createStatement()` mimo `findAllInternalForExcel`, viditeľnosť Štatistík podľa používateľa a nedokončený filter roka (`StatisticsService.java:2077-2092`).
- Na serveri sa menia: `serialization/dto/StatisticsField.java`, `serialization/dto/StatisticsFieldCategory.java`, 5 nových tried v `serialization/dto/statistics/`, `service/StatisticsService.java`, `service/CodebookService.java`, `service/EcontractService.java`, `dto/Econtract.java` (setter), `dto/EcontractActivity.java` a `dto/EcontractActivityConfirmanceStep.java` (konštanty) a 1 nový test.
- Na klientovi sa menia: `service/constants.js`, `service/codebookGenerator.js`, `controllers/statistics/editStatisticsList.js`, `views/statistics/editStatisticsList.html`, `controllers/statistics/showStatisticsList.js`. Preklady (`langs/*.js`), `index.html` ani `Gruntfile.js` sa nemenia.

## 1. Zistenia z kódu (doplnky k návrhu, nič z návrhu nevyvracajú)

| # | Zistenie | Dôsledok pre plán |
|---|---|---|
| Z1 | `StatisticsField` (`serialization/dto/StatisticsField.java:14-481`) nemá kľúč. `column`/`sqlQuery`/`sqlArray` skrýva pred JSON cez `@XmlTransient` (`:359-384`). JSON robí Jackson s `JaxbAnnotationModule` (`serialization/JacksonObjectMapperProvider.java:6`), takže verejný getter `getKey()` sa zapíše ako `key`. | Klient dostane `key` bez ďalšej konfigurácie. |
| Z2 | **Miesta kľúčované cez `identificator.name()`, ktoré musia prejsť na kľúč:** `StatisticsField.putValuesInTable` `:409, :414, :420`, `fillMissingValues` `:459, :461`; `StatisticsFieldCategory.tryGetFieldByIdentificator` `:40`; `StatisticsService.queryEcontractTable` `:2108, :2113`; `StatisticsService.importDataToExcel` `:833-836` (`Identificator.valueOf(c)` by pre `econtractCheckbox_5` hodil `IllegalArgumentException`). Poradie stĺpcov sa kľúčuje uloženým menom (`:2697`). `StatisticsColumnsComparator:21-25` padne na NPE, ak kľúč v tabuľke nie je v `columnOrder`. **Kľúč v tabuľke sa preto musí rovnať `report_field.name`.** | B1, B5. V 66 existujúcich podtriedach je 155 výskytov `getIdentificator().name()`. **Nemenia sa**, lebo žiadna z nich nie je dynamická a kľúč sa u nich rovná menu. Nové podtriedy používajú `getKey()`. Export VO (`:1000`) sa nemení, VO nemá dynamické polia. |
| Z3 | `ECONTRACT_FIELD_CATEGORIES` je zdieľaný zoznam v `@Stateless` bean, plnený v `@PostConstruct` (`StatisticsService.java:66, 119-132, 315-344`). | Dynamická kategória sa **nikdy nepridáva do zdieľaného zoznamu**. Každá požiadavka si zloží novú kópiu (B5). |
| Z4 | Klient pridáva, odoberá a označuje premenné cez `field.identificator` (`editStatisticsList.js:358, 363, 470`). Popisy berie len z codebooku: `editStatisticsList.html:198, 225` a `showStatisticsList.js:230-255`. Keď popis chýba, zobrazí surový kľúč (`:254-255`). `getNameById` vráti `''`, ak nič nenájde (`codebookGenerator.js:33-45`). | F3, F4. Všetky dynamické polia majú rovnaký `identificator` (`econtractCheckbox`), preto treba prejsť na `key`. |
| Z5 | Export Štatistík do Excelu (Aspose) už zalamuje text vo všetkých bunkách (`service/excel/ExcelExportFormatting.java:89-93`), robí `autoFitRows` (`:107-108`) a obmedzí šírku stĺpca na 40 (`StatisticsService.java:898-904`). Tabuľka na obrazovke má `white-space: pre-line` (`showStatisticsList.html:38`). | Pre bunky s `\n` **netreba meniť formátovanie**. Overí sa v teste T2. |
| Z6 | Text „Zazmluvnená suma s DPH" **nie je** v `numberColumns` (`StatisticsService.java:72-77`). Identifikátor `sum_with_vat` zdieľajú eZmluvy (`:333`) aj staré Zmluvy (`:306`). Klientsky codebook má pre oba jeden záznam (`codebookGenerator.js:2815`). TTSK má `NewAgreements = true` (lokálna DB), takže doména starých Zmlúv sa tu neponúka (`StatisticsService.java:674-681`). | Mení sa len `readableName` na `:333` a záznam v klientskom codebooku (**O1**). Do `numberColumns` sa nič nepridáva. |
| Z7 | Chyba „Zmluva pre VO": `... WHERE ecp.id IN (#)` (`StatisticsService.java:341`). | B4: zmeniť na `ec.id IN (#)`. |
| Z8 | „Stav" eZmluvy počíta getter `Econtract.getStatus()` (`dto/Econtract.java:551-598`) z aktivít. Používa `cancelled`, uložené `status` (Rejected/ZfkRejected), `isStarted()` (`:1014`), `getActiveActivityByType` (`:780`) a `getLastStartedActivity` (`:813`, porovnáva `creationDatetime`/`deadlineDatetime`). Zoznam eZmlúv k tomu pridáva počítadlá a popis poslednej aktivity v `Econtracts.getStatusLabel` (`client .../service/resources/econtracts.js:505-556`). Existujúci `EcontractService.getEcontractStatus` (`:3345-3363`) nepozná ZFK, Rejected ani ApprovalCancelled. | Server poskladá odľahčenú `Econtract` s aktivitami a krokmi, zavolá **pôvodný** `getStatus()` (logika sa neduplikuje) a nad ním zopakuje `getStatusLabel` (B3d). `getEcontractStatus` sa nepoužije ani nezmení. |
| Z9 | `CodebookService` nemá slovenské popisy stavov eZmluvy, aktivít ani krokov. Má len `Econtract.capexOpex` (`:311-315`) a `Econtract.contractBoundTo` (`:893-898`). Ak hodnota v číselníku chýba, `translate(String, Integer, …)` vráti číslo ako text (`:1357-1369`). Popisy na klientovi sú v `langs/sk.js:4324-4340` (aktivity, stavy), `:4475-4483, 4537-4539` (kroky) a `:4728` (ZFK). Detail eZmluvy zobrazuje kroky v `views/econtracts/editEcontract.html:997-1013`: pre stav 0/1 nič, pre 2 „ukončené", pri FinalApproval „schválené". | B2 pridá 4 číselníky. Hodnoty sa prevezmú doslovne z `sk.js`. Stavy 0/1 dostanú prázdny text, aby `translate` nevrátil „0"/„1" (**O3**). |
| Z10 | Lokálna DB (len `SELECT`): aktivity SendToCez **majú kroky** (6 aktivít, 6 krokov, všetky so `status = NULL`). FinalApproval má kroky so stavmi 0-8. `econtract_checkboxes` má stĺpec `active bit(1)`, aktívne sú 3 zo 6. | „Proces – Odoslaná do CEZ" sa berie z krokov rovnako ako ostatné procesy. Pri `status = NULL` sa vypíše len meno (a dátum, ak existuje). |
| Z11 | Identifikátor `capexOpex` už existuje pre VO. Klient mu priraďuje filter s číselníkom VO (`showStatisticsList.js:70`) a server ho prekladá cez `Procurement.capexOpex` (`StatisticsService.java:3035-3037`). Rovnaký problém by vznikol pri `status` (`showStatisticsList.js:72`, `StatisticsService.java:3079`). | **Všetky nové identifikátory majú prefix `econtract…`** a nesmú sa zhodovať s kľúčmi `filters` (`showStatisticsList.js:35-129`) ani s vetvami `getFormattedValue` (`:2896-3127`). Overené grepom, kolízia nie je. |
| Z12 | `findAllInternalForExcel` vracia **neúplné** objekty `Econtract` poskladané ručne zo SQL (`EcontractService.java:1449-1452, 1492-1576`). Žiadny z 10 atribútov sa nenačítava. `Econtract` nemá setter pre `seniorDirectorUser` (getter `:1463`). `createNewRowExcel` vypĺňa stĺpce atribútov na **každom** riadku: na riadku „Vytvoril" aj na riadku každého kroku (`:3517-3540`). Štýl čísla sa vytvára pre každý riadok (`:3617-3619`). | B7: 12 stĺpcov navyše v hlavnom SQL a nový setter. B8: nové stĺpce sa vypĺňajú v `createNewRowExcel`, teda na každom riadku ako dnešné atribúty. Použije sa ten istý `numberStyle`, nový štýl sa nevytvára. |
| Z13 | **Volania `createStatement()` v `findAllInternalForExcel`:** 16 filtrov (`:1035, 1049, 1064, 1080, 1096, 1112, 1134, 1169, 1182, 1211, 1234, 1267, 1295, 1323, 1336, 1349`). Hodnotu od používateľa skladá do SQL 15 z nich, `activeInactive` skladá len dátum servera. Ďalej `:1432` bez hodnoty a 8 detailných dotazov `IN (#)` s ID z DB (`:1448-1486`). | B6 prepíše všetkých 16 filtrov na `PreparedStatement`. `:1432` a 8 detailných dotazov ostávajú, nie je v nich hodnota od používateľa. |
| Z14 | Existujúce chyby exportu, ktoré **ostávajú nezmenené** (výsledok musí byť rovnaký): pri `activeInactive` s oboma hodnotami vznikne prázdny `WHERE` a SQL chyba (`:1215-1216`). Prázdny zoznam `ids` alebo prázdna hierarchia org. zložiek vytvorí `IN ()`, tiež SQL chyba (`:1440-1453`, `:1256-1257`). `getDate` oreže čas kroku na 00:00 (`:1685`). | Len zaznamenané (**O6**). Prepis ich nesmie opraviť ani zhoršiť. |
| Z15 | `StatisticsService` nie je `BaseService`. Služby si vstrekuje cez `@EJB` (`:90-112`) a SQL spúšťa cez JDBC spojenie. `EcontractCheckboxesService.findAllInternal` je `@PermitAll` (`:116-119`) a export ho volá s prázdnym `FindParameters` (`EcontractService.java:3420`). | Zaškrtávacie polia sa načítajú cez `EcontractCheckboxesService.findAllInternal` (metóda servisu, nie DAO). Tabuľka je malá, filter `active` sa robí v Jave. |
| Z16 | Lehota archivácie: návrh určuje „Neobmedzene". Detail má „Doba neurčitá" (`sk.js:4041`), export „doba neurčitá" (`EcontractService.java:3626`). | Podľa návrhu: „Neobmedzene" v Štatistikách, export sa nemení. |
| Z17 | Dátumy v Štatistikách: `sqlQuery` premení `Timestamp` na milisekundy (`StatisticsField.java:432-436`). Klient ich formátuje cez mapu `filters` (`ourDateFilter`, napr. `showStatisticsList.js:110`). Excel ich formátuje cez vetvu dátumov v `getFormattedValue` (`:2917-2963`) a názov v `dateColumns` (`:79-82`). | „Dátum archivácie" ide týmto vzorom: B5 a F4. „Lehota archivácie" je zmes dátumu a textu, preto server pošle hotový text. |
| Z18 | `ContractBoundToStatisticsField` (`serialization/dto/statistics/ContractBoundToStatisticsField.java:13-41`) je vzor podtriedy s `CodebookService` v konštruktore. `ConfirmancePersonsField` (`…/ConfirmancePersonsField.java:60-76`) je vzor spájania viacerých riadkov. | Nové podtriedy idú podľa nich. Oddeľovač je `"\n"` namiesto `", "`. |

## 2. Kontrakt FE ↔ BE

- `GET webresources/sc/statistics/agreementFields` (`StatisticsService.java:673-681`): každé pole má navyše `key` (string). Pri `NewAgreements = true` pribudne kategória `{identificator: "econtractCheckboxes", fields: [...]}` s jedným poľom za každé **aktívne** zaškrtávacie pole, napr. `{identificator: "econtractCheckbox", key: "econtractCheckbox_5", readableName: "Zmluva nad 3 milióny EUR"}`. Ak aktívne pole neexistuje, kategória sa nepošle.
- `report_field.name` = `key`. Pre existujúce polia je to rovnaká hodnota ako doteraz.
- `GET webresources/sc/statistics/{id}/data`: riadky kľúčované cez `key`. Typy hodnôt nových premenných:

| Kľúč | Typ hodnoty |
|---|---|
| `econtractArchivingDatetime` | milisekundy (number) |
| zaškrtávacie polia | `"Áno"` / `"Nie"` |
| `econtractOriginalFileNumber`, `econtractCrzLink`, `econtractBudgetItem`, `econtractAnnotation` | text z DB |
| ostatné nové | text, viacriadkové hodnoty oddelené `\n` |
| chýbajúca hodnota | `null` (ako doteraz) |

- `GET webresources/sc/statistics/{id}/exportToExcel`: hlavička = `readableName`, takže pre zaškrtávacie pole je to jeho názov.
- Export z eZmlúv (`POST webresources/sc/econtract/exportToExcel`, `GET …/exportToExcelAll`): požiadavka sa nemení, mení sa len obsah súboru. **Klient sa nemení.**

---

## 3. BACKEND (`publicERANET-server`, agent `executor-backend`)

Poradie: B1 → B2 → B3 → B4 → B5 (Štatistiky). B6 → B7 → B8 (export). Obe vetvy sa dajú robiť paralelne, `CodebookService` mení len B2. Komentáre v kóde sú anglické, jednoriadkové, len zámer. Slovenčina ide len do `readableName` a do hodnôt číselníkov, podľa existujúceho vzoru servera (napr. `StatisticsService.java:317-341`, `CodebookService.java:311-315`).

### B1 — Kľúč premennej a nové identifikátory

- **`serialization/dto/StatisticsField.java`:**
  - pole `private String key;`, plynulý setter `key(String)` podľa `readableName(...)` (`:342-345`), `setKey(String)` a getter (bez `@XmlTransient`, ide do JSON):

    ```java
    // Report column key; equals the identificator name unless the field is generated at runtime.
    public String getKey() {
    	return key != null ? key : identificator.name();
    }
    ```
  - `putValuesInTable` (`:409, :414, :420`) a `fillMissingValues` (`:459, :461`): `identificator.name()` → `getKey()`.
  - Enum `Identificator`, blok `//for econtract` (za `econtractProcurementContract`, `:144`): pridať `econtractOrganization, econtractOwners, econtractSeniorDirector, econtractOriginalFileNumber, econtractType, econtractCrzLink, econtractCapexOpex, econtractBudgetItem, econtractArchivingDatetime, econtractArchivingDeadline, econtractCheckbox, econtractAnnotation, econtractStatus, econtractProcessCreated, econtractProcessCommenting, econtractProcessApproval, econtractProcessSendToCez`. Enum sa nikde neukladá ako ordinal (v `report_field` je meno), takže vloženie do stredu nevadí.
- **`serialization/dto/StatisticsFieldCategory.java:40`:** `field.getIdentificator().name().equals(identificator)` → `field.getKey().equals(identificator)`.
- **Verifikácia:** build. JSON `procurementFields` pre jednu inú doménu obsahuje `key` = `identificator` pri každom poli (V2).

### B2 — Číselníky stavov a krokov eZmluvy (`CodebookService`)

- **Konštanty:**
  - `dto/EcontractActivity.java`: `public static final String ENTITY_NAME = "EcontractActivity";` (pri `PROPERTY_NAME_ACTIVITY_TYPE`, `:23`).
  - `dto/EcontractActivityConfirmanceStep.java`: `ENTITY_NAME = "EcontractActivityConfirmanceStep"`, `PROPERTY_NAME_STATUS = "status"`, `PROPERTY_NAME_STATUS_IN_FINAL_APPROVAL = "statusInFinalApproval"`.
- **`service/CodebookService.java`**, za `econtractBudgetExecution` (`:311-315`), rovnakým vzorom (`HashMap<Integer, String>` → `integerCodebook.put(getFullName(...), …)`). Kľúče sú ordinal hodnoty enumov. Hodnoty sa prevezmú doslovne z `client langs/sk.js`:

| Číselník | Hodnoty |
|---|---|
| `Econtract.status` (`Econtract.PROPERTY_NAME_STATUS`) | Concept „Koncept", InCommenting „V pripomienkovaní", CommentingEnd „Spripomienkovaná", CommentingCancelled „Pripomienkovanie zrušené", Cancelled „Zrušená", InApproval „V schvaľovaní", FinallyApproved „Finálne schválená", ApprovalCancelled „Schvaľovanie zrušené", Rejected „Zamietnutá", ZfkInProgress „ZFK prebieha", ZfkEnd „ZFK ukončená", ZfkRejected „ZFK zamietnutá" (`sk.js:4330-4340, 4538`). LastActivity sa nepridáva, pre ňu sa použije aktivita. |
| `EcontractActivity.activityType` | Commenting „Pripomienkovanie", CommentingEnd „Ukončenie pripomienkovania", SendToCez „Odoslaná do CEZ", ArchivedInCez „Archivovaná v CEZ", FinalApproval „Schvaľovanie", Zfk „Základná finančná kontrola" (klientsky `ECONTRACT_ACTIVITIES` `codebookGenerator.js:4329-4336` + `sk.js:4324-4329, 4728`) |
| `EcontractActivityConfirmanceStep.status` | Waiting „", Active „" (O3), Confirmed „ukončené", Rejected „zamietnuté", Moved „posunuté", Canceled „zrušené", ConfirmedWithoutComments „bez pripomienok", ConfirmedCommentsIncorporated „pripomienky zapracované", ConfirmedCommentsNotIncorporated „pripomienky nezapracované" |
| `EcontractActivityConfirmanceStep.statusInFinalApproval` | rovnaké ako predchádzajúci, len Confirmed „schválené" (`editEcontract.html:1003`) |

- **Verifikácia:** build. V B9 test `translate("Econtract.status", "6")` vráti „V schvaľovaní".

### B3 — Nové podtriedy premenných (`serialization/dto/statistics/`)

Všetky dedia `StatisticsField`, do tabuľky zapisujú cez `getKey()`, chýbajúce ID dopĺňajú cez `fillMissingValues`. SQL používa `#` rovnako ako dnes (`StatisticsService.java:2746-2763`). Dátumy sa formátujú cez `BaseService.STANDARD_DATE_FORMAT` / `STANDARD_DATETIME_FORMAT` (`BaseService.java:55-56`). Pre DATETIME sa číta `getTimestamp`, nie `getDate`, aby sa neorezal čas.

**B3a `MultiLineStatisticsField`** (vlastník, obecný). Konštruktor `(Identificator, String sqlQuery, String readableName)`. SQL vracia `(id, text)`. `putValuesInTable` spojí riadky jedného ID cez `"\n"` podľa `ConfirmancePersonsField:60-76`.

**B3b `EcontractCapexOpexStatisticsField`**. Konštruktor `(CodebookService)`, identifikátor `econtractCapexOpex`, popis „Kapitálové/bežné výdavky".
- SQL: `SELECT id, capex_opex, capex_value, opex_value FROM econtract WHERE capex_opex IS NOT NULL AND id IN (#)`.
- Bunka:
  - 1. riadok: `codebookService.translate(Econtract.ENTITY_NAME + "." + Econtract.PROPERTY_NAME_CAPEX_OPEX, value)` (`CodebookService.java:311-315`);
  - ďalej `"Kapitálové výdavky: " + suma`, ak `capex_value` nie je NULL;
  - ďalej `"Bežné výdavky: " + suma`, ak `opex_value` nie je NULL (popisy z `sk.js:4127-4128`).
- Suma sa formátuje ako v exporte Štatistík (`DecimalFormat "###,###,##0.00###"`, slovenské symboly, `StatisticsService.java:2890-2894`). Formátovanie patrí do súkromnej metódy triedy.

**B3c `EcontractArchivingDeadlineStatisticsField`**. Identifikátor `econtractArchivingDeadline`, popis „Lehota archivácie".
- SQL: `SELECT id, deadline_archiving, deadline_archiving_indefinite FROM econtract WHERE id IN (#)`.
- Ak `indefinite` = 1, hodnota je „Neobmedzene" (Z16). Inak dátum cez `STANDARD_DATE_FORMAT`, alebo `NULL_VALUE`.

**B3d `EcontractStatusStatisticsField`**. Konštruktor `(CodebookService)`, identifikátor `econtractStatus`, popis „Stav". Použije `sqlArray` a prepíše `putMultipleValuesInTable` (vetva `StatisticsService.java:2751-2758`):
- dotaz 0: `SELECT ec.id, ec.cancelled, ec.status, ea.id, ea.activity_type, ea.approval_status, ea.creation_datetime, ea.deadline_datetime FROM econtract ec LEFT JOIN econtract_activity ea ON ea.econtract_id = ec.id WHERE ec.id IN (#) ORDER BY ec.id, ea.id`;
- dotaz 1: `SELECT eas.econtract_activity_id, eas.status, eas.superior FROM econtract_activity ea JOIN econtract_activity_confirmance_step eas ON eas.econtract_activity_id = ea.id WHERE ea.econtract_id IN (#) ORDER BY eas.econtract_activity_id, eas.order_number, eas.id`.
- Z riadkov poskladať odľahčené `Econtract` objekty (`setId`, `setCancelled`, `setStatus(Status.values()[…])`, `setEcontractActivities`) a k nim `EcontractActivity` (`setId`, `setActivityType`, `setApprovalStatus`, `setCreationDatetime`, `setDeadlineDatetime`, `setEcontractActivitySteps`) a `EcontractActivityConfirmanceStep` (`setStatus`, `setSuperior`). Vzorom je mapovanie v `EcontractService.java:1654-1698`. Hodnoty NULL ostávajú `null`, enum sa nastaví len pri nenulovej hodnote.
- Pre každé ID zapísať `buildStatusLabel(econtract)`. Ide o presnú kópiu `Econtracts.getStatusLabel` (`econtracts.js:505-556`) nad **pôvodným** `econtract.getStatus()`. Logika patrí do pomenovaných súkromných metód:

| Stav | Popis |
|---|---|
| `InCommenting` | prvá aktivita Commenting so `approvalStatus = Started` (v poradí id). Počítadlo `(spracované/všetky)`, spracované = kroky Confirmed + Moved. Výsledok `"V pripomienkovaní (x/y)"`. |
| `InApproval` | prvá aktivita FinalApproval so stavom Started. Ak je prvý krok so stavom Active `Boolean.TRUE.equals(superior)` → len „V schvaľovaní". Inak sa počíta len z krokov `Boolean.FALSE.equals(superior)`, **null sa nepočíta**, presne ako klientsky `_.filter(…, {superior: false})`. Spracované = Confirmed, Moved, ConfirmedWithoutComments, ConfirmedCommentsIncorporated, ConfirmedCommentsNotIncorporated. |
| `ZfkInProgress` | prvá aktivita Zfk so stavom Started, spracované = Confirmed + Moved |
| `LastActivity` | posledná aktivita podľa id → popis z `EcontractActivity.activityType`. Bez aktivít `""`. |
| ostatné | popis z `Econtract.status` |

  Ak hľadaná aktivita chýba (klient by tu padol), vráti sa len popis stavu bez počítadla.
- Kolo („2. kolo") a aktuálny pripomienkovateľ, ktoré zoznam ukazuje ako samostatné štítky, sa **nepridávajú** (**O2**).

**B3e `EcontractProcessStatisticsField`** (Proces – Vytvoril / Pripomienkovanie / Schvaľovanie / Odoslaná do CEZ). Konštruktor `(Identificator, String sqlQuery, String readableName, EcontractActivity.ActivityType activityType, CodebookService)`, kde `activityType = null` pri „Vytvoril".
- SQL vracia `(econtract_id, meno, stav kroku alebo NULL, dátum a čas alebo NULL)`.
- Riadok = neprázdne časti spojené `" – "`:
  - meno;
  - popis stavu: číselník `…statusInFinalApproval` pre FinalApproval, inak `…status`, prázdny sa vynechá;
  - `STANDARD_DATETIME_FORMAT` dátumu.
- Riadky jednej zmluvy sa spoja `"\n"`.
- Dve statické továrne, aby SQL nebolo v `StatisticsService`:
  - `created(CodebookService)`: `SELECT ec.id, CONCAT(su.first_name, ' ', su.last_name), NULL, ec.creation_datetime FROM econtract ec JOIN system_user su ON su.id = ec.creation_author_id WHERE ec.id IN (#)`;
  - `activitySteps(Identificator, ActivityType, String readableName, CodebookService)`: `SELECT ea.econtract_id, CONCAT(su.first_name, ' ', su.last_name), eas.status, eas.status_decision_datetime FROM econtract_activity ea JOIN econtract_activity_confirmance_step eas ON eas.econtract_activity_id = ea.id LEFT JOIN system_user su ON su.id = eas.confirmance_person_id WHERE ea.activity_type = <activityType.ordinal()> AND ea.econtract_id IN (#) ORDER BY ea.econtract_id, ea.id, eas.order_number, eas.id`. Ordinal je konštanta servera, nie vstup.
- Viac kôl tej istej aktivity sa vypíše za sebou. Poradie je podľa id aktivity a `order_number`, rovnako ako v detaile (`editEcontract.html:977, 996`).

**B3f `EcontractCheckboxStatisticsField`**. Konštruktor `(EcontractCheckboxes checkbox)`:
- identifikátor `econtractCheckbox`, `key(KEY_PREFIX + checkbox.getId())`, `readableName(checkbox.getName())`;
- `sqlQuery("SELECT etec.econtract_id FROM econtract_to_econtract_checkboxes etec WHERE etec.econtract_checkboxes_id = " + checkbox.getId() + " AND etec.econtract_id IN (#)")`. ID je `Integer` z DB, nie vstup;
- `putValuesInTable`: vrátené ID → „Áno", zvyšné ID → „Nie" (ako `boolValueString`, `EcontractService.java:3633`).

```java
public static final String KEY_PREFIX = "econtractCheckbox_";

// Checkbox id encoded in a report column key, or null when the key is not a checkbox key.
public static Integer parseCheckboxId(final String key) { /* prefix check + Integer.valueOf, NumberFormatException → null */ }
```

- **Verifikácia:** build. Logika stavu a riadkov procesu sa overí testom v B9.

### B4 — Zoznam premenných eZmlúv (`StatisticsService.initializeEcontractFieldList`, `:315-344`)

- `:333` `readableName("Zazmluvnená suma s DPH")` → `readableName("Hodnota zmluvy s DPH")`. `:306` (staré Zmluvy) sa **nemení**.
- `:341` `WHERE ecp.id IN (#)` → `WHERE ec.id IN (#)` (Z7).
- Pridať do kategórií. Umiestnenie je predvolené, **O8**:

| Kategória | Premenná | Definícia |
|---|---|---|
| `identificators` | `econtractOrganization` „Organizácia" | `sqlQuery("SELECT etc.econtract_id, COALESCE(cp.name, etc.company_name) FROM econtract_to_company etc LEFT JOIN company cp ON cp.id = etc.company_id WHERE etc.domain = 0 AND etc.econtract_id IN (#);")`. `domain 0` = `DomainType.Owner` (`EcontractToCompany.java:21-26`), fallback na `company_name` ako v exporte (`:3594`). |
| | `econtractOwners` „Vlastník" | `new MultiLineStatisticsField(…, "SELECT eo.econtract_id, CONCAT(su.first_name, ' ', su.last_name) FROM econtract_owner eo JOIN system_user su ON su.id = eo.system_user_id WHERE eo.econtract_id IN (#) ORDER BY eo.econtract_id, eo.id", …)` |
| | `econtractSeniorDirector` „Nadriadený zamestnanec" | `sqlQuery("SELECT ec.id, CONCAT(su.first_name, ' ', su.last_name) FROM econtract ec JOIN system_user su ON su.id = ec.senior_director WHERE ec.id IN (#);")` |
| | `econtractOriginalFileNumber` „Číslo zmluvy z centrálnej evidencie" | `column("original_file_number")` |
| | `econtractType` „Typ / Druh zmluvy" | `sqlQuery("SELECT ec.id, et.name FROM econtract ec JOIN econtract_type et ON et.id = ec.agreement_type_1 WHERE ec.id IN (#);")` |
| | `econtractCrzLink` „CRZ link" | `column("crz_link")` |
| | `econtractStatus` „Stav" | `new EcontractStatusStatisticsField(codebookService)` |
| `deadlines` | `econtractArchivingDatetime` „Dátum archivácie" | `sqlQuery("SELECT ea.econtract_id, ea.deadline_datetime FROM econtract_activity ea WHERE ea.activity_type = 3 AND ea.econtract_id IN (#) ORDER BY ea.id DESC;")`. Pri viacerých platí prvá (posledný `put` vyhrá), rovnako ako `getArchiveDateTime` (`EcontractService.java:3740-3747`). `3` písať ako `EcontractActivity.ActivityType.ArchivedInCez.ordinal()`. |
| | `econtractArchivingDeadline` „Lehota archivácie" | `new EcontractArchivingDeadlineStatisticsField()` |
| `finantions` | `econtractCapexOpex` „Kapitálové/bežné výdavky" | `new EcontractCapexOpexStatisticsField(codebookService)` |
| | `econtractBudgetItem` „Rozpočtová položka" | `column("budget_item")` |
| `other` | `econtractAnnotation` „Anotácia" | `column("annotation")` |
| | `econtractProcessCreated` „Proces – Vytvoril" | `EcontractProcessStatisticsField.created(codebookService)` |
| | `econtractProcessCommenting` „Proces – Pripomienkovanie" | `activitySteps(…, ActivityType.Commenting, …)` |
| | `econtractProcessApproval` „Proces – Schvaľovanie" | `activitySteps(…, ActivityType.FinalApproval, …)` |
| | `econtractProcessSendToCez` „Proces – Odoslaná do CEZ" | `activitySteps(…, ActivityType.SendToCez, …)` |

- Mená stĺpcov `column(...)` musia byť medzi eZmluvami jedinečné. `getEcontractStatisticsFieldByColumn` (`:2540-2548`) hľadá podľa stĺpca. Existujúce sú `name, file_number, note, agreement_sum, agreement_sum_with_vat, price_total_value, price_total_value_including_vat`, nové sú `original_file_number, crz_link, budget_item, annotation`, kolízia nie je.
- **Verifikácia:** build. `GET sc/statistics/agreementFields` vráti nové polia so správnym `readableName` (V2).

### B5 — Dynamické zaškrtávacie polia a prepnutie na kľúč (`StatisticsService`)

- **Vstrek:** `@EJB private EcontractCheckboxesService econtractCheckboxesService;` k ostatným (`:90-112`).
- **Nové súkromné metódy:**

```java
// Econtract variables plus one variable per active checkbox; built per request, the shared list is never modified.
private List<StatisticsFieldCategory> getEcontractFieldCategories() { … }

// One statistics field per checkbox; only active ones are offered as new variables.
private List<StatisticsField> buildEcontractCheckboxFields(final boolean onlyActive) {
	// econtractCheckboxesService.findAllInternal(new FindParameters()).getItems(), filter Boolean.TRUE.equals(getActive()) when onlyActive
}

// Field for a stored checkbox key (active or not), or null when the checkbox no longer exists.
private StatisticsField findEcontractCheckboxField(final String key) { … }
```

  `getEcontractFieldCategories` vráti `new ArrayList<>(ECONTRACT_FIELD_CATEGORIES)`. Ak `buildEcontractCheckboxFields(true)` nie je prázdne, pridá `new StatisticsFieldCategory("econtractCheckboxes", …)`.
- **`getAgreementFields` (`:678`):** `ECONTRACT_FIELD_CATEGORIES.toArray(…)` → `getEcontractFieldCategories()` (ako pole).
- **`getEcontractStatisticsFieldByIdentificator` (`:2430-2438`):** na začiatku `if (EcontractCheckboxStatisticsField.parseCheckboxId(identificator) != null) { return findEcontractCheckboxField(identificator); }`. Zvyšok ostáva. Volá ju `getDataInternal` (`:2680`) aj hlavička exportu (`:796`), takže obe miesta dostanú rovnaký výsledok. Ak pole zmazal admin, vráti sa `null` a existujúca vetva `:2686-2687` ho zaloguje a vynechá. Stĺpec potom nie je v tabuľke ani v hlavičke Excelu (**O4**).
- **`queryEcontractTable` (`:2108, :2113`):** `field.getIdentificator().name()` → `field.getKey()`.
- **`importDataToExcel` (`:833-836`):** `StatisticsField.Identificator.valueOf(c)` → nová metóda:

```java
// Identificator of a report column; all dynamic checkbox columns share one identificator.
private StatisticsField.Identificator getIdentificatorForColumn(final String column) {
	if (EcontractCheckboxStatisticsField.parseCheckboxId(column) != null) {
		return StatisticsField.Identificator.econtractCheckbox;
	}
	return StatisticsField.Identificator.valueOf(column);
}
```
  `:1000` (export VO) sa nemení.
- **`getFormattedValue` (`:2917-2942`):** pridať `case econtractArchivingDatetime:` do skupiny dátumov. Ostatné nové identifikátory idú do `default` (`String.valueOf`), čo je správne, lebo hodnoty sú už text.
- **`dateColumns` (`:79-82`):** pridať „Dátum archivácie". `numberColumns` sa nemení (Z6).
- **Verifikácia:** build. Report s jedným zaškrtávacím poľom vráti v `{id}/data` stĺpec `econtractCheckbox_<id>` a Excel s hlavičkou podľa názvu poľa (T1, T2).

### B6 — `findAllInternalForExcel` cez `PreparedStatement` (`EcontractService.java:993-1360`)

- **Dve nové súkromné metódy** (za `findAllInternalForExcel`):

```java
// Runs an id query with bound parameters and returns the ids read from the given column.
private List<Integer> findIdsByQuery(final Connection connection, final String sql, final List<Object> parameters, final String idColumn) throws SQLException {
	final List<Integer> result = new ArrayList<>();
	try (PreparedStatement statement = connection.prepareStatement(sql)) {
		for (int i = 0; i < parameters.size(); i++) {
			statement.setObject(i + 1, parameters.get(i));
		}
		try (ResultSet resultSet = statement.executeQuery()) {
			while (resultSet.next()) {
				result.add(resultSet.getInt(idColumn));
			}
		}
	}
	return result;
}

// "?, ?, ?" for an IN clause with the given number of values.
private static String inPlaceholders(final int count) {
	return String.join(", ", Collections.nCopies(count, "?"));
}
```

- Každý z 16 blokov: SQL sa nezmení, len hodnota → `?`, výsledok → `byX.addAll(found); ids.addAll(found);`. Stĺpec ID ostáva (`HasId.PROPERTY_NAME_ID` / `Econtract.COLUMN_NAME_ECONTRACT_ID`). Serverové konštanty (`EcontractActivity.Status.NotStarted.ordinal()`, `ActivityType.SendToCez.ordinal()`) môžu ostať v SQL ako literály.

| Riadok | Filter | Parametre (v poradí) |
|---|---|---|
| `:1034` | fileNumber | `"%" + v.replaceAll("\\s+", "") + "%"` |
| `:1048` | name | `"%" + v + "%"` |
| `:1062` | searchString | `"%" + s + "%"`, `"%" + s + "%"` |
| `:1079` | userName | `v + "%"`, `v + "%"` (bez úvodného `%`, ako dnes) |
| `:1095` | partnerCompanyName | `"%" + v + "%"` ×2 |
| `:1111` | currentlyAssigned | `v + "%"` ×4 |
| `:1133` | agreementStatus | `statuses` → `IN (inPlaceholders(n))`; ak `activityTypes` nie je prázdny, aj `IN (inPlaceholders(m))`. Hodnoty sú stringy ako dnes, MySQL ich porovná s INT rovnako. |
| `:1168` | agreementType1 | všetky hodnoty → `IN (inPlaceholders(n))` |
| `:1181` | userId | `v` ×4; obe vetvy `isSendToCezFilter` ostávajú textovo rovnaké |
| `:1210` | activeInactive | `java.sql.Date` dnešného dňa (1 param vo vetve active aj inactive). Vetva s oboma hodnotami ostáva so svojou chybou (Z14). |
| `:1233` | visibleForOrganizationDirectory | ID používateľa ×4, potom hodnoty hierarchie → `IN (inPlaceholders(n))` |
| `:1266`, `:1294` | agreementDurationFrom / To | `java.sql.Date` (1 alebo 2) podľa vetvy, presne ako dnes |
| `:1322`, `:1335` | agreementSum / WithVat | `"%" + v + "%"` |
| `:1348` | note | `"%" + v + "%"` |

- Prienik (`:1361-1430`), vetva bez filtrov (`:1432`) a 8 detailných dotazov (`:1448-1486`) **sa nemenia**.
- Importy: `java.sql.PreparedStatement`, `java.util.Collections`, ak chýbajú. Nepoužitý `joiner` (`:1031`) zmazať, ak po prepise nič iné ho nepoužíva.
- **Verifikácia:**
  - build;
  - `grep -n "createStatement" EcontractService.java` v rozsahu metódy ukáže len `:1432` a 8 detailných dotazov;
  - T5 porovná export s exportom spred zmeny.

### B7 — Načítanie 10 atribútov do exportu (`EcontractService.findAllInternalForExcel`, `Econtract`)

- **`dto/Econtract.java`:** pridať `public void setSeniorDirectorUser(SystemUser seniorDirectorUser)` za getter (`:1463`). Mapovanie sa nemení.
- **Hlavné SQL (`:1449-1452`):** existujúcich 23 stĺpcov nechať na mieste. Za `s.last_name` pridať `od.name, sd.first_name, sd.last_name, c.signing_datetime, c.crz_link, c.agreement_sum_with_vat, c.budget_item, c.contract_bound_to, c.contract_bound_to_other, c.econtract_procurement_contract_id, c.annotation, c.note`, čo sú indexy 24-35. Za `JOIN system_user s …` pridať `LEFT OUTER JOIN organization_directory od ON od.id = c.organization_directory_id LEFT OUTER JOIN system_user sd ON sd.id = c.senior_director`. Oba JOINy sú N:1, takže `DISTINCT` nemení počet riadkov.
- **Mapovanie (`:1492-1575`)**, za `setCreationAuthor(author)` (`:1562`), vzorom `if (getObject(n) != null)`:
  - 24 → `OrganizationDirectory` s menom → `setOrganizationDirectory`;
  - 25/26 → `SystemUser` s menami → `setSeniorDirectorUser`, ak aspoň jedno meno nie je NULL;
  - 27 → `setSigningDatetime(getTimestamp)`;
  - 28 → `setCrzLink`;
  - 29 → `setAgreementSumWithVat(getBigDecimal)`;
  - 30 → `setBudgetItem`;
  - 31 → `setContractBoundTo(getInt)`;
  - 32 → `setContractBoundToOther`;
  - 33 → `setEcontractProcurementContractId(getInt)`;
  - 34 → `setAnnotation`;
  - 35 → `setNote`.
- **Verifikácia:** build. Export so zmluvou, ktorá má všetky atribúty vyplnené, ich zobrazí (T4).

### B8 — 10 nových stĺpcov v Exceli eZmlúv

- **Vstrek do `EcontractService`:** `@EJB private CodebookService codebookService;` a `@EJB private EcontractProcurementContractService econtractProcurementContractService;`. Vzorom je `EcontractDocxGeneratingService.java:47, 56, 69`. Cyklus nevznikne, ani jedna služba `EcontractService` nevstrekuje.
- **`exportToExcel` (`:3419-3426`) a `exportToExcelAll` (`:3444-3454`):** `FindResult<EcontractProcurementContract> procurementContracts = econtractProcurementContractService.findAll(parameters);` a zoznam odovzdať do `generateExcel`.
- **`generateExcel` (`:3501-3508`):** nový parameter `List<EcontractProcurementContract> procurementContracts`. Za cyklus hlavičiek zaškrtávacích polí (`:3506-3508`) pridať v tomto poradí: „Organizačná zložka", „Nadriadený zamestnanec", „Začiatok účinnosti", „CRZ link", „Hodnota zmluvy s DPH", „Rozpočtová položka", „Zmluva viazaná na", „Zmluva pre VO", „Anotácia", „Poznámka". Parameter sa odovzdá do všetkých 3 volaní `createNewRowExcel` (`:3521, :3527, :3534`).
- **`createNewRowExcel` (`:3547-3671`):** nový parameter. Za cyklus zaškrtávacích polí (`:3663-3668`) pokračovať tým istým `cellIndex`:

| Stĺpec | Hodnota |
|---|---|
| Organizačná zložka | `getOrganizationDirectory().getName()` alebo `""` |
| Nadriadený zamestnanec | `getSeniorDirectorUser().getFirstAndLastName()` alebo `""` |
| Začiatok účinnosti | `STANDARD_DATE_FORMAT.format(getSigningDatetime())` alebo `""` (ako docx, `EcontractDocxGeneratingService.java:250`) |
| CRZ link, Rozpočtová položka, Anotácia, Poznámka | text alebo `""` |
| Hodnota zmluvy s DPH | ak nie je NULL: `doubleValue()` + **ten istý** `numberStyle` (`:3617-3619`); inak prázdna bunka (**O5**) |
| Zmluva viazaná na | nová súkromná `getContractBoundToLabel(Econtract)`: `ECONTRACT_CONTRACT_BOUND_TO_OTHER` → `contractBoundToOther` (alebo `""`), inak `codebookService.translate(Econtract.ENTITY_NAME + "." + Econtract.PROPERTY_NAME_CONTRACT_BOUND_TO, …)`. Rovnako ako `ContractBoundToStatisticsField:31-35`. |
| Zmluva pre VO | `getEcontractProcurementContractId() != null ? getEcontractProcurementContract(item, procurementContracts) : ""` (`:3337-3343`) |

- Keďže stĺpce idú cez `createNewRowExcel`, vyplnia sa na **každom** riadku zmluvy rovnako ako dnešné atribúty (Z12). `autoSizeColumn` (`:3542-3544`) ich pokryje, lebo cyklus ide cez `header.size()`.
- **Verifikácia:** build, T4.

### B9 — Test, build, záverečná kontrola

- **Nový test** `src/test/java/sk/innovis/eranetpublic/server/serialization/dto/statistics/EcontractStatisticsFieldsTest.java` (JUnit 4 + Mockito ako `service/ExternalRequestServiceIsApprovedTest.java`). Mock `CodebookService.translate`. Aby šlo testovať bez `ResultSet`, nech je `buildStatusLabel(Econtract)` v B3d a riadok procesu v B3e (`formatProcessLine`) package-private. Prípady:
  1. InCommenting so 3 krokmi (Confirmed, Moved, Active) → „V pripomienkovaní (2/3)";
  2. InApproval s nadriadeným aktívnym krokom → „V schvaľovaní" bez počítadla, kroky so `superior = null` sa nepočítajú;
  3. LastActivity s poslednou aktivitou SendToCez → „Odoslaná do CEZ";
  4. `cancelled = true` → „Zrušená";
  5. riadok procesu s `status = null` a bez dátumu → len meno;
  6. `StatisticsField.getKey()` bez kľúča = `identificator.name()`, `parseCheckboxId("econtractCheckbox_5") = 5`, `parseCheckboxId("sum") = null`.
- Build: `JAVA_HOME="/c/Program Files/Java/jdk1.8.0_351" mvn -q -DskipTests clean package` v `publicERANET-server/`. Pod JDK 21 padá statický weaver.
- Testy: `JAVA_HOME=… mvn -q test`, všetky prejdú.
- `git diff --stat` = súbory zo sekcie 0. Žiadny changelog, žiadny `ApplicationConfig.java`.

---

## 4. FRONTEND (`publicERANET-client`, agent `executor-frontend`)

ES5, tabulátory, jednoduché úvodzovky, array DI, JSHint. Komentáre anglické, jednoriadkové. Popisy premenných v codebooku `statisticsField` sú dnes slovenské literály (`codebookGenerator.js:2651-2830`) a hlavička tabuľky ich neprekladá (`showStatisticsList.html:30`). Nové záznamy idú **rovnakým vzorom**, nezavádza sa iný mechanizmus. Reviewer to má brať ako zámer.

### F1 — Konštanty (`service/constants.js`)

- V bloku „Identifikatory štatistík pre eZmluvy" (`:638-643`) pridať 16 konštánt pre statické identifikátory z B1 (`econtractCheckbox` nie), napr. `ECONTRACT_IDENTIFICATION_FIELD_ORGANIZATION: 'econtractOrganization'`, …, `ECONTRACT_IDENTIFICATION_FIELD_ARCHIVING_DATETIME: 'econtractArchivingDatetime'`, …, `ECONTRACT_IDENTIFICATION_FIELD_PROCESS_SEND_TO_CEZ: 'econtractProcessSendToCez'`.
- Pri kategóriách (`:440-457`): `FIELD_CATEGORY_ECONTRACT_CHECKBOXES: 'econtractCheckboxes'`.
- **Verifikácia:** JSHint ≤ základ **25**.

### F2 — Popisy (`service/codebookGenerator.js`)

- `statisticsFieldCategorie` (`:2611-2631`): `{id: Constants.FIELD_CATEGORY_ECONTRACT_CHECKBOXES, name: 'Zaškrtávacie polia'}`.
- `statisticsField`, blok „for econtracts" (`:2826-2830`): 16 záznamov s rovnakými slovenskými popismi ako `readableName` v B4.
- `:2815` `'Zazmluvnená suma s DPH'` → `'Hodnota zmluvy s DPH'` (**O1**).
- **Verifikácia:** JSHint ≤ **24**. V `statisticsField` nie sú duplicitné `id`.

### F3 — Výber premenných podľa kľúča (`controllers/statistics/editStatisticsList.js`, `views/statistics/editStatisticsList.html`)

- Nové súkromné a scope funkcie (za `recalculateListOrder` / pred `addOrRemoveField`, `:356`):

```js
// Report column key of a variable; dynamic econtract checkboxes differ only by key
var getFieldKey = function (field) {
	return field.key || field.identificator;
};

// Variable found among the loaded categories by its report column key
var findFieldByKey = function (key) {
	var found;
	_.forEach($scope.getCategories() || [], function findInCategory(category) {
		found = found || _.find(category.fields, function hasKey(field) { return getFieldKey(field) === key; });
	});
	return found;
};

// Codebook label, otherwise the name sent by the server (dynamic econtract checkboxes)
$scope.getFieldLabel = function (field) {
	return CodebookGenerator.getNameById(CodebookGenerator.NAME_STATISTICS_FIELD, getFieldKey(field)) || field.readableName;
};

$scope.getReportFieldLabel = function (reportField) {
	var label = CodebookGenerator.getNameById(CodebookGenerator.NAME_STATISTICS_FIELD, reportField.name);
	var field = label ? undefined : findFieldByKey(reportField.name);
	return label || (field && field.readableName) || reportField.name;
};
```

  `getCategories` pozná len známe domény a pri inej volá `Alerts.error` (`:374-400`). Volá sa až v otvorenom dialógu so známou doménou. Ak by to robilo problém, `findFieldByKey` treba volať len pri `$scope.domain === Codebook.PLANNING_LIST_DOMAIN_AGREEMENT`.
- `addOrRemoveField` (`:357-364`): `field.identificator` → `getFieldKey(field)` (2×). Pre ostatné domény je to tá istá hodnota.
- Vetva `domain === 3` (`:470`): `_.find(category.fields, {'identificator': field.name})` → `_.find(category.fields, function hasKey(categoryField) { return getFieldKey(categoryField) === field.name; })`. Ostatné vetvy (`:425, 440, 455, 485-561`) sa **nemenia**.
- `editStatisticsList.html:198` → `{{getFieldLabel(field)}}`, `:225` → `{{getReportFieldLabel(reportField)}}`.
- **Verifikácia:** JSHint ≤ **13**. Ručne T1 a T3 (pridanie, odobratie, presun a znovuotvorenie uloženého reportu označí správne polia).

### F4 — Zobrazenie reportu (`controllers/statistics/showStatisticsList.js`)

- Mapa filtrov (za blok „agreement filters", `:110-112`): `filters[Constants.ECONTRACT_IDENTIFICATION_FIELD_ARCHIVING_DATETIME] = {filter: $filter(Constants.FILTER_NAME_OUR_DATE_FITLER)};`.
- Popisy dynamických stĺpcov: pri `$scope.domain === Codebook.PLANNING_LIST_DOMAIN_AGREEMENT` načítať `Statistics.loadAgreementFields` (`statistics.js:148-155`). Do `var fieldNamesByKey = {}` uložiť `key → readableName`.
- `getColumnName` (`:254-255`): `if(name) return name; return fieldNamesByKey[column] || column;`.
- **Verifikácia:** JSHint ≤ **16**. Ručne T1: hlavička zaškrtávacieho poľa = jeho názov, „Dátum archivácie" je dátum a viacriadkové bunky sú pod sebou.

### F5 — Lint a záverečná kontrola klienta

- `node node_modules/jshint/bin/jshint --config .jshintrc` na 4 JS súbory: počty nesmú stúpnuť nad **25 / 24 / 13 / 16** (`constants.js` / `codebookGenerator.js` / `editStatisticsList.js` / `showStatisticsList.js`, namerané 2026-11-16).
- Karma/Jasmine sa nepíše ani nespúšťa. Karma 0.12 na súčasnom Node nebeží (`docs/codebase/TESTING.md`, rovnako ako EP-13704).
- `git diff --stat` = presne 5 súborov zo sekcie 0.

---

## 5. Verifikácia

- **V1 Baseline (pred nasadením servera):** na aktuálnom WAR exportovať zo zoznamu eZmlúv 3 súbory a odložiť ich do scratch adresára, necommitujú sa:
  1. bez filtra;
  2. filter názov + stav;
  3. filter dodávateľ + trvanie od-do.
- **V2 Build a testy:** B9 (`mvn package`, `mvn test`), F5 (JSHint). Na nasadenom serveri overiť `GET webresources/sc/statistics/agreementFields` (prehliadač, Network): nové polia, `key`, kategória `econtractCheckboxes` s aktívnymi poľami. `GET …/internalRequestFields` má `key` = `identificator`.
- **V3 Ručný test:** zoznam nižšie. Pred testom vygenerovať checklist skillom `acceptance-test-checklist`.
- **V4 Review:** `code-reviewer-backend` a `code-reviewer-frontend`, oba len na čítanie. Review kontroluje hlavne Z2 (všetky miesta kľúča), Z13 (žiadny `createStatement` s hodnotou od používateľa) a to, že sa existujúce stĺpce exportu nezmenili.

### Testy (proporčne k zmene)

| Test | Čo overiť | Očakávanie |
|---|---|---|
| T1 | Štatistiky → Zmluvy: nový report so všetkými novými premennými a 2 zaškrtávacími poľami. Porovnať 2-3 zmluvy s detailom a so zoznamom eZmlúv: zmluvu v pripomienkovaní, zrušenú a odoslanú do CEZ. | Hodnoty sedia s detailom. „Stav" = text v zozname. Procesy sú pod sebou vo formáte `meno – stav – dátum`. Zaškrtávacie polia ukazujú Áno/Nie a hlavičku podľa názvu. „Zmluva pre VO" je vyplnená (oprava Z7). „Hodnota zmluvy s DPH" má nový popis. |
| T2 | Export tohto reportu do Excelu | Hlavičky = popisy vrátane názvov zaškrtávacích polí. Viacriadkové bunky sú zalomené. „Dátum archivácie" je dátum. |
| T3 | Existujúci report eZmlúv a jeden report inej domény (napr. Interné požiadavky): otvoriť, upraviť (pridať a odobrať premennú), exportovať | Funguje a vyzerá ako pred zmenou. Uložené premenné sú v dialógu označené. |
| T4 | Export zo zoznamu eZmlúv (V1, bez filtra) | 10 nových stĺpcov je na konci za zaškrtávacími poľami a sú vyplnené na všetkých riadkoch zmluvy. Prvých 22 stĺpcov a stĺpce zaškrtávacích polí sú rovnaké ako v baseline. |
| T5 | Export s filtrami z V1. Potom názov `O'Brien` a názov `' OR '1'='1`. | Rovnaký počet a rovnaké zmluvy ako v baseline. Apostrof nespôsobí chybu, pokus o injection nevráti nič navyše. |

## 6. Poradie krokov a paralelizmus

- **Backend a frontend môžu ísť paralelne.** Kontrakt je v sekcii 2. Frontend do nasadenia servera funguje, lebo `getFieldKey` padá späť na `identificator`.
- Server: B1 → B2 → B3 → B4 → B5 (`StatisticsService` a nové triedy). Vetva B6 → B7 → B8 (`EcontractService`, `Econtract`) môže ísť súbežne s B1-B5. B9 na konci.
- Klient: F1 → F2, potom F3 a F4 (rôzne súbory, súbežne), F5 na konci.
- Baseline V1 sa robí pred nasadením nového WAR.

## 7. Riziká

| # | Riziko | Zmiernenie |
|---|---|---|
| R1 | `Econtract.getStatus()` nad odľahčenými objektmi. `getLastStartedActivity` (`Econtract.java:813-840`) potrebuje `creationDatetime`/`deadlineDatetime` a pri chýbajúcom dátume spadne na NPE, rovnako ako dnes zoznam. | Čítať `getTimestamp`, plniť všetky polia, ktoré getter používa (B3d). Test B9. T1 porovná so zoznamom. |
| R2 | Prepnutie na kľúč v zdieľanom kóde (`StatisticsField`, `StatisticsFieldCategory`, `importDataToExcel`) zasiahne všetky domény | Predvolený kľúč = `identificator.name()` (Z2). T3 na inej doméne. |
| R3 | `PreparedStatement` sa môže správať inak pri hodnotách so spätnou lomkou (v literáli to bol escape znak, v parametri je to obyčajný znak) | Pri bežnom vstupe je výsledok rovnaký. T5 porovná s baseline. |
| R4 | Nové premenné pridajú 1 SQL dotaz na premennú (Stav 2) | Rovnaký vzor ako ostatné premenné, dotazy idú cez `IN (#)` nad tými istými ID |
| R5 | Popis zaškrtávacieho poľa na obrazovke pre **neaktívne** pole v starom reporte | Vyriešené v O4: neaktívne polia idú s `active = false` len na popis |
| R6 | Slovenské literály v klientskom codebooku `statisticsField` a v `readableName` servera | Existujúci vzor (sekcia 4, úvod). Reviewer to vezme ako zámer. |
| R7 | Statický `SimpleDateFormat` (`BaseService.java:55-56`) nie je thread-safe | Existujúci vzor v Štatistikách aj exporte, nemení sa |

## 8. Otvorené otázky

| # | Otázka | Stav / predvolené |
|---|---|---|
| O1 | Premenovanie „Zazmluvnená suma s DPH" → „Hodnota zmluvy s DPH" v klientskom codebooku platí pre jeden záznam, ktorý zdieľajú eZmluvy aj staré Zmluvy (Z6). Na inštancii s `NewAgreements = false` by sa premenovala aj premenná starých Zmlúv. | **Predvolené: premenovať záznam globálne.** TTSK má `NewAgreements = true`. Pri prenose na inú inštanciu treba skontrolovať jej nastavenie. |
| O2 | Má „Stav" obsahovať aj samostatné štítky zoznamu: kolo („2. kolo", `econtracts.js:562-575`) a aktuálneho pripomienkovateľa? | **Predvolené: nie**, len hlavný text `getStatusLabel`, vrátane počítadla a poslednej aktivity |
| O3 | Kroky v stave Čaká/Aktívny (0/1) a kroky SendToCez so `status = NULL` nemajú v detaile popis stavu | **Predvolené ako detail:** stav sa vynechá, vypíše sa „meno" alebo „meno – dátum". Ak treba „čaká"/„aktívny", stačí doplniť hodnoty v B2. |
| O4 | Admin pole **deaktivuje**: v ponuke premenných zmizne, ale uložený report ho stále načíta. Ak pole **zmaže**, stĺpec z reportu potichu zmizne. | **Rozhodnuté:** `agreementFields` pošle aj neaktívne polia s príznakom `active = false`. Klient ich **neponúka** vo Voľbe premenných (len aktívne), ale **používa na popis** hlavičky. Uložený report tak ukáže správny názov aj pre deaktivované pole. |
| O5 | „Hodnota zmluvy s DPH" v exporte pri NULL: existujúci stĺpec „Hodnota zmluvy" (`:3616`) zapisuje 0 | **Predvolené: prázdna bunka** (0 by klamala) |
| O6 | Existujúce chyby exportu zo Z14 (oba stavy aktívna/neaktívna, prázdne `IN ()`, orezaný čas kroku) | **Predvolené: neopravovať** (mimo rozsahu, AC 18 „rovnaký výsledok"). Ak treba, samostatný tiket. |
| O7 | Je tiket EP-13612 v Jira bez zmeny oproti návrhu? | Treba overiť (MCP v tejto relácii nebol dostupný) |
| O8 | Umiestnenie nových premenných do kategórií (tabuľka B4) | **Predvolené podľa B4.** Proces – … ide do „Ostatné", zaškrtávacie polia do novej kategórie „Zaškrtávacie polia". |

## 9. Odovzdanie a commity

1. Implementácia podľa krokov (backend `executor-backend`, frontend `executor-frontend`), potom verifikácia sekcie 5 a review `code-reviewer-backend` / `code-reviewer-frontend`.
2. Používateľovi predložiť výsledok `mvn test`, JSHint a checklist T1-T5. **Commit až po jeho potvrdení**, jeden na repozitár, rovnaká správa, bez miešania tiketov:
   - `publicERANET-server` (vetva `feat/EP-13744`): `feat(EP-13612, EP-13751): add econtract attributes to statistics and export`
   - `publicERANET-client` (vetva `feat/EP-13744`): `feat(EP-13612, EP-13751): add econtract attributes to statistics and export`
3. Baseline exporty (V1) ostávajú v scratch adresári. Nespúšťať `git add` na adresáre `publicERANET-*` z umbrella repozitára. Tento plán sa necommituje bez pokynu.
