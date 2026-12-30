---
title: "ISSUE-019 — Wspólna historia: osoby, para, grupa, „co najmniej N z M”"
type: issue
stage: 3
priority: MUST
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-019 — Wspólna historia: osoby, para, grupa, „co najmniej N z M”

## Scope
Przed świętami autor wybiera osobę, parę albo grupę i widzi wspólny rok ([[PROJECT_BRIEF]] §3a, krok 5): co robili, co zapisał w notatkach,
zdjęcia i tematy. Reguły z §3c (prototyp z 2026-12-14): „co najmniej N z M”, dla pary i grupy domyślnie wszyscy, powtarzające się spotkania
zwinięte w jedno. Ekran tylko czyta. Do pokazania innym, bez notatek → [[BACKLOG]], ISSUE-020.

## Acceptance Criteria
- [x] 1. Historia otwiera się z osoby, z pary, z grupy i z menu startu; osoby można dobrać i odjąć na miejscu (osoby, para, grupa, szukanie).
- [x] 2. Domyślnie liczą się spotkania, na których byli **wszyscy** wybrani; „co najmniej N z M” wybiera się z listy, która przy każdym N mówi,
      ile to spotkań. Gdy w komplecie nie byli nigdy, ekran sam proponuje największe N, które coś daje.
- [x] 3. Rok po roku (tylko lata ze spotkaniami) albo wszystkie lata naraz; każdy wpis ma dzień, aktywność, notatki w całości, zdjęcia i to,
      kto jeszcze był, a przy N < M — kogo z wybranych zabrakło.
- [x] 4. Spotkania o tej samej nazwie w jednym roku są jednym wpisem („Planszówki · 5 razy”) z notatkami i zdjęciami wszystkich; rozwija się do
      dni. Suma się zgadza: zwinięte i niezwinięte dają tyle spotkań, ile mówi rok.
- [x] 5. Tematy wybranych osób: otwarte i omówione w tym roku; temat pary (dwie kopie, [[ADR-004-pair-topic-as-copies]]) raz.
- [x] 6. Liczby zgodne z niezależnym przeliczeniem prawdziwej kopii: dla każdej osoby, pary i grupy, dla każdego N i roku.
- [x] 7. Ekran niczego nie zapisuje: odcisk danych bez zmian, wczytanie kopii ze starej aplikacji dalej działa.

## Out of Scope
Tryb pokazywania i telewizor (ISSUE-020) · pisanie życzeń (D-005: autor pisze sam) · eksport do pliku · awatary (ISSUE-033) · szukanie słów
w historii (jest na liście spotkań) · statystyki par i grup.

## Technical Notes
- Kształt prawdziwej kopii z 2026-12-19 (same liczby): 1033 spotkania, 303 notatki, **krótkie** (połowa do 19 znaków, najdłuższa 66, zawsze jedna
  linia), ale na jednym spotkaniu nawet 34; ponad 5 notatek ma 12 spotkań. Stąd notatki w całości, a od szóstej „Pokaż wszystkie”.
- **Zwijanie:** po samej nazwie zwija się 80 spotkań w 35 serii; po nazwie bez liczby na końcu („… 1”, „… 2”) — 117 w 40, największa
  seria 21. Usuwanie wszystkich cyfr dałoby jedno spotkanie więcej i myliło „18-tkę” z „30-tką”. Zostaje liczba na końcu.
- **Grupy:** 10 grup, 3–47 osób. Grupy po 14, 16 i 47 osób nigdy nie były w komplecie; piątki — w komplecie 37, 27 i 2 razy. Bez podpowiedzi
  „co najmniej N” te ekrany byłyby puste.
- W kopii jest jedno spotkanie zaplanowane na przyszły rok, więc ekran otwiera się na tym roku, a nie na najnowszym.
- Dane czytane raz przy otwarciu, wybór i rok liczone w pamięci (jak statystyki). Reguły bez Fluttera w `lib/story/story_rules.dart`, bo użyje
  ich bramka na komputerze, a potem MCP (ISSUE-028).

## Implementation plan
> `planning`, 2026-12-30, przebieg bez stopów ([[CURRENT_STATE]] → *Mode*). Stop #1 **odłożony do sesji oceny**. Specyfikacja ekranu:
> [[wspolna-historia]].

### Steps
1. `lib/story/story_rules.dart` (wybór, N z M, lata, zwijanie, najczęstsze aktywności, tematy) i `lib/story/story_data.dart` (jeden odczyt).
2. `lib/app/story_screen.dart`, `lib/app/story_entry.dart` (wpis), `lib/app/story_people_sheet.dart` (wybór osób).
3. Wejścia: `person_screen.dart` (osoba i para), `group_screen.dart`, menu startu; `YearBar` dostaje własny podpis pod rokiem.
4. `tool/story_check.dart`: bramka na prawdziwej kopii — same liczby. Testy reguł, odczytu, ekranu i bramki.

### When the task touches data
Nie dotyka: tylko odczyt. Test sprawdza, że baza po przejściu przez ekran jest taka sama.

### Decisions taken for the author (ISSUE-036)
| Decyzja | Odrzucone | Dlaczego |
|---|---|---|
| Domyślnie „wszyscy”, a przy pustym roku podpowiedź z największym N | od razu największe N, które coś daje | §3c mówi „wszyscy, chyba że autor ustawi inaczej”; N zmieniane po cichu dałoby liczbę, której autor nie wybrał |
| Najnowsze na górze | od stycznia do grudnia, jak opowieść | tak stoją wszystkie listy w aplikacji; w roku w toku na górze jest to, co autor pamięta najsłabiej z „dawno”, i to, co świeże — jednym ruchem palca |
| Zwijanie od dwóch spotkań o tej samej nazwie, bez liczby na końcu, w obrębie roku | zwijanie po aktywności; zwijanie przez lata | ta sama aktywność to nie to samo spotkanie; „Sylwester” co roku to osobne historie |
| Tematy zwinięte do jednego wiersza | rozwinięte od razu | historia jest o tym, co było; tematy są o jedno dotknięcie |
| Wejście z menu ⋮ na starcie | trzeci przycisk w pasku startu | dwa już ledwo się mieszczą przy dużym tekście; dolne zakładki przychodzą z ISSUE-025 |
| Po zmianie osób N wraca do „wszyscy” | N zostaje | „co najmniej 3 z 5” nic nie znaczy przy dwóch osobach |
| Po „Zmień” zostają dotychczasowe osoby, z „Wyczyść” obok | pusty wybór za każdym razem | dobranie jednej osoby do pary to jedno dotknięcie; przy życzeniach dla kilku osób po kolei jest o jedno więcej — pytanie na sesję oceny |
| Wersja „co najmniej 1 z 2” przy parze też jest na liście | tylko „razem” | daje rok obojga naraz, też osobno; nazywa się „spotkania”, nie „wspólne spotkania” |

## Dev report
> `dev`, 2026-12-30.

Zrobione według planu. Reguły w `lib/story/story_rules.dart` nie znają Fluttera ani bazy, więc użyje ich MCP (ISSUE-028). Ekran czyta dziennik
raz i liczy w pamięci. Poza planem: `tool/write_fake_copy.dart --review` — wymyślony dziennik z ośmiu lat (40 osób, 366 spotkań, 266
notatek, seria z numerami, grupa nigdy w komplecie, urodziny wokół wybranego dnia), bo dotychczasowy był za mały, żeby zobaczyć
zwijanie i długie notatki. Posłuży też sesji oceny. Wspólne elementy dostały po jednym polu: `YearBar.caption`, `PickerSheet.about`,
`OverlappingDiscs.size`.

## Verification
> `qa`, 2026-12-30.

| Warunek | Dowód |
|---|---|
| 1 wejścia i wybór osób | `test/app/story_links_test.dart` (osoba, para, grupa, ⋮) · `test/app/story_screen_test.dart` (arkusz, ksywka, para, grupa, „nic nie pasuje”) · emulator |
| 2 wszyscy, „co najmniej N z M”, propozycja N | `test/story/story_rules_test.dart` · testy ekranu, także grupa nigdy w komplecie i komplet tylko w innym roku |
| 3 lata, notatki, zdjęcia, kto jeszcze i kogo zabrakło | testy ekranu · emulator |
| 4 zwijanie, suma się zgadza | testy reguł i ekranu · bramka niżej: 93 zwinięte wpisy, 304 spotkania, nic nie ginie |
| 5 tematy, para raz | testy reguł, odczytu i ekranu · bramka: 561 list |
| 6 liczby zgodne z niezależnym przeliczeniem | bramka niżej |
| 7 niczego nie zapisuje | test przejścia przez cały ekran z odciskiem przed i po · bramka: odcisk jak po imporcie |

- **Bramka na prawdziwej kopii** (`tool/story_check.dart`, same liczby, na tym komputerze), dwa razy. Reguły zapisane drugi raz, najprościej,
  na rekordach kopii: 159 osób, 18 par i 10 grup, każde N i każdy rok — 1983 listy, 23 858 wierszy, **0 niezgodnych**; tak samo lata, lista N,
  rok otwarcia, najczęstsze aktywności i tematy. Odciski `a27902c2d1f15ef1` (2026-12-14) i `1777218283f21b48` (2026-12-19), jak w każdej
  bramce; pliki źródłowe bez zmian. 4 z 10 grup nigdy nie były w komplecie.
- `flutter test`: 1140 przeszło · `flutter analyze`: czysto · `dart format`: bez zmian · wydanie: bez `INTERNET` (`aapt`).
- **Emulator:** jasny, ciemny, 200 % przy 360 dp. Poprawione przed przeglądem: data powtarzana przy każdej notatce tego samego dnia · tytuł
  paska malejący przez „Zmień” przy dużym tekście · ramka czytnika obejmująca cały wpis zamiast wiersza. Log emulatora: 0 trafień na 201
  wymyślonych nazw i notatek.
- **Przegląd `ui`** (osobny agent, bez historii): nic nie blokowało, 14 uwag, poprawionych 12 — [[wspolna-historia]] → *Review*.
- Stop #1 i stop #2: **odłożone do sesji oceny** ([[ISSUE-036-review-session]]).
