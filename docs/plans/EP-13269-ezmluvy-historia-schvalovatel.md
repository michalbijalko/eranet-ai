# EP-13269 — eZmluvy: história dokumentu pre schvaľovateľa a nadriadeného

**Story / Dev:** EP-13269 / EP-13272 · **Epik:** EP-13744 · **Poradie v epiku:** 1. (pred EP-13612, EP-13267, EP-13747)

## Zadanie v skratke

Ikonka „Zobraziť históriu dokumentu“ v detaile eZmluvy má byť dostupná aj schvaľovateľovi a nadriadenému zamestnancovi.
Pravidlo: **prístup k histórii = viditeľnosť eZmluvy**, teda až od spustenia schvaľovania a potom vo všetkých stavoch.
História sa zobrazuje v plnom rozsahu, rovnako ako ju vidí správca kontraktov, teda existujúci dialóg „Archív verzií dokumentu“ bez rozširovania.

## Súčasný stav (zistené v kóde)

- Väčšinu už pokrýva **EP-10922** (commity `bfa21cd17`, `28afdb9db`, sú na `trnavavuc_test` aj `trnavavuc`).
  Podmienka ikonky v `views/econtracts/editEcontract.html` obsahuje `currentUserIsApprovalInAnyStartedStep()`.
  Tá vráti true, ak je používateľ v ľubovoľnom kroku aktivity ZFK (`ECONTRACT_ACTIVITY_FINAL_APPROVAL`).
  Nadriadený je tiež krok (`step.superior`), takže sú pokrytí obaja.
- **Chyba:** funkcia napriek názvu nekontroluje, či je aktivita spustená (AC 3, AC 6).
- **Server:** `EcontractService.loadVersions` nemá žiadnu kontrolu práv, má len `@RolesAllowed(ROLE_NAME_USER)` na triede.
- Viditeľnosť eZmluvy pre schvaľovateľa rieši zoznam: `EcontractDao.getWhere`, predikát `FILTER_USER_ID`.
  Ten zahŕňa používateľa v kroku aktivity, ktorej `approvalStatus != NotStarted`.

## Návrh riešenia

### Klient — `scripts/controllers/econtracts/editEcontract.js`
- Do `currentUserIsApprovalInAnyStartedStep` doplniť podmienku, že aktivita nie je v stave „nezačatá“ (`approvalStatus` ≠ NotStarted).
- Ignorovať kroky so stavom `ECONTRACT_CONFIRMANCE_STEP_CANCELED`.
  `cancelActivity` pri zrušení pridá do aktivity krok so zrušujúcim používateľom (autor, vlastník alebo správca).
  Bez tejto podmienky by autor videl ikonku aj v stave zrušená, čo je v rozpore s AC 8. Zistené pri teste.
- Podmienka nezávisí od stavu eZmluvy, preto ikonka zostáva aj v stavoch schválená, zamietnutá a zrušená (AC 7).
- Autor, pozorovateľ, správca a pripomienkujúci: bez zmeny (AC 8–10).

### Server — `EcontractService`
- Nová metóda `checkIfEcontractVisibleForCurrentUser(econtractId)`:
  - zavolá existujúce `findAllInternal` s filtrom na `id`;
  - ak je výsledok prázdny, zapíše varovanie do logu a vyhodí `WebApplicationException(FORBIDDEN)`;
  - vzor je ako `BaseService.checkIfSupplierWorkWithOwnCompany`.
- Metóda sa volá **len v `loadVersions`**.
- Vďaka tomu sa pri EP-13747 (rozsah správcu kontraktov) kontrola histórie zúži automaticky. To pokrýva AC 16 z EP-13747.

### Mimo rozsahu — známe medzery
- **`getEntityById` (detail eZmluvy) zostáva bez kontroly.** Detail cez `Econtracts.loadById` číta aj modul Plánovanie:
  - interná požiadavka;
  - skupina požiadaviek;
  - prevádzková požiadavka;
  - notifikácie eZmluvy;
  - dodatky.

  Jeho používatelia eZmluvu v zozname bežne nevidia, takže kontrola by im tieto obrazovky rozbila. Riešiť sa dá samostatným endpointom pre Plánovanie.
- `getFile`, `loadFileDescriptions`: používa ich aj Plánovanie (`downloadEcontract.html`).
- `getVersionFile`: pracuje len s UUID uzla v úložisku súborov, bez väzby na eZmluvu.

## Testovanie (AC)

1. Schvaľovateľ aj nadriadený vidia ikonku po spustení schvaľovania (AC 1–3).
2. Dialóg ukazuje všetky verzie vrátane tých spred spustenia schvaľovania (AC 4, 5).
3. Pred spustením schvaľovania:
   - eZmluva nie je v zozname;
   - ikonka sa nezobrazí ani pri priamom otvorení detailu;
   - `loadVersions` vráti 403 (AC 6).
4. Ikonka je dostupná aj v stavoch schválená, zamietnutá a zrušená (AC 7).
5. Regresia, výsledok má byť bez zmeny:
   - autor v stave v schvaľovaní a zrušená;
   - pozorovateľ;
   - správca kontraktov;
   - pripomienkujúci (AC 8–10).
6. Regresia: obrazovky Plánovania s naviazanou eZmluvou fungujú bez zmeny.
