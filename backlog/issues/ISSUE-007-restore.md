---
title: "ISSUE-007 — Odtworzenie i migawka przed zmianą bazy"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-14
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
