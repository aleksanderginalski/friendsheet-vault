---
title: "Friendsheet — Current State"
type: meta
status: active
created: 2026-12-14
updated: 2026-12-16
---

# Current State

> Jedyne miejsce, które mówi, co jest w toku. Krótkie i zmienne.

## Maturity stage
MVP.

## In progress
Nic.

## Next
ISSUE-034 — zrzuty w README z wymyślonymi osobami: wyjątek dla obrazów w jednym folderze `friendsheet-code` w strażniku danych,
`.gitignore` i testach strażnika (D5 z [[ISSUE-009-quick-add]] — osobne zadanie po ISSUE-010, bo zmiana strażnika idzie z własnym commitem).

## Recently done
- [[ISSUE-010-meeting-list]] (2026-12-16) — lista spotkań na starcie z szukaniem po nazwie i osobie (spotkanie sprzed lat w 3 · 2),
  szczegóły, poprawianie (tylko zmienione części), usuwanie z oknem i „Cofnij” 4 s. Wczytanie kopii odmawia po każdej zmianie zrobionej
  tutaj (D4 = a, `import.json`). Bramka na prawdziwej kopii: 1029 usunięć i „Cofnij” — ten sam odcisk.
- [[ISSUE-009-quick-add]] (2026-12-16) — „Nowe spotkanie”: wpisywanie z palca z podpowiedziami, para i grupa (G3), notatka na tym samym
  ekranie, jedna transakcja; H2 **11 · 7** wobec 15 · 7. Start z liczbą spotkań, uwagą o kopii (D16) i przypomnieniem; import po wpisie
  z nowej aplikacji odmawia (D4).
- [[ISSUE-008-style]] (2026-12-16) — styl D „Pianka” (w stronę Duolingo) z pikselowymi awatarami jako akcentem (D-014): motyw jasny
  i ciemny, Nunito, przycisk z wargą, tło startu bez mignięcia na czterech ekranach; wytyczne w [[style]].
- [[ISSUE-031-avatar-prototype]] (2026-12-16) — prototyp awatarów znajomych w trzech rundach (LPC, Widelands, własna postać według pomiaru
  osadników z Settlers II); autor: „tak” dla własnej postaci 11 × 19 px z warstwami (D-013). Brief *Should* zmieniony.

## Waiting for the author
Nic blokującego. Kopia klucza przesyłania — w BACKLOG → *Non-code — author*, przed ISSUE-022. W *Parked* dwa pomysły obudzone przez
ISSUE-008: twarde spacje w komunikatach kopii (komunikaty odmowy importu zrobione w ISSUE-010, reszta czeka) i etykieta nieaktywnej
strzałki — do decyzji, czy wchodzą do zadania.

## Retro
**2 z 10.** Ostatnie: [[2026-12-16-retro-01]] (po ISSUE-001–008, 030, 031).

## Until the switch (ISSUE-023)
Spotkania wpisuje się **i poprawia tylko w starej aplikacji**. Nowa dostaje je importem, który można powtarzać. Starej aplikacji nie
odinstalowywać. Każda zmiana w nowej aplikacji — nowe spotkanie, poprawka, usunięcie — zatrzymuje następne wczytanie kopii (D4 w
[[ISSUE-009-quick-add]] i [[ISSUE-010-meeting-list]]); usunięcie cofnięte „Cofnij” zmianą nie jest.
