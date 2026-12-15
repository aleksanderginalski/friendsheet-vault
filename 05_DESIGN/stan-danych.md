---
screen: "Stan danych"
tasks: ["[[ISSUE-005-data-state-screen]]"]
journey-step: "n/a — ekran techniczny spoza ścieżki z PROJECT_BRIEF §3a; pilnuje, żeby dane przeżyły (§1) i żeby import przed przejściem dało się sprawdzić (Architecture: import wielokrotny)"
mockup: "makieta-stan-danych.html w katalogu tymczasowym sesji `ui`, 2026-12-15 (poza repo, nietrwała)"
updated: 2026-12-15
---

# Stan danych — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (następne: [[ISSUE-006-backup]], [[ISSUE-007-restore]]).
> Prawdą o ekranie jest ten plik; makieta to podgląd. Wzór: ekran „Stan danych” Grobinga (`grobing-code/lib/app/data_state_screen.dart`).

## Purpose
Na tym ekranie autor sam sprawdza, czy aplikacja ma wszystkie dane. Widzi liczby, wersję bazy, odcisk danych i datę ostatniej kopii. Stąd też wczytuje kopię
pierwszej wersji i zaraz potem widzi liczby z pliku obok liczb w aplikacji.

## Navigation
- **Wejście:** menu ⋮ w górnym pasku ekranu startowego → „Stan danych” (D1 = A, autor 2026-12-15).
- **Powrót:** strzałka w pasku albo systemowe „wstecz” prowadzi na ekran startowy. **W trakcie wczytywania kopii „wstecz” nie działa** (D7).
- **Okno wyboru pliku** jest systemowym oknem Androida „Otwórz”, bez wtyczki, jak `documents.dart` Grobinga. Zamknięcie okna bez wyboru wraca na ekran bez
  zmian i bez komunikatu.
- **Niezapisany wpis:** n/a. Ekran nic nie wpisuje.

## Elements in order
Kolejność sekcji jest kolejnością z *Scope* zadania: liczby, wersja bazy, odcisk, ostatnia kopia. Na końcu wczytanie kopii.

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| 1 | Pasek: „Stan danych” i strzałka wstecz | pasek | wstecz | — | — | Grobing |
| 2 | Nagłówek „Dane w aplikacji” | tekst | — | — | — | — |
| 3 | Osiem liczb w kolejności z warunku: Spotkania · Notatki · Osoby · Pary · Aktywności · Tematy · Grupy · Zdjęcia. Etykieta po lewej, liczba po prawej. Każda liczba to liczba wierszy tabeli (`meetings`, `notes`, `persons`, `pairs`, `activities`, `topics`, `friend_groups`, `media`) z tego samego odczytu co odcisk (`readDataState`) | lista | — | 0 przy pustej bazie | — | warunek 1 |
| 4 | Wersja bazy (`PRAGMA user_version`) | wiersz | — | 1 | — | Scope |
| 5 | Odcisk danych: pierwsze 16 znaków, krój o stałej szerokości. Pod nim zdanie: „Ten sam odcisk znaczy te same dane — co do litery i co do zdjęcia.” | wiersz i tekst | — | — | — | warunek 2, Scope · zdanie = decyzja projektowa |
| 6 | „Wszystkie tabele”, zwinięte. Po rozwinięciu: 15 tabel pod polskimi nazwami i „Pliki zdjęć”. Tabela spoza listy pojawia się na końcu pod nazwą techniczną (wzór Grobinga) | lista rozwijana | dotknięcie rozwija i zwija | zwinięte | — | decyzja D2 |
| 7 | Nagłówek „Kopia zapasowa”; wiersz „Ostatnia udana kopia”: `RRRR-MM-DD GG:MM` w czasie telefonu albo „jeszcze nie było”. Przy świeżej kopii drobny dopisek („dziś”, „wczoraj”, „N dni temu”) | wiersz | — | „jeszcze nie było” (do [[ISSUE-006-backup]] zawsze) | — | warunek 4 |
| 8 | **Uwaga**: kontener z ikoną ostrzeżenia, słowo „Uwaga:” i zdanie. Brak kopii: „kopii jeszcze nie było. Dane w aplikacji nie mają kopii poza telefonem.” Kopia starsza niż 7 dni: „ostatnia kopia ma N dni. Zmiany z tego czasu nie mają kopii poza telefonem.” | tekst | — | widoczna, gdy kopii nie ma albo minęło więcej niż 7 × 24 h | — | warunek 4 · „brak kopii” = decyzja D3 |
| 9 | Nagłówek „Kopia z pierwszej wersji” i zdanie: „Wczytanie zastępuje dane w aplikacji zawartością pliku kopii. Plik się nie zmienia. Przerwane wczytywanie zostawia dane takie, jakie były.” | tekst | — | — | — | Scope (D1 z [[ISSUE-004-import]]) · zdanie opisuje transakcję z ISSUE-004 |
| 10 | Przycisk „Wczytaj kopię”, wypełniony, na całą szerokość | przycisk | otwiera okno „Otwórz” | aktywny; nieaktywny przy błędzie odczytu bazy | — | Scope |
| 11 | W trakcie wczytywania wskaźnik i „Wczytuję kopię…” w miejscu przycisku | stan | — | — | — | Scope |
| 12 | **Wynik** pod przyciskiem; ekran sam przewija się do niego. Zawiera: wniosek z ikoną · nazwę i rozmiar pliku · czas wczytywania · tabelę „w pliku” obok „w aplikacji” z 17 liczbami kontrolnymi (`controlCountLabels`, w ich kolejności). Wiersz z różnicą dostaje znak ≠. Przy odmowie lista problemów stoi nad tabelą, a tabela pojawia się tylko wtedy, gdy plik dało się odczytać. Tekst tabeli ma kolor panelu. Wynik widać do wyjścia z ekranu albo do wybrania następnego pliku (D6) | panel | — | ukryty | — | warunek 3 · czas: *Technical Notes* zadania · plik: decyzja D5 · trwałość: decyzja D6 |

**Teksty wyniku:**
- **Sukces:** „✓ Kopia wczytana — 17 z 17 liczb zgodnych”.
- **Odmowa:** „Nie wczytano — dane w aplikacji bez zmian”. Pod spodem problemy z `ImportReport.problems`, każdy jako „komunikat — N razy” (przy N = 1 bez
  dopisku). Kolumna tabeli ma wtedy nagłówek „w aplikacji (bez zmian)”. Komunikaty nie zawierają wartości z pliku, co gwarantuje
  [[ISSUE-004-import]] (warunek 4). Gdy plik nie przeszedł sprawdzenia, zamiast tabeli stoi: „Plik nie przeszedł sprawdzenia, więc liczb
  z pliku nie ma.” Błąd odczytu pliku (brak dostępu, plik zniknął, plik za duży) ma ten sam wniosek, a jego komunikat jest jedynym
  problemem. **2026-12-15 (przegląd ISSUE-005).**
- **Błąd w trakcie wczytywania:** „Wczytywanie przerwane błędem”, pod spodem „Liczby wyżej pokazują, co jest teraz w aplikacji.” i typ
  błędu, bez treści.

## States
| Stan | Co widać |
|---|---|
| pusty (pierwsze uruchomienie) | osiem zer, wersja 1, odcisk pustej bazy, uwaga „kopii jeszcze nie było”, aktywny przycisk „Wczytaj kopię” |
| typowy (po wczytaniu) | nowe liczby i nowy odcisk; pod przyciskiem wynik „17 z 17 liczb zgodnych” z tabelą |
| odczyt (wejście na ekran) | wskaźnik w miejscu sekcji „Dane w aplikacji”, dopóki trwa liczenie odcisku |
| wczytywanie | wskaźnik i „Wczytuję kopię…” w miejscu przycisku; liczby wyżej bez zmian aż do końca; strzałka wstecz wygaszona, „wstecz” nie działa |
| odmowa | panel w kolorze uwagi z ikoną, wniosek, pełna lista problemów bez skracania; tabela tylko wtedy, gdy plik dało się odczytać. Liczby wyżej bez zmian |
| błąd w trakcie wczytywania | panel w kolorze uwagi z ikoną: „Wczytywanie przerwane błędem”, nazwa i rozmiar pliku, zdanie „Liczby wyżej pokazują, co jest teraz w aplikacji.” i typ błędu, bez treści. Ekran czyta stan od nowa. Nie obiecuje „bez zmian”, bo nie wie, w którym miejscu przyszedł błąd; dane są albo stare, albo nowe w całości (jedna transakcja z ISSUE-004). **2026-12-15 (przegląd ISSUE-005):** stan dodany przez `dev`, specyfikacja go nie miała |
| skrajny | **lista problemów** (np. 30 nieznanych pól) w całości, a ekran się przewija · **długa nazwa pliku** łamie się na dwie linie · **tekst powiększony do 200 %**: etykiety się łamią, liczby nie; **odcisk** też nie: gdy nie mieści się obok etykiety, stoi pod nią w jednej linii (2026-12-15: przy 200 % łamał się 13 + 3, a odcisk porównuje się znak po znaku) · **tabela wyniku** zostaje tabelą trzech kolumn, dopóki najdłuższe słowo etykiety mieści się obok kolumn liczb (pomiar przy bieżącym powiększeniu). Gdy nie, każdy wiersz ma etykietę, a pod nią „w pliku X · w aplikacji Y”; para „etykieta liczba” nigdy się nie rozdziela. **2026-12-15 (przegląd ISSUE-005):** przy 200 % kolumny liczb zostawiały etykietom ok. 1/3 szerokości i słowa łamały się w środku („aktywnoś/ci”), więc założenie, że trzy kolumny zmieszczą się w 360 dp, nie wytrzymało pomiaru · **liczby pięciocyfrowe** bez skracania |
| błąd odczytu bazy | zamiast sekcji „Dane w aplikacji”: „Nie udało się odczytać danych” i komunikat techniczny. Przycisk „Wczytaj kopię” jest nieaktywny, bo ekran nie umie pokazać, co wczytanie by zastąpiło |
| zamknięte okno wyboru | ekran bez zmian, bez komunikatu |
| drugie dotknięcie „Wczytaj kopię”, zanim okno systemu zasłoni ekran | nic się nie dzieje i wygląd się nie zmienia. **2026-12-15 (przegląd ISSUE-005, U4):** wcześniej drugie dotknięcie dawało odmowę „okno wyboru pliku jest już otwarte”, która zostawała po zamknięciu okna |
| tryb ciemny | te same role kolorów z motywu ciemnego, a kontrast zmierzony niżej. Telefon decyduje o trybie (`ThemeMode.system`, jak dziś) |
| tryb pokazywania | n/a. Ekran nie pokazuje notatek, imion ani nazw, a komunikaty importu nie zawierają wartości z pliku. Tryb pokazywania przyjdzie dopiero w ISSUE-020 |

## Sketch
```
┌────────────────────────────────────┐
│ ←  Stan danych                     │
│                                    │
│ Dane w aplikacji                   │
│ Spotkania                       48 │
│ Notatki                         21 │
│ Osoby                           15 │
│ Pary                             2 │
│ Aktywności                       9 │
│ Tematy                           6 │
│ Grupy                            2 │
│ Zdjęcia                          0 │
│ ────────────────────────────────── │
│ Wersja bazy                      1 │
│ Odcisk danych     3f9c0b7e5a12d4c8 │
│ Ten sam odcisk znaczy te same dane │
│ Wszystkie tabele                 ⌄ │
│ ────────────────────────────────── │
│ Kopia zapasowa                     │
│ Ostatnia udana kopia  jeszcze nie… │
│ ┌────────────────────────────────┐ │
│ │ ⚠ Uwaga: kopii jeszcze nie było│ │
│ └────────────────────────────────┘ │
│ ────────────────────────────────── │
│ Kopia z pierwszej wersji           │
│ Wczytanie zastępuje dane…          │
│ (        Wczytaj kopię           ) │
│ ┌────────────────────────────────┐ │
│ │ ✓ Kopia wczytana — 17 z 17     │ │
│ │ kopia-wymyslona.json · 42 kB   │ │
│ │            w pliku  w aplikacji│ │
│ │ spotkania       48          48 │ │
│ │ …                              │ │
│ └────────────────────────────────┘ │
└────────────────────────────────────┘
```

## Taps
n/a — to ekran do oglądania. Dla porządku wczytanie kopii: ⋮ → „Stan danych” → „Wczytaj kopię” → plik w oknie systemu. To 4 dotknięcia plus nawigacja
po folderach okna. Do ISSUE-023 autor robi to kilka razy, więc nie dotyczy tego miara H2.

## Style rules applied
**Domyślny Material 3 Fluttera 3.41.1.** `ThemeData` jest bez własnych kolorów, jak dziś w `friendsheet_app.dart`. Własne wytyczne przyjdą z ISSUE-008, więc
nowych tokenów nie ma. Role:

| Rola | Gdzie |
|---|---|
| `onSurface` na `surface` | liczby, tytuł |
| `onSurfaceVariant` na `surface` | etykiety, zdania pomocnicze |
| `primary` | nagłówki sekcji |
| `errorContainer` / `onErrorContainer` | uwaga o kopii, panel odmowy. **Kolor nie jest jedynym nośnikiem:** ikona i słowo „Uwaga:” albo „Nie wczytano” |
| `FilledButton` (`primary` / `onPrimary`) | „Wczytaj kopię” |
| `surfaceContainer` | panel wyniku po sukcesie |
| krój `monospace` | odcisk |

**Kontrast** policzony z tokenów SDK (`theme_data.dart` → `_colorSchemeLightM3`, `_colorSchemeDarkM3`) 2026-12-15, wzór [WCAG 2.2](https://www.w3.org/TR/WCAG22/):

| Para | Jasny | Ciemny |
|---|---|---|
| `onSurface` / `surface` | 16,23:1 | 14,35:1 |
| `onSurfaceVariant` / `surface` | 8,88:1 | 10,91:1 |
| `onErrorContainer` / `errorContainer` (tekst i ikona uwagi) | 7,17:1 | 7,17:1 |
| `onPrimary` / `primary` (przycisk) | 6,44:1 | 7,71:1 |
| `primary` / `surface` (nagłówki sekcji) | 6,12:1 | 10,91:1 |
| `onSurface` / `surfaceContainer` (panel wyniku) | 14,85:1 | 12,57:1 |
| `onSurfaceVariant` / `surfaceContainer` | 8,13:1 | 9,56:1 |

Wszystkie pary przekraczają 4,5:1. **Cele dotyku** ≥ 48 dp ([Android](https://developer.android.com/guide/topics/ui/accessibility/apps)) mają przycisk,
nagłówek „Wszystkie tabele”, pozycja menu i strzałka wstecz. Zapewnia to domyślne `MaterialTapTargetSize.padded`. Przegląd `ui` przed stopem #2 liczy kontrast
z `Theme.of(context).colorScheme` uruchomionej aplikacji, a nie z tej tabeli.

## Criteria → element
| Warunek | Element | Jak widać spełnienie |
|---|---|---|
| 1 Liczby: spotkania, notatki, osoby, pary, aktywności, tematy, grupy, zdjęcia | #3 | osiem wierszy w kolejności z warunku, każdy z liczbą wierszy swojej tabeli |
| 2 Odcisk ten sam przy dwóch odczytach, zmienia się po zmianie jednej notatki | #5 | dwa wejścia na ekran pokazują ten sam odcisk; po zmianie jednej notatki (test) ekran pokazuje inny |
| 3 Po imporcie „w pliku” obok „w aplikacji” | #12 | tabela dwóch kolumn z 17 liczbami kontrolnymi zaraz po wczytaniu |
| 4 Data ostatniej udanej kopii, przy starszej niż 7 dni wyraźna uwaga | #7, #8 | data albo „jeszcze nie było”; uwaga w kolorze, z ikoną i słowem „Uwaga:”, przy braku kopii i po 7 × 24 h |
| Scope: przycisk, wybór pliku, komunikat importu | #9–#12 | przycisk otwiera okno systemu, wskaźnik w trakcie, wynik albo odmowa z problemami |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| D2 | „Wszystkie tabele” zwinięte pod ośmioma liczbami | Odcisk liczy 15 tabel i pliki zdjęć. Gdy odcisk na telefonie i na komputerze się nie zgadza (kopia [[ISSUE-006-backup]], odtworzenie [[ISSUE-007-restore]]), trzeba zobaczyć, w której tabeli. Zwinięte, bo na co dzień liczy się osiem liczb | nikt nie rozwinie listy do zamknięcia ISSUE-007 → usunąć |
| D3 | Brak kopii daje tę samą uwagę co kopia starsza niż 7 dni. „Starsza niż 7 dni” to więcej niż 7 × 24 h od chwili kopii, bez względu na strefę | Brak kopii to najgorszy przypadek warunku 4. Zmęczenie alarmem nie grozi: aplikacja trafi na telefon autora w ISSUE-022, a kopia przyjdzie wcześniej, w ISSUE-006 | autor uzna uwagę za szum przy stopie #2 |
| D4 | **Bez okna „czy na pewno?”** przed wczytaniem | Okno wyboru pliku już jest świadomym krokiem, a jego zamknięcie nic nie robi. Import jest „wszystko albo nic” i odmawia, gdy w aplikacji jest coś, czego plik nie odtworzy ([[ISSUE-004-import]]). Do przejścia wszystko w aplikacji da się odtworzyć z pliku | ISSUE-009: wpisy zrobione w nowej aplikacji; wtedy tamto zadanie decyduje o ponownym imporcie |
| D5 | Wynik pokazuje nazwę i rozmiar pliku oraz czas wczytywania | Nazwa: autor może mieć kilka kopii i widzi, którą wczytał. Czas: *Technical Notes* zadania każą zmierzyć czas importu prawdziwej kopii, a na telefonie (ISSUE-022) autor zobaczy go bez logów | — (tanie); znika razem z przyciskiem po przejściu |
| D6 | Wynik żyje do wyjścia z ekranu i nigdzie się nie zapisuje | Zapis wymagałby nowej tabeli, czyli zmiany schematu (stop danych), dla czegoś oglądanego raz. Liczby w aplikacji zostają w sekcji #3. **2026-12-15 (przegląd ISSUE-005):** wynik znika w chwili wybrania następnego pliku, a nie po imporcie. Pod „Wczytuję kopię…” opisywałby dane, które właśnie się zmieniają. Zamknięte okno go zostawia | autor zechce wrócić do wyniku później → razem z ustawieniami kopii w ISSUE-006 |
| D7 | „Wstecz” nie działa w trakcie wczytywania | Wynik nie może przepaść niewidziany. Przerwanie przez zabicie aplikacji zostaje bezpieczne (transakcja) | zmierzony czas powyżej ok. 10 s → potrzebny postęp z etapami |
| D8 | Bez przycisku „Odśwież” (Grobing go ma) | Dane zmieniają się tylko przez wczytanie z tego ekranu, po którym ekran czyta się sam. Drugi odczyt (warunek 2) to ponowne wejście | ISSUE-006: kopia w tle zmienia datę przy otwartym ekranie |
| D9 | Przycisk „Wczytaj kopię” także w wydaniu ze sklepu | Do przejścia autor wczytuje kopię na swoim telefonie. Po przejściu przycisk znika, a decyzję podejmuje ISSUE-023 | — |
| D10 | **Bez przycisku „wymyślone dane”** w wersji testowej (Grobing ma kilka). Zrzuty i stop #2 dostają wymyśloną kopię wgraną na emulator i wczytaną przez to samo okno wyboru | Sprawdza całą drogę autora (okno, wczytanie, wynik), a nie skrót obok niej | `qa` nie umie wgrać pliku do folderu widocznego w oknie → wtedy przycisk tylko w wersji testowej |

## Open
Brak. **D1 rozstrzygnięte przez autora 2026-12-15 na stopie #1 [[ISSUE-005-data-state-screen]]: wariant (A)** — menu ⋮ na ekranie startowym.

Rozważane warianty:
- **D1 — wejście na ekran:**
  - **(A) — rekomendacja:** ekran startowy zostaje taki jak dziś, a w pasku dochodzi menu ⋮ z pozycją „Stan danych”. To 2 dotknięcia do rzadkiego ekranu. Gdy
    ISSUE-009 da ekranowi startowemu spotkania, menu zostaje na swoim miejscu: w Material 3 menu górnego paska trzyma działania drugorzędne
    ([top app bar](https://m3.material.io/components/top-app-bar/guidelines)).
  - **(B):** aplikacja otwiera się od razu na „Stanie danych”, a ISSUE-009 przenosi go potem do menu. To 0 dotknięć dziś i przeprowadzka później.
