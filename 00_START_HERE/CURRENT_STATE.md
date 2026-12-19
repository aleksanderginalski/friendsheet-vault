---
title: "Friendsheet — Current State"
type: meta
status: active
created: 2026-12-14
updated: 2026-12-19
---

# Current State

> Jedyne miejsce, które mówi, co jest w toku. Krótkie i zmienne.

## Maturity stage
MVP.

## In progress
Nic.

## Next
**Retro 2** (licznik 10 z 10) — w następnej sesji, przed kolejnym zadaniem. Potem ISSUE-018 — zdjęcia z folderu na komputerze ze spisem;
przed planem decyzja z D1 [[ISSUE-017-photos]]: zdjęcie w nowej aplikacji zatrzymuje wczytanie kopii, więc paczka z folderu po ostatnim
imporcie (ISSUE-023) albo inaczej — wiersz ISSUE-018 w BACKLOG. Tam też linia o przeliczeniu `import.json` przy pierwszej migracji.

## Recently done
- [[ISSUE-017-photos]] (2026-12-19) — zdjęcia przy spotkaniu i osobie: systemowe okno wyboru bez uprawnień, kopia 2048 px bez EXIF
  ([[ADR-005-photo-access-copy-and-consistency]]), sekcja pod notatkami (M1), na osobie własne i „Ze spotkań” (Z-b), wiersz przy „Nowym
  spotkaniu” (N-a), podgląd na cały ekran (zawsze ciemny), usuwanie z „Cofnij”, sprzątanie plików bez wiersza. Bez migracji schematu.
  Krok 0: kopia z 243 wymyślonymi zdjęciami 187 MB; odcisk zdjęć liczony natywnie (decyzja autora). Prawdziwa kopia: 1186 zdjęć, każde
  usunięcie z „Cofnij” — ten sam odcisk; odtworzenie na drugim emulatorze — ten sam odcisk.
- [[ISSUE-016-statistics]] (2026-12-19) — statystyki: trzy karty starej aplikacji (zakres urósł decyzją autora 2026-12-18) na własnym
  ekranie, „Statystyki” w pasku startu. „Z kim” — ranking osób po sumie wag spotkań, w roku z porównaniem do poprzedniego albo „Łącznie”
  do końca roku, filtr grupy; „Co” — rodziny aktywności z podrzędnymi; „Kto przy” po dotknięciu aktywności. Rok na dole, strzałkami albo
  przeciąganiem; przy zmianie roku wiersze się mijają, a liczby odliczają, jak w starej (runda 2 stopu #2). Tylko odczyt. Prawdziwa kopia:
  te same liczby co stara w każdym roku, 0 niezgodnych, ten sam odcisk. Mapa więzi zapisana jako ISSUE-025 (D-015).
- [[ISSUE-015-topics]] (2026-12-18) — tematy do rozmowy: sekcja na ekranie osoby pod urodzinami (dopisanie z „kiedy wrócić”, poprawka,
  odhaczenie, powrót z omówionych, usuwanie z „Cofnij”), pytanie „Omówiliście któryś temat?” po zapisie spotkania (D2 = Q-a; w prawdziwym
  dzienniku padłoby po 195 z 205 spotkań z ostatniego roku — autor: zostaje), temat pary jako dwie kopie ([[ADR-004-pair-topic-as-copies]]):
  łączenie z „Połącz tematy”, rozłączenie z podziałem jak w starej. Bramka na prawdziwej kopii: 141 tematów, 144 rozłączenia, 195 pytań —
  ten sam odcisk.
- [[ISSUE-014-activities]] (2026-12-18) — aktywności: drzewo w dwóch poziomach z szukaniem (start → ⋮ → „Aktywności”), dodawanie
  i poprawka nazwy, ikony i nadrzędnej, scalanie z podsumowaniem i „Cofnij”, usuwanie tylko aktywności bez spotkań i podrzędnych (D1 = a).
  Ikony zamiast liter przy aktywnościach (52 klucze starej), 12 kolorów, podrzędne w kolorze nadrzędnej (K-b); ikona grupy z importu
  i do wyboru przy poprawce grupy. Bramka na prawdziwej kopii: 112 scaleń i 1 usunięcie przywrócone — ten sam odcisk; nieznanych kluczy
  ikon 0. 13 nadrzędnych przy 12 kolorach — dwie rodziny mają ten sam kolor.

## Waiting for the author
Nic blokującego. Kopia klucza przesyłania — w BACKLOG → *Non-code — author*, przed ISSUE-022. W *Parked* dwa pomysły obudzone przez
ISSUE-008: twarde spacje w komunikatach kopii (komunikaty odmowy importu zrobione w ISSUE-010, reszta czeka) i etykieta nieaktywnej
strzałki — do decyzji, czy wchodzą do zadania.

## Retro
**10 z 10** — retro przed kolejnym zadaniem (po ISSUE-009–017, 034). Ostatnie: [[2026-12-16-retro-01]] (po ISSUE-001–008, 030, 031).

## Until the switch (ISSUE-023)
Spotkania, notatki, osoby (także ksywki i daty urodzin), pary, grupy, aktywności **oraz tematy do rozmowy** wpisuje się i poprawia **tylko
w starej aplikacji**. Nowa dostaje je importem, który można powtarzać. Starej aplikacji nie odinstalowywać. Każda zmiana w nowej aplikacji —
spotkanie, notatka albo osoba dodana, poprawiona albo usunięta, ksywka, data urodzin, para połączona albo rozłączona, grupa założona,
poprawiona (także jej ikona) albo usunięta, ktoś dodany do grupy albo z niej zabrany, aktywność dodana, poprawiona, połączona z inną
albo usunięta, temat dopisany, poprawiony, odhaczony (także w pytaniu po spotkaniu), przywrócony albo usunięty — zatrzymuje następne
wczytanie kopii (D4 w [[ISSUE-009-quick-add]], [[ISSUE-010-meeting-list]], [[ISSUE-011-notes]], [[ISSUE-012-persons]],
[[ISSUE-013-pairs-groups]], [[ISSUE-014-activities]], [[ISSUE-015-topics]]); zmiana cofnięta „Cofnij” zmianą nie jest. Start, ekran osoby
i ekran grupy mówią to jednym zdaniem: „wpisuj i poprawiaj wszystko w starej aplikacji” (D5); ekran aktywności tego zdania nie ma.
Statystyki tylko czytają, więc wczytania nie zatrzymują ([[ISSUE-016-statistics]]). **Zdjęcia** ([[ISSUE-017-photos]], D1 = a) dodaje się
tylko w nowej — stara ich nie ma — ale zdjęcie przy prawdziwym spotkaniu albo osobie też zatrzymuje wczytanie kopii; przestaje po usunięciu
zdjęcia, gdy sprzątanie zabierze jego plik (przed następną kopią albo przy starcie).
