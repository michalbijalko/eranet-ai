# EP-13566 — Externé požiadavky: atribút „Finančný limit pre podlimitnú zákazku"

**Story:** EP-13566 · **Dev:** EP-13567 · **Test:** EP-13568 · **Epic:** EP-11645
**Commit prefix:** `feat(EP-13566, EP-13567): ...`

## Zámer

Do modulu Externé požiadavky pribudne nový **povinný** číselníkový atribút
„Finančný limit pre podlimitnú zákazku" s hodnotami **Podľa smernice / Podľa ZVO**,
a sprístupní sa aj v module Štatistiky (ako ostatné atribúty externej požiadavky).

## Rozhodnutia (odsúhlasené 2026-12-16)

- **Pomenovanie (EN):** pole/property/Identificator `financialLimitSubThreshold`,
  stĺpec `financial_limit_sub_threshold`; hodnoty `BY_DIRECTIVE = 0` („Podľa smernice"),
  `BY_ZVO = 1` („Podľa ZVO").
- **Lokalizácia:** prekladové kľúče v `sk.js` / `en.js` / `hr.js` (English-only pravidlo).
  `hr` dostane slovenskú hodnotu ako fallback, kým nebude chorvátsky preklad.
- **Povinnosť natvrdo:** `ng-required='true'` + pole vždy viditeľné — NIE cez serverový
  config `requiredAttribute`/`showAttribute`. Povinnosť sa nedá vypnúť v nastaveniach (AC3).
- **Entita bez `@NotNull`:** staré záznamy ostávajú `null` (migrácia nedopĺňa; serverová
  validácia povinnosti je mimo rozsahu). Vynútenie je klientske cez `mainForm.$invalid`.
- **Štatistiky:** atribút do oboch builderov (legacy aj CPS), číselníkový preklad hodnoty,
  prázdna hodnota → prázdna bunka.

## Implementácia — podľa súborov

### Server (`publicERANET-server`, `poseidon-test`)
1. `dto/ExternalRequest.java` — konštanty `FINANCIAL_LIMIT_SUB_THRESHOLD_BY_DIRECTIVE/_BY_ZVO`,
   `PROPERTY_NAME_FINANCIAL_LIMIT_SUB_THRESHOLD = "financialLimitSubThreshold"`,
   `@Column(name="financial_limit_sub_threshold") private Short financialLimitSubThreshold;`
   + getter/setter. Bez `@NotNull`.
2. `service/CodebookService.java` — mapa `{0:"Podľa smernice", 1:"Podľa ZVO"}` cez
   `shortCodebook.put(getFullName(ENTITY_NAME, PROPERTY_NAME_...), map)`.
3. `serialization/dto/StatisticsField.java` — `Identificator.financialLimitSubThreshold`
   (názov == property name — nutné pre číselníkový preklad).
4. `service/StatisticsService.java` — `.column("financial_limit_sub_threshold")` do
   `initializeExternalRequestFieldList()` aj `initializeExternalRequestCpsFieldList()`;
   `case financialLimitSubThreshold:` v `getFormattedValue` →
   `codebookService.translate("ExternalRequest." + identificator, value.toString())`.
5. Liquibase: nový `src/main/sql/2.6.0/db.changelog-EP13566.xml`
   (author `m.bijalko`, `TINYINT UNSIGNED` nullable, s `rollback`) + `<include>` na koniec
   `db.changelog-master.xml`. Len pridanie stĺpca, žiadne INSERTy.

### Klient (`publicERANET-client`, `poseidon-test`)
6. `service/codebook.js` — `EXTERNAL_REQUEST_FINANCIAL_LIMIT_SUB_THRESHOLD_BY_DIRECTIVE = 0`,
   `..._BY_ZVO = 1`.
7. `service/codebookGenerator.js` — `externalRequestFinancialLimitSubThreshold` options list
   s kľúčmi ako `name` (preklad).
8. `views/planningExternal/editExternalRequestBase.html` — nový `ui-select` riadok **hneď pod
   „Predpokladaná hodnota"** (klon `fundingSource`), ale s `data-ng-required='true'` a vždy
   viditeľný; červená `*`; pod poľom informačný text. `name='financialLimitSubThreshold'`
   v `mainForm`.
9. `scripts.no.min/langs/{sk,en,hr}.js` — kľúče: label, info text, 2 možnosti.
10. Kopírovanie je serverové (duplikuje entitu) — overiť, že copy zahŕňa nový stĺpec.

## Mapovanie AC
- AC1,2,4 → formulár (bod 8) + options (6,7) + info text (9).
- AC3,12,13 → `ng-required='true'` natvrdo + `mainForm.$invalid` gate.
- AC5,6 → väzba na „Štrukturálne fondy" sa NEvynucuje (žiadny watcher, len info text).
- AC7 → stĺpec nullable, migrácia nedopĺňa.
- AC8,9 → štatistiky (body 3,4), prázdne → prázdna bunka automaticky.
- AC11 → umiestnenie pod „Predpokladaná hodnota".
- AC14 → serverové kopírovanie prenesie hodnotu.
- AC10 → ostatné správanie nezmenené (len aditívne zmeny).

## Mimo rozsahu
Stĺpec/filter v zozname požiadaviek, PDF/tlač, história zmien, serverová validácia povinnosti,
spätná migrácia existujúcich záznamov.
