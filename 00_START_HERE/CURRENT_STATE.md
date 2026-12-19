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
**ISSUE-022** — instalacja z Google Play (testy wewnętrzne): baza otwiera się na telefonie, aktualizacja zachowuje dane; przed ISSUE-018
z decyzji autora przy retro ([[2026-12-19-retro-02]], R7). Przed startem kopia klucza przesyłania (*Waiting* niżej). Potem ISSUE-035 —
tytuł paska 22 sp. Potem ISSUE-018 — zdjęcia z folderu; przed planem decyzja z D1 [[ISSUE-017-photos]] (wiersz ISSUE-018 w BACKLOG).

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
- **Kopia klucza przesyłania i haseł** w zaszyfrowanym miejscu, poza komputerem (BACKLOG → *Non-code — author*; README kodu → *Podpis
  wydania*) — warunek startu ISSUE-022, czyli następnego zadania. Budzi się, gdy autor powie „zrobione”. Od 2026-12-19.
- W *Parked* dwa pomysły obudzone przez ISSUE-008 — twarde spacje w komunikatach kopii i etykieta nieaktywnej strzałki: decyzja przy planie
  ISSUE-022 (te same ekrany na telefonie).

## Retro
**0 z 10.** Ostatnie: [[2026-12-19-retro-02]] (po ISSUE-009–017, 034; R5–R9). Wcześniej: [[2026-12-16-retro-01]].

## Until the switch (ISSUE-023)
Spotkania, notatki, osoby (także ksywki i daty urodzin), pary, grupy, aktywności **oraz tematy do rozmowy** wpisuje się i poprawia **tylko
w starej aplikacji**. Nowa dostaje je importem, który można powtarzać. Starej aplikacji nie odinstalowywać. **Każda zmiana zapisana
w nowej aplikacji zatrzymuje następne wczytanie kopii** (D4, od [[ISSUE-009-quick-add]]); zmiana cofnięta „Cofnij” zmianą nie jest. Start,
ekran osoby i ekran grupy mówią to jednym zdaniem: „wpisuj i poprawiaj wszystko w starej aplikacji” (D5); ekran aktywności tego zdania nie
ma. Po ISSUE-022 nowa aplikacja będzie na telefonie autora — od tej chwili to zdanie nie jest teorią. **Wyjątki** (jedyna lista do
poprawiania, [[2026-12-19-retro-02]] R6): statystyki tylko czytają, więc wczytania nie zatrzymują ([[ISSUE-016-statistics]]) · **zdjęcia**
([[ISSUE-017-photos]], D1 = a) dodaje się tylko w nowej — stara ich nie ma — a mimo to zdjęcie przy prawdziwym spotkaniu albo osobie
zatrzymuje wczytanie; przestaje po usunięciu zdjęcia, gdy sprzątanie zabierze jego plik (przed następną kopią albo przy starcie).
