---
title: "ISSUE-004 — Import z kopii Firebase"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-004 — Import z kopii Firebase

> Najważniejsze zadanie w całym planie. Żadne spotkanie ani żadna notatka nie może zginąć — to pierwszy warunek autora.

## Scope
Aplikacja wczytuje plik pełnej kopii konta i buduje z niego bazę. Import można powtarzać od zera dowolną liczbę razy, aż do ISSUE-023.

## Acceptance Criteria
- [ ] Na prawdziwej kopii z 2026-12-14 liczby po imporcie są równe liczbom z [[RECON]]: spotkania, notatki, osoby, pary, aktywności, tematy
      (także archiwalne), grupy i przypisania.
- [ ] **Porównanie pole po polu** kopii z bazą: zero różnic poza polami pominiętymi w [[ISSUE-003-data-model]].
- [ ] 17 spotkań bez uczestników wchodzi i jest widocznych.
- [ ] Niezgodność zatrzymuje import i zostawia poprzednią bazę nietkniętą; komunikat mówi, czego brakuje.
- [ ] Nieznane pole w pliku jest zgłaszane, nie pomijane po cichu.
- [ ] Drugi import tego samego pliku daje ten sam odcisk danych.
- [ ] Polskie znaki, emoji i puste nazwiska bez zmian (test na wymyślonych danych).

## Out of Scope
- Zdjęcia → ISSUE-018. Ostatni import i przejście → ISSUE-023.

## Technical Notes
- Testy w repo używają **wymyślonej** kopii o tym samym kształcie. Sprawdzenie na prawdziwej uruchamia się lokalnie, a do repo trafia sam
  wynik: zgodne albo nie, bez nazw.
- Skrypty, które zrobiły i porównały kopię 2026-12-14, leżą w folderze kopii, w podfolderze `narzedzia`. Tym samym skryptem powstanie
  świeża kopia w ISSUE-023. Plik źródłowy jest tylko czytany, nigdy zmieniany.
- Po imporcie działa na danych każda funkcja dodana później, więc błąd tutaj wychodzi najdrożej.
- **Z [[ISSUE-003-data-model]] (2026-12-15):**
  - mapa pól, zasady odczytu (brak pola = `null` = pusta lista) i lista pominiętych są w [[data-model]] → *Map*;
  - **dzień spotkania liczy się według polskiego kalendarza (CET/CEST), nigdy według strefy urządzenia.** Emulator chodzi w UTC, a 83
    spotkania różnią się dniem w UTC i w Polsce ([[ADR-002-meeting-day-and-instants]]);
  - `id` nadawane w kolejności `createdAt`, potem `legacy_id` ([[ADR-001-record-identity]]);
  - pary z wzajemnych `partnerId` ([[ADR-003-pair-as-one-record]]);
  - **sprawdzić przed zapisem reguły, których nie pilnuje SQL:** waga z ciągu, nazwa do 50 znaków, dwa poziomy drzewa, osoba w jednej parze;
  - pierwsze otwarcie bazy przez aplikację na Androidzie jest tutaj;
  - na kształt prawdziwej kopii: `dart run tool/copy_shape.dart <plik>` (same nazwy pól i liczby).

## Dependencies
| Dependency | Type | Status |
|---|---|---|
| [[ISSUE-003-data-model]] | technical | draft |
| Kopia danych w drugim miejscu (autor) | non-code | ready |
