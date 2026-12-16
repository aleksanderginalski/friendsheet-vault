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
ISSUE-010 — lista spotkań: szukanie, poprawianie, usuwanie z „Cofnij”. Pierwsze zadanie, które zmienia rekordy z importu — strażnik
ponownego importu nie widzi dziś notatek ani łączy dopisanych do nich ([[ISSUE-009-quick-add]] → *Technical Notes*).

## Recently done
- [[ISSUE-009-quick-add]] (2026-12-16) — „Nowe spotkanie”: wpisywanie z palca z podpowiedziami, para i grupa (G3), notatka na tym samym
  ekranie, jedna transakcja; H2 **11 · 7** wobec 15 · 7. Start z liczbą spotkań, uwagą o kopii (D16) i przypomnieniem; import po wpisie
  z nowej aplikacji odmawia (D4).
- [[ISSUE-008-style]] (2026-12-16) — styl D „Pianka” (w stronę Duolingo) z pikselowymi awatarami jako akcentem (D-014): motyw jasny
  i ciemny, Nunito, przycisk z wargą, tło startu bez mignięcia na czterech ekranach; wytyczne w [[style]].
- [[ISSUE-031-avatar-prototype]] (2026-12-16) — prototyp awatarów znajomych w trzech rundach (LPC, Widelands, własna postać według pomiaru
  osadników z Settlers II); autor: „tak” dla własnej postaci 11 × 19 px z warstwami (D-013). Brief *Should* zmieniony.
- [[ISSUE-030-review-fixes]] (2026-12-15) — drobiazgi z przeglądów ekranów ISSUE-005–007, wydzielone z ISSUE-008: polskie etykiety
  dostępności, bez „Wszystkich tabel”, „dziś” pod datą, twarde spacje, „najnowszy”, łącznik w nazwie pliku.

## Waiting for the author
Nic blokującego. Kopia klucza przesyłania — w BACKLOG → *Non-code — author*, przed ISSUE-022. Dwa pomysły w *Parked* obudzone przez
ISSUE-008 (twarde spacje w komunikatach kopii, etykieta nieaktywnej strzałki) — do decyzji, czy wchodzą do zadania.

## Retro
**1 z 10.** Ostatnie: [[2026-12-16-retro-01]] (po ISSUE-001–008, 030, 031).

## Until the switch (ISSUE-023)
Spotkania wpisuje się **tylko w starej aplikacji**. Nowa dostaje je importem, który można powtarzać. Starej aplikacji nie odinstalowywać.
Nowa aplikacja ma już ekran dodawania, ale spotkanie dodane w niej zatrzymuje następne wczytanie kopii (D4 w [[ISSUE-009-quick-add]]).
