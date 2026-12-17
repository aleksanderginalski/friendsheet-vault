---
title: "Friendsheet — Current State"
type: meta
status: active
created: 2026-12-14
updated: 2026-12-17
---

# Current State

> Jedyne miejsce, które mówi, co jest w toku. Krótkie i zmienne.

## Maturity stage
MVP.

## In progress
Nic.

## Next
ISSUE-012 — osoby: lista, szczegóły, ksywki, urodziny. Zmienia ekrany, więc łańcuch zaczyna `planning` (plik zadania), potem `ui`.

## Recently done
- [[ISSUE-011-notes]] (2026-12-17) — notatki później: „Dopisz” w wierszu listy przy spotkaniach bez notatki z 7 dni (2 · 1 od otwarcia
  aplikacji, stara 4 · 1), arkusz dopisywania i poprawiania, usuwanie z oknem i „Cofnij” 4 s. Bramka na prawdziwej kopii: 286 notatek
  usuniętych i przywróconych — ten sam odcisk.
- [[ISSUE-034-readme-screenshots]] (2026-12-17) — README kodu pokazuje trzy zrzuty z emulatora na wymyślonym dzienniku (`--showcase`);
  drugi wyjątek strażnika danych: tylko PNG 540 × 1200 w `friendsheet-code/docs/screenshots/` (D3). Zrzut startu nie ma jeszcze „Dopisz”.
- [[ISSUE-010-meeting-list]] (2026-12-16) — lista spotkań na starcie z szukaniem po nazwie i osobie, szczegóły, poprawianie, usuwanie
  z „Cofnij”. Wczytanie kopii odmawia po każdej zmianie zrobionej tutaj (D4 = a, `import.json`).
- [[ISSUE-009-quick-add]] (2026-12-16) — „Nowe spotkanie”: wpisywanie z palca, para i grupa, notatka na tym samym ekranie; H2 **11 · 7**
  wobec 15 · 7.

## Waiting for the author
Nic blokującego. Kopia klucza przesyłania — w BACKLOG → *Non-code — author*, przed ISSUE-022. W *Parked* dwa pomysły obudzone przez
ISSUE-008: twarde spacje w komunikatach kopii (komunikaty odmowy importu zrobione w ISSUE-010, reszta czeka) i etykieta nieaktywnej
strzałki — do decyzji, czy wchodzą do zadania.

## Retro
**4 z 10.** Ostatnie: [[2026-12-16-retro-01]] (po ISSUE-001–008, 030, 031).

## Until the switch (ISSUE-023)
Spotkania **i notatki** wpisuje się i poprawia **tylko w starej aplikacji**. Nowa dostaje je importem, który można powtarzać. Starej
aplikacji nie odinstalowywać. Każda zmiana w nowej aplikacji — nowe spotkanie, poprawka, usunięcie, notatka dopisana, poprawiona albo
usunięta — zatrzymuje następne wczytanie kopii (D4 w [[ISSUE-009-quick-add]], [[ISSUE-010-meeting-list]], [[ISSUE-011-notes]]); usunięcie
cofnięte „Cofnij” zmianą nie jest.
