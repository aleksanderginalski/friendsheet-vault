---
title: "ISSUE-007 — Odtworzenie i migawka przed zmianą bazy"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-007 — Odtworzenie i migawka przed zmianą bazy

> Kopia, której nikt nie odtworzył, jest obietnicą. To zadanie zamyka etap 1.

## Scope
Odtworzenie pełnej kopii na czystym urządzeniu oraz automatyczna migawka bazy przed każdą zmianą schematu.

## Acceptance Criteria
- [ ] Kopia z prawdziwymi danymi odtworzona na **drugim** urządzeniu (emulator): ten sam odcisk i te same liczby.
- [ ] Przerwane odtworzenie nie rusza danych, które już były w aplikacji.
- [ ] Starsza kopia przechodzi przez zwykłe zmiany bazy; nowsza jest odrzucona z prośbą o aktualizację.
- [ ] Przed zmianą schematu powstaje migawka starej bazy; trzy ostatnie zostają.

## Out of Scope
- Aktualizacja ze sklepu na telefonie → ISSUE-022.

## Technical Notes
- Wzór: `restore_service`, `restore_swap` i migawka z Grobinga.
- **Warunek wyjścia z etapu 1:** to zadanie zamknięte na prawdziwych danych, nie na wymyślonych.
- **Z [[ISSUE-006-backup]] (2026-12-15):** odtworzenie czyta format v1 z [[backup-format]]: `age(gzip(tar))`, `friendsheet.db`, stany dni
  `history/RRRR-MM-DD.db` i `history[]` w manifeście (dzień, schemat, odcisk). Gotowe w kodzie: odszyfrowanie w module `age`, `tar_reader.dart`
  (tylko zwykłe pliki, bezpieczne ścieżki, limit bajtów), `ReadOnlyDatabase` (stan czytany w swojej wersji, bez migracji). Do zrobienia: rozpakowanie
  gzipa przed tarem, odtworzenie **stanu z wybranego dnia** (warunek 3 ISSUE-006 sprawdzony dziś tylko na komputerze), blokada danych wspólna
  z kopią (`DataLock`), znacznik odtworzenia sprawdzany przez kopię w tle (`background_backup.dart` → komentarz), otwarcie pliku: `CopyDocuments`
  czyta pliki, a kanał kopii tylko pisze.
