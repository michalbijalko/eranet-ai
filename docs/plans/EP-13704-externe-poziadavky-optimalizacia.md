# EP-13704 — Externé požiadavky: optimalizácia načítavania zoznamu

**Story:** [EP-13704](https://innovis.atlassian.net/browse/EP-13704) · **Dev:** EP-13706 (Test: EP-13707) · **Epic:** EP-13256
**Repozitáre / vetvy:** `publicERANET-server` a `publicERANET-client`, obe `trnavavuc_test`. Commit `feat(EP-13704, EP-13706): …` v každom repozitári zvlášť.
**Stav:** návrh schválený v brainstormingu. Čaká na plán a implementáciu.

## 1. Problém a meranie

Tiket: zoznam externých požiadaviek sa načítava veľmi dlho (cca 40 s). Na cpstt (130 958 požiadaviek, 193 834 schvaľovacích krokov, MySQL 8.0.46, buffer pool 256 MB) trval `POST externalRequest/query` (20 riadkov, `id desc`, `visibleForCurrentUser`) **1,8 min**. Rozpad podľa `server.log` (EclipseLink loguje každý SQL s časom), request 6. 11. 2026 10:25:07, používateľ ID 4:

| Krok | Čas |
|---|---|
| `SELECT COUNT(DISTINCT(t0.id))` — celkový počet pre stránkovanie | **85,9 s** |
| 20× `SELECT` + 20× `COUNT` nad `file_description` (počty príloh pre každý riadok) | 21,4 s |
| 20 riadkov zoznamu (`SELECT DISTINCT … LIMIT 20`) | 0,17 s |
| súvisiace požiadavky, N+1 pri serializácii (používatelia, kroky, aktivity) | < 1 s |

Celý log (33 min): 380 count dotazov ≥ 1 s, spolu ~2,2 h DB času, max 123 s. DB je zahltená a spomaľujú sa aj inak rýchle dotazy (`system_user_auth_history`, `external_request_confirmance` majú index).

**Príčiny:**

1. **Count viditeľnosti** (`ExternalRequestDao.getWhere`): full scan `external_request` s LEFT JOIN na `external_request_confirmance_step` (riadky sa znásobia, preto `DISTINCT`) a pre každý spojený riadok korelované `EXISTS` nad tabuľkami scope zodpovednej osoby (`…_by_request_type` ~617 riadkov, `…_in_organization_directory` ~757 riadkov) **bez indexu na `system_user_id`**. Produkčný `EXPLAIN`: `DEPENDENT SUBQUERY … type ALL`. Teda ~194k × (617 + 757) ≈ 270 mil. prečítaných riadkov na jeden count. Pozor: `information_schema.tables.table_rows` ukazoval pre tieto tabuľky 0 (zastaraná štatistika), skutočný stav ukázal až `EXPLAIN`.
2. **Dvojité načítanie z klienta:** `ExternalRequestsTableController` nenastavuje `paginationLoaded`, pätička stránkovania pri inicializácii emitne `PAGING_CHANGED` a zoznam (aj count) sa načíta druhýkrát. V logu sú páry count dotazov toho istého používateľa 8–14 ms od seba.
3. **Počty príloh:** `BaseService.findAllInternal` volá pre každú entitu `HasFiles` `fillWithFilesCount` (1 `SELECT` + 1 `COUNT` nad `file_description` na riadok), ak request nemá v `fields` `noFiles`. Klient `filesCount`/`filesCounts` pri externých požiadavkách nepoužíva. Samo osebe lacné (5–15 ms, tabuľka má 15k riadkov), pomalé len pri zahltenej DB.

**Reprodukcia** na lokálnej `public_trnavavuc_perf` (MySQL 8.1, produkčné objemy, syntetické dáta, používateľ so scope zodpovednej osoby, nezaťažená DB):

| Variant | Count |
|---|---|
| Pôvodný SQL z logu | **29,0 s** |
| Pôvodný + indexy na tabuľky scope | 1,7–1,9 s |
| Prepis (bez JOIN/`DISTINCT`, všetky poddotazy nekorelované) | **0,27 s** |
| Prepis + indexy | 0,27 s |

Všetky varianty vrátili rovnaký výsledok (289). Plný prístup zodpovednej osoby: 1,2 s → 0,14–0,17 s (123 103). Súvisiace požiadavky bez indexu na `parent_id`: ~0,16 s na načítanie.

## 2. Rozhodnutia

| Téma | Rozhodnutie |
|---|---|
| Prístup na serveri | Prepis predikátov viditeľnosti v DAO **a** indexy (variant C). Prepis robí hlavný efekt, indexy sú lacná poistka pre ostatné čítania tabuliek scope. |
| Logika viditeľnosti | Nemení sa. Servis (`dispatchVisibilityUnion`, rozhodovanie podľa rolí a značiek) ostáva bez zmeny, mení sa len tvar SQL v DAO. |
| Klient | Jedno načítanie zoznamu, `noFiles` v dotaze zoznamu, dotaz v menu s limitom 1. Načítanie všetkých org. zložiek po každom obnovení sa nemení (48 ms). |
| Menu „Na schválenie" | Počítadlo v menu nie je (`shouldShowForConfirmance` používa len `length > 0`), limit 1 je bezpečný. Výsledok ide cez callback, nie cez zdieľaný `externalRequestsResult` (dnes ho menu prepisuje a hromadné akcie môžu dostať riadky z menu). |
| SQL logovanie (`eclipselink.logging.level.sql=FINE` s parametrami) | Mimo tohto tiketu (globálne nastavenie). Navrhnúť tímu zvlášť: 547 MB logu za 33 min, v logu sú aj e-maily používateľov. |
| Index na `file_description (referenced_id, referenced_type)` | Mimo tiketu. Po `noFiles` ho zoznam nepotrebuje, tabuľka je malá. |

## 3. Server (`publicERANET-server`)

**Princíp:** žiadna vetva viditeľnosti sa neviaže na riadok požiadavky cez korelovaný poddotaz ani cez JOIN na kolekciu. Každá vetva má tvar `t0.<stĺpec> IN (SELECT … WHERE <podmienka len na používateľa>)`, ktorý MySQL vyhodnotí raz pre celý dotaz. Criteria API: `from.get(…).in(subquery)`, natívne SQL netreba.

- **„Viditeľné pre mňa"** (`buildVisibleForCurrentUserPredicate`): LEFT JOIN `confirmationSteps` → `t0.id IN (SELECT external_request_id FROM kroky WHERE confirmance_person_id = U OR delegated_confirmance_person_id = U)`. JOIN `creationAuthor` → priame porovnanie `creationAuthorId`. Ekvivalencia: pôvodný `DISTINCT` cez LEFT JOIN vráti požiadavku, ak aspoň jeden spojený riadok spĺňa podmienku; časti bez krokov na JOINe nezávisia, teda `(EXISTS krok AND A) OR B`. Požiadavka bez krokov: LEFT JOIN dá NULL, podmienka je nepravdivá, rovnako ako `IN`.
- **Schvaľovateľ** (`buildApproverDisjunct`): rovnaký `IN` ako vyššie.
- **Autor** (`buildAuthorBypassDisjunct`): `creationAuthorId = U` bez JOINu.
- **Scope zodpovednej osoby a pozorovateľa** (`buildResponsiblePersonScopeDisjunct`, `buildObserverScopeDisjunct`): `t0.type IN (SELECT external_request_type_cps_id … WHERE system_user_id = U)`, `t0.organization_directory_id IN (SELECT organization_directory_id … WHERE system_user_id = U)`. Kontroly „dimenzia nie je nastavená" (`NOT EXISTS … WHERE system_user_id = U`) sú už nekorelované a ostávajú. Pravdivostná tabuľka bez zmeny. NULL v `type` / `organization_directory_id` dá v `IN` „neznáme" namiesto „nepravda"; nad týmito vetvami nie je `NOT`, takže výsledok je rovnaký.
- **Zástupca** (`buildDelegateDisjunct`): dnes vnorený korelovaný poddotaz cez `system_user`. DAO si najprv načíta delegujúcich používateľov (`delegate_for_external_request_responsible_id = U`, zvyčajne 0–2) a pre každého poskladá rovnaký scope predikát ako pre zodpovednú osobu (s ID delegujúceho). Delegujúci s rolou `ROLE_RESPONSIBLE_EXTERNAL` scope obchádza → vetva je pravda. Žiadny delegujúci → vetva sa nepridá (dnes `EXISTS` nad prázdnou množinou = nepravda).
- **Retencia** (`buildRetentionDisjunct`): `t0.id IN (SELECT external_request_id FROM external_request_activity WHERE creation_author_id = U AND type IN (101, 103, 104, 106))`.
- **OvZP príjemca:** bez zmeny (stĺpce `t0`).
- **„Na schválenie"** (`onlyWaitingForConfirmation`): INNER JOIN → `t0.id IN (SELECT … kroky WHERE status = Active AND (osoba = U OR zástupca = U))`.
- **`DISTINCT`:** `ExternalRequestService.findAll` ho prestane zapínať. Po prepise ostanú v `getWhere` len JOINy N:1 (`creationAuthor`, `organizationDirectory`), ktoré riadky neznásobujú. `BaseDao` pre `ExternalRequest` žiadne JOINy nepridáva (`getTableToMetadataMap` nie je prepísaný). `getTotalCount` v `BaseDao` ostáva (`countDistinct`, bez JOINu lacné).
- **Liquibase** `src/main/sql/2.4.0/db.changelog-EP13704.xml` (zaradiť do `db.changelog-master.xml`), autor `m.bijalko`, každý index s `preConditions onFail="MARK_RAN"` + `not indexExists`:
  - `system_user_as_responsible_in_er_by_request_type (system_user_id, external_request_type_cps_id)`
  - `system_user_as_responsible_in_er_in_organization_directory (system_user_id, organization_directory_id)`
  - `system_user_as_observer_in_er_by_request_type (system_user_id, external_request_type_cps_id)`
  - `external_request (parent_id)`
  - `…_observer_…_in_organization_directory` index na `system_user_id` už má (FK).
  - MySQL 8 vytvára indexy online, tabuľky sú malé.

## 4. Klient (`publicERANET-client`)

1. **Jedno načítanie:** `ExternalRequestsTableController` (`directives/externalRequestsTable.js`) nastaví `paginationLoaded` ako ostatné tabuľky (vzor `annualPlansTable.js:141`), aby `pagingTableFooter.js:112` pri inicializácii neemitol `PAGING_CHANGED`. Vzor nastavuje príznak len pri obnovení filtra z WebStorage; doplniť aj prvú návštevu tak, aby sa veľkosť strany z `SETTING_PAGINATION` použila už pri prvom načítaní a zoznam sa načítal vždy len raz.
2. **`noFiles`:** `ExternalRequests.loadExternalRequestsInternal` (`service/resources/externalRequests.js`) pridá `noFiles` do `postData.fields` (ako `Utils.getNoFilesPostDataForQuery`).
3. **Menu:** `loadExternalRequestsInternalForWaiting` pošle `limit: 1` a `noFiles` a výsledok odovzdá callbacku. `planningExternalMenu.js` si ho uloží lokálne; zdieľaný `externalRequestsResult` sa nemení.

## 5. Okrajové prípady a pasce

- **Premenné v SQL:** pri ručnom meraní nepoužívať `@u` — MySQL poddotazy s používateľskou premennou nekešuje a vyhodnotí ich pre každý riadok (meranie vyjde zavádzajúco). Aplikácia posiela literály/parametre.
- **Zastarané štatistiky:** `information_schema.tables.table_rows` môže ukazovať 0; skutočné počty overiť `SELECT COUNT(*)` alebo `EXPLAIN`.
- **Scope bez riadkov:** ak používateľ nemá v scope žiadny riadok, MySQL vetvu vyhodnotí ako konštantu (lacné) — pomalé je to len pre používateľov so scope. Testovať oba prípady.
- **Zástupca so scope v jednej dimenzii:** pravdivostná tabuľka (nastavená dimenzia musí sedieť, aspoň jedna musí byť nastavená) platí pre každého delegujúceho zvlášť; nemiešať typy jedného s org. zložkami druhého.
- **Stránkovanie po zmene:** zrušenie dvojitého načítania nesmie rozbiť obnovu strany z WebStorage ani reset na stranu 1 pri zmene filtra.

## 6. Testovanie

1. **Automatické porovnanie (DAO, perf DB):** lokálny nástroj (necommituje sa — potrebuje lokálnu DB). EclipseLink v Java SE nad `public_trnavavuc_perf`, pôvodné predikáty skopírované ako `LegacyExternalRequestDao`, nové v `ExternalRequestDao`. Pre každý scenár porovnať `totalCount`, poradie ID na strane 1, 2 a poslednej a celú množinu ID bez limitu. **Kritérium: 100 % zhoda.**
   - **Roly** (doplniť do perf DB): CPS zodpovedná osoba s plným prístupom; zodpovedná osoba so scope len typ / len org. zložka / oboje / bez scope; pozorovateľ s rovnakými variantmi; zástupca (delegujúci so scope / s rolou obchádzajúcou scope / bez scope); retencia; schvaľovateľ a zástupca v kroku; príjemca OvZP; bežný autor vrátane konceptov; používateľ bez väzby; kombinácie (napr. zodpovedná osoba + pozorovateľ + zástupca).
   - **Filtre:** bez filtra; stav (aj zlúčené CPS stavy); druh; ZFK; kód a popis (LIKE); IČO a názov organizácie; autor (meno, JOIN); dátum požiadavky; lehota spracovania; rozšírený filter (texty, príjmy/výdavky, 4 typy dátumu); kombinácie; fulltext.
   - **Pohľady:** „Všetky" (`visibleForCurrentUser`), „Na schválenie" (stavy + `myWaitingForConfirmation`), dotaz z menu (limit 1).
   - Záloha, ak EclipseLink mimo WildFly nepôjde: SQL starej a novej verzie z logu lokálneho WildFly a porovnanie výsledkov priamo na perf DB.
2. **Výkon (perf DB):** count a 20 riadkov pre každú rolu pred/po; cieľ < 1 s na nezaťaženej DB. V `EXPLAIN` žiadny `DEPENDENT SUBQUERY` ani LEFT JOIN s `DISTINCT`.
3. **Unit testy:** `mvn test` — hlavne `ExternalRequestServiceScopeTest`, `ExternalRequestRelatedEnrichmentTest`, `ExternalRequestNotificationScopeTest`.
4. **Ručný test v aplikácii** (checklist zo skillu `acceptance-test-checklist`): v Network jeden `externalRequest/query` pri otvorení zoznamu a `noFiles` v payloade; položka „Na schválenie" v menu sa zobrazí/skryje správne; stránkovanie a zmena veľkosti strany; filtre a rozšírený filter; návrat z detailu; stĺpec súvisiacich požiadaviek; hromadné akcie pracujú s riadkami zoznamu; niekoľko rolí.
5. **Code review:** `code-reviewer-backend` a `code-reviewer-frontend` pred commitom.
