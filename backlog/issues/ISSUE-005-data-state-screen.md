---
title: "ISSUE-005 — Ekran „Stan danych”"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-005 — Ekran „Stan danych"

## Scope
Ekran, na którym autor sam sprawdza, czy ma wszystko: liczby rekordów, wersja bazy, odcisk danych, data ostatniej kopii.
Z niego też wczytuje kopię pierwszej wersji: przycisk, wybór pliku i komunikat importu (decyzja autora D1 w [[ISSUE-004-import]], 2026-12-15).

## Acceptance Criteria
- [ ] Pokazuje liczby: spotkania, notatki, osoby, pary, aktywności, tematy, grupy, zdjęcia.
- [ ] Odcisk danych jest ten sam przy dwóch odczytach i zmienia się po zmianie jednej notatki.
- [ ] Po imporcie widać obok siebie „w pliku" i „w aplikacji".
- [ ] Data ostatniej udanej kopii, a gdy jest starsza niż 7 dni — wyraźna uwaga.

## Out of Scope
- Docelowy wygląd → ISSUE-008. Robienie kopii → [[ISSUE-006-backup]].

## Technical Notes
- Wzór: ekran „Stan danych" i odcisk z Grobinga.
- **Z [[ISSUE-004-import]] (2026-12-15):**
  - **ten ekran dostaje przycisk „wczytaj kopię”** — decyzja autora D1 = (a): wybór pliku bez wtyczki, wzór `documents.dart` Grobinga
    (kanał do systemowego wyboru dokumentu), i komunikat importu. Przechodzi przez `ui`;
  - silnik jest gotowy: `importCopyFile(db, file)` zwraca `ImportReport` z liczbami „w pliku” i „w bazie” (`controlCountLabels`) albo
    z listą problemów bez wartości z danych. Odcisk: `readDataState` (`lib/data/data_state.dart`), definicja Grobinga bez zmian;
  - `main.dart` otwiera bazę przy starcie, ale nie przekazuje jej jeszcze aplikacji — to zrobi ten ekran;
  - **czas importu prawdziwej kopii nie był mierzony** — zmierzyć przy pierwszym imporcie z aplikacji, zanim autor zobaczy ekran.
