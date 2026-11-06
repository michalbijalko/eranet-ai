# EP-13704 — Implementačný plán: Externé požiadavky – optimalizácia načítavania zoznamu

**Story:** [EP-13704](https://innovis.atlassian.net/browse/EP-13704) · **Dev:** EP-13706 (Test: EP-13707) · **Epic:** EP-13256
**Pár v `docs/TICKETS.md`:** riadok 31 (`EP-13704` → `EP-13706`) — už existuje, súbor sa nemení.
**Commit (jeden na repozitár, obe vetvy `trnavavuc_test`):** `feat(EP-13704, EP-13706): speed up loading of the external requests list`
**Záväzný vstup:** schválený návrh `docs/plans/EP-13704-externe-poziadavky-optimalizacia.md` (umbrella commit `89c13d3`). Rozhodnutia návrhu sa nemenia; zistenia z kódu sú v sekcii 1.
**Dátum plánu:** 2026-11-06 · **Stav repozitárov pri plánovaní:** server `ee633c7f5`, klient `1b7146a62`, oba čisté, vetva `trnavavuc_test`.

> **Pre agentov:** vykonávať podľa `superpowers:executing-plans` (backend `executor-backend`, frontend `executor-frontend`), pred tvrdením „hotovo" `superpowers:verification-before-completion`.
>
> **Cieľ:** zoznam externých požiadaviek (`POST webresources/sc/externalRequest/query`) sa načíta raz a pod 1 s na nezaťaženej DB pri nezmenenej viditeľnosti.
>
> **Architektúra:** v `ExternalRequestDao` sa menia len tvary SQL vetiev viditeľnosti (korelované `EXISTS` a JOIN na kroky → nekorelované `t0.<stĺpec> IN (SELECT …)`), servis prestane zapínať `DISTINCT`, Liquibase pridá 4 indexy. Klient prestane načítavať zoznam dvakrát, pošle `noFiles` a menu sa pýta s `limit: 1` cez vlastný callback.
>
> **Stack:** Java 8 / EclipseLink 2.7.3 Criteria API / MySQL 8; AngularJS 1.5 ES5. Nič nové sa nepridáva.

> **Stav vstupov.** Atlassian MCP nebol v tejto relácii dostupný (nástroje `getJiraIssue` sa nenačítali), tiket som znova nečítal. Plán stojí na schválenom návrhu, ktorý vznikol z tiketu. Pred implementáciou treba overiť, že sa tiket odvtedy nezmenil (O2).

---

## 0. Rozsah a čo sa NEMENÍ

- **Logika viditeľnosti sa nemení.** `ExternalRequestService.dispatchVisibilityUnion` (`:918-951`), `findAllInternal` (`:400-416`), kontroly rolí (`:868-1029`) a značky `FILTER_VISIBILITY_UNION_*` zostávajú bez zmeny. Mení sa len SQL, ktoré z nich DAO poskladá. Pravdivostná tabuľka scope sa nemení.
- Na serveri sa menia: `dao/ExternalRequestDao.java`, `service/ExternalRequestService.java` (1 riadok), nový `src/main/sql/2.4.0/db.changelog-EP13704.xml` a 1 riadok v `src/main/sql/db.changelog-master.xml`. Žiadny nový endpoint ani DTO, **žiadna zmena `ApplicationConfig.java`**, `persistence.xml` ani entít.
- Na klientovi sa menia: `directives/externalRequestsTable.js`, `service/resources/externalRequests.js`, `controllers/planningExternalMenu.js`. Žiadna šablóna, preklad, `index.html` ani `Gruntfile.js`.
- `ExternalRequestService.calculateTotalSum` (`:292`) si `setDistinct(TRUE)` **ponecháva** (návrh mení len `findAll`; zoznam externých požiadaviek ho nevolá).
- Načítanie všetkých org. zložiek po každom obnovení (`loadOrganizationDirectories`, `externalRequestsTable.js:551`) sa nemení (rozhodnutie návrhu, 48 ms).
- Mimo tiketu (rozhodnutia návrhu): SQL logovanie `eclipselink.logging.level.sql=FINE`, index na `file_description`.
- Overovací nástroj (sekcia 5.2), seed dáta a zmeny v lokálnej perf DB sa **necommitujú**.

## 1. Zistenia z kódu (doplnky k návrhu, nič z návrhu nevyvracajú)

| # | Zistenie | Dôsledok pre plán |
|---|---|---|
| Z1 | Overené odkazy: `ExternalRequestDao` `getWhere` `:65`, „Na schválenie" INNER JOIN `:101-111`, `buildVisibleForCurrentUserPredicate` `:167-229`, `buildVisibilityUnionPredicate` `:233-260`, autor `:271`, scope RP `:281-343`, pozorovateľ `:347-409`, zástupca `:413-489`, retencia `:492-506`, schvaľovateľ `:509-524`, OvZP `:528`, `buildUserBypassesScopeExistsPredicateForRoot` `:539-551`. Servis `findAll` `:149-162` (`setDistinct` na `:160`). `BaseDao.findItems` `:119-137`, `getTotalCount` `:139-151` (`countDistinct`). Klient: `reloadRequests` `:136`, `storeFilterAndDoReload` `:166`, `$on(PAGING_CHANGED)` `:506`, `reloadRequests(true)` `:594` (jediné volanie s `true`), `pagingTableFooter.js:112-120`. | — |
| Z2 | `external_request.creation_author_id` je `NOT NULL` s FK na `system_user` (`2.2.1/db.changelog-EP5258.xml:33-34, 62-63`), entita `@ManyToOne(optional = false)`. | Nahradenie INNER JOIN `creationAuthor` porovnaním `creationAuthorId` je **presne ekvivalentné** (JOIN dnes žiadny riadok nevyraďuje). V0 to overí SQL dotazom. |
| Z3 | **Obnova strany z WebStorage dnes v praxi nefunguje.** Pri každom otvorení zoznamu pätička (`pagingTableFooter.js:112-120`) prepíše veľkosť strany nastavením `Pagination`, nastaví stranu 1 a emitne `PAGING_CHANGED`. Druhé načítanie potom prepíše uložený filter stranou 1. | Keď sa (ako v návrhu, vzor `annualPlansTable.js:141`) nastaví `paginationLoaded`, po návrate z detailu sa **obnoví uložená strana aj veľkosť strany**, rovnako ako v ostatných tabuľkách (`internalRequestsTable.js:141`, `operatingRequestsTable.js:135`). Je to viditeľná zmena správania → **O1** (predvolené: obnovovať). |
| Z4 | Menu (`loadExternalRequestsInternalForWaiting` → `loadExternalRequestsByPostData`, `externalRequests.js:112-123, 180-184`) pri každom volaní vynuluje a prepíše zdieľaný `externalRequestsResult`. Okrem tabuľky ho číta aj detail (`editExternalRequestBase.js:477, 530, 624, 658, 1498` po `loadExternalRequestById`). | Presmerovanie výsledku menu do callbacku (návrh) odstráni aj možný súbeh s detailom. Pribudne test T09. |
| Z5 | `Utils.getPostDataForQuery` nastaví `limit` len pri `paging.count > 1` (`utils.js:153`). | `limit: 1` pre menu treba nastaviť priamo na `postData`, nie cez `paging`. |
| Z6 | `OpenTaskService` (`:166-194`) volá `findAllInternal` s `myWaitingForConfirmation` **bez** `DISTINCT`. Dnešný INNER JOIN mohol vrátiť tú istú požiadavku dvakrát, ak má používateľ na nej 2 aktívne kroky (osoba aj zástupca). `IN` duplicity nevytvára, `totalCount` (`countDistinct`) je rovnaký. | Vedľajší účinok (oprava) prepisu „Na schválenie" z návrhu. Overovací nástroj ho zmeria (pohľad P4) a výsledok sa zapíše. |
| Z7 | V kóde zatiaľ nikde nie je `path.in(subquery)` (DAO používajú len `EXISTS`). EclipseLink 2.7.3 ho podporuje (`ExpressionImpl.in(Expression<?>…)` so `Subquery`). | B1 je zároveň malý spike: prvá vetva sa hneď overí v SQL (B1, krok 4). Záložné riešenie je `criteriaBuilder.in(path).value(subquery)`. |
| Z8 | Pri zástupcovi s obchádzajúcou rolou musí vetva byť „vždy pravda". Správanie `criteriaBuilder.conjunction()` vnútri `or()` v EclipseLink 2.7.3 som neoveroval. | Použiť `criteriaBuilder.isNotNull(from.get(ExternalRequest_.id))` (PK nie je nikdy NULL) ako protiklad existujúceho „nemožného" sentinelu `equal(type, -1)` (`:254`). |
| Z9 | `POSITION` je v JPQL rezervované slovo. | Kontrolu roly delegujúcich písať cez Criteria API s rovnakými JOINmi ako dnešný `buildUserBypassesScopeExistsPredicateForRoot` (`userPositionList` → `position` → `userPositionRoles`, `roleName`). `SystemUser.containsPositionRole` (`SystemUser.java:586`) prechádza rovnakú cestu bez dátumovej platnosti, takže sa správanie zhoduje so servisom. |
| Z10 | **Načítanie delegujúcich v DAO a vrstvy.** Pravidlo CLAUDE.md „DAO nevolať priamo, použiť `BaseService`" sa týka volajúcich nad DAO (servis/endpoint). Tu DAO spúšťa vlastný malý dotaz cez vlastný `entityManager`. Je to dátová vrstva a v tom istom DAO už tak fungujú `hasAnyRetentionActivity` (`:701`) a `findChildrenByParentIds` (`:721`). Dnešná vetva zástupcu číta `system_user` a tabuľky pozícií už teraz, priamo v SQL tohto DAO. | Zvolené: súkromné metódy `findDelegatorIds` a `anyUserBypassesScope` v `ExternalRequestDao`. Zamietnuté: (a) servis predpočíta delegujúcich a pošle ich v značke, čo by zmenilo dispečer (návrh to zakazuje); (b) `@EJB SystemUserService` v DAO, teda cyklus servis → DAO → servis (precedens `CompanyDao:39` nechceme šíriť); (c) `@EJB SystemUserDao` (precedens `FileDao:28`): zbytočné EJB prepojenie a generický `findAll` s filtrami, ktorý tu netreba. |
| Z11 | `buildUserBypassesScopeExistsPredicateForRoot` používa len vetva zástupcu. | Po B4 sa metóda zmaže (mŕtvy kód). |
| Z12 | Indexy: `external_request.parent_id` nemá FK ani index (`2.4.0/db.changelog-EP7093.xml:5-7`). Tri tabuľky scope vznikli bez FK aj indexu (`2.4.0/db.changelog-EP12353.xml:149-186`). `…_observer_…_in_organization_directory` má FK (`2.4.0/db.changelog-EP7361.xml:13, 22`). Ani `system_user.delegate_for_external_request_responsible_id` nemá index (`EP12353.xml:188-195`). | Indexy presne podľa návrhu. Index na stĺpec delegáta sa nepridáva: `system_user` je malá tabuľka a index je mimo návrhu (O4). |
| Z13 | V perf DB môžu ostať ručne vytvorené indexy z merania v návrhu (§1 „Pôvodný + indexy"). | V0 skontroluje `SHOW INDEX`. Meranie „pred" musí bežať bez nich; odstránenie len so súhlasom používateľa. |
| Z14 | Liquibase sa spúšťa CLI cez `configS.bat` (`docs/codebase/STACK.md:171, 230`), nie Maven pluginom. WildFly datasource `PublicTrnavavucDS` ukazuje na `public_trnavavuc` (nie perf DB). | Pre perf DB najprv suchý beh `updateSQL` (V4). Heslo sa nikam nevypisuje ani nezapisuje. |

## 2. Kontrakt FE ↔ BE (`POST webresources/sc/externalRequest/query`)

- URL, DTO a tvar odpovede (`items`, `totalCount`) sa nemenia. Zmeny sú spätne kompatibilné.
- **Zoznam:** telo dostane `fields: ["noFiles"]`. Server potom preskočí `fillWithFilesCount` (`BaseService.java:664`) a `filesCount`/`filesCounts` v položkách zoznamu sú `null`. Sú to `@Transient` polia (`ExternalRequest.java:365-372`). V `planningExternal` kontroléroch, v `externalRequestsTable.js` ani v šablónach zoznamu sa nepoužívajú (overené grepom). Detail sa načítava cez `GET` (`loadExternalRequestById`) a nemení sa.
- **Menu:** telo `{ queryFilters: [{fieldName: "myWaitingForConfirmation", …}], fields: ["noFiles"], limit: 1 }`. Server vráti najviac 1 položku a správny `totalCount`. Menu používa len `items.length > 0`.
- Bez filtra `visibleForCurrentUser` (menu, karta „Na schválenie") servis nedispečuje viditeľnosť (`findAllInternal :404-416`). Tento tok sa nemení.

---

## 3. BACKEND (`publicERANET-server`, agent `executor-backend`)

B1–B5 upravujú jeden súbor (`ExternalRequestDao.java`), takže idú sekvenčne. B6 a B7 sú nezávislé. Komentáre v kóde sú anglické, jednoriadkové, len zámer. Signatúry builderov vetiev zostávajú, mení sa ich telo. Jedinú novú signatúru dostane `buildVisibleForCurrentUserPredicate` (+ `criteriaQuery`).

**Prehľad vetiev (pred → po):**

| Vetva | Dnes | Po zmene |
|---|---|---|
| „Viditeľné pre mňa" – krok | `LEFT JOIN confirmationSteps` + `DISTINCT` | `t0.id IN (SELECT external_request_id FROM external_request_confirmance_step WHERE confirmance_person_id = U OR delegated_confirmance_person_id = U)` |
| „Viditeľné pre mňa" – autor | `JOIN creationAuthor`, `system_user.id = U` | `t0.creation_author_id = U` |
| „Na schválenie" | `INNER JOIN confirmationSteps` | rovnaký `IN` + `status = Active` |
| Autor (únia) | `JOIN creationAuthor` | `t0.creation_author_id = U` |
| Scope RP / pozorovateľa | korelované `EXISTS … = t0.type` / `= t0.organization_directory_id` | `t0.type IN (SELECT external_request_type_cps_id … WHERE system_user_id = U)`, `t0.organization_directory_id IN (…)`; sentinely `[NOT] EXISTS … WHERE system_user_id = U` bez zmeny |
| Zástupca | vnorený korelovaný poddotaz cez `system_user` + pozície | DAO načíta delegujúcich; žiadny → vetva sa nepridá; niekto s rolou `responsibleExternalYearly` → vždy pravda; inak OR scope predikátov RP s ID delegujúceho |
| Retencia | korelované `EXISTS` nad aktivitami | `t0.id IN (SELECT external_request_id FROM external_request_activity WHERE creation_author_id = U AND type IN (101, 103, 104, 106))` |
| Schvaľovateľ | korelované `EXISTS` nad krokmi | rovnaký `IN` ako krok „Viditeľné pre mňa" |
| OvZP príjemca | stĺpce `t0` | bez zmeny |

**Prečo je to ekvivalentné (pre review):** (1) `DISTINCT` cez LEFT JOIN vráti požiadavku, ak aspoň jeden spojený riadok spĺňa celý WHERE. Na kroky sa viaže len `isForUser`, ostatné predikáty na JOINe nezávisia, takže výsledok je `(EXISTS krok AND A) OR B`. Bez krokov dá LEFT JOIN NULL a `isForUser` je nepravdivé, rovnako ako `IN` nad prázdnou množinou. (2) INNER JOIN „Na schválenie" s dvoma podmienkami na tom istom aliase znamená „existuje krok aktívny a zároveň pre U", čo je presne `IN` s oboma podmienkami. (3) `NULL` v `t0.type`/`t0.organization_directory_id` alebo v riadku scope dá v `IN` „neznáme" namiesto „nepravda". Nad vetvami nie je `NOT` (jediné `not` v `isPublished` obaľuje `status`), takže WHERE riadok vyradí v oboch prípadoch. (4) Z2: JOIN autora nič nevyraďuje.

### B1 — Spoločný poddotaz krokov; „Viditeľné pre mňa", „Na schválenie", schvaľovateľ

- **Edit:** `src/main/java/sk/innovis/eranetpublic/server/dao/ExternalRequestDao.java`.
- **Nová súkromná metóda** (umiestniť za `addIfNonNull`, `:263-267`):

```java
// Ids of requests where the user is named on a confirmance step (directly or as delegate); uncorrelated, evaluated once.
private Subquery<Integer> buildRequestIdsWithStepForUser(CriteriaBuilder criteriaBuilder, CriteriaQuery<?> criteriaQuery, Object userId, boolean onlyActiveSteps) {
	Subquery<Integer> stepSubquery = criteriaQuery.subquery(Integer.class);
	Root<ExternalRequestConfirmanceStep> stepRoot = stepSubquery.from(ExternalRequestConfirmanceStep.class);
	List<Predicate> where = new ArrayList<>();
	where.add(criteriaBuilder.or(
		criteriaBuilder.equal(stepRoot.get(ExternalRequestConfirmanceStep_.confirmancePersonId), userId),
		criteriaBuilder.equal(stepRoot.get(ExternalRequestConfirmanceStep_.delegatedConfirmancePersonId), userId)));
	if (onlyActiveSteps) {
		where.add(criteriaBuilder.equal(stepRoot.get(ExternalRequestConfirmanceStep_.status), ExternalRequestConfirmanceStep.ConfirmanceStepStatus.Active));
	}
	stepSubquery.select(stepRoot.get(ExternalRequestConfirmanceStep_.externalRequestId))
		.where(where.toArray(new Predicate[0]));
	return stepSubquery;
}
```

- **`getWhere` – „Na schválenie" (`:101-111`):** JOIN a dva predikáty nahradiť jedným (log riadok ponechať). `userId` = `onlyWaitingForConfirmation.getFilterValues().get(0)` (ten istý objekt ako dnes, reťazec):

```java
result.add(from.get(ExternalRequest_.id).in(buildRequestIdsWithStepForUser(criteriaBuilder, criteriaQuery, onlyWaitingForConfirmation.getFilterValues().get(0), true)));
```

- **`buildVisibleForCurrentUserPredicate` (`:167`):** pridať parameter `CriteriaQuery<?> criteriaQuery` (druhý, za `criteriaBuilder`) a upraviť volanie na `:98`. Riadky `:169-174` (dva JOINy a `isForUser`) nahradiť týmto:

```java
Object currentUserId = onlyVisibleForCurrentUser.getFilterValues().get(0);
Predicate currentUserIsAuthor = criteriaBuilder.equal(from.get(ExternalRequest_.creationAuthorId), currentUserId);
Predicate isForUser = from.get(ExternalRequest_.id).in(buildRequestIdsWithStepForUser(criteriaBuilder, criteriaQuery, currentUserId, false));
```

  Zvyšok metódy (`notPublishedStatuses`, `allForCPS`, OvZP, `waitingForFinalConfirmation`) sa **nemení**, ani poradie disjunkcií v `or(...)`. Hodnota používateľa ostáva tá, ktorú dostala doteraz (pri plnom prístupe hodnota od klienta, `findAllInternal` ju vtedy neprepisuje).
- **`buildApproverDisjunct` (`:509-524`):** telo za kontrolou `null` nahradiť riadkom `return from.get(ExternalRequest_.id).in(buildRequestIdsWithStepForUser(criteriaBuilder, criteriaQuery, currentUserId, false));` (`currentUserId` ostáva `Integer`, ako dnes).
- **Verifikácia (spike Z7):** (1) `mvn -q -DskipTests clean package` pod JDK 8 prejde. (2) V harness (5.2) alebo v `server.log` lokálneho WildFly zobraziť SQL pre bežného používateľa (pohľad „Všetky"). Očakávané `t0.ID IN (SELECT t1.external_request_id FROM external_request_confirmance_step t1 WHERE …)`, žiadny `LEFT OUTER JOIN external_request_confirmance_step`. Ak EclipseLink `in(subquery)` nevygeneruje správne, prepnúť na `criteriaBuilder.in(from.get(ExternalRequest_.id)).value(subquery)` a zapísať to do commitu ako odchýlku.

### B2 — Autor bez JOINu

- **`buildAuthorBypassDisjunct` (`:271-277`):** JOIN zmazať, vrátiť `criteriaBuilder.equal(from.get(ExternalRequest_.creationAuthorId), onlyVisibleForCurrentUser.getFilterValues().get(0))`.
- JOINy `creationAuthor` vo filtroch `creationAuthor` (`:82-89`) a `authorOrganizationDictionaryFilter` (`:91-95`) **ostávajú**. Sú to filtre, nie viditeľnosť, a sú N:1.
- **Verifikácia:** SQL bez `system_user` v hlavnom FROM, ak nie je zadaný filter autora (V3, filter F09 JOIN obsahuje).

### B3 — Scope zodpovednej osoby a pozorovateľa (spoločný helper)

- Konštanty a tri súkromné metódy (všetky štyri entity scope majú rovnaké mená atribútov: `PROPERTY_SYSTEM_USER_ID = "systemUserId"`, `externalRequestTypeCpsId`, resp. `organizationDirectoryId`):

```java
// Attribute names shared by the four external request scope tables (RP and observer, by request type and by organization directory).
private static final String SCOPE_USER_ID = "systemUserId";
private static final String SCOPE_REQUEST_TYPE_ID = "externalRequestTypeCpsId";
private static final String SCOPE_ORGANIZATION_DIRECTORY_ID = "organizationDirectoryId";

// Configured scope dimensions must match the request and at least one dimension must be configured; all subqueries are uncorrelated.
private Predicate buildScopeMatchPredicate(CriteriaBuilder criteriaBuilder, CriteriaQuery<?> criteriaQuery, From from, Integer scopeUserId,
		Class<?> requestTypeScope, Class<?> organizationDirectoryScope) {
	Predicate typeMatches = from.get(ExternalRequest_.type)
		.in(buildScopeValuesSubquery(criteriaBuilder, criteriaQuery, requestTypeScope, SCOPE_REQUEST_TYPE_ID, scopeUserId));
	Predicate organizationDirectoryMatches = from.get(ExternalRequest_.organizationDirectoryId)
		.in(buildScopeValuesSubquery(criteriaBuilder, criteriaQuery, organizationDirectoryScope, SCOPE_ORGANIZATION_DIRECTORY_ID, scopeUserId));

	Subquery<Integer> typeRows = buildScopeRowsSubquery(criteriaBuilder, criteriaQuery, requestTypeScope, scopeUserId);
	Subquery<Integer> organizationDirectoryRows = buildScopeRowsSubquery(criteriaBuilder, criteriaQuery, organizationDirectoryScope, scopeUserId);

	return criteriaBuilder.and(
		criteriaBuilder.or(typeMatches, criteriaBuilder.not(criteriaBuilder.exists(typeRows))),
		criteriaBuilder.or(organizationDirectoryMatches, criteriaBuilder.not(criteriaBuilder.exists(organizationDirectoryRows))),
		criteriaBuilder.or(criteriaBuilder.exists(typeRows), criteriaBuilder.exists(organizationDirectoryRows)));
}

// One scope column of the user, e.g. the request types the user is responsible for.
private Subquery<Integer> buildScopeValuesSubquery(CriteriaBuilder criteriaBuilder, CriteriaQuery<?> criteriaQuery, Class<?> scopeEntity, String valueAttribute, Integer scopeUserId) {
	Subquery<Integer> subquery = criteriaQuery.subquery(Integer.class);
	Root<?> scopeRoot = subquery.from(scopeEntity);
	subquery.select(scopeRoot.<Integer>get(valueAttribute))
		.where(criteriaBuilder.equal(scopeRoot.get(SCOPE_USER_ID), scopeUserId));
	return subquery;
}

// Any scope row of the user in the table ("dimension configured" sentinel).
private Subquery<Integer> buildScopeRowsSubquery(CriteriaBuilder criteriaBuilder, CriteriaQuery<?> criteriaQuery, Class<?> scopeEntity, Integer scopeUserId) {
	Subquery<Integer> subquery = criteriaQuery.subquery(Integer.class);
	Root<?> scopeRoot = subquery.from(scopeEntity);
	subquery.select(criteriaBuilder.literal(1))
		.where(criteriaBuilder.equal(scopeRoot.get(SCOPE_USER_ID), scopeUserId));
	return subquery;
}
```

  Sentinely zostávajú tak ako dnes: `SELECT 1 … WHERE system_user_id = U`, jeden objekt poddotazu pre `exists` aj `not(exists)` (`:315-336`). Pre `IN` sa vyberá surový `Integer` stĺpec bez `.as(Short.class)`. `IN` typy nevyžaduje a SQL tak nedostane `CAST`.
- **`buildResponsiblePersonScopeDisjunct` (`:281-343`):** za kontrolou `null` a parsovaním `currentUserId` len `return buildResponsiblePersonScopeMatch(criteriaBuilder, criteriaQuery, from, currentUserId);` a nová krátka metóda:

```java
private Predicate buildResponsiblePersonScopeMatch(CriteriaBuilder criteriaBuilder, CriteriaQuery<?> criteriaQuery, From from, Integer scopeUserId) {
	return buildScopeMatchPredicate(criteriaBuilder, criteriaQuery, from, scopeUserId,
		SystemUserAsResponsibleInExternalRequestByRequestType.class, SystemUserAsResponsibleInExternalRequestInOrganizationDirectory.class);
}
```

- **`buildObserverScopeDisjunct` (`:347-409`):** rovnako, s `SystemUserAsObserverInExternalRequestByRequestType.class` a `SystemUserAsObserverInExternalRequestInOrganizationDirectory.class`.
- **Verifikácia:** build; v SQL pre zodpovednú osobu so scope (V3, R04) je `t0.TYPE IN (SELECT t2.external_request_type_cps_id FROM system_user_as_responsible_in_er_by_request_type t2 WHERE (t2.system_user_id = …))` a v `EXPLAIN` žiadny `DEPENDENT SUBQUERY` (V4).

### B4 — Zástupca: delegujúci načítaní v DAO

- **`buildDelegateDisjunct` (`:413-489`)** – nové telo:

```java
if (onlyVisibleForCurrentUser == null || onlyVisibleForCurrentUser.getFilterValues().isEmpty()) {
	return null;
}
final Integer currentUserId = Integer.valueOf(onlyVisibleForCurrentUser.getFilterValues().get(0).toString());
List<Integer> delegatorIds = findDelegatorIds(currentUserId);
if (delegatorIds.isEmpty()) {
	return null;
}
if (anyUserBypassesScope(delegatorIds)) {
	// The delegator's full access passes to the delegate; primary key is never null, so this is always true.
	return criteriaBuilder.isNotNull(from.get(ExternalRequest_.id));
}
List<Predicate> delegatorScopes = new ArrayList<>();
for (Integer delegatorId : delegatorIds) {
	delegatorScopes.add(buildResponsiblePersonScopeMatch(criteriaBuilder, criteriaQuery, from, delegatorId));
}
return criteriaBuilder.or(delegatorScopes.toArray(new Predicate[0]));
```

  Každý delegujúci má vlastný scope predikát, takže sa typy jedného nemiešajú s org. zložkami druhého (návrh §5). Bez delegujúcich vráti `null`: dnešný `EXISTS` nad prázdnou množinou je nepravda a `addIfNonNull` vetvu vynechá. Autor a OvZP sú v únii vždy, takže sentinel `:251-255` sa neuplatní inak ako dnes.
- **Dve nové súkromné metódy** (Criteria API, kvôli Z9):

```java
// Users who named the given user as their external request delegate (usually none or a few).
private List<Integer> findDelegatorIds(Integer delegateUserId) {
	CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
	CriteriaQuery<Integer> query = criteriaBuilder.createQuery(Integer.class);
	Root<SystemUser> user = query.from(SystemUser.class);
	query.select(user.get(SystemUser_.id))
		.where(criteriaBuilder.equal(user.get(SystemUser_.delegateForExternalRequestResponsibleId), delegateUserId));
	return entityManager.createQuery(query).getResultList();
}

// True iff any of the users holds the position role that bypasses scope (same path as SystemUser.containsPositionRole).
private boolean anyUserBypassesScope(List<Integer> userIds) {
	CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
	CriteriaQuery<Integer> query = criteriaBuilder.createQuery(Integer.class);
	Root<SystemUser> user = query.from(SystemUser.class);
	Join<SystemUser, UserToUserPosition> userPosition = user.join("userPositionList", JoinType.INNER);
	Join<UserToUserPosition, ?> position = userPosition.join("position", JoinType.INNER);
	Join<?, UserPositionRole> role = position.join("userPositionRoles", JoinType.INNER);
	query.select(user.get(SystemUser_.id))
		.where(user.get(SystemUser_.id).in(userIds),
			criteriaBuilder.equal(role.get("roleName"), UserPositionRole.ROLE_RESPONSIBLE_EXTERNAL));
	return !entityManager.createQuery(query).setMaxResults(1).getResultList().isEmpty();
}
```

  `userIds` nie je nikdy prázdny (kontrola vyššie; EclipseLink 2.7.3 padá na `IN ()`, pozri komentár `:720`).
- **Zmazať** `buildUserBypassesScopeExistsPredicateForRoot` (`:538-551`, Z11).
- Poznámka: `getWhere` beží dvakrát (items aj count), takže pribudnú 4 malé dotazy na `system_user` na jedno načítanie zoznamu. Servis rovnaký zoznam načítava už dnes (`isCurrentUserActiveDelegate :955-970`). Riziko R3.
- **Verifikácia:** build; scenáre R10–R13 a R20 vo V3 (100 % zhoda) a SQL bez `system_user` v poddotazoch viditeľnosti.

### B5 — Retencia

- **`buildRetentionDisjunct` (`:492-506`):** `EXISTS` s koreláciou nahradiť:

```java
Subquery<Integer> activitySubquery = criteriaQuery.subquery(Integer.class);
Root<ExternalRequestActivity> actRoot = activitySubquery.from(ExternalRequestActivity.class);
activitySubquery.select(actRoot.get(ExternalRequestActivity_.externalRequest).get(ExternalRequest_.id))
	.where(criteriaBuilder.and(
		criteriaBuilder.equal(actRoot.get("creationAuthor").get("id"), currentUserId),
		actRoot.get("type").in((Object[]) RP_DECISION_ACTIVITY_TYPES)));
return from.get(ExternalRequest_.id).in(activitySubquery);
```

- **Verifikácia:** v SQL by mal poddotaz vybrať `t1.external_request_id` bez JOINu na `external_request`. Ak EclipseLink pridá JOIN `external_request` vnútri poddotazu, poddotaz je stále nekorelovaný. Akceptovať, ak `EXPLAIN` nemá `DEPENDENT SUBQUERY`. Entita `ExternalRequestActivity` sa kvôli tomu nemení (bez nového atribútu).

### B6 — Servis bez `DISTINCT`

- **Edit:** `service/ExternalRequestService.java` – zmazať riadok `:160` `parameters.setDistinct(Boolean.TRUE);` v `findAll`. `calculateTotalSum` (`:292`) ostáva.
- **Prečo je to bezpečné:** po B1–B5 sú v `getWhere` len N:1 JOINy (`creationAuthor` `:83, :93`, `organizationDirectory` `:115, :121, :573`). `BaseDao.getWhere` JOIN nepridá, lebo `getTableToMetadataMap` nie je prepísaný (`BaseDao.java:186-203`). Zoradenie je len `root.get(fieldName)` (`:164-178`).
- **Verifikácia:** V3 kontroluje, že nová množina ID nemá duplicity (`list.size() == set.size()`) pre každý scenár a filter.

### B7 — Liquibase indexy

- **Create:** `src/main/sql/2.4.0/db.changelog-EP13704.xml` (hlavička a XSD ako `2.4.0/db.changelog-EP13354.xml`, precondition ako `2.1.10/db.changelog-EP4760.xml:10-12`, `createIndex` ako `2.1.6/db.changelog-EP3691.xml`, názvy `idx_…`):

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.1.xsd">

    <changeSet id="create-index-responsible-in-er-by-request-type-user-type-EP-13704" author="m.bijalko">
        <preConditions onFail="MARK_RAN">
            <not><indexExists tableName="system_user_as_responsible_in_er_by_request_type" indexName="idx_su_resp_er_by_request_type_user_type"/></not>
        </preConditions>
        <createIndex tableName="system_user_as_responsible_in_er_by_request_type" indexName="idx_su_resp_er_by_request_type_user_type">
            <column name="system_user_id"/>
            <column name="external_request_type_cps_id"/>
        </createIndex>
        <rollback>
            <dropIndex tableName="system_user_as_responsible_in_er_by_request_type" indexName="idx_su_resp_er_by_request_type_user_type"/>
        </rollback>
    </changeSet>

    <!-- rovnako: -->
    <!-- create-index-responsible-in-er-in-organization-directory-user-org-EP-13704:
         system_user_as_responsible_in_er_in_organization_directory (system_user_id, organization_directory_id), idx_su_resp_er_in_org_dir_user_org_dir -->
    <!-- create-index-observer-in-er-by-request-type-user-type-EP-13704:
         system_user_as_observer_in_er_by_request_type (system_user_id, external_request_type_cps_id), idx_su_obs_er_by_request_type_user_type -->
    <!-- create-index-external-request-parent-id-EP-13704:
         external_request (parent_id), idx_external_request_parent_id -->

</databaseChangeLog>
```

  V súbore budú 4 plné `changeSet` bloky. Komentáre vyššie sú len skratka plánu, do súboru nepatria. Názvy indexov majú najviac 40 znakov (limit MySQL 64). `…_observer_…_in_organization_directory` sa nemení, index na `system_user_id` už má (FK, Z12).
- **Edit:** `src/main/sql/db.changelog-master.xml` – za posledný `include` (`EP13354`) pridať `    <include file=".\2.4.0\db.changelog-EP13704.xml" relativeToChangelogFile="true"/>`.
- **Verifikácia:** XML je platné (otvoriť v IDE / `xmllint --noout`); `updateSQL` na perf DB (V4) ukáže práve 4 `CREATE INDEX` z tohto súboru.

### B8 — Upratanie, build, unit testy

- Importy: `JoinType`, `UserToUserPosition`, `SystemUser`, `SystemUser_` ostávajú (B4 a filtre autora). Odstrániť len to, čo po zmene nič nepoužíva (kompilátor/IDE). Stringy `"delegateForExternalRequestResponsibleId"` po B4 v DAO nezostanú.
- Build: `JAVA_HOME="/c/Program Files/Java/jdk1.8.0_351" mvn -q -DskipTests clean package` v `publicERANET-server/` (pod JDK 21 padá statický weaver, `coding-conventions`).
- Testy: `JAVA_HOME=… mvn -q test` → všetky prejdú, hlavne `ExternalRequestServiceScopeTest`, `ExternalRequestRelatedEnrichmentTest` a `ExternalRequestNotificationScopeTest` (`src/test/java/sk/innovis/eranetpublic/server/service/`). Testy `getWhere` ani `DISTINCT` nekontrolujú (overené grepom), mali by prejsť bez úpravy. Ak niektorý padne, rozobrať ho `superpowers:systematic-debugging`, nie upravovať test naslepo.
- `git diff --stat`: `ExternalRequestDao.java`, `ExternalRequestService.java`, `db.changelog-master.xml`, nový `2.4.0/db.changelog-EP13704.xml`. Nič z `localperf/` (5.2).

---

## 4. FRONTEND (`publicERANET-client`, agent `executor-frontend`)

ES5, tabulátory, jednoduché úvodzovky, array DI, JSHint. Komentáre anglické, jednoriadkové. Zmeny v `ExternalRequestsTableController` platia pre CPS aj non-CPS tabuľku (zdieľaný kontrolér), čo je zámer.

### F1 — Zoznam sa načíta raz (`directives/externalRequestsTable.js`)

- **Problém:** `reloadRequests(true)` (`:594`) načíta zoznam. Pätička (`pagingTableFooter.js:112-120`), keď nevidí `paginationLoaded`, potom prepíše `count` a `page` a emitne `PAGING_CHANGED`, čo cez `:506` vyvolá `storeFilterAndDoReload` a druhé načítanie.
- **Prečo to funguje synchrónne:** pätička je v šablóne priamo pod `ng-controller` tabuľky (`externalRequestsTableCps.html:212`, `externalRequestsTable.html:182`, nie v `ng-if`). Jej kontrolér beží až po tele `ExternalRequestsTableController`, kde `reloadRequests(true)` nastaví príznak. Nastavenia sú vtedy už načítané, lebo tabuľka sa vykreslí až po `settingsSet` (`yearlyExternalRequestsCollecting.html:23, 37` a `yearlyExternalRequestsCollecting.js:36-39`). Watchery pätičky na `page`/`count` sa zaregistrujú až po úprave hodnôt, takže pri prvom behu nič neemitnú.
- **Zmena:** dve nové súkromné funkcie (za `afterLoadByFilterYear`, `:164`) a úprava začiatku `reloadRequests`:

```js
// Same page size the paging footer applies on its first start (setting Pagination, default 10)
var applyConfiguredPageSize = function () {
	var paginationSetting = ServerSettings.getSetting(ServerSettings.SETTING_PAGINATION);
	$scope.help.paging.count = (paginationSetting && paginationSetting.value || 10) * 1;
	$scope.help.paging.page = 1;
};

// First load: restore the stored filter or start with the configured page size, so the paging footer does not reload again
var restoreFilterOrApplyConfiguredPaging = function () {
	var serializedFilter = $scope.$parent.webStorageNameForFilter ? WebStorage.get($scope.$parent.webStorageNameForFilter) : undefined;
	if (serializedFilter !== undefined && serializedFilter !== null) {
		$scope.help = JSON.parse(serializedFilter);
	} else {
		applyConfiguredPageSize();
	}
	$scope.paginationLoaded = true;
};
```

  V `reloadRequests` nahradiť blok `:137-143` týmto:

```js
if (useWebStorageFilter) {
	restoreFilterOrApplyConfiguredPaging();
}
```

  Zvyšok `reloadRequests` (rok, invariant rozšíreného filtra z EP-13665, `filterOn`, `change_table_filters`, volanie servisu) sa nemení. `ServerSettings` je už vstreknutý (`:56, :76`).
- Správanie po zmene: prvá návšteva zoberie veľkosť strany z nastavenia a stranu 1, rovnako ako dnes po druhom načítaní. Pri návrate z uloženého filtra sa **obnoví uložená strana aj veľkosť** (Z3, O1). Zmenu strany, veľkosti a filtra (`pagingTableFooter.js:73-89`, `externalRequestsTable.js:226-233, 264-270`) obsluhujú existujúce watchery a handlery bez zmeny. Kontrolu „strana mimo rozsahu" (`pagingTableFooter.js:68-70`) pri obnovenej strane rieši pätička: zníži stranu a načíta raz.
- **Verifikácia:** JSHint počet súboru ≤ základ **36** (nameraný 2026-11-06); ručne T01–T05.

### F2 — `noFiles` v dotaze zoznamu (`service/resources/externalRequests.js`)

- V `loadExternalRequestsInternal` (`:133`) nahradiť `Utils.getPostDataForQuery(parameters, filters, sorting)` volaním `Utils.getNoFilesPostDataForQuery(parameters, filters, sorting)` (`utils.js:209-213`). Pomocná funkcia volá to isté a len doplní `fields: ['noFiles']`. Rozšírený filter, stavy, `visibleForCurrentUser` a `myWaitingForConfirmation` ostávajú.
- Volá to len tabuľka (`loadExternalRequestsByYear` z `externalRequestsTable.js:154`; `loadExternalRequests` nemá volajúcich).
- `calculateTotalSum` a `loadIEBySubstring` sa nemenia.

### F3 — Dotaz pre menu (`externalRequests.js` + `controllers/planningExternalMenu.js`)

- `loadExternalRequestsInternalForWaiting` (`:180-184`) – nové telo, už nevolá `loadExternalRequestsByPostData`:

```js
// The menu only needs to know whether anything waits for the user; the shared list result stays untouched
serviceResult.loadExternalRequestsInternalForWaiting = function (doneCallback) {
	var postData = Utils.getNoFilesPostDataForQuery();
	postData.limit = 1;
	postData.queryFilters.push(FilterHelper.getFilter(undefined, 'myWaitingForConfirmation'));
	ExternalRequestsResource.query({}, postData, function afterLoad(data) {
		if (doneCallback) {
			doneCallback(data);
		}
	});
};
```

  `limit` sa nastaví priamo (Z5).
- `planningExternalMenu.js:45-48` → `ExternalRequests.loadExternalRequestsInternalForWaiting(function afterLoad(data) { requestsForWaiting = data.items; });`. `shouldShowForConfirmance` (`:26-33`) a `views/planningExternalMenu.html:4` sa nemenia (počítadlo v menu nie je).
- `planningMenu.js` používa `InternalRequests`/`AnnualPlans`/`OperatingRequests`, nie `ExternalRequests` (overené). Nič iné `loadExternalRequestsInternalForWaiting` nevolá.
- **Verifikácia:** JSHint `externalRequests.js` ≤ **17**, `planningExternalMenu.js` ≤ **8**; ručne T06–T09.

### F4 — Lint a záverečná kontrola klienta

- `node node_modules/jshint/bin/jshint app/scripts/directives/externalRequestsTable.js app/scripts/service/resources/externalRequests.js app/scripts/controllers/planningExternalMenu.js`: počty nesmú stúpnuť nad 36 / 17 / 8.
- Karma/Jasmine sa nepíše ani nespúšťa (Karma 0.12 na súčasnom Node nebeží, `docs/codebase/TESTING.md`).
- `git diff --stat` = presne 3 súbory, žiadna šablóna.

---

## 5. Verifikácia (povinná, návrh §6)

### 5.0 Poradie

```
V0 kontroly perf DB (len čítanie) ─┐
B1–B8 (server)  ──────────────────┼─► V2 seed perf DB ─► V3a meranie „pred" (legacy, bez indexov)
F1–F4 (klient)  ──────┐           │                     ─► V4 indexy na perf DB
V1 harness (paralelne s B) ───────┘                     ─► V3b ekvivalencia (100 %) ─► V3c meranie „po" + EXPLAIN
                      └──────────────────────────────────► V5 mvn test ─► V6 lint ─► V7 ručný test ─► V8 review ─► commit
```

Zásahy do DB (V2 seed, V4 indexy, prípadné odstránenie ručných indexov zo Z13) idú len do **lokálnej** `public_trnavavuc_perf`, pre ručný test (V7) aj do lokálnej `public_trnavavuc` cez `configS.bat`. Pred každým zásahom treba súhlas používateľa (O3). Heslo z `configS.bat` sa nikam nezapisuje ani nevypisuje.

### 5.1 V0 — kontroly perf DB (len `SELECT`/`SHOW`)

```sql
-- Q0.1 Z2: očakávať NOT NULL + FK a 0 / 0
SHOW CREATE TABLE external_request;
SELECT COUNT(*) FROM external_request WHERE creation_author_id IS NULL;
SELECT COUNT(*) FROM external_request r LEFT JOIN system_user u ON u.id = r.creation_author_id WHERE u.id IS NULL;

-- Q0.2 Z13: pred meraním „pred" nesmú existovať ručné indexy na system_user_id / parent_id
SHOW INDEX FROM system_user_as_responsible_in_er_by_request_type;
SHOW INDEX FROM system_user_as_responsible_in_er_in_organization_directory;
SHOW INDEX FROM system_user_as_observer_in_er_by_request_type;
SHOW INDEX FROM system_user_as_observer_in_er_in_organization_directory;
SHOW INDEX FROM external_request;

-- Q0.3 Liquibase stav perf DB (existuje DATABASECHANGELOG? posledný changeset?)
SELECT COUNT(*), MAX(DATEEXECUTED) FROM DATABASECHANGELOG;

-- Q0.4 okrajové dáta pre NULL sémantiku IN
SELECT SUM(type IS NULL), SUM(organization_directory_id IS NULL), SUM(soft_deleted = 1) FROM external_request;
SELECT COUNT(*) FROM external_request r WHERE NOT EXISTS (SELECT 1 FROM external_request_confirmance_step s WHERE s.external_request_id = r.id);
SELECT COUNT(*) FROM external_request_confirmance_step WHERE external_request_id IS NULL;
SELECT SUM(external_request_type_cps_id IS NULL) FROM system_user_as_responsible_in_er_by_request_type;
SELECT SUM(organization_directory_id IS NULL) FROM system_user_as_responsible_in_er_in_organization_directory;

-- Q0.5 voľný rozsah ID pre seed (návrh: ≥ 990000) a existencia falošných používateľov 1000–1299
SELECT MAX(id) FROM system_user;  -- rovnako external_request, external_request_activity, external_request_confirmance_step, user_position
SELECT COUNT(*) FROM system_user WHERE id BETWEEN 1000 AND 1299;

-- Q0.6 pozícia s rolou plného prístupu, hodnoty skupín
SELECT p.id, p.name FROM user_position p JOIN user_position_role r ON r.user_position_id = p.id WHERE r.role_name = 'responsibleExternalYearly';
SELECT DISTINCT group_id FROM system_user_group;
```

Ak Q0.1 nevráti 0 / 0, zastaviť a hlásiť: B2 by nebol ekvivalentný. Riešením by bol `isNotNull(creationAuthorId)` navyše, a to je rozhodnutie pre používateľa.

### 5.2 V1 — lokálny overovací nástroj (harness), **necommituje sa**

**Realizovateľnosť: áno, odhad 0,5–1 deň.** Dôvody:
- `eclipselink 2.7.3` je compile závislosť, takže je na test classpath. Je to tá istá verzia ako vo WAR; WildFly modul `org/eclipse/persistence` obsahuje len `jipijapa`.
- `persistence.xml` (PU `PublicTestPU`, `transaction-type="JTA"`, `jta-data-source PublicTrnavavucDS`, `eclipselink.weaving=static`, `target-server=JBoss`, `exclude-unlisted-classes=false`) je v `target/classes/META-INF`. Statický weaving beží vo fáze `process-classes`, teda pred testami.
- Vlastnosti sa dajú prepísať mapou v `Persistence.createEntityManagerFactory("PublicTestPU", props)`.
- MySQL driver je lokálne v `C:\WildFly\26.1.3\modules\system\layers\base\com\mysql\driver\main\mysql-connector-java-8.0.22.jar`.
- Inštancovanie `ExternalRequestService`/`ExternalRequestDao` mimo kontajnera s injekciou cez reflexiu už existuje (`ExternalRequestServiceScopeTest:69-160`). Hák `doBaseFindAll` (`ExternalRequestService:390`) slúži práve na zachytenie `FindParameters`.

**Riziká nástroja:** trieda entity, ktorá pri načítaní potrebuje kontajner; lazy-loading skupín a pozícií mimo transakcie (EM ostane otvorený); dlhý štart PU (≈ 290 entít). **Časový limit:** ak nástroj nebeží do ~2 h práce, prejsť na zálohu 5.2.4.

#### 5.2.1 Súbory (všetko lokálne, vylúčené z gitu)

- Do `publicERANET-server/.git/info/exclude` (nie do `.gitignore`) pridať:
  ```
  src/test/java/sk/innovis/eranetpublic/server/localperf/
  src/test/resources/localperf/
  ```
- `src/test/java/sk/innovis/eranetpublic/server/localperf/`:
  - `LegacyExternalRequestDao.java` vznikne cez `git show ee633c7f5:src/main/java/sk/innovis/eranetpublic/server/dao/ExternalRequestDao.java`. Zmeniť balík na `…localperf`, triedu a konštruktor na `LegacyExternalRequestDao` a doplniť `import sk.innovis.eranetpublic.server.dao.BaseDao;`. Inak sa súbor nemení.
  - `VisibilityQueries.java`: rozhranie `int count(FindParameters)`, `List<Integer> pageIds(FindParameters)` (`findItems` s limitom → ID) a `List<Integer> allIds(FindParameters)`. `allIds` je Criteria `select(root.get(ExternalRequest_.id))` s `getWhere(p, cb, root, cq)` a `distinct` podľa `p.getDistinct()`, bez limitu, aby sa nenačítavali celé entity (plný prístup má ~123 tis. riadkov).
  - `LegacyQueries extends LegacyExternalRequestDao implements VisibilityQueries` a `CurrentQueries extends ExternalRequestDao implements VisibilityQueries`. Chránené `getWhere`/`findItems`/`getTotalCount` sú v podtriede dostupné.
  - `PerfDb.java`: vytvorí EMF s prepísanými vlastnosťami (konštanty `PersistenceUnitProperties`):
    `TRANSACTION_TYPE=RESOURCE_LOCAL`, `JTA_DATASOURCE=""`, `NON_JTA_DATASOURCE=""`, `TARGET_SERVER=None`, `JDBC_DRIVER=com.mysql.cj.jdbc.Driver`, `JDBC_URL=$PERF_DB_URL` (napr. `jdbc:mysql://localhost:3306/public_trnavavuc_perf?serverTimezone=CET` ako WildFly DS), `JDBC_USER=$PERF_DB_USER`, `JDBC_PASSWORD=$PERF_DB_PASSWORD`, `LOGGING_LEVEL=WARNING`. V režime `sql` navyše `eclipselink.logging.level.sql=FINE` a `JDBC_BIND_PARAMETERS=false` (literály v SQL pre `EXPLAIN`). Do `BaseDao.entityManager` a `BaseDao.logger` vloží EM a `LoggerFactory.getLogger(…)` reflexiou.
  - `ParametersFactory.java`: **zachytí reálne `FindParameters` zo servisu** podľa vzoru `ExternalRequestServiceScopeTest`. Podtrieda `ExternalRequestService` prepíše `getCurrentUser()` (vráti `em.find(SystemUser.class, userId)`) a `doBaseFindAll(p)` (uloží `p`, vráti `FindResult.getEmpty()`). Reflexiou vloží: `BaseService.logger`, `BaseService.dao` a `externalRequestDao` (`CurrentQueries` s EM, kvôli `hasAnyRetentionActivity`), ďalej `systemUserService` (fake: `findAllInternal` vráti JPQL `SELECT u FROM SystemUser u WHERE u.delegateForExternalRequestResponsibleId = :id` s hodnotou z filtra), `systemUserAsResponsibleInExternalRequestInOrganizationDirectoryService` a `…ByRequestTypeService` (fake: JPQL podľa `systemUserId`) a `settingService` (fake: `isCPS = "false"`, aby sa preskočilo obohatenie). Pohľady „Všetky", „Na schválenie" a menu volajú REST `svc.findAll(p)`, čo pridá `allForCPS` ako v produkcii. Otvorené úlohy volajú `svc.findAllInternal(p)` ako `OpenTaskService`.
    *Povolená záloha, ak sa servis nedá zostaviť:* poskladať značky ručne presne podľa `findAll :149-161`, `findAllInternal :400-416` a `dispatchVisibilityUnion :918-951`, s faktami používateľa načítanými SQL. Musí to byť zapísané v reporte.
  - `ExternalRequestVisibilityEquivalenceCheck.java`: JUnit 4. `Assume.assumeNotNull(System.getenv("PERF_DB_URL"))`. Meno nekončí na `Test`, takže ho bežné `mvn test` nespustí. Prejde maticu z 5.3 a výsledok zapíše do `target/localperf/equivalence-report.txt` a `perf-report.txt` (`target/` je ignorovaný).
- `src/test/resources/localperf/filters/*.json` obsahuje telá requestov. Zachytiť ich z Network tabu bežiacej aplikácie (`POST externalRequest/query`, pravý klik → Copy request payload) pre každý filter F01–F17 z 5.3. Nástroj pred každým behom nahradí hodnotu `visibleForCurrentUser` ID scenárového používateľa.

#### 5.2.2 Pravidlá behu

- **Čerstvé `FindParameters` pre každé volanie.** `tryGetFilterByNameAndMarkAsNotEntityFilter` filtre mení a kopírovací konštruktor `FindParameters(FindParameters)` je plytký (`FindParameters.java:37-48`). Fixture sa preto pred každým volaním deserializuje znova (Jackson `ObjectMapper`, rovnako ako RESTEasy) a znova prejde servisom.
- **`DISTINCT` podľa verzie:** pre `LegacyQueries` nastaviť `setDistinct(TRUE)`, ako to robil starý `findAll`. Pre `CurrentQueries` ponechať to, čo vráti nový servis (`null`). Pohľad P4 (otvorené úlohy) beží bez `DISTINCT` v oboch verziách.
- Strany: `limit 20`, offset `0`, `20` a `floor((total-1)/20)*20`.
- Zoradenie: predvolené `id desc` (`externalRequestsTable.js:92`), potom `id asc` a jeden neunikátny stĺpec (`status asc`). Pri neunikátnom zoradení sa porovná postupnosť hodnôt kľúča na strane a celá množina ID, nie presné poradie ID (poradie zhodných hodnôt je nedeterministické v oboch verziách).

#### 5.2.3 Spustenie (Git Bash)

```bash
cd /c/Innovis/trnavavuc/publicERANET-server
export JAVA_HOME="/c/Program Files/Java/jdk1.8.0_351"
# PERF_DB_URL, PERF_DB_USER, PERF_DB_PASSWORD si nastaví používateľ sám v termináli (hodnoty z configS.bat) – nikdy do súboru
mvn -q test -Dtest=ExternalRequestVisibilityEquivalenceCheck \
  -Dmaven.test.additionalClasspath="C:/WildFly/26.1.3/modules/system/layers/base/com/mysql/driver/main/mysql-connector-java-8.0.22.jar" \
  -Dlocalperf.mode=equivalence          # alebo perf | sql
```

Surefire 3.2.5 spustí triedu cez `-Dtest` aj mimo predvolených vzorov mien. `maven.test.additionalClasspath` je user property parametra `additionalClasspathElements`.

#### 5.2.4 Záloha (ak harness nepôjde)

1. Lokálny WildFly s pôvodným WAR (`ee633c7f5`), DS `public_trnavavuc`. V UI nastaviť lokálnym používateľom roly a scope (RP scope, pozorovateľ, zástupca, schvaľovateľ). Otvoriť zoznam s filtrami F00, F01, F05, F09, F11, F14 a z `server.log` skopírovať `SELECT COUNT(DISTINCT…)` a dotaz položiek (EclipseLink ich loguje s parametrami, `persistence.xml:300-303`).
2. To isté s novým WAR.
3. V SQL nahradiť ID používateľov (a v novej verzii aj ID delegujúcich, ktoré DAO vloží) ID scenárov z perf DB. Spustiť na `public_trnavavuc_perf` a porovnať `COUNT` aj množiny ID v oboch smeroch: `SELECT id FROM (<old>) a EXCEPT SELECT id FROM (<new>) b` (MySQL 8.1 podporuje `EXCEPT`).
4. Pokrytie najmenej rolí R01, R04, R08, R13, R18 a R20. Výsledok zapísať a uviesť, že ide o zálohu s menším pokrytím.

### 5.3 V2 + V3 — seed rolí a matica scenárov

**V2 seed** (len lokálna perf DB, len `INSERT` / `INSERT … SELECT`, ID ≥ 990000 podľa Q0.5, skript mimo repozitárov v scratch adresári):
- Používatelia: `INSERT INTO system_user (…) SELECT … FROM system_user WHERE id = 228` so zmeneným `id`, `login` a e-mailom (zoznam stĺpcov z `information_schema.columns`). Delegujúcim sa `delegate_for_external_request_responsible_id` nastaví už v `INSERT`, takže netreba `UPDATE`.
- Skupiny cez `system_user_group (login, group_id, …)` s hodnotami z Q0.6 (`externalRequestResponsiblePerson`, `externalRequestObserver`).
- Plný prístup cez `user_to_user_position` na pozíciu s rolou `responsibleExternalYearly`. Ak taká pozícia nie je (Q0.6), vložiť `user_position` + `user_position_role`.
- Scope do 4 tabuliek scope. Retencia cez `external_request_activity` typov 101/103/104/106. Kroky cez `external_request_confirmance_step` (status: 0 Waiting, **1 Active**, 2 Confirmed, …, `ExternalRequestConfirmanceStep.java:50-63`). OvZP a koncepty cez `INSERT … SELECT` kópie existujúcich požiadaviek so zmeneným `ovzp_recipient_person_id` / `creation_author_id` / `status`.
- Okrajové dáta (ak Q0.4 ukáže 0): požiadavka s `type = NULL`, s `organization_directory_id = NULL`, bez krokov, soft-deleted v scope; riadok scope s NULL hodnotou.
- Ak by niečo nešlo bez `UPDATE`, vypísať to používateľovi a čakať na súhlas.

**Roly (R):**

| Kód | Používateľ | Nastavenie |
|---|---|---|
| R01 | U_FULL | pozícia s rolou `responsibleExternalYearly` (plný prístup), bez skupín |
| R02 | U_RP_TYPE | skupina RP, scope len typ (2 typy) |
| R03 | U_RP_ORG | skupina RP, scope len org. zložka (2) |
| R04 | U_RP_BOTH | skupina RP, typ 5 + org 10 (ako 228, ale bez ďalších väzieb) |
| R05 | U_RP_NONE | skupina RP, žiadny riadok scope |
| R06–R09 | U_OBS_TYPE / _ORG / _BOTH / _NONE | skupina pozorovateľ, rovnaké varianty (observer tabuľky sú dnes prázdne) |
| R10 | U_DEL_SCOPE | delegát pre D1 (D1: RP typ + org) |
| R11 | U_DEL_BYPASS | delegát pre D2 (D2: rola `responsibleExternalYearly`) → vidí všetko |
| R12 | U_DEL_NOSCOPE | delegát pre D3 (D3 bez scope) → nie je aktívny delegát, bežná cesta |
| R13 | U_DEL_MIXED | delegát pre D4 (len typ A) **a** D5 (len org B) → nesmie vidieť „typ A v org B" mimo ich scope |
| R14 | U_RETENTION | aktivity 101/103/104/106 na požiadavkách mimo iných vetiev |
| R15 | U_APPROVER | `confirmance_person_id` (aktívne aj neaktívne kroky), bez rolí |
| R16 | U_APPROVER_DELEG | `delegated_confirmance_person_id`; jedna požiadavka s 2 aktívnymi krokmi pre neho (osoba aj zástupca, Z6) |
| R17 | U_OVZP | `ovzp_recipient_person_id` na požiadavkách v stavoch 100/200 (nesmú byť viditeľné) aj iných |
| R18 | U_AUTHOR | autor vrátane konceptov 0 / 100 / 200 a jednej soft-deleted |
| R19 | U_NOBODY | žiadna väzba (očakávať 0) |
| R20 | 228 + doplnky | RP typ 5 + org 10, pozorovateľ (iný typ), delegát D1, retencia, schvaľovateľ, OvZP, autor |

**Pohľady (P):** P1 „Všetky" (`visibleForCurrentUser`). P2 „Na schválenie" (`status IN [SEND_FOR_CONFIRMATION_BEFORE_ACCEPTED, …_AFTER_ACCEPTED, ZFK_IN_PROGRESS]` + `myWaitingForConfirmation`, `yearlyExternalRequestsCollecting.js:23-27`; klient vtedy `visibleForCurrentUser` neposiela, `externalRequests.js:140-152`). P3 menu (stará verzia bez limitu, nová `limit 1` + `noFiles`). P4 otvorené úlohy (`status IN` + `myWaitingForConfirmation` cez `findAllInternal`, bez `DISTINCT`).

**Filtre (F, na P1):** F00 bez filtra · F01 stav (jeden) · F02 zlúčený CPS stav (Vybavená = 103 + 203) · F03 druh (`type`) · F04 ZFK „Nie" (`basicFinancialControl ["false"]`) · F05 kód (`uniqCode`, like) · F06 popis (`description`) · F07 IČO (`organizationDirectoryIco`) · F08 názov org. (`organizationDirectoryName`) · F09 autor (`creationAuthor`, start-with → JOIN) · F10 dátum požiadavky (`requestDate`, between) · F11 lehota spracovania (`processingDeadlineAndActionRequired`: len od / len do / od–do) · F12 rozšírený – texty (kód, IČO, názov, číslo dokladu, popis) · F13 rozšírený – príjmy `0–X` a výdavky · F14 rozšírený – 4 typy dátumu, každý zvlášť · F15 kombinácia (stav + druh + dátum + autor) · F16 fulltext (`_searchText` → `searchString`) · F17 zoradenie `id asc` a `status asc`.

**Matica:** všetky R × P1/F00, všetky R × P2, P3 a P4, a R01, R04, R13, R18, R20 × F01–F17.

**Kritériá úspechu (100 %, inak zastaviť a hlásiť):**
- P1/P2: rovnaký `totalCount`; rovnaké ID na strane 1, 2 a poslednej (pri F17/status podľa 5.2.2); rovnaká celá množina ID; nová množina bez duplicít.
- P3: rovnaký `totalCount`; `old.items.isEmpty() == new.items.isEmpty()`; nová položka je medzi starými.
- P4: rovnaká množina ID, nový zoznam bez duplicít. Počet duplicít starej verzie zapísať do reportu (Z6, očakávané pri R16).
- R19 = 0 riadkov v oboch verziách. R11 = rovnaký počet ako R01 v P1/F00 (plný prístup cez delegujúceho).

### 5.4 V3a / V4 / V3c — výkon pred a po, `EXPLAIN`

- **V3a pred** (legacy kód, perf DB **bez** indexov, nezaťažená): `-Dlocalperf.mode=perf`. Pre R01, R04, R08, R13, R18, R19 a R20 zmerať čas `getTotalCount` a strany 1 (20 riadkov): 1 zahrievací beh, potom medián z 3. Pre R04 očakávať rádovo 29 s ako v návrhu.
- **V4 indexy na perf DB:** najprv `updateSQL` (Liquibase CLI ako v `configS.bat`, s `--url` na `public_trnavavuc_perf`). Pri behu nevypisovať príkaz s heslom do logu ani do chatu. Výstup musí obsahovať len 4 `CREATE INDEX` z `db.changelog-EP13704.xml`. Ak sú čakajúce aj iné changesety (perf DB bez histórie, Q0.3), aplikovať **len** súbor `2.4.0/db.changelog-EP13704.xml`; preconditions ho neskôr pri master behu označia `MARK_RAN`. Potom `SHOW INDEX` (Q0.2) ukáže 4 nové indexy.
- **V3b ekvivalencia:** celá matica 5.3 (`-Dlocalperf.mode=equivalence`).
- **V3c po** (nový kód + indexy): rovnaké merania ako V3a. **Cieľ: count aj strana 1 < 1 s** pre každú rolu.
- **`EXPLAIN`** (`-Dlocalperf.mode=sql` vypíše SQL s literálmi): pre R04, R13 a R20 count aj dotaz položiek a pre R01 count. V MySQL klientovi `EXPLAIN <sql>` a voliteľne `EXPLAIN ANALYZE`. Požiadavky:
  - v stĺpci `select_type` žiadny `DEPENDENT SUBQUERY` (očakávané `SUBQUERY` / materializácia `<subqueryN>`);
  - v hlavnom dotaze žiadny `external_request_confirmance_step` cez LEFT JOIN;
  - dotaz položiek bez `DISTINCT`;
  - nekontrolovať cez `@u` premenné (návrh §5).
- Výsledok zapísať do tabuľky (rola · count pred · count po · strana pred · strana po · `EXPLAIN` OK) do správy pre používateľa. Do repozitára sa nezapisuje.

### 5.5 V5 — unit testy servera

`JAVA_HOME=… mvn -q test` → zelené. Harness sa pri bežnom behu nespustí (meno + `Assume`).

### 5.6 V6 — statické kontroly

- Server: build B8; `git status --porcelain` neukazuje nič z `localperf/`.
- Klient: JSHint podľa F4; `git diff --stat` = 3 súbory.

### 5.7 V7 — ručný test v aplikácii

Pred testom vygenerovať checklist skillom `acceptance-test-checklist` z tejto tabuľky. Prostredie: WildFly s novým WAR, `configS.bat` s novým changesetom na `public_trnavavuc`, klient `grunt serve`. Počas testu otvorená konzola prehliadača a Network tab.

| Test | Čo overiť | Očakávanie |
|---|---|---|
| T01 | Prvá návšteva zoznamu (CPS, „Všetky"), v DevTools zmazaný WebStorage kľúč `yearlyExternalRequestsCollecting` | Z tabuľky presne **1** `POST externalRequest/query`, payload s `visibleForCurrentUser`, `fields: ["noFiles"]` a `limit` = nastavenie Pagination. Pätička ukazuje rovnakú veľkosť strany. Z menu samostatný `POST` s `myWaitingForConfirmation` a `limit: 1`. |
| T02 | Strana 3, veľkosť 20 → detail → späť (tlačidlo aj po uložení) | Obnovená strana 3 a veľkosť 20 (O1), 1 načítanie, filtre zachované |
| T03 | Zmena strany a veľkosti strany | Na každú zmenu 1 načítanie; zmena veľkosti vráti stranu 1 |
| T04 | Zmena stĺpcového filtra na strane 2 | Návrat na stranu 1, správny výsledok; počet `query` zapísať a porovnať s dneškom (nesmie stúpnuť) |
| T05 | Rozšírený filter (EP-13665): „Použiť", „×", „Súvisiaca požiadavka" | Funguje ako doteraz, zoznam sa načíta raz |
| T06 | Karta „Na schválenie" | Zoznam a počet zodpovedajú SQL/harness (P2) |
| T07 | Položka menu „Na schválenie" | Zobrazí sa používateľovi s aktívnym krokom (aj ako zástupca v kroku), skryje sa bez neho; vetvy `findDelegateUserMatch` a `isConfirmancePerson` sa nezmenili |
| T08 | Hromadné akcie (non-CPS tabuľka: zmazanie / zmena stavu; CPS podľa dostupnosti) hneď po otvorení modulu | ID v payload hromadnej akcie = označené riadky zoznamu, nie riadky z menu |
| T09 | Detail otvorený priamo z menu modulu (`editExternalRequest`) | Zobrazí správnu požiadavku (Z4); prílohy v detaile sú (počty príloh v detaile `noFiles` neovplyvňuje) |
| T10 | Stĺpec súvisiacich požiadaviek (CPS) | Zobrazuje sa, klik filtruje |
| T11 | Roly (CPS RP plný prístup, RP so scope, pozorovateľ, zástupca, bežný autor) | `totalCount` v pätičke = harness/SQL pre danú rolu |
| T12 | Non-CPS tabuľka (inštancia `isCPS=false`, ak je k dispozícii) | 1 načítanie, stránkovanie funguje |
| T13 | `server.log` pri otvorení zoznamu | Count bez `LEFT OUTER JOIN external_request_confirmance_step` a bez korelovaných `EXISTS`; položky bez `DISTINCT`; po zozname žiadne `file_description` dotazy pre riadky |
| T14 | Otvorené úlohy na dashboarde (`OpenTaskService`) | Externé požiadavky čakajúce na schválenie sa zobrazujú, bez duplicít |
| T15 | Úprava a uloženie požiadavky schvaľovateľom (kontrola viditeľnosti `ExternalRequestService:224-226`) | Uloženie prejde ako doteraz |

### 5.8 V8 — code review

`code-reviewer-backend` (diff servera vrátane Liquibase) a `code-reviewer-frontend` (diff klienta), oba len na čítanie. Review kontroluje aj argumentáciu ekvivalencie (sekcia 3), Z10 (vrstvy) a to, že `localperf/` nie je v diffe.

---

## 6. Poradie krokov a paralelizmus

- **Backend a frontend idú paralelne.** Kontrakt sa nemení, len pribudne `noFiles` / `limit`.
- Server: B1 (spike Z7) → B2 → B3 → B4 → B5 sekvenčne v jednom súbore. B6 a B7 kedykoľvek. B8 na konci.
- Harness (V1) sa dá pripravovať paralelne s B1. `LegacyExternalRequestDao` sa berie z `ee633c7f5`, takže nezáleží na tom, kedy sa DAO upraví.
- Klient: F1, F2 a F3 sú v rôznych miestach (F2 a F3 v tom istom súbore, preto sekvenčne). F4 na konci.
- Integrácia: V3a pred V4 (meranie „pred" bez indexov), potom V3b, V3c, V5–V8.

## 7. Riziká

| # | Riziko | Zmiernenie |
|---|---|---|
| R1 | EclipseLink 2.7.3 a `path.in(subquery)` (v kóde bez precedensu, Z7) | Spike v B1, záložné `criteriaBuilder.in(path).value(subquery)` |
| R2 | MySQL zvolí pre niektorú vetvu prepis `IN` → `EXISTS` (`DEPENDENT SUBQUERY`), napr. kvôli `SMALLINT` vs `INT` pri `type` | `EXPLAIN` vo V4. Indexy z B7 aj tak zrýchlia závislý variant (návrh: 29 s → 1,7 s). Ak sa to stane, hlásiť pred ďalšou úpravou. |
| R3 | 2 malé dotazy na `system_user` pri každom `getWhere` vo vetve zástupcu (4 na jedno načítanie); stĺpec delegáta bez indexu | `system_user` je malá; servis robí ten istý dotaz už dnes; index mimo návrhu (O4) |
| R4 | Viditeľná zmena: návrat z detailu obnoví stranu a veľkosť strany (Z3) | O1; zhodné s ostatnými tabuľkami; T02 |
| R5 | Harness nepôjde mimo WildFly | Časový limit ~2 h, záloha 5.2.4 |
| R6 | Ručné indexy v perf DB skreslia meranie „pred" (Z13) | Q0.2; odstrániť len so súhlasom |
| R7 | Otvorené úlohy prestanú vracať duplicitné riadky (Z6) | Je to oprava; P4 v harness to zdokumentuje |
| R8 | Niečo v zozname potrebuje `filesCount` | Overené grepom (nepoužíva sa); T09 (detail), T10 |
| R9 | Liquibase na perf DB bez histórie by spustil celý master | `updateSQL` najprv; inak len súbor EP13704 (preconditions `MARK_RAN`) |
| R10 | Nedeterministické poradie pri neunikátnom zoradení zmätie porovnanie | Pravidlo 5.2.2 |
| R11 | Seed a indexy menia lokálnu DB | Len perf DB a lokálna dev DB, len so súhlasom (O3), seed len `INSERT`, ID ≥ 990000 |

## 8. Otvorené otázky

| # | Otázka | Stav / predvolené |
|---|---|---|
| O1 | Po návrate z detailu obnoviť uloženú stranu a veľkosť strany (vzor ostatných tabuliek), alebo ako dnes vždy začať na strane 1 s veľkosťou z nastavenia? | **Rozhodnuté (6. 11. 2026): obnovovať** (vzor `annualPlansTable.js:141`). |
| O2 | Je tiket EP-13704 v Jira bez zmeny oproti návrhu? | **Overené (6. 11. 2026):** bez zmeny (posledná úprava 09:51, rovnaký popis). |
| O3 | Súhlas so zásahmi do lokálnych DB: seed perf DB (V2), indexy na perf DB (V4), prípadné odstránenie ručných indexov (Z13), `configS.bat` na `public_trnavavuc` pre V7 | **Súhlas daný (6. 11. 2026).** Z13: v perf DB žiadne ručné indexy nie sú (overené `information_schema.statistics`). |
| O4 | Index na `system_user.delegate_for_external_request_responsible_id` | **Predvolené: nepridávať** (mimo návrhu, malá tabuľka) |
| O5 | Karty „Všetky" a „Na schválenie" zdieľajú kľúč WebStorage `yearlyExternalRequestsCollecting`; po O1 by sa uložená strana preniesla aj na druhú kartu a pri menšom počte strán by tabuľka ostala prázdna (pätička ide späť len o 1 stranu). | **Rozhodnuté (6. 11. 2026):** stranu obnoviť len pri návrate na tú istú kartu. `storeFilterAndDoReload` uloží `help.storedRouteFilter = $routeParams.filter`, `restoreFilterOrApplyConfiguredPaging` pri inej karte nastaví stranu 1. Filtre sa medzi kartami prenášajú ďalej ako doteraz (rozdelenie kľúčov by zmenilo aj správanie filtrov). Ručný test T02b. Po review klienta pribudla kontrola rozsahu: ak uložená strana leží mimo uloženého `totalCount`, zoznam začne na strane 1 (inak by na prvom otvorení ostala prázdna tabuľka, pätička stranu potichu zníži bez načítania). |

## 9. Odovzdanie a commity

1. Implementácia podľa krokov (backend `executor-backend`, frontend `executor-frontend`), potom verifikácia sekcie 5 a review `code-reviewer-backend` / `code-reviewer-frontend`.
2. Používateľovi predložiť výsledok V3b (100 % zhoda), tabuľku výkonu V3c s `EXPLAIN`, výsledok `mvn test` a checklist V7. **Commit až po jeho potvrdení**, jeden na repozitár, rovnaká správa, bez miešania tiketov:
   - `publicERANET-server` (vetva `trnavavuc_test`): `feat(EP-13704, EP-13706): speed up loading of the external requests list`
   - `publicERANET-client` (vetva `trnavavuc_test`): `feat(EP-13704, EP-13706): speed up loading of the external requests list`
3. Pred commitom servera skontrolovať `git status`: `localperf/` nesmie byť v indexe (je v `.git/info/exclude`). Seed skript ostáva v scratch adresári.
4. Nespúšťať `git add` na adresáre `publicERANET-*` z umbrella repozitára. Tento plán sa necommituje bez pokynu.
