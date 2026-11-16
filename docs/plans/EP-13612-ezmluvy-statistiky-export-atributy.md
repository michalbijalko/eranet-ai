# EP-13612 — eZmluvy: doplnenie atribútov do Štatistík a do exportu

**Story / Dev:** EP-13612 / EP-13751 · **Epik:** EP-13744 · **Poradie v epiku:** 2. (po EP-13269)

## Rozhodnutia z brainstormingu

- Atribúty sa dopĺňajú ako **stĺpce**, nie ako filtre.
  - Štatistiky: nové premenné vo „Voľbe premenných“.
  - Export z eZmlúv: nové stĺpce v Exceli.
  - AC o filtrovaní (3–7, 9, 12–16, 20) treba s analytikom prepísať na stĺpce.
- **Proces/Stav/…:** všetky kroky danej aktivity pod sebou v jednej bunke, vo formáte `meno – stav – dátum`.
- **„Zazmluvnená suma s DPH“** sa v Štatistikách premenuje na **„Hodnota zmluvy s DPH“**, podľa popisu v detaile eZmluvy. Duplikát sa nepridáva.
- **Zaškrtávacie polia** (Zmluva bez finančného plnenia, EŠIF zmluva, Dotačné výzvy) sú nastavenia administrátora (`econtract_checkboxes`), nie polia v kóde.
  - Každé aktívne pole bude **samostatná dynamická premenná** s hodnotou Áno/Nie.
  - Musí fungovať aj v exporte Štatistík do Excelu.
- **SQL injection v exporte z eZmlúv** (`findAllInternalForExcel`) sa opraví **v tomto tikete** (rozhodnutie používateľa).
  - Všetky dotazy s hodnotou od používateľa pôjdu cez `PreparedStatement` s parametrami.
- **„Začiatok účinnosti“** = `signingDatetime`. Toto pole má v detaile eZmluvy popis „Začiatok účinnosti“.

## A) Štatistiky — premenné nad eZmluvami

Stav kódu:
- premenné sú v `StatisticsService.initializeEcontractFieldList`;
- typ `StatisticsField` sa skladá z `identificator` (enum), `column` alebo `sqlQuery` a `readableName`;
- popisy na klientovi sú v codebooku `statisticsField` podľa identifikátora.

| # | Premenná | Zdroj |
|---|---|---|
| 1 | Organizácia | spoločnosť vlastníka (`econtract_to_company`, domain 0) |
| 2 | Vlastník | `econtract_owner` → mená, každé na samostatnom riadku |
| 3 | Nadriadený zamestnanec | `senior_director` → meno |
| 4 | Číslo zmluvy z centrálnej evidencie | `original_file_number` |
| 5 | Typ / Druh zmluvy | `agreement_type_1` → `econtract_type.name` |
| 6 | CRZ link | `crz_link` |
| 7 | Hodnota zmluvy s DPH | existujúca `sum_with_vat`, len sa premenuje |
| 8 | Kapitálové/bežné výdavky | `capex_opex` (preložená hodnota) + `capex_value` / `opex_value` |
| 9 | Rozpočtová položka | `budget_item` |
| 10 | Zmluva pre VO | existujúca; oprava SQL (`WHERE ecp.id IN (#)` → `ec.id`) |
| 11 | Dátum archivácie | `deadline_datetime` aktivity „Archivované v CEZ“ |
| 12 | Lehota archivácie | `deadline_archiving`, alebo „Neobmedzene“ (`deadline_archiving_indefinite`) |
| 13–15 | Zaškrtávacie polia | dynamicky, jedna premenná za každé aktívne pole, Áno/Nie |
| 16 | Anotácia | `annotation` |
| 17 | Stav | stav zmluvy rovnako ako v zozname eZmlúv (vrátane „posledná aktivita“) |
| 18 | Proces – Vytvoril | `creation_author_id` + `creation_datetime` |
| 19 | Proces – Pripomienkovanie | kroky aktivít typu Commenting |
| 20 | Proces – Schvaľovanie | kroky aktivít typu FinalApproval |
| 21 | Proces – Odoslaná do CEZ | kroky aktivít typu SendToCez |

- **Viacriadkové bunky:** tabuľka už má `white-space: pre-line`. Pre Excel treba overiť zalamovanie textu.
- **Dynamické premenné:** `StatisticsField` dostane voliteľný textový kľúč (predvolene `identificator.name()`).
  - Pole zo zaškrtávacích polí bude mať kľúč `econtractCheckbox_<id>` a popis z názvu poľa.
  - Zoznam premenných eZmlúv sa doplní o kategóriu zaškrtávacích polí, ktorá sa zostaví z DB pri každom načítaní.
  - Ostatné domény Štatistík zostávajú bez zmeny.
  - Klient použije popis z codebooku, a ak ho nenájde, `readableName` zo servera.
  - Export Štatistík do Excelu berie hlavičku z `readableName`.
- **Oprávnenia (AC 21):** nové premenné nemenia, ktoré zmluvy sa v Štatistikách zobrazia. Prístup k modulu je obmedzený rolou (administrátor, pozorovateľ, správca štatistík), rovnako ako doteraz.

## B) Export z eZmlúv — 10 nových stĺpcov

Pridajú sa **na koniec**, za dynamické stĺpce zaškrtávacích polí. Existujúce stĺpce si ponechajú poradie (AC 19).

| # | Stĺpec | Zdroj |
|---|---|---|
| 1 | Organizačná zložka | `organization_directory_id` → názov |
| 2 | Nadriadený zamestnanec | `senior_director` → meno |
| 3 | Začiatok účinnosti | `signing_datetime` |
| 4 | CRZ link | `crz_link` |
| 5 | Hodnota zmluvy s DPH | `agreement_sum_with_vat` |
| 6 | Rozpočtová položka | `budget_item` |
| 7 | Zmluva viazaná na | hodnota číselníka; pri „Iné“ text `contract_bound_to_other` |
| 8 | Zmluva pre VO | `econtract_procurement_contract.name` |
| 9 | Anotácia | `annotation` |
| 10 | Poznámka | `note` |

### Oprava SQL injection
- `findAllInternalForExcel`: každý dotaz, do ktorého ide hodnota filtra, sa prepíše na `PreparedStatement`.
  - Pri `LIKE` sa `%` pridá k parametru.
  - Pri `IN (…)` sa vygeneruje zodpovedajúci počet `?`.
- Výsledok exportu pri rovnakých filtroch musí byť rovnaký ako pred zmenou (AC 18).

## Mimo rozsahu — známe medzery
- Export ignoruje filter „Začiatok účinnosti“ (`signingDatetime`) zo zoznamu.
- Filter v exporte, ktorý nič nenájde, sa pri prieniku zahodí a export vráti viac zmlúv.
- Filter Aktívna/Neaktívna s oboma hodnotami vytvorí prázdny `WHERE` (chyba SQL). Prázdny zoznam organizačných zložiek vytvorí `IN ()`.
- Ostatné služby majú ďalších ~47 volaní `createStatement()`. Audit SQL injection je samostatná úloha.
- Štatistiky eZmlúv nefiltrujú podľa oprávnení používateľa, prístup obmedzuje len rola. Tento stav sa nemení.
- Filter roka v Štatistikách eZmlúv je nedokončený: `procurementIdsByYear` sa nenapĺňa.

## Testovanie (proporčne k zmene)
1. Štatistiky – Zmluvy:
   - report so všetkými novými premennými, vrátane dynamických zaškrtávacích polí;
   - hodnoty sedia s detailom eZmluvy na 2–3 zmluvách;
   - export reportu do Excelu má správne hlavičky a viacriadkové bunky.
2. Existujúci report Štatistík (eZmluvy a jedna iná doména) funguje bez zmeny.
3. Export z eZmlúv:
   - 10 nových stĺpcov na konci;
   - existujúce stĺpce sú bez zmeny;
   - filtre vrátia rovnaké zmluvy ako predtým;
   - apostrof vo filtri nespôsobí chybu a pokus o injection nemá efekt.
