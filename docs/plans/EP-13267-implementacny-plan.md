# EP-13267 — Implementačný plán: eDokumenty – osoba zodpovedná za správu (správca) s pravidlami

**Story:** [EP-13267](https://innovis.atlassian.net/browse/EP-13267) · **Dev:** EP-13276 · **Epik:** EP-13744 (3. v poradí, po EP-13269 a EP-13612, pred EP-13747)
**Pár v `docs/TICKETS.md`:** riadok 35 (`EP-13267` → `EP-13276`). Riadok je už commitnutý, súbor sa nemení.
**Commit (jeden na repozitár, obe vetvy `feat/EP-13744`):** `feat(EP-13267, EP-13276): add edocument manager with rules`
**Záväzný vstup:** schválený návrh `docs/plans/EP-13267-edokumenty-spravca-pravidla.md`. Rozhodnutia návrhu sa nemenia:
- pravidlo = zoznamy, v rámci pravidla (zložka AND druh), medzi pravidlami zjednotenie;
- prázdne pravidlo nesprístupní nič;
- checkbox = globálny správca, má prednosť pred pravidlami;
- v rozsahu má správca plné práva, chybné kontroly `getContractManager()` sa opravia;
- globálne nastavenia mení len globálny správca;
- variant B: vlastné tabuľky a kód pre eDokumenty, nič sa nezdieľa s eZmluvami;
- server vynúti rozsah v zozname, akciách, detaile aj exporte;
- UI je kópia „Správa zodpovedných osôb" z Externých požiadaviek.

**Dátum plánu:** 2026-11-17 · **Stav repozitárov pri plánovaní:** server `8b361fbd8`, klient `9b19fc2ae`, oba čisté, vetva `feat/EP-13744`.

> **Pre agentov:** vykonávať podľa `superpowers:executing-plans` (backend `executor-backend`, frontend `executor-frontend`). Pred tvrdením „hotovo" použiť `superpowers:verification-before-completion`.
>
> **Cieľ:** (A) Administrátor v Nastavenia → eDokumenty → Právomoci priradí používateľovi rolu správcu s 0..n pravidlami (zložky × druhy objektu). (B) Server rozšíri viditeľnosť a práva tohto používateľa na dokumenty v rozsahu a vynúti ich v zozname, detaile, všetkých akciách nad dokumentom a v exporte. (C) Klient sa pri právach ku konkrétnemu dokumentu riadi príznakom `edocument.currentUserIsManager` zo servera.
>
> **Architektúra:**
> - Agregát `EdocumentManager` → `EdocumentManagerRule` → (`…OrganizationDirectory`, `…Type`) cez kaskádu `@OneToMany` + `@PrivateOwned`, rovnako ako `Edocument` a jeho väzby. Je to jedna REST služba `sc/edocumentManager` (CRUD, len administrátor).
> - Vyhodnotenie rozsahu je na jednom mieste, v `EdocumentRoleService`. Zoznam a export ho dostanú ako nový neentitný filter `managerScope`, ktorý `EdocumentDao.getWhere` pridá cez OR k existujúcej viditeľnosti používateľa.
> - Detail = výber zo zoznamu pre jedno ID, ako v EP-13269.
>
> **Stack:** Java 8 / Java EE 7 / EclipseLink Criteria API / RESTEasy / Liquibase; AngularJS 1.5 ES5 + `ui-select`. Nič nové sa nepridáva.

> **Stav vstupov.** Atlassian MCP v tejto relácii nebol dostupný (`getJiraIssue` sa nenačítal). Tiket so 17 AC som preto nečítal. Plán stojí na schválenom návrhu. Pred implementáciou treba overiť, že sa tiket nezmenil a že znenie AC 3, AC 14 a AC 17 sedí s textami v F7 (**O1**).

Cesty na serveri sú relatívne k `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/`, na klientovi k `publicERANET-client/app/`.

---

## 0. Rozsah a čo sa NEMENÍ

- **eZmluvy sa nemenia** (EP-13747 riešenie neskôr skopíruje). Nič sa nepridáva do `Econtract*`.
- **Checkbox `SystemUser.edocumentManager`** zostáva. Ďalej ho používa:
  - export používateľov `SystemUserService.java:934`;
  - zachovanie hodnoty pri uložení `SystemUserService.java:1367`;
  - klient `main.js:107` (`$rootScope.isEdocumentManager()`).

  Odstránenie checkboxu rieši EP-13748.
- **Bez zmeny ostávajú:**
  - súborové endpointy `getFile`, `loadFileDescriptions`, `loadVersions`, `getVersionFile` (známa medzera z návrhu);
  - `copy` (`EdocumentService.java:1350-1355`), v UI je skrytý (`edocumentsTable.html:325`, `ng-hide='true'`);
  - `findAllEndingInRangeForUser` (`:2851-2881`), ktorý nemá volajúceho, `CalendarEventService:132` volá verziu pre eZmluvy;
  - mŕtvy `isContractManager()` v `planning/editNotificationsEdocument.html`;
  - `findAllArchive` (`:717-733`), ktorý skladá nové objekty bez príznaku.
- **Migrácia dát sa nerobí.** Existujúci používatelia so zaškrtnutým checkboxom ostávajú globálnymi správcami.
- **Na serveri pribudne:**
  - Liquibase `2.4.0/db.changelog-EP13267.xml`;
  - 4 entity, 1 DAO, 1 REST služba;
  - registrácia v `persistence.xml` a `ApplicationConfig.java`;
  - 1 test.
- **Na serveri sa mení:** `EdocumentRoleService`, `EdocumentDao`, `EdocumentService`, `EdocumentActivityService`, `EdocumentCommentService`, `EdocumentCommentingSettingsService`, `EdocumentApprovalSettingsService`, `EdocumentTemplateService` a `dto/Edocument.java` (konštanty a prechodné pole).
- **Na klientovi pribudne:**
  - resource `service/resources/edocumentManagers.js`;
  - dialóg `controllers/edocuments/edocumentManagerDialog.js` a `views/edocuments/edocumentManagerDialog.html`.
- **Na klientovi sa mení:**
  - `index.html`;
  - `views/edocuments/edocumentSettings.html` a `controllers/edocuments/edocumentSettings.js`;
  - `controllers/edocuments/editEdocument.js` a `controllers/edocuments/editEdocumentRedirectController.js`;
  - `views/edocuments/addActivityToEdocument.html`;
  - `directives/edocumentsTable.js` a `views/directives/edocumentsTable.html`;
  - `scripts.no.min/langs/sk.js` a `en.js`.

  `Gruntfile.js` sa nemení. Skripty sa zbierajú z `index.html` (vzor `responsiblePersonDialog.js`, `index.html:359`).

## 1. Zistenia z kódu (doplnky k návrhu, nič z návrhu nevyvracajú)

| # | Zistenie | Dôsledok pre plán |
|---|---|---|
| Z1 | **Všetky použitia `getEdocumentManager()` na serveri:** `EdocumentService.findAllInternal:739-740` (ruší filter), `moveCommenting:517`, `moveApproval:564`, `cancelActivity:611`, `checkIfEditAvailable:1517` (volá ho `addDocumentToNode:1534`, ktorý používa upload, `useTemplate` aj WOPI), `deleteFile:1785, :1789` (`!currentUser.getEdocumentManager()` hodí NPE pri `null`), `exportToExcel:2781`, `findAllEndingInRangeForUser:2854` (bez volajúceho); `EdocumentCommentService.create:58`; `EdocumentCommentingSettingsService.bulkUpdate:50` a `EdocumentApprovalSettingsService.bulkUpdate:50` (`== true` hodí NPE pri `null`); `SystemUserService:934, :1367`. | B7–B10 nahradia každé miesto okrem `SystemUserService` a `findAllEndingInRangeForUser`. |
| Z2 | **Chybné kontroly `getContractManager()`:** `EdocumentService.update:367` a `EdocumentActivityService.create:59`, `update:85`, `delete:122`. Pri `update` a `delete` je navyše chyba `Boolean.FALSE.equals(...)`: používateľ s `contractManager = null` kontrolou prejde, aj keď nie je vlastník. | B7, B8: `isOwner OR isManagerOf`, bez `FALSE.equals`. Ide o zámernú zmenu správania (R3). |
| Z3 | `delete:1321`, `cancel:1336` a `copy:1353` nemajú serverovú kontrolu. Klient povolí zmazanie správcovi, alebo autorovi pri koncepte (`edocumentsTable.js:130-138`). Zrušenie povolí autorovi alebo správcovi (`:140-145`). Administrátor tu výnimku nemá. | B7 doplní kontroly v zrkadle klienta, len so správcom v rozsahu (**O5**). `copy` sa nemení (§0). |
| Z4 | Detail `getEntityById:697-703` kontrolu nemá. Volajú ho akcie v `EdocumentService` (`:365, 387, 418, 453, 489, 512, 559, 605, 651, 1322, 1337, 1782`), `EdocumentActivityService:57, 83, 120` a `EdocumentCommentService:55, 78`. `generatePdf*`, `generate*` a `saveToProcurement` volajú `super.getEntityById` (`:1996-2041`), WOPI volá `getEntityByIdInternal` (`:1533`). Vzor kontroly je `EcontractService.checkIfEcontractVisibleForCurrentUser:2046-2060`. | B6: detail = `findAllInternal` s filtrom ID. Akcie v `EdocumentService` tak dostanú kontrolu viditeľnosti automaticky. `EdocumentActivityService` a `EdocumentCommentService` prejdú na `getEntityByIdInternal` (návrh, bod 6), lebo majú vlastnú kontrolu práv. |
| Z5 | **Viditeľnosť zoznamu** (`findAllInternal:735-763`):<br>• administrátor, globálny správca a pozorovateľ eDokumentov nemajú filter;<br>• autor eDokumentov má `FILTER_VISIBLE_FOR_ORGANIZATION_DIRECTORY` (DAO `:239-275`);<br>• ostatní majú `FILTER_USER_ID` (DAO `:107-136`);<br>• vždy platí `FILTER_CONCEPT_VISIBILITY` (DAO `:291-298`).<br>Oba používateľské bloky skladajú `finalPredicate` = `(koncept AND autor) OR (nie koncept AND (vlastník OR pozorovateľ OR autor OR krok OR …))`. Klient tieto dva filtre neposiela (grep v `controllers/edocuments`, `directives/edocumentsTable.js` a `service/resources/edocuments.js` nenašiel nič). | B5: predikát rozsahu sa pridá cez `OR` k `finalPredicate` v oboch blokoch. Filter konceptov ostáva ako samostatný `AND`, takže cudzí koncept sa cez rozsah neukáže. |
| Z6 | `FindParameters.tryGetFilterByNameAndMarkAsNotEntityFilter` hľadá filter **v celom strome** (preorder, `FindParameters.java:155-167`). Základný `BaseDao.processQueryFilter` preskočí len filter označený ako neentitný (`BaseDao.java:246-249`). Raw SQL exportu číta `Edocument.FILTER_AGREEMENT_TYPE_1 = "agreementType1"` (`EdocumentService.java:789`). | Vnorené filtre rozsahu musia mať **vlastné mená** (`managerScopeOrganizationDirectories`, `managerScopeTypes`), nie mená vlastností entity. Filter rozsahu sa do parametrov raw SQL exportu nikdy nedáva (B10). |
| Z7 | **Export** `exportToExcel:2765-2820` má inú viditeľnosť ako zoznam:<br>• výnimka platí pre administrátora a `getBuyer()` (`:2780`);<br>• checkbox správca dostane len filter autora podľa zložky (`:2781-2793`), takže exportuje menej, ako vidí;<br>• raw SQL `findAllInternalForExcel:783` nepozná filter konceptov, cudzie koncepty idú do exportu.<br>`exportToExcelAll:2822-2849` nemá serverovú kontrolu roly, klient ho ukáže len `isAdministrator()` (`edocumentsOverview.html:17-19`). | B10: viditeľné ID sa vypočítajú cez Criteria s **tou istou** metódou filtrov ako zoznam (`EdocumentDao.findIds`) a odovzdajú sa do `findAllInternalForExcel`, ktorý s nimi urobí prienik. `exportToExcelAll` dostane `@RolesAllowed` admin a rovnaký prienik (**O3**, **O6**). |
| Z8 | `findAllInternalForExcel` po filtroch skladá `ids` a potom `IN (#)` (`:1082-1093`). Prázdny zoznam dá SQL chybu. | B10: prienik s viditeľnými ID tesne pred `:1082`. Pri prázdnom výsledku sa vráti prázdny zoznam (prázdny Excel namiesto SQL chyby). |
| Z9 | `EdocumentTemplateService` (`:17-73`) **nemá `getSessionContext()`**. `BaseService.getCurrentUser()` pri `null` kontexte vráti `null` (`BaseService.java:823-834`). `@RolesAllowed` admin je zakomentovaný (`:38, :46, :68`). | B9 doplní `@Resource SessionContext` + `getSessionContext()` podľa `EdocumentCommentingSettingsService:31-32, 74-77`. Bez toho by kontrola vždy padla. |
| Z10 | Klient pri predvoľbách pripomienkovania a schvaľovania volá aj `save` (create, `POST /`) a `delete` (`edocumentCommentingSettingsDialog.js:45, :52, :127`, rovnako pre schvaľovanie). Server kontroluje len `bulkUpdate`. | B9 doplní kontrolu globálneho správcu aj do `create`, `update` a `delete` oboch služieb (**O4**). |
| Z11 | `EdocumentRoleService` (`:10-79`) je obyčajný `@Stateless` bez `BaseService` a bez `SessionContext`. Volajú ho `EdocumentService`, `EdocumentActivityService` a `EdocumentCommentService`. | Rozsah správcu sa sem pridá (B4). Používateľa dostane ako parameter, takže funguje aj pre WOPI (`addDocumentToNode(…, SystemUser currentUser, …)`). |
| Z12 | Vzor agregátu s kaskádou: `Edocument.java:388-418` (`@OneToMany(cascade = ALL, mappedBy, orphanRemoval = true)` + `@PrivateOwned`). Spätná väzba má `@JsonIgnore` na getteri (`EdocumentVisibleForOrganizationDirectory.java:42-45`, `com.fasterxml.jackson.annotation.JsonIgnore`). `BaseService.createInternal` aj `doUpdate` volajú `setupWithReferences` (`BaseService.java:436-447, 475-480`). | B2, B3. |
| Z13 | Vzor REST pre Externé požiadavky: `SystemUserAsResponsibleInExternalRequestInOrganizationDirectoryService.java` (`@RolesAllowed({ROLE_NAME_SYSTEM_ADMINISTRATOR, ROLE_NAME_ADMINISTRATOR})`, `query`, `create`, `{id}`, `bulk*`). Klient ukladá cez 4 volania bulk + `Users.saveUser` (`responsiblePersonDialog.js:118-183`). | Pre agregát je jednoduchší jeden `create` / `update` s celým stromom (B3). Rola v `systemUserGroupList` netreba, rozhoduje existencia riadku `edocument_manager`. |
| Z14 | Prechodné polia v entitách: `@Transient` bez `@XmlTransient` ide do JSON (napr. `Addendum.java:47-54`). | `Edocument.currentUserIsManager` = `@Transient Boolean`. Server ho vždy počíta sám, hodnotu od klienta pri uložení ignoruje (B2, R7). |
| Z15 | **Klient, rozdelenie `isEdocumentManager()`:**<br>• **Pre konkrétny dokument → `currentUserIsManager`:**<br>  – `editEdocument.js:812` (mazanie súboru), `:913, :919` (presun kroku), `:924, :930` (uloženie), `:987, :991, :995, :1001` (`isEditable`), `:1006` (`isEditableOffice`), `:1016` (`canChangeVisibility`), `:1378` (`disableComment`);<br>  – `editEdocumentRedirectController.js:79`;<br>  – `addActivityToEdocument.html:101`;<br>  – `edocumentsTable.js:131, :141, :379`;<br>  – `edocumentsTable.html:93, :105, :120, :242, :297`.<br>• **Globálne → ostáva `isEdocumentManager()`:**<br>  – `edocumentsOverview.html:22-23` (predvoľby);<br>  – `edocumentsOverview.js:209` (`shouldDisableEdocumentEdit`: Vytvoriť a Export, **O2**);<br>  – `edocumentTemplateDialog.js:39`;<br>  – `edocumentCommentingSettingsDialog.js:63` a `.html:22-109`;<br>  – `edocumentApprovalSettingsDialog.js:63` a `.html:22-109`. | F4–F6. Komentované riadky v `edocumentsTable.html` (`:139, 195, 211, 227, 260, 276`) sa nemenia. |
| Z16 | Detail na klientovi: `EdocumentsResource.get` → `GET sc/edocument/{id}` (`service/resources/edocuments.js:198`). Dialóg aktivity dostane `$scope.edocument` cez `resolve` (`editEdocument.js:838-843`). Tabuľka ukladá inline cez `Edocuments.save` → `update` (`edocumentsTable.js:482-499`). | Príznak z detailu je dostupný v detaile aj v dialógu aktivity. Inline úprava v zozname sa po B7 prestane končiť 403 pre správcu. |
| Z17 | Nastavenia eDokumentov sú karta profilu spoločnosti (`controllers/companyProfile.js:45`). Sekcia Právomoci je `edocumentSettings.html:92-143` (fieldset `:95-143`). Pozorovatelia sa spravujú cez `editAdminUser` (`edocumentSettings.js:176-208`). `DialogConfirmer` nie je v DI controllera (`:4-31`). | F3: nová sekcia ide pred `</fieldset>` na `:143`. `DialogConfirmer` sa doplní do DI. |
| Z18 | Druhy objektu na klientovi: `EdocumentTypes.loadEdocumentTypes(undefined, undefined, undefined, cb)` → `getEdocumentTypes().items` s `active` (`service/resources/edocumentTypes.js`, použité v `edocumentsTable.js:618-619`). Organizačné zložky: `OrganizationDirectories.loadOrganizationDictionariesForCompany` (`responsiblePersonDialog.js:73-75`). Používatelia: `Users.loadUsersForCurrentCompanyIncludeExternalAndInactiveUsers` (`:85-97`). JSON `SystemUser` má `formattedName` (`dto/SystemUser.java:522`) a `edocumentManager`. | F2. |
| Z19 | Server testy: JUnit 4, falošné služby sa do `@EJB` polí vkladajú reflexiou (`src/test/java/.../service/ExternalRequestServiceScopeTest.java:36-60`). | B11. |
| Z20 | JSHint (namerané 2026-11-17, `node node_modules/jshint/bin/jshint --config .jshintrc`): `editEdocument.js` **51**, `edocumentsTable.js` **51**, `editEdocumentRedirectController.js` **5**, `edocumentSettings.js` **14**. | F8: počty nesmú stúpnuť, nové súbory majú 0. |

## 2. Kontrakt FE ↔ BE

### 2.1 Nový REST `webresources/sc/edocumentManager` (len `administrator`, `systemAdministrator`)

| Metóda | Cesta | Telo | Odpoveď |
|---|---|---|---|
| POST | `/query` | `FindParameters` (klient posiela prázdne) | `{items: [EdocumentManager], totalCount}` |
| POST | `/` | `EdocumentManager` bez `id` | `200` + uložený objekt; `409 CONFLICT`, ak používateľ už priradenie má |
| POST | `/{id}` | `EdocumentManager` s `id` | `200` + uložený objekt. `systemUserId` sa nemení, server berie hodnotu z DB. |
| DELETE | `/{id}` | — | `200` |

```json
{
  "id": 3,
  "systemUserId": 42,
  "systemUser": { "id": 42, "formattedName": "Novák Ján", "edocumentManager": false, "...": "..." },
  "rules": [
    {
      "id": 7,
      "organizationDirectories": [ { "id": 11, "organizationDirectoryId": 5, "organizationDirectory": { "id": 5, "name": "Odbor A" } } ],
      "edocumentTypes":          [ { "id": 12, "edocumentTypeId": 2, "edocumentType": { "id": 2, "name": "Zmluva", "active": true } } ]
    },
    { "id": 8, "organizationDirectories": [], "edocumentTypes": [ { "edocumentTypeId": 4 } ] }
  ]
}
```

- `systemUser`, `organizationDirectory` a `edocumentType` sú len na čítanie (`insertable = false, updatable = false`). Klient posiela len ID.
- Pri uložení klient posiela **celý strom**. Pravidlá a ich položky posiela **bez `id`**, server nahradí zoznam (`orphanRemoval` + `@PrivateOwned`). `id` priradenia sa posiela.
- Spätné väzby (`rule.edocumentManager`, `item.edocumentManagerRule`) sa do JSON neposielajú (`@JsonIgnore`).

### 2.2 Zmeny existujúcich endpointov

- `Edocument` má navyše `currentUserIsManager` (boolean) v odpovedi:
  - `GET sc/edocument/{id}`;
  - `POST sc/edocument/query`;
  - `POST sc/edocument/queryAll`.

  Hodnota je `true` pre globálneho správcu aj pre správcu, ktorého pravidlo dokument pokrýva, inak `false`. Cudzí koncept má vždy `false`. Na vstupe sa ignoruje.
- Zoznam `query` / `queryAll` vráti pre správcu s pravidlami aj dokumenty v rozsahu. Ostatní používatelia dostanú rovnaký výsledok ako doteraz.
- **Nové `403`:**
  - `GET sc/edocument/{id}` mimo viditeľnosti, rovnako každá akcia v `EdocumentService`, ktorá detail načíta (Z4);
  - `DELETE sc/edocument/{id}` a `GET sc/edocument/cancel/{id}` bez práva (B7);
  - `sc/edocument/{id}/edocumentActivity` (create, update, delete) bez vlastníctva alebo rozsahu;
  - `sc/edocumentTemplate` (create, update, delete);
  - `sc/edocumentCommentingSettings` a `sc/edocumentApprovalSettings` (create, update, delete, bulkUpdate) bez checkboxu;
  - `GET sc/edocument/exportToExcelAll` pre neadministrátora.
- `POST sc/edocument/exportToExcel`: požiadavka je rovnaká, mení sa len obsah, teda rovnaká viditeľnosť ako zoznam a bez cudzích konceptov.

---

## 3. BACKEND (`publicERANET-server`, agent `executor-backend`)

Poradie: B1 → B2 → B3 → B4 → B5 → B6. Potom B7, B8, B9, B10, ktoré idú v rôznych súboroch a môžu ísť súbežne, B7 a B10 sú obe v `EdocumentService`. B11 na konci. Komentáre v kóde sú anglické, jednoriadkové, len zámer. Odsadenie podľa súboru: `EdocumentService` a DAO majú 4 medzery, nové služby tabulátory ako vzor Externých požiadaviek.

### B1 — Liquibase (`src/main/sql/2.4.0/db.changelog-EP13267.xml`, author `m.bijalko`)

- Hlavička súboru podľa `2.4.0/db.changelog-EP13704.xml:1-2` (xsd 3.1). Každý changeset má `preConditions onFail="MARK_RAN"` + `<not><tableExists …/></not>` a `rollback` `dropTable`, ako `EP13704`.
- Changesety (ID s príponou `-EP-13267`), stĺpce `INT(10)` ako `2.4.0/db.changelog-EP7391.xml:377-406`:

| changeSet id | Obsah |
|---|---|
| `create-edocument-manager-EP-13267` | `edocument_manager`: `id` (autoIncrement, PK), `system_user_id` (NOT NULL). `addUniqueConstraint` `UQ_edocument_manager_system_user` na `system_user_id`. FK `FK_edocument_manager_to_system_user` → `system_user.id`, `onDelete/onUpdate="CASCADE"`. |
| `create-edocument-manager-rule-EP-13267` | `edocument_manager_rule`: `id`, `edocument_manager_id` (NOT NULL). FK `FK_edocument_manager_rule_to_manager` → `edocument_manager.id`, CASCADE. |
| `create-edocument-manager-rule-organization-directory-EP-13267` | `edocument_manager_rule_organization_directory`: `id`, `edocument_manager_rule_id`, `organization_directory_id` (oba NOT NULL). FK `FK_edoc_manager_rule_org_dir_to_rule` → `edocument_manager_rule.id` a `FK_edoc_manager_rule_org_dir_to_org_dir` → `organization_directory.id`, oba CASCADE. |
| `create-edocument-manager-rule-type-EP-13267` | `edocument_manager_rule_type`: `id`, `edocument_manager_rule_id`, `edocument_type_id` (oba NOT NULL). FK `FK_edoc_manager_rule_type_to_rule` → `edocument_manager_rule.id` a `FK_edoc_manager_rule_type_to_edocument_type` → `edocument_type.id`, oba CASCADE. |

- `src/main/sql/db.changelog-master.xml`: za posledný `include` (`EP13704`) pridať `<include file=".\2.4.0\db.changelog-EP13267.xml" relativeToChangelogFile="true"/>`.
- Žiadne INSERT, migrácia sa nerobí.
- **Verifikácia:** `configS.bat` (alebo bežná migrácia lokálnej DB) prebehne bez chyby. `SHOW CREATE TABLE` 4 tabuliek ukáže FK a unikátny kľúč. Druhý beh zmeny označí ako `MARK_RAN`.

### B2 — Entity (`dto/`) a `Edocument`

- **`dto/EdocumentManager.java`** (`@Entity @Table(name = "edocument_manager") @XmlRootElement implements Serializable`):
  - konštanty: `ENTITY_NAME = "EdocumentManager"`, `PROPERTY_NAME_SYSTEM_USER_ID = "systemUserId"`;
  - polia:
    - `id` (IDENTITY);
    - `@Column(name = "system_user_id") Integer systemUserId`;
    - `@JoinColumn(name = "system_user_id", insertable = false, updatable = false) @ManyToOne SystemUser systemUser`;
    - `@OneToMany(cascade = CascadeType.ALL, mappedBy = "edocumentManager", orphanRemoval = true) @PrivateOwned List<EdocumentManagerRule> rules`.
  - Gettery a settery.
- **`dto/EdocumentManagerRule.java`** (`edocument_manager_rule`):
  - `id`;
  - `@JoinColumn(name = "edocument_manager_id", referencedColumnName = "id") @ManyToOne EdocumentManager edocumentManager` (getter `@JsonIgnore`);
  - `@OneToMany(… mappedBy = "edocumentManagerRule" …) @PrivateOwned List<EdocumentManagerRuleOrganizationDirectory> organizationDirectories`;
  - rovnako `List<EdocumentManagerRuleType> edocumentTypes`.
  - **Bez metód `isX()` a `getX()` s logikou**, aby Jackson nepridal pole do JSON. Logika rozsahu je v B4.
- **`dto/EdocumentManagerRuleOrganizationDirectory.java`** (`edocument_manager_rule_organization_directory`): vzor `EdocumentVisibleForOrganizationDirectory.java`.
  - `id`;
  - `edocumentManagerRule` (`@JsonIgnore` getter);
  - `@Column organizationDirectoryId`;
  - `@JoinColumn(insertable = false, updatable = false) @ManyToOne OrganizationDirectory organizationDirectory`.
- **`dto/EdocumentManagerRuleType.java`** (`edocument_manager_rule_type`): rovnako s `edocumentTypeId` a `@ManyToOne EdocumentType edocumentType` (read-only).
- **`src/main/resources/META-INF/persistence.xml`:** za `SystemUserAsObserverInExternalRequestByRequestType` (`:295`) pridať 4× `<class>sk.innovis.eranetpublic.server.dto.EdocumentManager…</class>`. Bez toho WAR spadne až pri nasadení (app-foundation).
- **`dto/Edocument.java`:**
  - konštanty pri filtroch (`:38-56`):

    ```java
    public final static String FILTER_MANAGER_SCOPE = "managerScope";
    public final static String FILTER_MANAGER_SCOPE_ORGANIZATION_DIRECTORIES = "managerScopeOrganizationDirectories";
    public final static String FILTER_MANAGER_SCOPE_TYPES = "managerScopeTypes";
    ```
  - prechodné pole (pri ostatných poliach, napr. za `organizationDirectory` `:359-361`):

    ```java
    // Computed per request: the current user may manage this edocument (global manager or matching rule); never persisted.
    @Transient
    private Boolean currentUserIsManager;
    ```
    s `getCurrentUserIsManager()` / `setCurrentUserIsManager(Boolean)`.
- **Verifikácia:** build (B11). Po nasadení WildFly naštartuje bez chyby EclipseLink.

### B3 — DAO a REST služba priradenia

- **`dao/EdocumentManagerDao.java`:** `@Stateless @LocalBean public class EdocumentManagerDao extends BaseDao<EdocumentManager>`, konštruktor `super(EdocumentManager.class)`. Vzor `SystemUserAsResponsibleInExternalRequestInOrganizationDirectoryDao`, bez `getWhere`. Filter podľa `systemUserId` je bežná vlastnosť entity.
- **`service/EdocumentManagerService.java`:** kópia štruktúry `SystemUserAsResponsibleInExternalRequestInOrganizationDirectoryService.java`:
  - `@Path("sc/edocumentManager")`, `@Produces` / `@Consumes(APPLICATION_JSON)`, `@Stateless`, `@RolesAllowed({SystemUserGroup.ROLE_NAME_SYSTEM_ADMINISTRATOR, SystemUserGroup.ROLE_NAME_ADMINISTRATOR})`;
  - `@EJB EdocumentManagerDao`, `@Resource SessionContext` + `getSessionContext()`, `@PostConstruct setDao(...)`.

  ```java
  @POST
  @Override
  public Response create(final EdocumentManager edocumentManager) {
  	if (findByUserIdInternal(edocumentManager.getSystemUserId()) != null) {
  		return Response.status(Response.Status.CONFLICT).build();
  	}
  	return super.createWithReturnObjectAsResponse(edocumentManager);
  }

  @POST
  @Path("{id}")
  @Override
  public Response update(final EdocumentManager edocumentManager) {
  	final EdocumentManager existing = super.getEntityById(edocumentManager.getId());
  	if (existing == null) {
  		return Response.status(Response.Status.NOT_FOUND).build();
  	}
  	// The assigned user cannot be changed, only the rules
  	edocumentManager.setSystemUserId(existing.getSystemUserId());
  	return super.updateWithReturnObjectAsResponse(edocumentManager);
  }
  ```
  - `@DELETE @Path("{id}") delete(id)` → `super.delete(id)`.
  - `@POST @Path("/query") findAll(parameters)` → `findAllInternal(parameters)`.
  - `@PermitAll public FindResult<EdocumentManager> findAllInternal(FindParameters)` → `super.findAll`.
  - `@PermitAll public EdocumentManager findByUserIdInternal(final Integer systemUserId)`: `null` pri `null` ID. Inak `findAllInternal(FindParameters.getWithFilter(QueryFilter.getEqual(EdocumentManager.PROPERTY_NAME_SYSTEM_USER_ID, systemUserId)))` a prvá položka alebo `null`.
  - `setupWithReferences(EdocumentManager)`: pre každé pravidlo `rule.setEdocumentManager(manager)`, pre každú položku `item.setEdocumentManagerRule(rule)` (null-safe zoznamy, vzor `EdocumentService.setupWithReferences:1357-1405`).
  - Služba **nevstrekuje** `EdocumentRoleService` ani `EdocumentService`, aby nevznikol cyklus.
- **`service/ApplicationConfig.java`:** za `SystemUserAsResponsibleInExternalRequestInOrganizationDirectoryService` (`:242`) pridať `resources.add(sk.innovis.eranetpublic.server.service.EdocumentManagerService.class);`.
- **Verifikácia:** cez prehliadač ako admin vykonať `POST /query`, create, update so zmenou pravidiel (staré riadky v DB zmiznú) a delete (DB je prázdna vrátane detí). Druhý create pre toho istého používateľa vráti 409. Ako bežný používateľ vráti `/query` 403.

### B4 — Vyhodnotenie rozsahu (`service/EdocumentRoleService.java`)

- `@EJB private EdocumentManagerService edocumentManagerService;`
- Nové metódy (verejné okrem označených):

```java
// Checkbox on the user card: manages all edocuments and the module-wide settings.
public boolean isGlobalManager(final SystemUser user) {
    return user != null && Boolean.TRUE.equals(user.getEdocumentManager());
}

// Manager rules of the user that restrict something; an empty rule grants nothing.
public List<EdocumentManagerRule> getEffectiveManagerRules(final SystemUser user) { … } // [] when user null / no assignment

// Global manager, or the edocument matches one of the user's rules; a foreign concept is never managed.
public boolean isManagerOf(final Edocument edocument, final SystemUser user) {
    return isManagerOf(edocument, user, isGlobalManager(user) ? Collections.emptyList() : getEffectiveManagerRules(user));
}

// Same as above with rules loaded once (used for whole lists).
public boolean isManagerOf(final Edocument edocument, final SystemUser user, final List<EdocumentManagerRule> rules) { … }

// List filter for the user's manager scope, or null when the user has no effective rule.
public QueryFilter buildManagerScopeFilter(final List<EdocumentManagerRule> rules) { … }

private boolean isRuleEmpty(final EdocumentManagerRule rule) { … }      // both lists null/empty
private boolean ruleCovers(final EdocumentManagerRule rule, final Edocument edocument) { … }
private boolean isForeignConcept(final Edocument edocument, final SystemUser user) { … } // Status.Concept && author != user
```

- **Sémantika** (musí sedieť s B5):
  - `ruleCovers` = (zložky prázdne **alebo** obsahujú `edocument.getOrganizationDirectoryId()`) **a** (druhy prázdne **alebo** obsahujú `edocument.getAgreementType1()`);
  - `null` hodnota na dokumente pri neprázdnom zozname = nepokryté;
  - zložka sa porovnáva plocho, bez podriadených;
  - `isManagerOf` vráti `false` pre `user == null` aj pre cudzí koncept, inak `isGlobalManager(user) || rules.stream().anyMatch(rule -> ruleCovers(rule, edocument))`.
- **`buildManagerScopeFilter`:**
  - pre každé pravidlo zloží `QueryFilter.getAnd(...)` z `QueryFilter.getIn(Edocument.FILTER_MANAGER_SCOPE_ORGANIZATION_DIRECTORIES, orgIds)` (len pri neprázdnom zozname) a `QueryFilter.getIn(Edocument.FILTER_MANAGER_SCOPE_TYPES, typeIds)` (len pri neprázdnom);
  - výsledok = `QueryFilter.getOr(ruleFilters)` + `setFieldName(Edocument.FILTER_MANAGER_SCOPE)`;
  - pri prázdnom zozname pravidiel vráti `null`.
- **Verifikácia:** test B11.

### B5 — Predikát rozsahu a výber ID (`dao/EdocumentDao.java`)

- V `getWhere` (`:32-48`) načítať `final QueryFilter managerScopeFilter = findParameters.tryGetFilterByNameAndMarkAsNotEntityFilter(Edocument.FILTER_MANAGER_SCOPE);` a hneď `final Predicate managerScope = buildManagerScopePredicate(managerScopeFilter, criteriaBuilder, from);`.
- Blok `userIdFilter` (`:134-135`) a blok `visibleForOrganizationDirectoryFilter` (`:273-274`): `result.add(finalPredicate)` → `result.add(orWithManagerScope(finalPredicate, managerScope, criteriaBuilder));`.
- Nové súkromné metódy (za `getWhere`):

```java
// OR of the user's rules; inside a rule organization directory AND edocument type; null when there is no scope filter.
private Predicate buildManagerScopePredicate(final QueryFilter managerScopeFilter, final CriteriaBuilder criteriaBuilder, final From from) {
    // for each rule filter: for each child -> FILTER_MANAGER_SCOPE_ORGANIZATION_DIRECTORIES: from.get(Edocument_.organizationDirectoryId).in(toIntegers(values))
    //                                        FILTER_MANAGER_SCOPE_TYPES: from.get(Edocument_.agreementType1).in(toIntegers(values))
    //  rule = criteriaBuilder.and(children); skip a rule without children (defensive, B4 never sends one)
    // return rules.isEmpty() ? null : criteriaBuilder.or(rules)
}

private Predicate orWithManagerScope(final Predicate visibility, final Predicate managerScope, final CriteriaBuilder criteriaBuilder) {
    return managerScope == null ? visibility : criteriaBuilder.or(visibility, managerScope);
}

private List<Integer> toIntegers(final List<String> values) { … } // Integer.valueOf, as :262-265
```

- **Výber len ID** (pre export, B10). Ide o novú verejnú metódu podľa `BaseDao.findItems` (`BaseDao.java:119-137`):

```java
// Distinct ids matching the same filters as findAll, without loading the entities.
public List<Integer> findIds(final FindParameters findParameters) {
    final CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
    final CriteriaQuery<Integer> criteriaQuery = criteriaBuilder.createQuery(Integer.class);
    final Root<Edocument> root = criteriaQuery.from(Edocument.class);
    criteriaQuery.select(root.get(Edocument_.id)).distinct(true);
    final Predicate[] where = getWhere(findParameters, criteriaBuilder, root, criteriaQuery);
    if (where != null) {
        criteriaQuery.where(where);
    }
    return entityManager.createQuery(criteriaQuery).getResultList();
}
```
  `entityManager` je v `BaseDao` `protected` (`BaseDao.java:37`).
- **Verifikácia:** build. T1 overí SQL v `server.log` (OR s `IN` za existujúcou viditeľnosťou).

### B6 — Zoznam a detail (`service/EdocumentService.java`)

- **`findAllInternal` (`:735-763`)** sa rozdelí na pomenované metódy. Výsledok je pre doterajšie roly rovnaký:

```java
@PermitAll
public FindResult findAllInternal(final FindParameters parameters) {
    final SystemUser user = getCurrentUser();
    final List<EdocumentManagerRule> managerRules = edocumentRoleService.getEffectiveManagerRules(user);
    addVisibilityFilters(parameters, user, managerRules);
    final FindResult<Edocument> result = findAllAndSort(parameters);
    markManagedEdocuments(result.getItems(), user, managerRules);
    return result;
}

// Same visibility for the list, the detail and the Excel export.
private void addVisibilityFilters(final FindParameters parameters, final SystemUser user, final List<EdocumentManagerRule> managerRules) {
    if (!seesAllEdocuments(user)) {
        // existing author (:741-754) / user (:755-758) branches, unchanged
        final QueryFilter managerScope = edocumentRoleService.buildManagerScopeFilter(managerRules);
        if (managerScope != null) {
            parameters.getQueryFilters().add(managerScope);
        }
    }
    // existing concept filter (:760-761), always
}

// Administrator, global manager and edocument observer see every edocument except foreign concepts.
private boolean seesAllEdocuments(final SystemUser user) { /* condition :739-740 negated */ }

private void markManagedEdocuments(final List<Edocument> edocuments, final SystemUser user, final List<EdocumentManagerRule> managerRules) {
    // each: setCurrentUserIsManager(edocumentRoleService.isManagerOf(edocument, user, managerRules))
}
```
  Pre globálneho správcu `getEffectiveManagerRules` netreba volať, `isManagerOf(…, rules)` aj tak vráti `true`. Volať ho stačí len pri `!isGlobalManager(user)` a inak odovzdať `Collections.emptyList()`.
- **`getEntityById` (`:697-703`):**

```java
@GET
@Path("{id}")
@Override
public Edocument getEntityById(@PathParam("id") final Integer id) {
    return getVisibleEdocumentForCurrentUser(id);
}

// Same visibility as the edocument list; forbidden if the current user cannot see the edocument
private Edocument getVisibleEdocumentForCurrentUser(final Integer id) {
    final FindParameters parameters = FindParameters.getWithFilter(QueryFilter.getEqual(HasId.PROPERTY_NAME_ID, id));
    parameters.setDistinct(Boolean.TRUE);
    final FindResult<Edocument> found = findAllInternal(parameters);
    if (!found.isNotEmpty()) {
        logger.warn("User {} has no access to edocument {}", getCurrentUser().getId(), id);
        throw new WebApplicationException(Response.Status.FORBIDDEN);
    }
    return found.getFirstItem();
}
```
  Vráti sa entita zo zoznamu, už s nastaveným `currentUserIsManager`. `getEntityByIdInternal` (`:705-707`) sa nemení.
- **Verifikácia:** build. Ako bežný používateľ `GET sc/edocument/{cudzie id}` vráti 403. Vlastný dokument vráti 200 a `currentUserIsManager: false`, ako globálny správca `true`.

### B7 — Akcie nad dokumentom (`service/EdocumentService.java`)

Všade sa použije `edocumentRoleService.isManagerOf(edocument, currentUser)`. Ak treba vyhodnotenie viackrát v jednej metóde, uloží sa do lokálnej premennej `isManager`.

| Metóda (riadok) | Zmena |
|---|---|
| `update` (`:367`) | `Boolean.TRUE.equals(currentUser.getContractManager())` → `edocumentRoleService.isManagerOf(existingEdocument, currentUser)`. Komentár `:368` → `// owner, author or edocument manager in scope may edit`. Vetva archivára `:373-379` sa nemení. |
| `moveCommenting` (`:517`), `moveApproval` (`:564`) | `Boolean.TRUE.equals(currentUser.getEdocumentManager())` → `edocumentRoleService.isManagerOf(edocument, currentUser)` |
| `cancelActivity` (`:611`) | `!Boolean.TRUE.equals(currentUser.getEdocumentManager())` → `!edocumentRoleService.isManagerOf(edocument, currentUser)`. Stavový kód `BAD_REQUEST` ostáva. |
| `checkIfEditAvailable` (`:1517`) | `(currentUser.getEdocumentManager() != null && Boolean.TRUE.equals(…))` → `edocumentRoleService.isManagerOf(edocument, currentUser)`. Kontrola pozorovateľa (`:1513-1516`) ostáva prvá, správanie sa nemení (**O7**). |
| `deleteFile` (`:1784-1792`) | `final boolean isManager = edocumentRoleService.isManagerOf(edocument, currentUser);` a oba `!currentUser.getEdocumentManager()` → `!isManager` (zároveň sa odstráni NPE). |
| `delete` (`:1321`) | Na začiatok: `if (!canDeleteEdocument(source, getCurrentUser())) { return Response.status(Response.Status.FORBIDDEN).build(); }` |
| `cancel` (`:1336`) | Na začiatok: `if (!canCancelEdocument(source, getCurrentUser())) { … FORBIDDEN … }` |

```java
// Mirrors the list actions: manager in scope, or the author while the edocument is a concept.
private boolean canDeleteEdocument(final Edocument edocument, final SystemUser user) {
    return edocumentRoleService.isManagerOf(edocument, user)
        || (Objects.equals(edocument.getCreationAuthorId(), user.getId()) && Edocument.Status.Concept.equals(edocument.getStatus()));
}

// Mirrors the list actions: manager in scope or the author.
private boolean canCancelEdocument(final Edocument edocument, final SystemUser user) {
    return edocumentRoleService.isManagerOf(edocument, user) || Objects.equals(edocument.getCreationAuthorId(), user.getId());
}
```

- `exportToExcel:2781` rieši B10, `findAllInternal:739-740` rieši B6.
- **Verifikácia:** `grep -n "getEdocumentManager\|getContractManager" service/EdocumentService.java` ukáže len `:2854` (`findAllEndingInRangeForUser`, §0).

### B8 — Aktivity a komentáre

- **`service/EdocumentActivityService.java`:**
  - `:57, :83, :120`: `edocumentService.getEntityById(edocumentId)` → `edocumentService.getEntityByIdInternal(edocumentId)`;
  - `:59`, `:85`, `:122`: celá podmienka → `if (!edocumentRoleService.isOwner(edocument, currentUser) && !edocumentRoleService.isManagerOf(edocument, currentUser))` → `FORBIDDEN`. Tým zmizne aj chyba `FALSE.equals` (Z2).
- **`service/EdocumentCommentService.java`:**
  - `:55, :78`: `getEntityById` → `getEntityByIdInternal`;
  - `:58`: `!Boolean.TRUE.equals(currentUser.getEdocumentManager())` → `!edocumentRoleService.isManagerOf(edocument, currentUser)`. Ostatné podmienky `:57-61` ostávajú.
- **Verifikácia:** `grep -rn "getContractManager\|getEdocumentManager" service/EdocumentActivityService.java service/EdocumentCommentService.java` nič nenájde.

### B9 — Globálne nastavenia len pre globálneho správcu

- **`service/EdocumentCommentingSettingsService.java` a `service/EdocumentApprovalSettingsService.java`** (zmena je rovnaká v oboch):
  - `@EJB private EdocumentRoleService edocumentRoleService;`
  - nová súkromná metóda:

    ```java
    // Module-wide presets may be changed only by the global edocument manager (checkbox).
    private void checkIfGlobalManager() {
    	final SystemUser currentUser = getCurrentUser();
    	if (!edocumentRoleService.isGlobalManager(currentUser)) {
    		logger.warn("User {} is not a global edocument manager and tried to change edocument presets", currentUser != null ? currentUser.getId() : null);
    		throw new WebApplicationException(Response.Status.FORBIDDEN);
    	}
    }
    ```
  - `bulkUpdate` (`:48-58`): telo → `checkIfGlobalManager(); return super.bulkUpdate(…);`, čím zmizne NPE `== true`;
  - `create`, `update`, `delete`: `checkIfGlobalManager();` na začiatok (Z10, **O4**);
  - `query` / `findAllInternal` sa nemenia, aktivity predvoľby čítajú (`addActivityToEdocument.js:87, :111`).
- **`service/EdocumentTemplateService.java`:**
  - doplniť `@Resource private SessionContext sessionContext;` + `@Override protected SessionContext getSessionContext()` (Z9);
  - `@EJB EdocumentRoleService`, rovnaká `checkIfGlobalManager()`;
  - volať na začiatku `create` (`:40`), `update` (`:48`) a `delete` (`:70`);
  - zakomentované `@RolesAllowed` riadky (`:38, :46, :68`) zmazať, nahrádza ich táto kontrola;
  - `getEntityById` a `query` ostávajú bez kontroly, šablóny sa používajú pri tvorbe dokumentu.
- **Verifikácia:** ako používateľ bez checkboxu `POST sc/edocumentTemplate` a `POST sc/edocumentCommentingSettings/bulkUpdate` vrátia 403. Používateľ s `edocumentManager = null` dostane 403, nie 500.

### B10 — Export do Excelu

- **`findAllInternalForExcel` (`:782-783`):** nový parameter `final Set<Integer> visibleIds`. Tesne pred skladaním `idListBuilder` (`:1082`):

```java
// Only edocuments the current user may see in the list (also drops foreign concepts)
ids.retainAll(visibleIds);
if (ids.isEmpty()) {
    return new ArrayList<>();
}
```
  Ak je návrat vnútri `try`, nechať existujúce `finally` a `catch` bez zmeny.
- **Nová súkromná metóda:**

```java
// Ids visible in the edocument list for the current user, without loading the entities.
private Set<Integer> findVisibleEdocumentIds() {
    final SystemUser user = getCurrentUser();
    final FindParameters parameters = new FindParameters();
    addVisibilityFilters(parameters, user, edocumentRoleService.isGlobalManager(user) ? Collections.emptyList() : edocumentRoleService.getEffectiveManagerRules(user));
    return new HashSet<>(edocumentDao.findIds(parameters));
}
```
  `new FindParameters()` má zoznam filtrov inicializovaný (`FindParameters.java:18`). Filtre sa skladajú do **samostatných** parametrov, nie do parametrov raw SQL (Z6).
- **`exportToExcel` (`:2778-2798`):** celý blok s filtrami podľa používateľa (vrátane výnimky `getBuyer()`) zmazať (**O6**). `:2803` → `findAllInternalForExcel(findTaskByEdocument, findVisibleEdocumentIds())`. Nepoužitú premennú `user` zmazať.
- **`exportToExcelAll` (`:2822-2824`):** pridať `@RolesAllowed({SystemUserGroup.ROLE_NAME_SYSTEM_ADMINISTRATOR, SystemUserGroup.ROLE_NAME_ADMINISTRATOR})`. `:2830` → `findAllInternalForExcel(parameters, findVisibleEdocumentIds())`, administrátor tak dostane všetko okrem cudzích konceptov (**O3**).
- **Verifikácia:** T4. V `server.log` je jeden `SELECT DISTINCT t0.ID …` s viditeľnosťou a potom existujúce raw dotazy.

### B11 — Test, build, záverečná kontrola

- **Nový test** `src/test/java/sk/innovis/eranetpublic/server/service/EdocumentRoleServiceManagerScopeTest.java`. Vzor je `ExternalRequestServiceScopeTest`: falošná podtrieda `EdocumentManagerService` s prepísaným `findByUserIdInternal` sa vloží reflexiou do `@EJB` poľa. Prípady:
  1. pravidlo len so zložkou 5: dokument so zložkou 5 a ľubovoľným druhom je spravovaný, zložka 6 nie, zložka `null` nie;
  2. pravidlo len s druhom 2: analogicky;
  3. pravidlo so zložkou 5 a druhom 2: (5, 2) áno, (5, 3) nie, (6, 2) nie;
  4. dve pravidlá (zložka 5) a (druh 3): (6, 3) áno, (5, 9) áno, (6, 9) nie;
  5. prázdne pravidlo: `getEffectiveManagerRules` ho vynechá, `buildManagerScopeFilter` vráti `null`, nič nie je spravované;
  6. checkbox bez pravidiel: všetko spravované, `isGlobalManager` = true. Používateľ `edocumentManager = null` → false;
  7. cudzí koncept (status `Concept`, iný autor): `isManagerOf` = false aj pre globálneho správcu. Vlastný koncept a pravidlo ho pokrýva → true;
  8. `buildManagerScopeFilter` pre prípad 4: `OR` s dvoma `AND`, mená vnorených filtrov `managerScopeOrganizationDirectories` / `managerScopeTypes`, hodnoty `"5"` a `"3"`.
- **Build:** `JAVA_HOME="/c/Program Files/Java/jdk1.8.0_351" mvn -q -DskipTests clean package` v `publicERANET-server/`. Pod JDK 21 padá statický weaver.
- **Testy:** `JAVA_HOME=… mvn -q test`, všetky prejdú.
- **Grepy:**
  - `grep -rn "getContractManager" src/main/java/…/service/Edocument*.java` nenájde nič;
  - `grep -rn "getEdocumentManager()" src/main/java/…/service/` nájde len `EdocumentRoleService.isGlobalManager`, `EdocumentService:2854` a `SystemUserService:934, :1367`.
- `git diff --stat` = súbory zo sekcie 0.

---

## 4. FRONTEND (`publicERANET-client`, agent `executor-frontend`)

ES5, tabulátory, jednoduché úvodzovky, array DI, JSHint. Komentáre anglické, jednoriadkové. UI je kópia Externých požiadaviek (`externalRequestSettings.html:133-184`, `responsiblePersonDialog.html` / `.js`), žiadne nové komponenty ani CSS.

### F1 — Resource (`scripts/service/resources/edocumentManagers.js`)

- Vzor `service/resources/edocumentTypes.js`:

```js
angular.module('services').factory('EdocumentManagersResource', ['$resource',
	function defineResource($resource) {
		return $resource('webresources/sc/edocumentManager/:id', {id: '@id'}, {
			query: {method: 'POST', url: 'webresources/sc/edocumentManager/query'},
			update: {method: 'POST', url: 'webresources/sc/edocumentManager/:id'}
		});
	}
]);
```
  Wrapper `EdocumentManagers` (`ResultManipulator.getEmptyResult()`):
  - `loadAll(doneCallback)` (`query({}, {}, …)`);
  - `getEdocumentManagers()`;
  - `create(edocumentManager, doneCallback)` (`save`);
  - `update(edocumentManager, doneCallback)`;
  - `delete(id, doneCallback)` (`EdocumentManagersResource.delete({id: id}, …)`).
- `index.html`: za `edocumentTypes.js` (`:346`) pridať `<script src="scripts/service/resources/edocumentManagers.js"></script>`.
- **Verifikácia:** JSHint 0.

### F2 — Dialóg správcu (`controllers/edocuments/edocumentManagerDialog.js`, `views/edocuments/edocumentManagerDialog.html`)

- **Controller `EdocumentManagerDialogController`:** kópia štruktúry `responsiblePersonDialog.js`.
  - DI: `$scope`, `$uibModalInstance`, `OrganizationDirectories`, `EdocumentTypes`, `EdocumentManagers`, `Users`, `Alerts`, `$translate`, `FormUnsavedChecker`, `edocumentManager`, `assignedUserIds`.
  - `resolve`: `edocumentManager` (pri pridaní `undefined`), `assignedUserIds` (ID používateľov, ktorí už priradenie majú).
  - Stav: `$scope.help = {selectedUser: null, rules: []}`, kde pravidlo je `{organizationDirectories: [], edocumentTypes: []}` s objektmi pre `ui-select`. Ďalej `$scope.directories`, `$scope.edocumentTypes`, `$scope.users`.
  - **Načítanie:**
    - `OrganizationDirectories.loadOrganizationDictionariesForCompany` → `$scope.directories`;
    - `EdocumentTypes.loadEdocumentTypes(undefined, undefined, undefined, …)` → `$scope.edocumentTypes`;
    - pri editácii poskladať `help.rules` z `edocumentManager.rules`: zložky = `row.organizationDirectory`, druhy = `row.edocumentType`, `.filter(Boolean)`;
    - pri pridaní `Users.loadUsersForCurrentCompanyIncludeExternalAndInactiveUsers` → `$scope.users` bez `isExternal`, `!active` a `assignedUserIds` (vzor `:85-97`).
  - **Funkcie:**
    - `addRule()` pridá prázdne pravidlo; nové priradenie začína s jedným prázdnym pravidlom (**O8**);
    - `removeRule(index)`;
    - `addAll(rule, type)`: 0 = všetky zložky, 1 = aktívne druhy (`_.filter($scope.edocumentTypes, {active: true})`);
    - `removeAll(rule, type)`;
    - `isRuleEmpty(rule)`;
    - `getSelectedUser()` (`edocumentManager ? edocumentManager.systemUser : help.selectedUser`);
    - `isGlobalManagerSelected()` (`!!(user && user.edocumentManager)`, AC 14);
    - `hasNoRules()`.
  - **`save()`:**
    - validácia ako `:118-130`;
    - payload podľa §2.1:

      ```js
      var payload = {
      	id: edocumentManager ? edocumentManager.id : undefined,
      	systemUserId: getSelectedUser().id,
      	rules: _.map($scope.help.rules, toRulePayload)
      };
      ```
      kde `toRulePayload` mapuje na `{organizationDirectories: [{organizationDirectoryId: d.id}], edocumentTypes: [{edocumentTypeId: t.id}]}`, bez `id`;
    - `EdocumentManagers.create` alebo `update` → `$uibModalInstance.close`;
    - prázdne pravidlo uloženie **neblokuje**, len upozorňuje (návrh).
  - `close()` → `dismiss('cancel')`.
- **View:** kópia `responsiblePersonDialog.html`.
  - Hlavička `EDOCUMENT_MANAGER_ADD_DIALOG_TITLE` / `EDOCUMENT_MANAGER_EDIT_DIALOG_TITLE`.
  - Riadok používateľa: `ui-select` s `SEARCH_MIN_3_CHARS` a filtrom od 3 znakov (`:19-37`). Pri editácii sa zobrazí len meno (`:39-46`).
  - Pod ním `help-block text-warning` `EDOCUMENT_MANAGER_GLOBAL_MANAGER_WARNING` pri `isGlobalManagerSelected()` (AC 14).
  - Potom `data-ng-repeat="rule in help.rules"`, každé pravidlo:
    - riadok s nadpisom `{{'EDOCUMENT_MANAGER_RULE'|translate}} {{$index + 1}}` a vpravo `btn btn-circle` `fa-trash-o` (`removeRule($index)`, tooltip `DELETE`);
    - riadok „Organizačné zložky" (`COMPANY_PROFILE_EDIT_USER_ORGANIZATION_DIRECTORY`): `ui-select multiple` + `fa-plus-square` / `fa-minus-square` (`:48-77`);
    - riadok „Druh objektu" (`EDOCUMENT_DOCUMENT_TYPE`): `ui-select multiple` nad `edocumentTypes | filter: {active: true}` + rovnaké tlačidlá (`:79-108` bez `ng-show='isCPS'`);
    - `help-block text-warning` `EDOCUMENT_MANAGER_EMPTY_RULE_HINT` pri `isRuleEmpty(rule)` (AC 3, vzor `:110-115`);
    - oddelenie pravidiel `<hr>`.
  - Pod zoznamom `a.btn.btn-default` `EDOCUMENT_MANAGER_ADD_RULE` (`addRule()`) a pri `hasNoRules()` `help-block text-warning` `EDOCUMENT_MANAGER_NO_RULES_HINT`.
  - Pätička `SAVE` / `CANCEL` (`:119-126`) a `pageSetUp()` (`:127-129`).
- `index.html`: za `edocumentSettings.js` (`:919`) pridať `<script src="scripts/controllers/edocuments/edocumentManagerDialog.js"></script>`.
- **Verifikácia:** JSHint 0. Ručne T3 (pridanie, úprava, odstránenie pravidla, upozornenia).

### F3 — Sekcia v Nastavenia → eDokumenty → Právomoci

- **`views/edocuments/edocumentSettings.html`:** pred `</fieldset>` (`:143`) vložiť kópiu `externalRequestSettings.html:133-183`:
  - popis `EDOCUMENT_MANAGERS_MANAGEMENT` (`col col-3`, `padding-right: 0` ako `:97`);
  - tlačidlo `EDOCUMENT_MANAGER_ADD` (`addOrEditEdocumentManager(undefined)`);
  - tabuľka `COMPANY_PROFILE_SYSTEM_PERMISSIONS_NAME` + prázdny stĺpec;
  - prázdny riadok `EDOCUMENT_MANAGERS_EMPTY_STATE`;
  - `data-ng-repeat="manager in help.edocumentManagers | orderBy:'systemUser.formattedName'"` s `{{manager.systemUser.formattedName}}`, `fa-edit` → `addOrEditEdocumentManager(manager)`, `fa-trash-o` → `deleteEdocumentManager(manager)`.
- **`controllers/edocuments/edocumentSettings.js`:**
  - DI: pridať `'EdocumentManagers'` a `'DialogConfirmer'`;
  - `var reloadEdocumentManagers = function () { EdocumentManagers.loadAll(function afterLoad() { $scope.help.edocumentManagers = EdocumentManagers.getEdocumentManagers().items; }); };`, zavolať pri inicializácii vedľa `reloadObserverTablesData()` (`:353`);
  - `$scope.addOrEditEdocumentManager(manager)`: `$uibModal.open` ako `externalRequestSettings.js:151-164`, `templateUrl` `views/edocuments/edocumentManagerDialog.html`, `controller` `EdocumentManagerDialogController`, `size: 'md'`, `backdrop: 'static'`. `resolve` `edocumentManager` a `assignedUserIds` (`_.map($scope.help.edocumentManagers, 'systemUserId')`), `result.then(reloadEdocumentManagers)`;
  - `$scope.deleteEdocumentManager(manager)`: `DialogConfirmer.confirmDelete(function afterConfirm() { EdocumentManagers.delete(manager.id, reloadEdocumentManagers); })`.
- Ukladanie celej karty (`save`) sa nemení. Priradenie sa ukladá hneď v dialógu, rovnako ako zodpovedné osoby.
- **Verifikácia:** JSHint `edocumentSettings.js` ≤ **14**. Ručne T3.

### F4 — Práva k dokumentu v detaile (`controllers/edocuments/editEdocument.js`)

- Nová súkromná funkcia (pri `isDeleteDisabled`, `:811`):

```js
// Server-computed: the current user manages this edocument (global manager or matching rule)
var isCurrentUserManager = function () {
	return !!($scope.edocument && $scope.edocument.currentUserIsManager);
};
```
- `$rootScope.isEdocumentManager()` → `isCurrentUserManager()` na `:812, :913, :919, :924, :930, :987, :991, :995, :1001, :1006, :1016, :1378`. Ostatné časti podmienok (`isSystemAdmin`, `isEdocumentOwner`, `isArchive`…) ostávajú.
- Nový dokument (`:303-315`) nemá príznak. Tvorca je vlastník (`$rootScope.isEdocumentOwner = true`, `:311`), takže sa jeho správanie nemení.
- **Verifikácia:** `grep -n "isEdocumentManager" editEdocument.js` nenájde nič. JSHint ≤ **51**.

### F5 — Presmerovanie do Office a dialóg aktivity

- `controllers/edocuments/editEdocumentRedirectController.js:79`: `$rootScope.isEdocumentManager()` → `($scope.edocument && $scope.edocument.currentUserIsManager)`. JSHint ≤ **5**.
- `views/edocuments/addActivityToEdocument.html:101`: `$root.isEdocumentManager()` → `edocument.currentUserIsManager`. `$scope.edocument` je dokument z detailu (`addActivityToEdocument.js:54`).

### F6 — Zoznam eDokumentov (`directives/edocumentsTable.js`, `views/directives/edocumentsTable.html`)

- `edocumentsTable.js`:
  - `:131` `if (!$rootScope.isEdocumentManager())` → `if (!edocument.currentUserIsManager)`;
  - `:141` `!$rootScope.isEdocumentManager()` → `!edocument.currentUserIsManager`;
  - `:379` `if($rootScope.isEdocumentManager())` → `if (edocument.currentUserIsManager)`.
- `edocumentsTable.html:93, :105, :120, :242, :297`: `data-ng-disabled="!$root.isEdocumentManager()"` → `data-ng-disabled="!edocument.currentUserIsManager"`. Komentované riadky (Z15) sa nemenia.
- **Verifikácia:** JSHint ≤ **51**. `grep -n "isEdocumentManager" directives/edocumentsTable.js views/directives/edocumentsTable.html` nájde len komentované riadky.

### F7 — Preklady (`scripts.no.min/langs/sk.js`, `en.js`)

- Pridať pred záverečný `"":""` (koniec súboru) v oboch súboroch. Kľúče sú anglické, hodnoty návrh (**O8**):

| Kľúč | sk | en |
|---|---|---|
| `EDOCUMENT_MANAGERS_MANAGEMENT` | Osoba zodpovedná za správu | Persons responsible for management |
| `EDOCUMENT_MANAGER_ADD` | Pridať správcu | Add manager |
| `EDOCUMENT_MANAGERS_EMPTY_STATE` | Žiadni správcovia eDokumentov | No eDocument managers |
| `EDOCUMENT_MANAGER_ADD_DIALOG_TITLE` | Pridať správcu eDokumentov | Add eDocument manager |
| `EDOCUMENT_MANAGER_EDIT_DIALOG_TITLE` | Zmeniť správcu eDokumentov | Edit eDocument manager |
| `EDOCUMENT_MANAGER_RULE` | Pravidlo | Rule |
| `EDOCUMENT_MANAGER_ADD_RULE` | Pridať pravidlo | Add rule |
| `EDOCUMENT_MANAGER_EMPTY_RULE_HINT` | Pravidlo bez organizačných zložiek a druhov objektu nesprístupní žiadne eDokumenty. | A rule without organization units and object types grants access to no eDocuments. |
| `EDOCUMENT_MANAGER_NO_RULES_HINT` | Bez pravidiel táto osoba nespravuje žiadne eDokumenty. | Without rules this person manages no eDocuments. |
| `EDOCUMENT_MANAGER_GLOBAL_MANAGER_WARNING` | Používateľ má na karte zaškrtnuté „Správca eDokumentov“, preto spravuje všetky eDokumenty bez ohľadu na pravidlá. | The user has "eDocument manager" checked on the user card and manages all eDocuments regardless of the rules. |

- Existujúce kľúče sa použijú znova: `COMPANY_PROFILE_EDIT_USER_ORGANIZATION_DIRECTORY`, `EDOCUMENT_DOCUMENT_TYPE`, `EDIT_ADMIN_USER_PERSON`, `SEARCH_MIN_3_CHARS`, `ADD_ALL`, `REMOVE_ALL`, `COMPANY_PROFILE_SYSTEM_PERMISSIONS_NAME`, `EDIT`, `DELETE`, `SAVE`, `CANCEL`, `CLOSE_DIALOG`.
- **Verifikácia:** `node -e "require('./app/scripts.no.min/langs/sk.js')"` sa nedá použiť, lebo súbor je objektový literál. Stačí overiť, že JSHint / prehliadač nehlási syntaktickú chybu a kľúče sa v UI preložia.

### F8 — Lint a záverečná kontrola klienta

- `node node_modules/jshint/bin/jshint --config .jshintrc`:
  - zmenené súbory: `editEdocument.js` ≤ 51, `edocumentsTable.js` ≤ 51, `editEdocumentRedirectController.js` ≤ 5, `edocumentSettings.js` ≤ 14;
  - nové súbory: 0.
- Karma/Jasmine sa nepíše ani nespúšťa. Karma 0.12 na súčasnom Node nebeží (`docs/codebase/TESTING.md`, rovnako ako EP-13704 a EP-13612).
- `grep -rn "isEdocumentManager" app/scripts app/views` nájde len globálne miesta zo Z15 a komentované riadky.
- `git diff --stat` = súbory zo sekcie 0.

---

## 5. Verifikácia

- **V1 Dáta na test** (lokálna DB, pred testom):
  - 2 organizačné zložky A, B a podriadená A1;
  - 2 druhy objektu X, Y;
  - eDokumenty (A, X), (A, Y), (B, X), (A1, X) od rôznych autorov;
  - 1 cudzí koncept (A, X);
  - používateľ S bez checkboxu, ktorý nie je vlastník ani pozorovateľ týchto dokumentov.
- **V2 Build a testy:** B11 (`mvn package`, `mvn test`) a F8 (JSHint). Po nasadení cez Network:
  - `GET sc/edocument/{id}` má `currentUserIsManager`;
  - `POST sc/edocumentManager/query` vráti strom podľa §2.1.
- **V3 Ručný test:** zoznam nižšie. Pred testom vygenerovať checklist skillom `acceptance-test-checklist`.
- **V4 Review:** `code-reviewer-backend` a `code-reviewer-frontend`, oba len na čítanie. Review kontroluje hlavne:
  - každé miesto zo Z1/Z2 je nahradené;
  - sémantika B4 = B5 (in-memory vs SQL);
  - export dostáva viditeľné ID, nie filter rozsahu;
  - `persistence.xml` a `ApplicationConfig.java`.

### Testy (proporčne k zmene)

| Test | Čo overiť | Očakávanie |
|---|---|---|
| T1 | Správca S s pravidlami: (A), potom (X), potom (A + X), potom (A) + (Y). Raz aj s jedným prázdnym pravidlom. | Zoznam má presne dokumenty v rozsahu: A1 sa nezahrnie, prázdne pravidlo nepridá nič. Cudzí koncept sa nezobrazí. |
| T2 | S v rozsahu: uloží hlavičku (detail aj inline v zozname), pridá a zmaže aktivitu, nahrá a zmaže súbor, zruší dokument. S mimo rozsahu: priamy `GET sc/edocument/{id}` a `POST sc/edocument/{id}`. | V rozsahu všetko prejde. Mimo rozsahu 403 a v UI sú akcie zakázané. |
| T3 | Admin v Nastavenia → eDokumenty → Právomoci pridá S, upraví pravidlá, odoberie pravidlo a zmaže priradenie. Potom pridá používateľa so zaškrtnutým checkboxom. | Tabuľka a dialóg vyzerajú ako Externé požiadavky. Upozornenie pri prázdnom pravidle a pri používateľovi s checkboxom sa zobrazí, uloženie prejde. Globálny správca vidí všetko aj s pravidlami. |
| T4 | Export z eDokumentov: ako S (bez checkboxu, cez API alebo dočasne ako globálny správca, **O2**), ako globálny správca a ako admin (aj „Exportovať všetko"). | S dostane len svoj rozsah. Nikto nedostane cudzí koncept. `exportToExcelAll` ako ne-admin vráti 403. |
| T5 | S bez checkboxu cez API: `POST sc/edocumentTemplate`, `POST sc/edocumentCommentingSettings/bulkUpdate`, `DELETE sc/edocumentApprovalSettings/{id}` | 403, nie 500. Globálny správca to v UI urobí ako doteraz. |
| T6 | Regresia: správca kontraktov bez práv k eDokumentom v cudzom eDokumente. Vlastník založí eDokument, spustí pripomienkovanie, pripomienkujúci otvorí detail a pridá komentár. | Správca kontraktov už nemá práva navyše (AC 17). Bežný tok vlastníka a pripomienkujúceho funguje ako predtým. eZmluvy sa nezmenili. |

## 6. Poradie krokov a paralelizmus

- **Backend a frontend môžu ísť paralelne**, kontrakt je v sekcii 2. Pred nasadením servera klient funguje bez práv správcu pre konkrétny dokument (`currentUserIsManager` je `undefined`). Testovať treba až spolu.
- **Server:**
  - B1 → B2 → B3 (dáta a CRUD) → B4 → B5 → B6 (rozsah, zoznam, detail);
  - B7, B8, B9, B10 sú nezávislé, B7 a B10 menia ten istý súbor, preto za sebou;
  - B11 na konci.
- **Klient:** F1 → F2 → F3 (nastavenia). F4, F5, F6 súbežne (rôzne súbory), F7 kedykoľvek, F8 na konci.

## 7. Riziká

| # | Riziko | Zmiernenie |
|---|---|---|
| R1 | Kontrola detailu (B6) vráti 403 tomu, kto dokument vidí len inak ako cez zoznam, napr. soft-deleted dokument alebo archivár (`econtractKeeper`), ktorý nie je osobou kroku. Klient filter `isSendToCez` neposiela. | Rovnaké správanie ako EP-13269 pri eZmluvách. Archivár je bežne osobou kroku SendToCez, overiť v T6 s archivárom, ak je na lokálnej DB. |
| R2 | Každá akcia v `EdocumentService` robí navyše dotaz na viditeľnosť a načítanie pravidiel | Malé dotazy nad indexovaným ID. Pravidlá používateľa sú v jednotkách riadkov. |
| R3 | Oprava `FALSE.equals` (Z2): používatelia s `contractManager = null` mohli upravovať a mazať aktivity cudzích dokumentov, po zmene nemôžu | Zámerné (AC 17 / návrh bod 3). Vlastníkov a správcov sa to netýka. |
| R4 | Správcovia kontraktov stratia práva v eDokumentoch (AC 17) | Oznámiť zákazníkovi pri nasadení. Ak treba, admin im dá checkbox alebo pravidlo. |
| R5 | Správca v rozsahu zmení zložku alebo druh dokumentu mimo svojho rozsahu a po uložení k nemu stratí prístup | Vyplýva z pravidiel návrhu, nerieši sa |
| R6 | Zlúčenie (merge) dvojúrovňového stromu s `orphanRemoval` v EclipseLink nemusí zmazať staré deti | B3 verifikácia kontroluje DB po úprave. Záloha: v `update` najprv vyprázdniť `existing.getRules()`, uložiť a potom nastaviť nové. |
| R7 | Klient pri `Edocuments.save` pošle `currentUserIsManager` späť | `@Transient`, neukladá sa. Server ho pri každom čítaní počíta znova, vstupná hodnota sa nikde nečíta. |
| R8 | `EdocumentScheduleService:99` a `OpenTaskService:303` volajú `findAllInternal` | Úlohy sa ďalej filtrujú cez `FILTER_WAITING_FOR_USER` (AND), rozsah ich nerozšíri. Plánovač pri `null` používateľovi padal už predtým (`:739`), B6 nepridáva nové miesto pádu, lebo `getEffectiveManagerRules(null)` vráti `[]`. |
| R9 | Kolízia mien vnorených filtrov pri hľadaní v strome (Z6) | Vlastné mená `managerScope*`. Filter rozsahu nejde do parametrov raw SQL. |
| R10 | Prázdny export pri prázdnom prieniku namiesto doterajšej SQL chyby (Z8) | Zlepšenie, správanie inak ostáva |

## 8. Otvorené otázky

| # | Otázka | Stav / predvolené |
|---|---|---|
| O1 | Je tiket EP-13267 (17 AC) v Jira bez zmeny oproti návrhu? Sedí znenie AC 3 a AC 14 s textami v F7? | **Overené** v hlavnej relácii: AC 1–17 zodpovedajú návrhu. |
| O2 | Má správca s pravidlami (bez checkboxu) vidieť v zozname tlačidlá „Vytvoriť eDokument" a „Export"? Dnes ich ukazuje `shouldDisableEdocumentEdit` (`edocumentsOverview.js:209`) len administrátorovi a globálnemu správcovi. Server by export obmedzil na jeho rozsah. | **Rozhodnuté: Export áno, Vytvoriť bez zmeny.** Správca s priradením (aj bez checkboxu) vidí tlačidlo Export; server mu exportuje jeho viditeľnosť. Server pridá do `currentUser` prechodný príznak `edocumentManagerAssigned` (má priradenie správcu); klient ho použije len pre Export. „Vytvoriť eDokument" ostáva podľa doterajšej podmienky. |
| O3 | `exportToExcelAll`: obmedziť na administrátora aj na serveri a vynechať cudzie koncepty? | **Predvolené: áno** (návrh: „ostáva len pre administrátora", „cudzí koncept skrytý pre každého") |
| O4 | Kontrolovať globálneho správcu aj pri `create`, `update` a `delete` predvolieb, nielen pri `bulkUpdate`? | **Predvolené: áno.** Klient tieto volania používa (Z10) a bez kontroly by bod 4 návrhu nebol vynútený. |
| O5 | Zmazanie a zrušenie dokumentu: má mať administrátor (bez checkboxu) výnimku? | **Predvolené: nie**, zrkadlo klienta (Z3) |
| O6 | Export dnes vynecháva filter pre `getBuyer()` (`:2780`). Pri rovnakej viditeľnosti ako zoznam táto výnimka zmizne. | **Rozhodnuté: zrušiť** (používateľ). Nákupca v exporte vidí to isté ako v zozname. |
| O7 | Pozorovateľ dokumentu, ktorý je zároveň správcom v rozsahu, nesmie nahrávať súbory (`checkIfEditAvailable:1513` kontroluje pozorovateľa ako prvého, platí to aj pre dnešného globálneho správcu) | **Predvolené: bez zmeny** |
| O8 | Texty upozornení a nadpisov (F7) a to, či nové priradenie začína s jedným prázdnym pravidlom | **Predvolené podľa F2/F7.** Potvrdiť s analytikom spolu s O1. |

## 9. Odovzdanie a commity

1. Implementácia podľa krokov (backend `executor-backend`, frontend `executor-frontend`), potom verifikácia podľa sekcie 5 a review `code-reviewer-backend` / `code-reviewer-frontend`.
2. Používateľovi predložiť výsledok `mvn test`, JSHint a checklist T1-T6. **Commit až po jeho potvrdení**, jeden na repozitár, rovnaká správa, bez miešania tiketov:
   - `publicERANET-server` (vetva `feat/EP-13744`, vrátane `2.4.0/db.changelog-EP13267.xml` a `db.changelog-master.xml`): `feat(EP-13267, EP-13276): add edocument manager with rules`
   - `publicERANET-client` (vetva `feat/EP-13744`): `feat(EP-13267, EP-13276): add edocument manager with rules`
3. Nespúšťať `git add` na adresáre `publicERANET-*` z umbrella repozitára. Tento plán sa necommituje bez pokynu.
