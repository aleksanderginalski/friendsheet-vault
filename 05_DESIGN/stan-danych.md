---
screen: "Stan danych"
tasks: ["[[ISSUE-005-data-state-screen]]", "[[ISSUE-006-backup]]", "[[ISSUE-007-restore]]", "[[ISSUE-018-photos-from-folder]]"]
journey-step: "n/a — ekran techniczny spoza ścieżki z PROJECT_BRIEF §3a; pilnuje, żeby dane przeżyły (§1) i żeby import przed przejściem dało się sprawdzić (Architecture: import wielokrotny)"
mockup: "makieta-stan-danych.html (ISSUE-005), makieta-kopia.html (ISSUE-006) i makieta-odtworzenie.html (ISSUE-007) w katalogu tymczasowym sesji `ui`, 2026-12-15 (poza repo, nietrwałe)"
updated: 2026-12-30
---

# Stan danych — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ostatnio: [[ISSUE-008-style]], 2026-12-16 — styl D: role,
> przyciski z wargą i pomiar w [[style]], *Style rules applied*; wcześniej [[ISSUE-030-review-fixes]] — #6 usunięte, #7 dopisek pod datą,
> polskie etykiety dostępności, twarde spacje).
> **Stałe teksty ekranu (`lib/app/`): twarde spacje po jednoliterowych słowach** („a”, „i”, „o”, „u”, „w”, „z”) — nie zostają na końcu linii
> (2026-12-15, [[ISSUE-030-review-fixes]]). Komunikaty z `lib/backup/` i `lib/import/` jeszcze nie — sprawa w `BACKLOG.md` → *Parked*.
> Prawdą o ekranie jest ten plik; makieta to podgląd. Wzór: ekran „Stan danych” Grobinga (`grobing-code/lib/app/data_state_screen.dart`).

## Purpose
Na tym ekranie autor sam sprawdza, czy aplikacja ma wszystkie dane. Widzi liczby, wersję bazy, odcisk danych i datę ostatniej kopii. Stąd też wczytuje kopię
pierwszej wersji i zaraz potem widzi liczby z pliku obok liczb w aplikacji. Od [[ISSUE-006-backup]] stąd też włącza kopię zapasową, robi ją na żądanie i widzi,
czy ostatnia próba się udała. Od [[ISSUE-007-restore]] tu wraca aplikacja po odtworzeniu z kopii i mówi, co odtworzono (#1a).

## Navigation
- **Wejście:** menu ⋮ w górnym pasku ekranu startowego → „Stan danych” (D1 = A, autor 2026-12-15).
- **Powrót:** strzałka w pasku albo systemowe „wstecz” prowadzi na ekran startowy. **W trakcie wczytywania kopii „wstecz” nie działa** (D7).
- **Okno wyboru pliku** jest systemowym oknem Androida „Otwórz”, bez wtyczki, jak `documents.dart` Grobinga. Zamknięcie okna bez wyboru wraca na ekran bez
  zmian i bez komunikatu.
- **„Skonfiguruj kopię” i „Skonfiguruj kopię od nowa”** prowadzą na [[konfiguracja-kopii]]. Po powrocie ekran czyta sekcję kopii od nowa.
- **Odtworzenie z kopii** ([[ISSUE-007-restore]]) nie ma wejścia na tym ekranie. Jest w menu ⋮ ekranu startowego, pod „Stanem danych” (D17,
  [[odtworzenie]] O2). Po odtworzeniu aplikacja wczytuje się od nowa i otwiera ten ekran z komunikatem #1a; „wstecz” prowadzi na ekran startowy.
- **Niezapisany wpis:** n/a. Ekran nic nie wpisuje.

## Elements in order
Kolejność sekcji jest kolejnością z *Scope* zadania: liczby, wersja bazy, odcisk, ostatnia kopia, wczytanie kopii. Od [[ISSUE-018-photos-from-folder]]
na końcu sekcja „Zdjęcia z komputera”: opis w [[paczka-z-komputera]] (K1, K7).

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| 1 | Pasek: „Stan danych” i strzałka wstecz | pasek | wstecz | — | — | Grobing |
| 1a | **Komunikat po odtworzeniu** ([[ISSUE-007-restore]]): panel nad sekcją „Dane w aplikacji”, tylko po wejściu z [[odtworzenie]]. Po sukcesie panel jak wynik wczytania (#12) z ikoną ✓, po błędzie za punktem zatwierdzenia panel w kolorze uwagi z ikoną. Teksty niżej. Żyje do wyjścia z ekranu | panel | — | ukryty | — | Grobing (`notice`) · [[odtworzenie]] O7 |
| 2 | Nagłówek „Dane w aplikacji” | tekst | — | — | — | — |
| 3 | Osiem liczb w kolejności z warunku: Spotkania · Notatki · Osoby · Pary · Aktywności · Tematy · Grupy · Zdjęcia. Etykieta po lewej, liczba po prawej. Każda liczba to liczba wierszy tabeli (`meetings`, `notes`, `persons`, `pairs`, `activities`, `topics`, `friend_groups`, `media`) z tego samego odczytu co odcisk (`readDataState`) | lista | — | 0 przy pustej bazie | — | warunek 1 |
| 4 | Wersja bazy (`PRAGMA user_version`) | wiersz | — | 1 | — | Scope |
| 5 | Odcisk danych: pierwsze 16 znaków, krój o stałej szerokości. Pod nim zdanie: „Ten sam odcisk znaczy te same dane — co do litery i co do zdjęcia.” | wiersz i tekst | — | — | — | warunek 2, Scope · zdanie = decyzja projektowa |
| 6 | ~~„Wszystkie tabele”~~ — **usunięte 2026-12-15** ([[ISSUE-030-review-fixes]], D2: przy żadnym odtworzeniu nie była potrzebna). Odcisk dalej liczy 15 tabel i pliki zdjęć | — | — | — | — | decyzja D2 |
| 7 | Nagłówek „Kopia zapasowa”; wiersz „Ostatnia udana kopia”: `RRRR-MM-DD GG:MM` w czasie telefonu albo „jeszcze nie było”. Po kopii zrobionej w tle dopisek „(w tle)” przy dacie. Przy świeżej kopii drobny dopisek („dziś”, „wczoraj”, „N dni temu”) **pod datą, wyrównany do prawej** — należy do wartości, nie do etykiety (2026-12-15, [[ISSUE-030-review-fixes]]; jak [[odtworzenie]] #13) | wiersz | — | „jeszcze nie było” | — | warunek 4 · „(w tle)”: Grobing, warunek 1 [[ISSUE-006-backup]] |
| 7a | Wiersz „Stany bazy w kopii”: „N dni, od RRRR-MM-DD” — ile dziennych stanów ma ostatnia udana kopia i z którego dnia jest najstarszy. Tylko po pierwszej udanej kopii | wiersz | — | ukryty | — | decyzja D12 · warunek 2 [[ISSUE-006-backup]] |
| 7b | Dwa zdania pomocnicze, tylko przy skonfigurowanej kopii: „Kopia jest zapisana w Dysku na telefonie. Do chmury wysyła ją aplikacja Dysk — Friendsheet nie widzi, kiedy.” · „Kopia w tle: <termin z planu>; dokładny termin wyznacza Android.” | tekst | — | ukryte | — | Grobing (ADR-004, SPIKE-003) · brief *Bez dostępu do internetu* · decyzja D15 |
| 8 | **Uwaga**: jeden kontener z ikoną ostrzeżenia, słowem „Uwaga:” i zdaniami jedno pod drugim, w tej kolejności. (1) **Nieudana próba**, gdy ostatnia próba jest późniejsza niż ostatnia udana kopia: „ostatnia próba kopii (RRRR-MM-DD GG:MM) nie powiodła się: <powód>” — powód z listy *Komunikaty nieudanej kopii*. (2) **Wiek**: brak kopii: „kopii jeszcze nie było. Dane w aplikacji nie mają kopii poza telefonem.” Kopia starsza niż 7 dni: „ostatnia kopia ma N dni. Zmiany z tego czasu nie mają kopii poza telefonem.” | tekst | — | widoczna, gdy jest zdanie (1) albo (2) | — | warunek 4 · warunek 5 [[ISSUE-006-backup]] · „brak kopii” = D3 · jeden kontener = D13 |
| 8a | Przycisk „Skonfiguruj kopię”, obrysowany, na całą szerokość, pod uwagą. Tylko gdy kopia nie jest skonfigurowana | przycisk | otwiera [[konfiguracja-kopii]] | — | — | decyzja K1 z [[konfiguracja-kopii]] |
| 8b | Przycisk „Zrób kopię teraz”, obrysowany, na całą szerokość. Tylko przy skonfigurowanej kopii. W trakcie: wskaźnik i „Robię kopię…” w miejscu przycisku | przycisk | robi kopię; wynik pojawia się w #7, #7a albo #8 | — | — | Grobing · decyzja D14 |
| 8c | Przycisk tekstowy „Skonfiguruj kopię od nowa”. Tylko przy skonfigurowanej kopii | przycisk | otwiera [[konfiguracja-kopii]] z uwagą o nowym kluczu | — | — | Grobing · komunikaty błędów do niego odsyłają |
| 8d | Komunikat pod #8b, gdy kopia nie mogła ruszyć, choć nie jest nieudana („Kopia już trwa.”): tekst w kolorze `error`, do następnego dotknięcia albo wyjścia. **2026-12-15 (przegląd ISSUE-006):** w praktyce to „Trwa kopia w tle — spróbuj za chwilę.”, gdy blokadę trzyma kopia w tle; „Kopia już trwa.” jest z ekranu prawie nieosiągalne, bo przycisk zamienia się we wskaźnik | tekst | — | ukryty | — | decyzja D13 |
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
- **Kopia zapasowa w toku** ([[ISSUE-006-backup]]): wczytanie i kopia nie idą naraz. Gdy w chwili wczytania trwa kopia w tle, wynik to odmowa
  z jedynym problemem „Trwa kopia w tle — spróbuj za chwilę.” (tekst Grobinga). Nazwa pliku jest w panelu tylko wtedy, gdy plik już wybrano.

**Teksty komunikatu po odtworzeniu (#1a)** ([[ISSUE-007-restore]], teksty Grobinga `restore_screen.dart` → `_notice`). Zdania jedno pod drugim:
1. **Co odtworzono:** najnowszy stan → „✓ Odtworzono kopię z RRRR-MM-DD GG:MM.”; starszy dzień → „✓ Odtworzono stan z RRRR-MM-DD z kopii
   z RRRR-MM-DD GG:MM.”
2. **Odcisk:** „Odcisk danych w kopii: <16 znaków> — ten sam co niżej.” Po przeniesieniu do nowszej wersji bazy: „Dane przeniesione z wersji N
   do M, więc odcisk niżej różni się od odcisku w kopii (<16 znaków>).”
3. **Kopia zapasowa** (zależy od decyzji `planning` o kopii po odtworzeniu, wzór Grobing D3): „Kopia działa jak dotąd: ten sam klucz, ten sam
   plik.” · „Kopia działa dalej tym samym kluczem, do pliku, z którego odtworzono.” · „Kopia nie jest skonfigurowana: Dysk nie pozwolił
   zapisywać do tego pliku. Skonfiguruj ją niżej — nowa konfiguracja utworzy nowy klucz.”
4. **Błąd za punktem zatwierdzenia** (zamiast 1–3, panel w kolorze uwagi): „Odtworzenie zostało przerwane: <komunikat> Aplikacja wczytała dane
   od nowa — sprawdź odcisk danych.”

**Komunikaty nieudanej kopii** ([[ISSUE-006-backup]], teksty Grobinga `backup_service.dart`). Po polsku, bez ścieżek, treści plików i hasła. Te same
na tym ekranie (#8, zdanie 1) i na [[konfiguracja-kopii]] (#9):
- „Pliku kopii nie ma już w Dysku. Skonfiguruj kopię od nowa.”
- „Aplikacja nie ma już dostępu do pliku kopii. Skonfiguruj kopię od nowa.”
- „Brak miejsca w telefonie na przygotowanie kopii.”
- „Nie udało się zapisać pliku w Dysku (<kod>).”
- „Kopia nie powiodła się (<typ błędu>).”

Nowy komunikat dopisuje `dev` w tym samym tonie: co się stało i co zrobić. Przegląd `ui` sprawdza go z listą.

## States
| Stan | Co widać |
|---|---|
| pusty (pierwsze uruchomienie) | osiem zer, wersja 1, odcisk pustej bazy, uwaga „kopii jeszcze nie było”, pod nią „Skonfiguruj kopię”; aktywny przycisk „Wczytaj kopię” |
| kopia świeża ([[ISSUE-006-backup]]) | „Ostatnia udana kopia 2026-12-15 14:02 (w tle)” i „dziś”, „Stany bazy w kopii 12 dni, od 2026-12-03”, zdania #7b, „Zrób kopię teraz”, „Skonfiguruj kopię od nowa”. Bez uwagi |
| robię kopię (po „Zrób kopię teraz”) | wskaźnik i „Robię kopię…” w miejscu #8b; #8c i „Wczytaj kopię” nieaktywne. „Wstecz” działa: kopia idzie dalej, a wynik widać przy następnym wejściu |
| nieudana próba | data ostatniej udanej kopii bez zmian; uwaga ze zdaniem (1), a pod nim zdanie (2), gdy kopia jest też za stara albo jej nie było. Zdanie (2) stoi w nowym wierszu i zaczyna się wielką literą. Uwaga znika przy następnej udanej kopii. **2026-12-15 (przegląd ISSUE-006):** ponowna konfiguracja też ją kasuje — stara próba opisywała stary plik, a nowa zapisze się sama |
| kopia skonfigurowana, pierwsza kopia nieudana | „jeszcze nie było”, uwaga ze zdaniami (1) i (2), „Zrób kopię teraz” i „Skonfiguruj kopię od nowa” |
| wczytywanie, a kopia w tle właśnie trwa | odmowa „Trwa kopia w tle — spróbuj za chwilę.”, dane bez zmian (*Teksty wyniku*) |
| błąd odczytu stanu kopii | w miejscu #7–#7b: „Nie udało się odczytać stanu kopii (<typ błędu>).” w kolorze `error`; aktywne tylko „Skonfiguruj kopię od nowa”, bo tylko ono to naprawia |
| typowy (po wczytaniu) | nowe liczby i nowy odcisk; pod przyciskiem wynik „17 z 17 liczb zgodnych” z tabelą |
| odczyt (wejście na ekran) | wskaźnik w miejscu sekcji „Dane w aplikacji”, dopóki trwa liczenie odcisku |
| wczytywanie | wskaźnik i „Wczytuję kopię…” w miejscu przycisku; liczby wyżej bez zmian aż do końca; strzałka wstecz wygaszona, „wstecz” nie działa; #8a–#8c nieaktywne |
| odmowa | panel w kolorze uwagi z ikoną, wniosek, pełna lista problemów bez skracania; tabela tylko wtedy, gdy plik dało się odczytać. Liczby wyżej bez zmian |
| błąd w trakcie wczytywania | panel w kolorze uwagi z ikoną: „Wczytywanie przerwane błędem”, nazwa i rozmiar pliku, zdanie „Liczby wyżej pokazują, co jest teraz w aplikacji.” i typ błędu, bez treści. Ekran czyta stan od nowa. Nie obiecuje „bez zmian”, bo nie wie, w którym miejscu przyszedł błąd; dane są albo stare, albo nowe w całości (jedna transakcja z ISSUE-004). **2026-12-15 (przegląd ISSUE-005):** stan dodany przez `dev`, specyfikacja go nie miała |
| skrajny | **lista problemów** (np. 30 nieznanych pól) w całości, a ekran się przewija · **długa nazwa pliku** łamie się na dwie linie · **tekst powiększony do 200 %**: etykiety się łamią, liczby nie; **odcisk** też nie: gdy nie mieści się obok etykiety, stoi pod nią w jednej linii (2026-12-15: przy 200 % łamał się 13 + 3, a odcisk porównuje się znak po znaku) · **tabela wyniku** zostaje tabelą trzech kolumn, dopóki najdłuższe słowo etykiety mieści się obok kolumn liczb (pomiar przy bieżącym powiększeniu). Gdy nie, każdy wiersz ma etykietę, a pod nią „w pliku X · w aplikacji Y”; para „etykieta liczba” nigdy się nie rozdziela. **2026-12-15 (przegląd ISSUE-005):** przy 200 % kolumny liczb zostawiały etykietom ok. 1/3 szerokości i słowa łamały się w środku („aktywnoś/ci”), więc założenie, że trzy kolumny zmieszczą się w 360 dp, nie wytrzymało pomiaru · **liczby pięciocyfrowe** bez skracania · **data kopii z „(w tle)”** przy 200 % stoi pod etykietą jak odcisk (`_Row`), a data z godziną nie łamie się w środku · **długi powód nieudanej kopii** łamie się w kontenerze uwagi bez skracania ([[ISSUE-006-backup]]) |
| błąd odczytu bazy | zamiast sekcji „Dane w aplikacji”: „Nie udało się odczytać danych” i komunikat techniczny. Przycisk „Wczytaj kopię” jest nieaktywny, bo ekran nie umie pokazać, co wczytanie by zastąpiło |
| zamknięte okno wyboru | ekran bez zmian, bez komunikatu |
| drugie dotknięcie „Wczytaj kopię”, zanim okno systemu zasłoni ekran | nic się nie dzieje i wygląd się nie zmienia. **2026-12-15 (przegląd ISSUE-005, U4):** wcześniej drugie dotknięcie dawało odmowę „okno wyboru pliku jest już otwarte”, która zostawała po zamknięciu okna |
| tryb ciemny | te same role kolorów z ciemnej palety stylu D, kontrast w [[style]] → *Measurement*. Telefon decyduje o trybie (`ThemeMode.system`, jak dziś) |
| po odtworzeniu ([[ISSUE-007-restore]]) | nad „Danymi w aplikacji” panel #1a z ✓: co odtworzono, odcisk „ten sam co niżej”, zdanie o kopii zapasowej. Niżej liczby i odcisk odtworzonych danych. Panel znika po wyjściu z ekranu |
| odtworzenie przerwane za punktem zatwierdzenia | panel #1a w kolorze uwagi z ikoną i zdaniem 4. Niżej liczby i odcisk danych, które aplikacja wczytała: stare albo nowe w całości |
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
│ ────────────────────────────────── │
│ Kopia zapasowa                     │
│ Ostatnia udana kopia               │
│            2026-12-12 14:02 (w tle)│
│                         3 dni temu │
│ Stany bazy w kopii                 │
│              12 dni, od 2026-12-03 │
│ Kopia jest zapisana w Dysku na     │
│ telefonie. Do chmury wysyła ją …   │
│ Kopia w tle: …                     │
│ ┌────────────────────────────────┐ │
│ │ ⚠ Uwaga: ostatnia próba kopii  │ │
│ │ (2026-12-15 09:40) nie powiodła│ │
│ │ się: Aplikacja nie ma już …    │ │
│ └────────────────────────────────┘ │
│ (       Zrób kopię teraz         ) │
│      Skonfiguruj kopię od nowa     │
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
**Styl D od [[ISSUE-008-style]] (2026-12-16)** — role, krój, ikony, kształty i progi: [[style]]. Wartości kolorów są tylko w
`lib/app/theme.dart`. Do ISSUE-008 ekran stał na domyślnym Material 3 Fluttera. Role tego ekranu (nazwa z [[style]] → *Token roles*, w nawiasie
rola `ColorScheme`, którą czyta kod):

| Rola | Gdzie |
|---|---|
| tekst na tle (`onSurface` na `surface`) | liczby, wartości (także „(w tle)” przy dacie — część wartości od [[ISSUE-006-backup]]), tytuł |
| tekst pomocniczy na tle (`onSurfaceVariant`) | etykiety, zdania pomocnicze, zdania działania w toku („Wczytuję kopię…”, „Robię kopię…”), dopisek „dziś” |
| akcent jako tekst (`primary`) | nagłówki sekcji: „Dane w aplikacji”, „Kopia zapasowa”, „Kopia z pierwszej wersji” |
| akcent jako element (`primary`) | wskaźnik w trakcie odczytu, kopii i wczytywania |
| powierzchnia (`surfaceContainer`) z tekstem i tekstem pomocniczym | panel wyniku po sukcesie (#12), komunikat #1a po sukcesie |
| uwaga (`errorContainer` / `onErrorContainer`) | uwaga o kopii (#8), panel odmowy i przerwania (#12), komunikat #1a po przerwaniu. **Kolor nie jest jedynym nośnikiem:** ikona i słowo „Uwaga:” albo „Nie wczytano” |
| błąd na tle (`error`) | #8d i błąd odczytu stanu kopii |
| dzielnik (`outlineVariant`) | linie między sekcjami i wiersze tabeli wyniku — dekoracja |
| krój o stałej szerokości (`monospace`) | odcisk |

**Przyciski — przycisk z wargą** (`LipButton`, [[style]] → *Spacing and shapes*): napis wersalikami, czytnik dostaje zwykłą pisownię.
- **wypełniony** (akcent z wargą): „Wczytaj kopię” — jedyne wypełnione działanie na ekranie;
- **obrysowany** (lico tła, napis w akcencie, krawędź i warga kafelka): „Skonfiguruj kopię”, „Zrób kopię teraz” ([[ISSUE-006-backup]]);
- **przycisk tekstowy bez zmian** (akcent, zwykła pisownia): „Skonfiguruj kopię od nowa”.

Wyłączony przycisk („Wczytaj kopię” przy błędzie odczytu bazy, #8a–#8c w trakcie wczytywania) jest szary i bez wargi. **Ikony** pełne
zaokrąglone ([[style]] → *Icons*): ✓ wyniku, znak odmowy, błąd, ostrzeżenie w uwadze.

**Kontrast:** każda para tego ekranu jest w [[style]] → *Measurement* (2026-12-16, oba tryby, z wartości w `theme.dart`). Para z pierwszego
pomiaru poniżej progu — wciśnięty obrysowany przycisk przy wyłączonych animacjach w trybie jasnym — poprawiona tego samego dnia, tak samo
ramka fokusu z klawiatury na wypełnionym przycisku. Wszystkie pary przechodzą w obu trybach. **Cele dotyku**
≥ 48 dp ([Android](https://developer.android.com/guide/topics/ui/accessibility/apps)): przycisk z wargą ma `minimumSize` 48 dp i 4 dp miejsca
na wargę pod spodem, przycisk tekstowy 48 dp, pozycja menu i strzałka wstecz — z motywu. Przegląd `ui` przed stopem #2 liczy kontrast
z `theme.dart`, a nie z tej specyfikacji.

## Criteria → element
| Warunek | Element | Jak widać spełnienie |
|---|---|---|
| 1 Liczby: spotkania, notatki, osoby, pary, aktywności, tematy, grupy, zdjęcia | #3 | osiem wierszy w kolejności z warunku, każdy z liczbą wierszy swojej tabeli |
| 2 Odcisk ten sam przy dwóch odczytach, zmienia się po zmianie jednej notatki | #5 | dwa wejścia na ekran pokazują ten sam odcisk; po zmianie jednej notatki (test) ekran pokazuje inny |
| 3 Po imporcie „w pliku” obok „w aplikacji” | #12 | tabela dwóch kolumn z 17 liczbami kontrolnymi zaraz po wczytaniu |
| 4 Data ostatniej udanej kopii, przy starszej niż 7 dni wyraźna uwaga | #7, #8 | data albo „jeszcze nie było”; uwaga w kolorze, z ikoną i słowem „Uwaga:”, przy braku kopii i po 7 × 24 h |
| Scope: przycisk, wybór pliku, komunikat importu | #9–#12 | przycisk otwiera okno systemu, wskaźnik w trakcie, wynik albo odmowa z problemami |
| [[ISSUE-006-backup]] 1 Kopia w tle po zmianie danych | #7 „(w tle)”, #7b | po kopii z tła data ma dopisek „(w tle)”; autor widzi to bez logów |
| [[ISSUE-006-backup]] 2 Stany z 30 dni | #7a | „N dni, od …” po każdej udanej kopii |
| [[ISSUE-006-backup]] 3 Stan sprzed wskazanego dnia | n/a na tym ekranie | odzyskanie na komputerze (warunek 4); w aplikacji to [[ISSUE-007-restore]]. #7a mówi, jak daleko wstecz sięga kopia |
| [[ISSUE-006-backup]] 4 Plik otwiera się na komputerze | n/a na tym ekranie | [[konfiguracja-kopii]] #3 mówi, jakie trzy rzeczy są potrzebne |
| [[ISSUE-006-backup]] 5 Nieudana kopia na „Stanie danych” | #8 zdanie (1) | data próby i powód w kontenerze uwagi, aż do następnej udanej kopii; także po nieudanej kopii w tle |
| [[ISSUE-007-restore]] 1 Ten sam odcisk i te same liczby na drugim urządzeniu | #1a, #3, #5 | po odtworzeniu panel mówi „ten sam co niżej”; liczby i odcisk porównuje się z telefonem źródłowym. Reszta warunków na [[odtworzenie]] |
| [[ISSUE-007-restore]] 2 Przerwane odtworzenie nie rusza danych | #1a zdanie 4 | błąd za punktem zatwierdzenia: aplikacja wczytana od nowa, panel każe sprawdzić odcisk |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| D2 | „Wszystkie tabele” zwinięte pod ośmioma liczbami | Odcisk liczy 15 tabel i pliki zdjęć. Gdy odcisk na telefonie i na komputerze się nie zgadza (kopia [[ISSUE-006-backup]], odtworzenie [[ISSUE-007-restore]]), trzeba zobaczyć, w której tabeli. Zwinięte, bo na co dzień liczy się osiem liczb | nikt nie rozwinie listy do zamknięcia ISSUE-007 → usunąć. **Zamknięte 2026-12-15:** przy odtworzeniach ISSUE-007 lista nie była potrzebna → usunięta w [[ISSUE-030-review-fixes]] |
| D3 | Brak kopii daje tę samą uwagę co kopia starsza niż 7 dni. „Starsza niż 7 dni” to więcej niż 7 × 24 h od chwili kopii, bez względu na strefę | Brak kopii to najgorszy przypadek warunku 4. Zmęczenie alarmem nie grozi: aplikacja trafi na telefon autora w ISSUE-022, a kopia przyjdzie wcześniej, w ISSUE-006. **2026-12-15 ([[ISSUE-006-backup]]):** pod uwagą o braku kopii stoi „Skonfiguruj kopię” (#8a), więc uwaga od razu mówi, co zrobić | autor uzna uwagę za szum przy stopie #2 |
| D4 | **Bez okna „czy na pewno?”** przed wczytaniem | Okno wyboru pliku już jest świadomym krokiem, a jego zamknięcie nic nie robi. Import jest „wszystko albo nic” i odmawia, gdy w aplikacji jest coś, czego plik nie odtworzy ([[ISSUE-004-import]]). Do przejścia wszystko w aplikacji da się odtworzyć z pliku | ISSUE-009: wpisy zrobione w nowej aplikacji; wtedy tamto zadanie decyduje o ponownym imporcie |
| D5 | Wynik pokazuje nazwę i rozmiar pliku oraz czas wczytywania | Nazwa: autor może mieć kilka kopii i widzi, którą wczytał. Czas: *Technical Notes* zadania każą zmierzyć czas importu prawdziwej kopii, a na telefonie (ISSUE-022) autor zobaczy go bez logów | — (tanie); znika razem z przyciskiem po przejściu |
| D6 | Wynik żyje do wyjścia z ekranu i nigdzie się nie zapisuje | Zapis wymagałby nowej tabeli, czyli zmiany schematu (stop danych), dla czegoś oglądanego raz. Liczby w aplikacji zostają w sekcji #3. **2026-12-15 (przegląd ISSUE-005):** wynik znika w chwili wybrania następnego pliku, a nie po imporcie. Pod „Wczytuję kopię…” opisywałby dane, które właśnie się zmieniają. Zamknięte okno go zostawia | autor zechce wrócić do wyniku później → razem z ustawieniami kopii w ISSUE-006. **2026-12-15:** autor o to nie prosił, [[ISSUE-006-backup]] tego nie dokłada |
| D7 | „Wstecz” nie działa w trakcie wczytywania | Wynik nie może przepaść niewidziany. Przerwanie przez zabicie aplikacji zostaje bezpieczne (transakcja) | zmierzony czas powyżej ok. 10 s → potrzebny postęp z etapami |
| D8 | Bez przycisku „Odśwież” (Grobing go ma) | Dane zmieniają się tylko przez wczytanie z tego ekranu, po którym ekran czyta się sam. Drugi odczyt (warunek 2) to ponowne wejście. **2026-12-15 ([[ISSUE-006-backup]]):** nadal bez przycisku. Sekcja kopii czyta się od nowa przy wejściu, po „Zrób kopię teraz”, po powrocie z [[konfiguracja-kopii]] i po powrocie do aplikacji z tła. Na czas odczytu zostaje ostatni znany stan, więc nic poniżej nie skacze (przegląd ISSUE-006) | autor przy stopie #2 zobaczy datę kopii, która się nie zgadza z tym, co zrobił |
| D9 | Przycisk „Wczytaj kopię” także w wydaniu ze sklepu | Do przejścia autor wczytuje kopię na swoim telefonie. Po przejściu przycisk znika, a decyzję podejmuje ISSUE-023 | — |
| D10 | **Bez przycisku „wymyślone dane”** w wersji testowej (Grobing ma kilka). Zrzuty i stop #2 dostają wymyśloną kopię wgraną na emulator i wczytaną przez to samo okno wyboru | Sprawdza całą drogę autora (okno, wczytanie, wynik), a nie skrót obok niej | `qa` nie umie wgrać pliku do folderu widocznego w oknie → wtedy przycisk tylko w wersji testowej |
| D11 | Konfiguracja kopii na osobnym ekranie, wejście z tej sekcji (#8a, #8c) | Opis i obalenie: K1 w [[konfiguracja-kopii]]. Wejście tutaj, bo menu ⋮ ma jedną pozycję, a sekcja kopii już jest na tym ekranie (Grobing tak samo) | ekran ustawień w późniejszym zadaniu → wejście przenosi się tam |
| D12 | Wiersz „Stany bazy w kopii: N dni, od …” (#7a) | Historia to jedyna nowość względem Grobinga (warunek 2). Bez tego wiersza autor nie zobaczy jej bez komputera, a przy warunku 3 musi wiedzieć, jak daleko wstecz sięga kopia | `planning`: telefon nie zna tej liczby bez czytania pliku z Dysku → wiersz wypada |
| D13 | Nieudana próba w tym samym kontenerze uwagi co wiek kopii (#8), zdanie nad zdaniem; „Kopia już trwa.” osobno pod przyciskiem (#8d) | Jeden znak ostrzeżenia na sekcję, a nie dwa obok siebie. Nieudana próba jest najpilniejsza, więc stoi pierwsza. Uwaga trwa do następnej udanej kopii, więc nieudaną kopię w tle też widać (warunek 5). „Kopia już trwa” to nie nieudana kopia, więc nie trafia do uwagi | — |
| D14 | Przycisk „Zrób kopię teraz” (Grobing) | Przed „Wczytaj kopię” autor może zrobić kopię tego, co jest. `qa` sprawdza kopię bez czekania na Androida | nikt go nie użyje do ISSUE-023 → zostaje tylko w wersji testowej |
| D16 | Uwaga o kopii **tylko na tym ekranie**, jak chce warunek 5 | Ekran startowy jest dziś pusty, a aplikacja trafi na telefon autora dopiero w ISSUE-022. Sygnał gdzie indziej to rozszerzenie zakresu | ISSUE-009 da ekranowi startowemu spotkania; wtedy pytanie, czy nieudana albo stara kopia ma być widoczna i tam. **2026-12-16, stop #1 [[ISSUE-009-quick-add]]: tak** — ten sam kontener i te same zdania także na starcie ([[ekran-startowy]] S4) |
| D17 | **„Odtwórz z kopii” nie na tym ekranie**, tylko w menu ⋮ ekranu startowego ([[ISSUE-007-restore]]) | Na świeżym telefonie ten ekran pokazuje „Uwaga: kopii jeszcze nie było” i „Skonfiguruj kopię”, które prowadzą do nowego klucza zamiast do odtworzenia. Lekcja Grobinga z przeglądu ISSUE-022. Szczegóły: [[odtworzenie]] O2 | ekran ustawień w późniejszym zadaniu → oba wejścia przenoszą się tam |
| D15 | Dwa zdania o Dysku i terminie kopii w tle (#7b), przeniesione z Grobinga | Aplikacja bez internetu nie wie, kiedy plik trafił do chmury (Grobing ADR-004); bez tego zdania „udana kopia” obiecywałaby więcej, niż wie. Termin kopii w tle wynika z planu (Grobing: ok. 10 min po zmianie, przy dłuższej pracy co godzinę) | — |

## Open
Brak. **D1 rozstrzygnięte przez autora 2026-12-15 na stopie #1 [[ISSUE-005-data-state-screen]]: wariant (A)** — menu ⋮ na ekranie startowym.

Rozważane warianty:
- **D1 — wejście na ekran:**
  - **(A) — rekomendacja:** ekran startowy zostaje taki jak dziś, a w pasku dochodzi menu ⋮ z pozycją „Stan danych”. To 2 dotknięcia do rzadkiego ekranu. Gdy
    ISSUE-009 da ekranowi startowemu spotkania, menu zostaje na swoim miejscu: w Material 3 menu górnego paska trzyma działania drugorzędne
    ([top app bar](https://m3.material.io/components/top-app-bar/guidelines)).
  - **(B):** aplikacja otwiera się od razu na „Stanie danych”, a ISSUE-009 przenosi go potem do menu. To 0 dotknięć dziś i przeprowadzka później.
