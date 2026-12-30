---
title: "ISSUE-035 — Tytuł paska w wielkości titleLarge"
type: issue
stage: 3
priority: SHOULD
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-035 — Tytuł paska w wielkości `titleLarge`

## Scope
Usterka od [[ISSUE-008-style]], znaleziona w przeglądzie `ui` [[ISSUE-016-statistics]]: tytuły ekranów w górnym pasku mają ok. 14 sp zamiast
22 sp ze skali Material 3 ([[style]] → *Typography*). Pierwsze zadanie przebiegu z 2026-12-30 ([[CURRENT_STATE]] → *Mode*).

## Acceptance Criteria
- [x] Tytuł paska ma 22 sp na każdym ekranie z tytułem i rośnie z tekstem telefonu — test na wielkość, w obu trybach.
- [x] Przy 200 % na 360 dp nic się nie ucina i nic nie wchodzi pod przyciski paska.
- [x] Nazwa aktywności do 50 znaków jest cała widoczna na „Kto przy” i „Połącz z inną”.

**Warunek zmieniony w planie:** tabela mówiła „dwuliniowy „Kto przy: …” mieści się w 56 dp”. Zastąpiony trzecim warunkiem — powód niżej.

## Out of Scope
Nazwy osób, grup i spotkań (już są nagłówkami w treści) · odświeżenie zrzutów w README — dopiero po obejrzeniu przez autora
(ISSUE-036).

## Technical Notes
**Przyczyna:** `appBarTheme.titleTextStyle` brał `text.titleLarge` z motywu bazowego, który nie ma jeszcze wielkości — Flutter dokłada skalę
dopiero przy odczycie motywu na ekranie (`ThemeData.localize`), a pasek bierze podany styl bez zmian.

## Implementation plan
> `planning`, 2026-12-30, przebieg bez stopów. Stop #1 **odłożony do sesji oceny** (zgoda autora na wygląd z góry). Nie dotyka danych.

1. `theme.dart`: styl paska z wielkością ze skali (`Typography.material2021().englishLike.titleLarge`).
2. `bar_title.dart`: `BarTitle` — jedna linia, zmniejsza się przy braku miejsca; użyty na wszystkich ekranach ze stałym tytułem.
3. „Kto przy” i „Połącz z inną”: nazwa aktywności jako nagłówek w treści, z kółkiem aktywności.
4. Podgląd zdjęcia (dwie linie): wysokość paska rośnie z tekstem.

### Decisions taken for the author (ISSUE-036)
| Decyzja | Odrzucone | Dlaczego |
|---|---|---|
| Nazwa aktywności schodzi z paska do treści, jako nagłówek 24 sp | „Kto przy: {nazwa}” w dwóch liniach 22 sp | dwie linie zajmują dokładnie 56 dp i ucinają się, gdy tekst telefonu rośnie; na ekranach osoby, grupy i spotkania nazwa też jest w treści |
| Kółko aktywności 56 dp przy nazwie, jak na ekranie grupy | sama nazwa | tytuł 22 sp i nagłówek 24 sp obok siebie wyglądały jak dwa równe nagłówki (przegląd `ui`) |
| „Wybierz, gdzie trafią jej spotkania.” na „Połącz z inną” | „Wybierz aktywność, którą dostaną jej spotkania.” | mieści się w jednej linii na telefonie 360 dp |
| Tytuł, któremu brakuje miejsca, zmniejsza się | wielokropek albo dwie linie | „Aktywno…” mówi mniej niż mniejsze „Aktywności” |

## Dev report
> `dev`, 2026-12-30.

Zrobione według planu: nowe `lib/app/bar_title.dart` (`BarTitle`, `twoLineBarHeight`, `screenHeadline`); `theme.dart`; `BarTitle` na ośmiu
ekranach; nagłówek nazwy na `stats_activity_screen.dart` (także w trakcie liczenia i przy błędzie) i `activity_merge_screen.dart`;
`toolbarHeight` w `photo_viewer_screen.dart`. Po przeglądzie `ui`: `ActivityHeadline` (`activity_icons.dart`) na obu ekranach, a na
„Połącz z inną” nazwa przewija się z listą i zostaje samo pole szukania.

## Verification
> `qa`, 2026-12-30.

| Warunek | Dowód |
|---|---|
| 1 wielkość | `test/app/bar_title_test.dart`: 22 sp przy 100 % w obu trybach z prawdziwym krojem Nunito; test, że każdy tytuł paska to `BarTitle` · zrzuty |
| 2 bez ucinania | test: sześć ekranów przy 200 % na 360 dp · emulator, 200 % i 360 dp: dziesięć ekranów, najmniejszy odstęp od przycisku 22 dp |
| 3 długa nazwa | test: 50 znaków przy 200 % na „Kto przy”; „Połącz z inną” z otwartą klawiaturą zostawia ponad 200 dp na listę |

- `flutter test`: 1046 przeszło · `flutter analyze`: czysto · `dart format`: bez zmian.
- **Emulator** (wymyślony dziennik): jasny, ciemny, 200 % przy 360 dp — dziesięć ekranów z paskiem.
- **Przegląd `ui`** (osobny agent, bez historii): trzy usterki, wszystkie poprawione. (1) Pasek podglądu zdjęcia nie rósł na Androidzie 14+,
  który skaluje duży tekst słabiej niż mały — test używał skali liniowej i tego nie widział; dodany test ze skalą jak w Androidzie.
  (2) „Połącz z inną”: długa nazwa przy 200 % i klawiaturze zostawiała ok. 20 dp na listę. (3) Zdanie pod nazwą większe niż na „Kto przy”.
- Poza zakresem: podpowiedź w polu szukania na „Osobach” ucina się przy 200 % → *Parked*.
- **Nie dotyka danych.** Stop #2: **odłożony do sesji oceny** (ISSUE-036).

**Kroki dla sesji oceny:** (1) „Osoby”, „Statystyki” — tytuł większy. (2) „Statystyki” → „Co” → aktywność: „Kto przy” w pasku, nazwa
z kółkiem pod nim.
