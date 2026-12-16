---
screen: "Odtwórz z kopii"
tasks: ["[[ISSUE-007-restore]]"]
journey-step: "n/a — ekran techniczny spoza ścieżki z PROJECT_BRIEF §3a; to druga połowa „kopii i odtwarzania” z Must (§3) i warunek wyjścia z etapu 1: kopia, której nikt nie odtworzył, jest obietnicą"
mockup: "makieta-odtworzenie.html w katalogu tymczasowym sesji `ui`, 2026-12-15 (poza repo, nietrwała)"
updated: 2026-12-16
---

# Odtwórz z kopii — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia. Prawdą o ekranie jest ten plik; makieta to podgląd.
> **Stałe teksty ekranu (`lib/app/`): twarde spacje po jednoliterowych słowach** („a”, „i”, „o”, „u”, „w”, „z”) — nie zostają na końcu linii
> (2026-12-15, [[ISSUE-030-review-fixes]]). Komunikaty z `lib/backup/` i `lib/import/` (odmowy, etykiety tabeli wyniku) jeszcze nie —
> sprawa w `BACKLOG.md` → *Parked*.
> Wzór: `grobing-code/lib/app/restore_screen.dart` (Grobing ISSUE-009) — teksty, kroki, komunikaty odmowy, ostrzeżenie przy telefonie
> z danymi. Wygląd: styl D ([[style]]) jak [[stan-danych]] i [[konfiguracja-kopii]] — **2026-12-16 ([[ISSUE-008-style]])** zamiast
> domyślnego Material, *Style rules applied*. **Nowość względem Grobinga:** wybór stanu z jednego
> z dni zapisanych w kopii ([[ADR-004-backup-format-and-history]] pkt 4), więc odtworzenie ma dwa kroki: najpierw otwarcie kopii, potem
> wybór stanu (O1).

## Purpose
Tu autor przywraca dane z kopii zapasowej: na nowym telefonie albo wtedy, gdy dane w telefonie się zepsuły. Wskazuje plik kopii i plik
klucza i wpisuje hasło. Aplikacja otwiera kopię, sprawdza ją i pokazuje, co w niej jest, także stany z poprzednich dni. Dane w telefonie
zastępuje dopiero wtedy, gdy autor wybierze stan.

## Navigation
- **Wejście:** menu ⋮ na ekranie startowym → druga pozycja „Odtwórz z kopii”, pod „Stanem danych” (O2). W wydaniu ze sklepu także, bo to
  funkcja dla prawdziwego telefonu (Grobing). To 2 dotknięcia.
- **Powrót:** strzałka w pasku albo systemowe „wstecz” → ekran startowy, dane bez zmian. **W trakcie kroków „wstecz” nie działa**, a strzałka
  jest wygaszona (O11).
- **Okna wyboru pliku** to systemowe okna Androida „Otwórz”, jak przy „Wczytaj kopię” na [[stan-danych]]. Zamknięte bez wyboru zostawia
  poprzedni wybór i nie pokazuje komunikatu.
- **Wybór dnia:** wiersz „Stan z dnia” otwiera arkusz od dołu z listą dni (O3, wariant B). Wybór zamyka arkusz. Zamknięcie arkusza bez
  wyboru niczego nie zmienia.
- **Po odtworzeniu** aplikacja wczytuje się od nowa na odtworzonych danych i otwiera „Stan danych” z komunikatem [[stan-danych]] #1a. „Wstecz”
  prowadzi stamtąd na ekran startowy (wzór Grobinga).
- **Niezapisany wpis:** hasło nie jest nigdzie zapisywane. Po otwarciu kopii znika z pola i z pamięci ekranu (O10). Wyjście z ekranu
  porzuca wybór plików bez pytania. Rozpakowaną kopię aplikacja usuwa przy wyjściu, a po zabiciu aplikacji przy następnym starcie.

## Elements in order
Ekran ma dwie fazy na jednym przewijanym widoku. **Faza 1** to wybór plików i hasło, a kończy ją „Otwórz kopię”. **Faza 2** zaczyna się po
udanym otwarciu i zastępuje elementy #5–#10 elementami #11–#23.

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| 1 | Pasek „Odtwórz z kopii” ze strzałką wstecz | pasek | wstecz | — | — | Grobing |
| 2 | Zdanie: „Odtworzenie zastępuje dane w telefonie danymi z kopii. Potrzebne są trzy rzeczy: plik kopii (friendsheet-kopia.age), plik klucza (friendsheet-klucz.age) i hasło.” **Łącznik w nazwach plików nierozdzielający** — przy tekście 200 % nazwa nie łamie się w środku (2026-12-15, [[ISSUE-030-review-fixes]]) | tekst | — | — | — | Grobing · nazwy plików z [[backup-format]] |
| 3 | Zdanie: „Najpierw aplikacja otwiera kopię i ją sprawdza: hasło, sumy kontrolne, spójność bazy, liczby i odcisk danych. Potem pokazuje, co jest w kopii. Do tej chwili nic w telefonie się nie zmienia.” | tekst | — | — | — | Grobing · dwa kroki = O1 |
| 4 | Zdanie pomocnicze: „Na nowym telefonie folder Dysku w oknie wyboru bywa przez kilka minut pusty. Wtedy dotknij lupy u góry okna i wpisz »friendsheet«. Kopia zrobiona przed chwilą na innym telefonie może jeszcze nie być w chmurze.” | tekst | — | — | — | Grobing SPIKE-003 (M6) · Grobing ISSUE-009, uwaga 2 `qa` |
| **Faza 1** | | | | | | |
| 5 | Wiersz „Plik kopii”: „nie wybrano” albo „<nazwa> · <rozmiar>” (KB poniżej 1 MB, wyżej MB z jednym miejscem po przecinku; rozmiar nieznany → sama nazwa). Pod nim przycisk „Wybierz plik kopii”, obrysowany, na całą szerokość. **2026-12-16 (przegląd `ui`, [[ISSUE-008-style]]):** nazwa z rozmiarem stoi pod etykietą już przy zwykłej wielkości tekstu (tu, w #6 i w #11), bo Nunito jest szersze od Roboto, a wiersz przenosi wartość pod etykietę, gdy obok się nie mieści — oczekiwane, kod bez zmian | wiersz i przycisk | otwiera okno „Otwórz” | „nie wybrano” | — | Grobing (z odstępstwem `dev`: nazwa pliku z okna) |
| 6 | Wiersz „Plik klucza” i przycisk „Wybierz plik klucza”, jak #5 | wiersz i przycisk | jak #5 | „nie wybrano” | — | Grobing |
| 7 | Pole „Hasło”: ukryte znaki | pole | `visiblePassword`, bez podpowiedzi i autokorekty; „Gotowe” chowa klawiaturę | puste | puste → #10 nieaktywny | Grobing |
| 8 | **Problem**: kontener uwagi z ikoną, komunikat z listy *Komunikaty odmowy*, a w nowej linii „Dane w telefonie są nietknięte.” | tekst | — | ukryty | — | Grobing · warunek 2 |
| 9 | W trakcie: wskaźnik i zdanie bieżącego kroku (lista *Kroki otwierania*) w miejscu przycisku #10 | stan | — | ukryte | — | Grobing · miejsce jak „Wczytuję kopię…” na [[stan-danych]] #11 |
| 10 | Przycisk „Otwórz kopię”, wypełniony, na całą szerokość | przycisk | otwiera i sprawdza kopię; po sukcesie faza 2 | nieaktywny, dopóki brakuje pliku kopii, pliku klucza albo hasła | — | O1 |
| **Faza 2** | | | | | | |
| 11 | Wiersze „Plik kopii” i „Plik klucza” z nazwą i rozmiarem, bez przycisków; pod nimi przycisk tekstowy „Wybierz inne pliki” | wiersze i przycisk | wraca do fazy 1 z wybranymi plikami i pustym hasłem; rozpakowana kopia jest usuwana | — | — | O10 |
| 12 | Nagłówek „W kopii” | tekst | — | — | — | — |
| 13 | Wiersz „Kopia z”: `RRRR-MM-DD GG:MM` (`created_at` w czasie telefonu) i dopisek „dziś”, „wczoraj” albo „N dni temu”, jak [[stan-danych]] #7. **2026-12-15 (przegląd ISSUE-007):** dopisek stoi pod datą, wyrównany do prawej, bo należy do wartości, a nie do etykiety (uwaga z przeglądu ISSUE-006; na [[stan-danych]] #7 poprawione w [[ISSUE-030-review-fixes]]) | wiersz | — | — | — | Grobing (komunikat „Odtworzono kopię z dnia …”) |
| 14 | Wiersz „Stany bazy w kopii”: „N dni, od RRRR-MM-DD”, ta sama etykieta i ten sam zapis co [[stan-danych]] #7a | wiersz | — | — | — | [[stan-danych]] D12 |
| 15 | Wiersz „Stan z dnia”: „RRRR-MM-DD · najnowszy” albo sam dzień; z prawej ⌄. Cały wiersz jest celem dotyku 48 dp. Przy jednym stanie w kopii bez ⌄ i nieaktywny. **2026-12-15 (przegląd ISSUE-007):** wartość zajmuje do 60 % szerokości wiersza, jak wiersze #13–#14; przy połowie szerokości „2026-12-15 · najnowszy” łamało się już przy zwykłym tekście. **2026-12-15 ([[ISSUE-030-review-fixes]]):** dopisek „· najnowszy” w `onSurfaceVariant`, data w `onSurface` — także w arkuszu #16 | wiersz z wyborem | otwiera arkusz #16 | najnowszy dzień | — | [[ADR-004-backup-format-and-history]] pkt 4 · O3 |
| 16 | **Arkusz „Stan z dnia”** (od dołu ekranu): lista dni od najnowszego, każdy dzień z przyciskiem wyboru (radio). Pod datą liczby tego stanu: „spotkania N · notatki N · osoby N”. Najnowszy ma dopisek „najnowszy”. Uszkodzony stan jest nieaktywny i ma dopisek „stan uszkodzony” (O9) | arkusz z listą | dotknięcie dnia wybiera go i zamyka arkusz | zaznaczony bieżący wybór | — | O3 · O5 |
| 17 | Tabela ośmiu liczb wybranego stanu: kolumna „w kopii” obok kolumny „w telefonie”, w kolejności z [[stan-danych]] #3 (`dataStateMainCounts`). Wiersz z różnicą dostaje znak ≠, **ale tylko wtedy, gdy w telefonie są dane**: przy pustym telefonie różni się prawie każdy wiersz i znak nic nie mówi (makieta, 2026-12-15). Układ przy powiększonym tekście jak [[stan-danych]] #12 | tabela | — | — | — | O4 · warunek 1 |
| 18 | Wiersze „Wersja bazy” (wersja stanu) i „Odcisk danych” (pierwsze 16 znaków odcisku stanu z manifestu, krój o stałej szerokości) | wiersze | — | — | — | warunki 1 i 3 · [[stan-danych]] #4–#5 |
| 19 | Zdanie przy starszej wersji bazy stanu: „Ten stan ma starszą wersję bazy (N). Aplikacja przeniesie dane do wersji M, więc odcisk po odtworzeniu będzie inny niż w kopii. Liczby zostaną te same.” | tekst | — | ukryte, gdy wersje są równe | — | warunek 3 · Grobing (komunikat po migracji) |
| 20 | **Uwaga** (tylko gdy w telefonie są dane): kontener uwagi: „Uwaga: w telefonie są dane (kolumna »w telefonie«). Odtworzenie zastąpi je w całości. Tego nie da się cofnąć.” | tekst | — | ukryta przy pustym telefonie | — | Grobing D4 · O6 |
| 21 | Przycisk „Odtwórz stan z RRRR-MM-DD”, wypełniony, na całą szerokość; data = wybrany dzień | przycisk | przy pustym telefonie od razu zastępuje; przy danych otwiera okno #22 | aktywny | — | O1 · O3 |
| 22 | **Okno potwierdzenia** (tylko przy danych w telefonie): tytuł „Zastąpić dane w telefonie?”, treść „Dane w telefonie zastąpi stan z RRRR-MM-DD. Tego nie da się cofnąć.”, przyciski „Anuluj” i „Zastąp dane” | okno | „Anuluj” zamyka okno bez zmian; „Zastąp dane” rusza z krokami | — | — | Grobing D4 · O6 |
| 23 | W trakcie zastępowania: wskaźnik i zdanie kroku w miejscu #21: „Przenoszę dane do tej wersji aplikacji…” (tylko przy starszej wersji), potem „Zastępuję dane…”. Problem przed punktem zatwierdzenia: kontener jak #8 nad przyciskiem, a faza 2 zostaje | stan | — | ukryte | — | Grobing · warunek 2 |

**Kroki otwierania (#9), w tej kolejności:**
1. „Sprawdzam miejsce w telefonie…”
2. „Otwieram plik klucza hasłem — to potrwa do minuty…” Ten sam scrypt co przy konfiguracji: [[konfiguracja-kopii]] krok 1, tam też powód,
   dla którego tekst nie podaje liczby.
3. „Pobieram plik kopii…”
4. „Odszyfrowuję i rozpakowuję kopię…”
5. „Sprawdzam sumy kontrolne, bazę i odcisk danych…”
6. „Czytam stany z poprzednich dni…” — tylko przy więcej niż jednym stanie. Tu powstają liczby do arkusza #16 (O5).

**Komunikaty odmowy (#8, #23)** — teksty Grobinga (`restore_service.dart`) z nazwą „Friendsheet” i bez notki przekazania. Bez ścieżek,
treści plików i hasła. **2026-12-15 (przegląd ISSUE-007):** w aplikacji cudzysłowy są zwykłe „…”, także w #4 i #20. Znaki »…« stoją w tym
pliku tylko dlatego, że cały tekst jest tu już ujęty w cudzysłów:
- „Złe hasło albo to nie jest plik klucza.”
- „To nie jest plik klucza Friendsheet. Wybierz plik klucza (np. friendsheet-klucz.age).”
- „Nie da się otworzyć pliku klucza: to nie jest plik klucza Friendsheet, jest uszkodzony albo wymaga więcej pamięci, niż ma telefon.”
- „Plik klucza jest uszkodzony.”
- „Ten plik klucza nie otwiera tej kopii. Kopię zaszyfrowano innym kluczem — wybierz plik klucza z tej samej konfiguracji.”
- „To nie jest plik kopii Friendsheet albo jest uszkodzony.”
- „To wygląda na kopię pierwszej wersji. Wczytuje się ją na ekranie »Stan danych« przyciskiem »Wczytaj kopię«.” (O8)
- „Plik kopii jest uszkodzony albo niepełny.”
- „Plik kopii ma zawartość, której Friendsheet nie zapisuje — odtworzenie odrzucone.”
- „Zawartość kopii nie zgadza się z jej opisem — plik jest uszkodzony.”
- „Baza danych w kopii jest uszkodzona — odtworzenie odrzucone.”
- **„Kopia pochodzi z nowszej wersji Friendsheet. Zaktualizuj aplikację ze sklepu i spróbuj jeszcze raz.”** (warunek 3)
- „Nie udało się przenieść danych z kopii do tej wersji aplikacji.”
- „Za mało miejsca w telefonie: kopia ma N MB, a odtworzenie potrzebuje M MB wolnego miejsca (wolne: K MB). Zwolnij miejsce i spróbuj jeszcze
  raz.” — przy nieznanym rozmiarze: „Za mało miejsca w telefonie na odtworzenie tej kopii. Zwolnij miejsce i spróbuj jeszcze raz.”
- „Nie ma już tego pliku. Wybierz go jeszcze raz.” · „Aplikacja nie ma dostępu do tego pliku. Wybierz go jeszcze raz.” · „Nie udało się
  odczytać pliku (<kod>).” · „Nie udało się wybrać pliku (<typ błędu>).”
- „Trwa kopia w tle — spróbuj za chwilę.” (tekst z [[stan-danych]] i [[konfiguracja-kopii]])
- „Odtworzenie nie powiodło się (<typ błędu>).” — także przy błędzie typu `Error` (lekcja z przeglądu ISSUE-006, [[konfiguracja-kopii]] #9)
- **2026-12-15 (przegląd ISSUE-007), dwa komunikaty dopisane przez `dev`:** „Otwarta kopia zniknęła z telefonu. Otwórz kopię jeszcze raz.”
  (#23: rozpakowanej kopii nie ma już przed krokiem 2) · „Stan z tego dnia jest uszkodzony — wybierz inny dzień.” (#23: O9, gdy stan dnia
  nie przejdzie sprawdzenia dopiero przy odtwarzaniu)

Nowy komunikat dopisuje `dev` w tym samym tonie: co się stało i co zrobić. Przegląd `ui` sprawdza go z listą.

## States
| Stan | Co widać |
|---|---|
| pusty (wejście) | zdania #2–#4, „nie wybrano” przy obu plikach, puste hasło, „Otwórz kopię” nieaktywny |
| gotowy | oba pliki z nazwą i rozmiarem, hasło wpisane, „Otwórz kopię” aktywny |
| otwieranie | w miejscu #10 wskaźnik z bieżącym krokiem; #5–#7 nieaktywne; „wstecz” nie działa. Nad ekranem nie otwiera się żadne okno |
| odmowa przy otwieraniu | problem #8 nad przyciskiem, pliki i hasło zostają (jedno dotknięcie do ponownej próby po poprawce); przycisk aktywny |
| zawartość kopii, pusty telefon | faza 2: „Kopia z”, „Stany bazy w kopii”, „Stan z dnia: … · najnowszy”, tabela z kolumną „w telefonie” pełną zer, bez uwagi #20; „Odtwórz stan z …” zastępuje bez okna |
| zawartość kopii, telefon z danymi | jak wyżej, a do tego uwaga #20 nad przyciskiem; przycisk otwiera okno #22. Różnice między kolumnami mają ≠ |
| wybrany starszy dzień | #15 pokazuje ten dzień, tabela #17 i odcisk #18 pokazują jego stan, przycisk ma jego datę |
| stan w starszej wersji bazy | #18 podaje wersję stanu, pod nim zdanie #19 |
| jeden stan w kopii | wiersz #15 bez ⌄, nieaktywny; arkusza nie ma |
| uszkodzony stan dnia | w arkuszu wiersz wygaszony, „stan uszkodzony”, nie da się go wybrać; reszta kopii działa (O9) |
| zastępowanie | w miejscu #21 wskaźnik z krokiem; #11, #15 nieaktywne; strzałka wygaszona, „wstecz” nie działa |
| odmowa przy zastępowaniu (przed punktem zatwierdzenia) | problem jak #8 nad przyciskiem „Odtwórz stan z …”, faza 2 zostaje: można spróbować jeszcze raz albo wybrać inny dzień |
| błąd za punktem zatwierdzenia | aplikacja wczytuje się od nowa i otwiera „Stan danych” z komunikatem błędu ([[stan-danych]] #1a). Ekran nie obiecuje „nietknięte”, bo dane są stare albo nowe w całości, a który przypadek zaszedł, widać po odcisku |
| sukces | ekran znika; „Stan danych” z komunikatem [[stan-danych]] #1a i odciskiem odtworzonych danych |
| kopia w tle trwa | odmowa „Trwa kopia w tle — spróbuj za chwilę.” przy otwieraniu albo przy zastępowaniu |
| błąd odczytu danych w telefonie | kolumna „w telefonie” ma „—”; uwaga #20: „Uwaga: nie udało się odczytać danych w telefonie. Odtworzenie zastąpi je w całości.”; okno #22 pojawia się zawsze. To przypadek, w którym odtworzenie jest najbardziej potrzebne, więc ekran działa dalej |
| zły rodzaj pliku | plik pierwszej wersji (JSON) jako plik kopii → komunikat O8; plik kopii jako plik klucza → „To nie jest plik klucza Friendsheet…” |
| skrajny | **tekst 200 %**: zdania i etykiety się łamią, a wiersze #13–#15 i #18 mają wartość pod etykietą jak [[stan-danych]] (`_Row`). Data z godziną i odcisk nie łamią się w środku. Tabela #17 przechodzi w układ „etykieta, pod nią »w kopii X · w telefonie Y«”, jak [[stan-danych]] #12 · **30 dni** w arkuszu: arkusz się przewija, a wybrany dzień jest widoczny po otwarciu · **długa nazwa pliku** łamie się na dwie linie · **liczby pięciocyfrowe** bez skracania · **długi komunikat odmowy** łamie się w kontenerze bez skracania. **2026-12-15 (przegląd ISSUE-007):** twarde spacje trzymają razem liczbę z jednostką („2,2 MB”), nazwę kolumny w cudzysłowie („w telefonie” w #20) i parę „etykieta liczba” w arkuszu („notatki 286”), więc wiersz łamie się tylko przy „·”. Wiersz #15 przy 200 % nie przechodzi pod etykietę: wartość łamie się przy „·” w swoich 60 %, etykieta na dwie linie, data zostaje w całości, a ⌄ i cel dotyku bez zmian |
| tryb ciemny | te same role z ciemnej palety stylu D, kontrast w [[style]] → *Measurement*. Okno #22 stoi w ciemnym na powierzchni, w jasnym na tle. Tryb wybiera telefon (`ThemeMode.system`) |
| tryb pokazywania | n/a. Ekran nie pokazuje notatek, imion ani nazw, tylko liczby, daty i odciski. Tryb pokazywania przyjdzie w ISSUE-020 |

## Sketch
```
Faza 1                                  Faza 2 (telefon z danymi, wybrany starszy dzień)
┌────────────────────────────────────┐  ┌────────────────────────────────────┐
│ ←  Odtwórz z kopii                 │  │ ←  Odtwórz z kopii                 │
│                                    │  │ Odtworzenie zastępuje dane …       │
│ Odtworzenie zastępuje dane w tele- │  │ Najpierw aplikacja otwiera …       │
│ fonie danymi z kopii. Potrzebne są │  │ Plik kopii                         │
│ trzy rzeczy: plik kopii (…), plik  │  │     friendsheet-kopia.age · 5,3 MB │
│ klucza (…) i hasło.                │  │ Plik klucza                        │
│ Najpierw aplikacja otwiera kopię … │  │      friendsheet-klucz.age · 1 KB  │
│ Na nowym telefonie folder Dysku …  │  │        Wybierz inne pliki          │
│ Plik kopii              nie wybrano│  │ ────────────────────────────────── │
│ (       Wybierz plik kopii       ) │  │ W kopii                            │
│ Plik klucza             nie wybrano│  │ Kopia z           2026-12-15 14:02 │
│ (       Wybierz plik klucza      ) │  │                               dziś │
│ ┌ Hasło ─────────────────────────┐ │  │ Stany bazy w kopii                 │
│ │ ••••••••••                     │ │  │              12 dni, od 2026-12-04 │
│ └────────────────────────────────┘ │  │ Stan z dnia          2026-12-14  ⌄ │
│ ┌────────────────────────────────┐ │  │               w kopii  w telefonie │
│ │ ⚠ Złe hasło albo to nie jest   │ │  │ Spotkania ≠        48           31 │
│ │ plik klucza.                   │ │  │ Notatki            21           21 │
│ │ Dane w telefonie są nietknięte.│ │  │ …                                  │
│ └────────────────────────────────┘ │  │ Wersja bazy                      1 │
│ [         Otwórz kopię           ] │  │ Odcisk danych     7b21e0c94f3a6d58 │
└────────────────────────────────────┘  │ ┌────────────────────────────────┐ │
                                        │ │ ⚠ Uwaga: w telefonie są dane … │ │
Arkusz „Stan z dnia” (O3, wariant B)    │ │ Tego nie da się cofnąć.        │ │
┌────────────────────────────────────┐  │ └────────────────────────────────┘ │
│ Stan z dnia                        │  │ [ Odtwórz stan z 2026-12-14     ] │
│ ○ 2026-12-15 · najnowszy           │  └────────────────────────────────────┘
│   spotkania 31 · notatki 21 ·      │
│   osoby 15                         │
│ ● 2026-12-14                       │
│   spotkania 48 · notatki 21 ·      │
│   osoby 15                         │
│ …                                  │
└────────────────────────────────────┘
```

## Taps
n/a dla H2, bo to ekran rzadki. Dla porządku, najnowszy stan: ⋮ → „Odtwórz z kopii” → „Wybierz plik kopii” → plik w oknie → „Wybierz plik
klucza” → plik w oknie → pole hasła → „Otwórz kopię” → „Odtwórz stan z …” (→ „Zastąp dane” przy danych w telefonie). To 9 albo 10
dotknięć plus hasło i nawigacja po folderach okna. Starszy dzień: +2 (wiersz „Stan z dnia”, dzień w arkuszu). W Grobingu jest jeden
krok mniej, a różnicę daje O1.

## Style rules applied
**Styl D od [[ISSUE-008-style]] (2026-12-16)**, jak [[stan-danych]] i [[konfiguracja-kopii]] — role, krój, kształty i progi: [[style]].
Do ISSUE-008 ekran stał na domyślnym Material 3 Fluttera. Role tego ekranu (nazwa z [[style]] → *Token roles*, w nawiasie rola
`ColorScheme`):

| Rola | Gdzie |
|---|---|
| tekst na tle (`onSurface` na `surface`) | zdania #2–#3, wartości wierszy, liczby |
| tekst pomocniczy (`onSurfaceVariant`) | zdanie #4, etykiety, dopiski („dziś”, „· najnowszy”), zdanie kroku, zdanie #19, etykieta pola bez fokusu, niezaznaczony przycisk wyboru w arkuszu |
| akcent (`primary`) | nagłówek „W kopii”, zaznaczony przycisk wyboru w arkuszu, ⌄, ramka i etykieta pola z fokusem, wskaźnik kroku |
| powierzchnia (`surfaceContainer`) | wypełnienie pola hasła; okno #22 w trybie ciemnym (M3 `AlertDialog` → `surfaceContainerHigh`) |
| tło (`surface`) | arkusz #16 (M3 `BottomSheet` → `surfaceContainerLow`); okno #22 w trybie jasnym — od ekranu odcina je przyciemnienie pod oknem |
| obrys (`outline`), 2 dp | ramka pola hasła |
| uwaga (`errorContainer` / `onErrorContainer`) | problem #8 i #23, uwaga #20. **Kolor nie jest jedynym nośnikiem:** ikona i słowo „Uwaga:” albo zdanie „Dane w telefonie są nietknięte.” |
| dzielnik (`outlineVariant`) | linia przed „W kopii”, wiersze tabeli #17 — dekoracja |
| krój o stałej szerokości (`monospace`) | odcisk #18 |
| znak ≠ | różnica w tabeli #17; kolor nie jest jedynym nośnikiem |

**Przyciski — przycisk z wargą** ([[style]] → *Spacing and shapes*): napis wersalikami, czytnik dostaje zwykłą pisownię.
- **wypełniony:** „Otwórz kopię”, „Odtwórz stan z …” — na ekranie zawsze jedno wypełnione działanie, bo fazy się nie nakładają. „Otwórz
  kopię” bez pliku albo hasła jest wyłączony: szary, bez wargi;
- **obrysowany:** „Wybierz plik kopii”, „Wybierz plik klucza”;
- **przycisk tekstowy bez zmian** (akcent, zwykła pisownia): „Wybierz inne pliki”; w oknie #22 „Anuluj” i „Zastąp dane”.

**Ikony** pełne zaokrąglone, także ⌄ wiersza #15 ([[style]] → *Icons*).

**Kontrast:** każda para tego ekranu jest w [[style]] → *Measurement* (2026-12-16, oba tryby) — także okno #22 (w ciemnym tekst, tekst
pomocniczy i akcent na powierzchni) i arkusz #16 (pary na tle). Trzy pary z pierwszego pomiaru poniżej progu w trybie jasnym — **etykieta
pola hasła z fokusem**, ramka pola wobec własnego wypełnienia i wciśnięty obrysowany przycisk przy wyłączonych animacjach — poprawione tego
samego dnia ([[style]] → *History*), tak samo tekst pomocniczy w wierszu #15 i w dniach arkusza #16 pod nakładką fokusu z klawiatury
(przegląd `ui`, [[style]] → *Measurement* → *Over press and focus overlays*). Wszystkie pary przechodzą w obu trybach.
**Cele dotyku** ≥ 48 dp ([Android](https://developer.android.com/guide/topics/ui/accessibility/apps)) mają przyciski z wargą (`minimumSize`
48 dp i 4 dp miejsca na wargę), przyciski tekstowe, wiersz #15 i każdy dzień w arkuszu (`ListTile` ma co najmniej 56 dp). Elementy
nieaktywne w trakcie kroków są zwolnione z progu (WCAG 1.4.3).

## Criteria → element
| Warunek [[ISSUE-007-restore]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 Kopia z prawdziwymi danymi odtworzona na drugim urządzeniu: ten sam odcisk i te same liczby | #17, #18 · [[stan-danych]] #1a, #3, #5 | przed zastąpieniem: liczby i odcisk w kopii; po nim „Stan danych” mówi „ten sam co niżej”, a autor porównuje odcisk z telefonem źródłowym |
| 2 Przerwane odtworzenie nie rusza danych, które już były | #8, #23 · stan „błąd za punktem zatwierdzenia” | każda odmowa kończy się zdaniem „Dane w telefonie są nietknięte.”; błąd za punktem zatwierdzenia wczytuje aplikację od nowa i każe sprawdzić odcisk. Zabicie aplikacji obsługuje start, bez ekranu |
| 3 Starsza kopia przechodzi przez zmiany bazy; nowsza odrzucona z prośbą o aktualizację | #18, #19, #23 · komunikat „Kopia pochodzi z nowszej wersji…” | starsza: zdanie o przeniesieniu i krok „Przenoszę dane…”; nowsza: odmowa z prośbą o aktualizację ze sklepu |
| 4 Migawka starej bazy przed zmianą schematu, trzy ostatnie zostają | n/a na tym ekranie (O12) | — |
| [[ADR-004-backup-format-and-history]] pkt 4: odtworzenie stanu z wybranego dnia (*Technical Notes* zadania) | #14–#17, #21 | arkusz z dniami i ich liczbami; tabela i przycisk pokazują wybrany dzień. **Warunek nie stoi w *Acceptance Criteria* zadania** — `planning` dopisuje go albo zapisuje, dlaczego nie |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| O1 | **Dwa kroki:** „Otwórz kopię”, a potem „Odtwórz stan z …”. W Grobingu jest jeden przycisk „Odtwórz” | Listę dni i ich liczby da się poznać dopiero po odszyfrowaniu, bo manifest stoi na końcu zaszyfrowanego tara ([[backup-format]]). Autor wybiera stan z tego, co jest w pliku, i przed zastąpieniem widzi „w kopii” obok „w telefonie”. Otwarcie niczego nie zmienia, więc zmienia dopiero drugi przycisk | autor na stopie #1 woli jeden przycisk, który zawsze bierze najnowszy stan, a dzień zostawia komputerowi. To jest sprzeczne z ADR-004 pkt 4 i wymaga nowej decyzji |
| O2 | **Wejście z menu ⋮ na ekranie startowym**, a nie przyciskiem na „Stanie danych” | Lekcja Grobinga (przegląd `ui` ISSUE-022, `settings_screen.dart`): najrzadsza i najważniejsza droga, czyli nowy telefon, nie może się chować pod „Skonfiguruj kopię od nowa”. Na świeżym telefonie „Stan danych” pokazuje „Uwaga: kopii jeszcze nie było” i „Skonfiguruj kopię”, co prowadzi w złą stronę: nowy klucz zamiast odtworzenia | ekran ustawień w późniejszym zadaniu → wejście przenosi się tam, jak w Grobingu |
| O3 | **Wybór dnia: wiersz „Stan z dnia” i arkusz z listą (wariant B)**. Domyślnie najnowszy stan, więc zwykłe odtworzenie na nowym telefonie omija listę | Najczęstszy przypadek (nowy telefon, ISSUE-022, ISSUE-023) chce najnowszego stanu. Starszy dzień jest dla zepsutych danych i kosztuje 2 dotknięcia więcej. Wariant A (lista wszystkich dni od razu na ekranie) spycha przycisk pod 30 wierszy | — (autor wybrał B na stopie #1, 2026-12-15) |
| O4 | Osiem liczb „w kopii” obok „w telefonie” z ≠ przy różnicy, ten sam układ co wynik wczytania na [[stan-danych]] #12 | Autor widzi przed zastąpieniem, co straci, a co dostanie. Ten sam układ, bo ten sam rodzaj porównania jest już na „Stanie danych” | — |
| O5 | W arkuszu przy każdym dniu trzy liczby: spotkania, notatki, osoby. Pełne osiem po wyborze w tabeli #17 | Wybiera się dzień sprzed zepsucia danych, a spadek liczby spotkań albo notatek widać od razu. Osiem liczb w wierszu listy przy 360 dp to trzy linie. Manifest ma liczby tylko dla stanu bieżącego, więc liczby dni powstają przy otwieraniu (krok 6) | `planning`: liczenie 30 stanów trwa na emulatorze dłużej niż ok. 3 s → liczby tylko dla wybranego dnia, a w arkuszu same daty |
| O6 | Przy telefonie z danymi uwaga #20 **i** okno #22; przy pustym telefonie ani jednego, ani drugiego (Grobing D4). Zdanie „Tego nie da się cofnąć.” | Zastąpienie danych jest nieodwracalne, a to jest jedyne miejsce w aplikacji, które celowo kasuje wszystkie dane. Pusty telefon nie ma czego stracić. Grobing D4: bez przycisku „najpierw zrób kopię”, bo kopia nadpisałaby w Dysku plik, z którego właśnie odtwarzamy | `planning` zostawia migawkę danych sprzed odtworzenia (ten sam mechanizm co warunek 4) → zdanie mówi, gdzie ona jest, zamiast „nie da się cofnąć” |
| O7 | Komunikat po odtworzeniu na „Stanie danych” ([[stan-danych]] #1a) żyje do wyjścia z ekranu i nigdzie się nie zapisuje | Wzór Grobinga (`notice`). Autor widzi wynik tam, gdzie porównuje odcisk. Zapis wymagałby zmiany schematu albo pliku obok bazy, a komunikat ogląda się raz ([[stan-danych]] D6) | — |
| O8 | Plik JSON pierwszej wersji wybrany jako plik kopii → komunikat wskazuje „Wczytaj kopię” | Do ISSUE-023 są dwa rodzaje „kopii”: plik pierwszej wersji i kopia zapasowa Friendsheeta. Pomyłka jest prawdopodobna, a komunikat od razu mówi, gdzie iść | `planning`: rozpoznanie pliku pierwszej wersji nie jest tanie (np. pierwszy bajt `{`) → zostaje ogólne „To nie jest plik kopii Friendsheet…” · po ISSUE-023 komunikat wypada razem z „Wczytaj kopię” ([[stan-danych]] D9) |
| O9 | Uszkodzony stan dnia jest w arkuszu nieaktywny, a reszta kopii działa | Jeden zły stan sprzed tygodnia nie powinien blokować odtworzenia dzisiejszego | `planning` odrzuca całą kopię przy jednym złym stanie (np. bo manifest i sumy obejmują wszystkie pliki naraz) → stan znika z ekranu, a odmowa przychodzi przy otwieraniu |
| O10 | Hasło znika z pola i pamięci ekranu zaraz po otwarciu kopii. „Wybierz inne pliki” wraca do fazy 1 i usuwa rozpakowaną kopię | Odszyfrowane dane i hasło są w telefonie tylko tak długo, jak to konieczne. Po otwarciu hasło nie jest już potrzebne | — |
| O11 | „Wstecz” nie działa w trakcie kroków, ani przy otwieraniu, ani przy zastępowaniu (Grobing `PopScope`, [[konfiguracja-kopii]]) | Przy zastępowaniu wynik nie może przepaść niewidziany. Przy otwieraniu scrypt w osobnym wątku i tak trwa do końca | zmierzone otwieranie > 1 min → przycisk „Przerwij” w fazie 1 |
| O12 | Migawka przed zmianą schematu (warunek 4) nie ma elementu na żadnym ekranie, jak w Grobingu (jedna linia w logach) | Schemat v1 nie ma jeszcze żadnej zmiany, więc migawki nie powstają. Ekran pokazywałby pusty wiersz przez cały etap 2 | pierwsza zmiana schematu, po której autor chce zobaczyć, że migawka powstała → wiersz na [[stan-danych]] |

**Dla `planning`** — pytania, od których zależą teksty, a które nie należą do ekranu:
- **Stany dni po odtworzeniu:** czy trafiają do telefonu (`history/`)? Bez tego następna kopia w tle nadpisze plik w Dysku kopią z jednym
  stanem i 30 dni historii zniknie z Dysku. Komunikat #1a mówi o tym tylko wtedy, gdy stany przepadają.
- **Kopia po odtworzeniu na świeżym telefonie** (Grobing D3: ten sam klucz, ten sam plik albo „nie skonfigurowana”) → trzy zdania
  w [[stan-danych]] #1a.
- **Migawka danych sprzed odtworzenia** (O6).
- **Blokada danych:** w której fazie ją brać. Otwarcie nie zmienia danych, ale trwa do minuty, a w tym czasie może ruszyć kopia w tle.
- **Liczby dni** przy otwieraniu albo dopiero w arkuszu (O5).

## Open
Brak. **O3 rozstrzygnięte przez autora 2026-12-15 na stopie #1 [[ISSUE-007-restore]]: wariant (B).** Decyzje O1–O12 przyjęte bez poprawek.
Przy O6 autor wybrał bez migawki zastąpionych danych (D3 = A planu), więc zdanie „Tego nie da się cofnąć.” zostaje.

Rozważane warianty:
- **O3 — układ wyboru dnia:**
  - **(B) — rekomendacja:** pod „Kopia z” i „Stany bazy w kopii” stoi wiersz „Stan z dnia: 2026-12-15 · najnowszy ⌄”. Dotknięcie otwiera
    arkusz z dniami i liczbami. Zwykłe odtworzenie omija listę, a starszy dzień kosztuje 2 dotknięcia więcej.
  - **(A):** wszystkie dni od razu na ekranie jako lista z przyciskami wyboru, z najnowszym zaznaczonym; pod listą tabela i przycisk. Całą
    historię widać od razu, ale przy 30 dniach przycisk jest 30 wierszy niżej.
