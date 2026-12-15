---
title: "ISSUE-030 — Drobiazgi z przeglądów ekranów ISSUE-005–007"
type: issue
stage: 2
priority: MUST
created: 2026-12-15
updated: 2026-12-15
---

# ISSUE-030 — Drobiazgi z przeglądów ekranów ISSUE-005–007

## Scope
Poprawki znalezione przez przeglądy `ui` przy [[ISSUE-005-data-state-screen]], [[ISSUE-006-backup]] i [[ISSUE-007-restore]], wydzielone
z [[ISSUE-008-style]] (warunki 5–10) decyzją autora 2026-12-15 („tak, rób drobiazgi z ISSUE-008”). Nie zależą od wyglądu aplikacji, więc
idą teraz; styl (ISSUE-008) czeka na prototyp awatarów (ISSUE-031). **Bez zmiany motywu i bez nowych krojów.**

## Acceptance Criteria
- [x] **Polskie etykiety dostępności Material** (`flutter_localizations`): czytnik ekranu nie mówi już „Back” ani „Dismiss menu”.
- [x] **Lista „Wszystkie tabele” usunięta** ze „Stanu danych” (D2 w [[stan-danych]]: przy żadnym odtworzeniu nie była potrzebna). Odcisk
      dalej liczy wszystkie tabele i pliki zdjęć. Uwaga z [[ISSUE-005-data-state-screen]] o powtórzonych etykietach znika razem z listą.
- [x] **„dziś”, „wczoraj”, „N dni temu” pod datą**, wyrównane do prawej, w wierszu „Ostatnia udana kopia” na „Stanie danych” (#7), jak
      w [[odtworzenie]] #13.
- [x] **Twarde spacje po jednoliterowych słowach** („a”, „i”, „o”, „u”, „w”, „z”, także wielką literą) we wszystkich stałych tekstach ekranów
      w `lib/app/`: takie słowo nie zostaje na końcu linii.
- [x] **Dopisek „najnowszy”** w kolorze tekstu pomocniczego (`onSurfaceVariant`) na „Odtwórz z kopii”: w wierszu #15 i w arkuszu #16;
      data dalej w kolorze tekstu.
- [x] **Nazwy plików w zdaniu #2 „Odtwórz z kopii”** (`friendsheet-kopia.age`, `friendsheet-klucz.age`) nie łamią się na łączniku przy
      tekście 200 %.

## Out of Scope
- **Wygląd aplikacji** (motyw, kolory, kroje, przycisk) → [[ISSUE-008-style]]. **Awatary i ludek** → ISSUE-031 (prototyp) i etap 4.
- Nazwy plików wybranych przez autora w wierszach „Plik kopii” i „Plik klucza” — to dane z systemu, nie stały tekst.
- Zmiany danych, schematu, kopii i odtworzenia — zadanie **nie dotyka danych**.

## Technical Notes
- Źródła poprawek: [[ISSUE-005-data-state-screen]] (*Verification*, polskie etykiety; obserwacja o „Wszystkich tabelach”) ·
  [[ISSUE-006-backup]] (*Screen review*: twarde spacje, „dziś” pod datą) · [[ISSUE-007-restore]] (*ui review*: „najnowszy”, jednoliterowe
  słowa, łącznik przy 200 %, „dziś” na „Stanie danych”; sprawdzian D2).
- Plan i kroki przeniesione z [[ISSUE-008-style]] → *Implementation plan*, kroki 3–6.

## Implementation plan
> `planning`, 2026-12-15, auto-flow. Stop #1 przyjęty: zakres zaakceptowany przez autora jako część planu ISSUE-008 (warunki 5–10, kroki 3–6),
> potwierdzony zdaniem „tak, rób drobiazgi z ISSUE-008”. **Nie dotyka danych.** Specyfikacje: [[stan-danych]] (#6, #7, D2), [[odtworzenie]]
> (#2, #13, #15, #16) — `ui` dopisuje zmiany przed `dev` (krok 1).

### Steps
1. **`ui`:** [[stan-danych]] — #6 usunięte, D2 zamknięta („nie była potrzebna przy żadnym odtworzeniu ISSUE-007 → usunięta”), #7: dopisek pod
   datą, wyrównany do prawej; [[odtworzenie]] — #2: łącznik nierozdzielający w nazwach plików; #15–#16: „najnowszy” w `onSurfaceVariant`
   (zrobione); reguła twardych spacji w obu i w [[konfiguracja-kopii]].
2. **Polskie etykiety** (`friendsheet_app.dart`, `pubspec.yaml`): `flutter_localizations` z SDK; `localizationsDelegates` =
   `GlobalMaterialLocalizations`, `GlobalWidgetsLocalizations`, `GlobalCupertinoLocalizations`; `supportedLocales` i `locale` = `pl`.
   Nic nie pobiera się z sieci. Testy szukające angielskich podpowiedzi („Back”) — poprawić na polskie.
3. **„Stan danych”** (`data_state_screen.dart`): usunąć `ExpansionTile` „Wszystkie tabele” i stałą `dataStateTableLabels` (używana tylko tam);
   `DataState` i odcisk bez zmian. Dopisek `daysAgo` pod datą z `textAlign: TextAlign.end`, jak w `restore_screen.dart` (#13).
4. **„Odtwórz z kopii”** (`restore_screen.dart`): `_dayLabel` → dwie części tekstu: data w `onSurface`, „ · najnowszy” w `onSurfaceVariant`
   (wiersz #15 i tytuł w arkuszu #16). W zdaniu #2 łącznik w nazwach plików → `‑` (U+2011); jeśli zrzut pokaże pusty prostokąt, łącznik
   otoczony znakami U+2060.
5. **Twarde spacje** w stałych tekstach `lib/app/*.dart`: zwykła spacja po jednoliterowym słowie → U+00A0, zapisane w literałach tak samo jak
   w `CountsTable._together` (znak w źródle).

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 polskie etykiety | test widżetu: `MaterialLocalizations.of(context).backButtonTooltip` = „Wstecz”, `modalBarrierDismissLabel` po polsku · zrzut drzewa dostępności z emulatora (strzałka wstecz, menu ⋮) |
| 2 bez „Wszystkie tabele” | test: tekst „Wszystkie tabele” nie występuje; testy odcisku i `DataState` bez zmian i zielone |
| 3 „dziś” pod datą | test widżetu: dopisek leży niżej niż data i jest wyrównany do prawej (`textAlign: end`), jak test #13 w `restore_screen_test.dart` |
| 4 twarde spacje | test skanujący literały tekstowe w `lib/app/*.dart`: zero zwykłych spacji po jednoliterowym słowie |
| 5 „najnowszy” | test widżetu: część „najnowszy” ma kolor `onSurfaceVariant`, data — `onSurface`; w wierszu i w arkuszu |
| 6 łącznik | test: zdanie #2 nie zawiera zwykłego łącznika w nazwach plików · zrzut zdania #2 przy tekście 200 % |

### When the task touches data
Nie dotyka: zmienia stałe teksty, kolor jednego dopisku i usuwa listę z ekranu. Baza, schemat, kopia, odtworzenie i odcisk bez zmian; testy
danych zostają zielone bez edycji. Przerwanie w połowie zostawia najwyżej część poprawek w kodzie, nie w danych.

### Verification steps
**Agent na emulatorze** (wymyślone dane): `flutter test`, `flutter analyze`, `dart format` · zrzuty „Stanu danych” (świeża kopia z „dziś”,
bez listy) i „Odtwórz z kopii” (#2 przy 200 %, #15, arkusz #16) w trybie jasnym i ciemnym · drzewo dostępności po polsku · `aapt` na
wydaniu: dalej bez `INTERNET` · przegląd `ui` jako subagent.

**Autor: odczucie** (stop #2, jeden krok): **wygląd** — zrzuty dwóch ekranów: lista zniknęła, „dziś” pod datą, „najnowszy” szarszy,
słowa „z”, „w” nie wiszą na końcu linii.

### Closing (docs)
- **Kod:** `lib/app/friendsheet_app.dart`, `lib/app/data_state_screen.dart`, `lib/app/restore_screen.dart`, inne pliki `lib/app/` z twardymi
  spacjami, `pubspec.yaml`, `pubspec.lock`, testy.
- **Vault:** ten plik · [[ISSUE-008-style]] (warunki 5–10 przeniesione, status `draft`, czeka na ISSUE-031) · [[kierunki]] (zapis sesji:
  wersje 1–8, cel ludka) · [[stan-danych]], [[odtworzenie]], [[konfiguracja-kopii]] · `BACKLOG.md`: nowe wiersze ISSUE-030 (`done`)
  i ISSUE-031 (prototyp awatarów, `draft`), ISSUE-008 → `draft` · `CURRENT_STATE.md` (następne: ISSUE-031; licznik retro) ·
  `DOC_MAP.md`: `05_DESIGN/brand/` (`kierunki.md`).
- **`friendsheet-agents`:** nic.

### What this plan does not give
Nowego wyglądu (ISSUE-008) · polskich etykiet w oknach systemu Android (wybór pliku) — to język telefonu · sprawdzenia na telefonie autora
(ISSUE-022).

## Dev report
> `dev`, 2026-12-15. Flutter 3.41.1 (przypięty). `flutter analyze` na `lib/` czysty; dwa błędy w `test/app/data_state_screen_test.dart`
> (odwołanie do usuniętej `dataStateTableLabels`) — testy należą do `qa`.

### What was built
- **Polskie etykiety** — `pubspec.yaml`: `flutter_localizations` z SDK (bez sieci i uprawnień; `pubspec.lock` dostał je i `intl`);
  `friendsheet_app.dart`: `locale` i `supportedLocales` = `pl`, `localizationsDelegates: GlobalMaterialLocalizations.delegates`.
- **„Stan danych”** — usunięte `ExpansionTile` „Wszystkie tabele” i stała `dataStateTableLabels` (używana tylko tam); `DataState` i odcisk
  bez zmian. Dopisek `daysAgo` z `textAlign: TextAlign.end`.
- **„Odtwórz z kopii”** — zdanie #2: `friendsheet‑kopia.age`, `friendsheet‑klucz.age` (zapis z ucieczką `‑`, żeby nikt nie
  „poprawił” go na zwykły łącznik). **Sprostowanie `qa` (przegląd `ui`):** w źródle jest sam znak U+2011 (bajty E2 80 91) z komentarzem
  obok, nie zapis z ucieczką — działa tak samo. `_dayLabel` zwraca `TextSpan`: data bez własnego koloru (dziedziczy `onSurface` wiersza #15 i tytuł
  `RadioListTile` w #16), „ · najnowszy” w `onSurfaceVariant`; oba miejsca przez `Text.rich`.
- **Twarde spacje** — 57 stałych tekstów w `backup_setup_screen.dart`, `data_state_screen.dart`, `restore_notice.dart`,
  `restore_screen.dart`, `start_screen.dart`: zwykła spacja po „a/i/o/u/w/z” (także wielką literą) → U+00A0 w literale, jak
  `CountsTable._together`. Zrobione skryptem poza repo; sprawdzone porównaniem z `HEAD`: po zamianie U+00A0 na spację pliki są identyczne.

### Deviations from the plan
- Twarde spacje także w tytułach i etykietach („Odtwórz z kopii”, „Stan z dnia”, „w pliku”, „w kopii”) — to też stałe teksty. **Skutek dla
  `qa`:** testy szukające tych tekstów ze zwykłą spacją (`find.text('Odtwórz z kopii')`, `find.text('Stan z dnia')`) trzeba przepisać.
- Teksty spoza `lib/app/` (komunikaty z `lib/backup/`, `lib/import/`, które ekran pokazuje jako powód błędu) — poza zakresem planu.

### Smoke checks (dev, emulator `Medium_Phone_API_36.1`, build debug, wymyślone dane)
- **Polskie etykiety:** drzewo dostępności — strzałka wstecz „Wstecz”, bariera menu „Zamknij menu” (było „Back”, „Dismiss menu”).
- **„Stan danych”:** po „Ten sam odcisk…” od razu „Kopia zapasowa” — listy nie ma; „dziś” pod datą „2026-12-15 18:45 (w tle)”, przy prawej
  krawędzi (zrzut).
- **Zdanie #2 przy tekście 200 %:** „(friendsheet‑klucz.age)” przechodzi w całości do nowej linii, znak U+2011 rysuje się (bez pustego
  prostokąta); „w telefonie”, „i odcisk”, „w chmurze” — jednoliterowe słowo przechodzi razem z następnym. Rozmiar tekstu przywrócony do 1,0.
- **„najnowszy”:** wymyślona kopia z 12 dniami (`tool/backup_check.dart fake`, hasło testowe), wgrana jako `friendsheet-kopia-030.age`
  i `friendsheet-klucz-030.age` w Pobranych → faza 2: wiersz #15 i arkusz #16 — dopisek szarszy od daty, w trybie jasnym i ciemnym (zrzuty).
  Nic nie odtworzono; tryb jasny przywrócony.
- **Uwaga z przejścia:** skrypt dotykający ślepo po przełączeniu trybu trafił w ekran główny emulatora i otworzył Aparat (ekran powitalny,
  nic nie zatwierdzone; zamknięty klawiszem HOME). Dalsze kroki szły z czekaniem na element.

### For qa
1. Testy: usunąć test „Wszystkie tabele” (`data_state_screen_test.dart` ok. 246–262 i 849–850), poprawić teksty z twardą spacją.
2. Nowe testy według *AC → evidence* (polskie etykiety, brak listy, „dziś” pod datą, skan literałów, kolor „najnowszy”, łącznik w #2).
3. `aapt` na wydaniu: bez `INTERNET` po dodaniu `flutter_localizations`.
4. Na emulatorze zostały pliki `friendsheet-kopia-030.age` i `friendsheet-klucz-030.age` (wymyślone, hasło testowe `Testowe-haslo-030`) —
   do ponownego użycia albo usunięcia.

## Verification
> `qa`, 2026-12-15. Flutter 3.41.1. **Nie dotyka danych** — bramka „Dotyka danych” nie dotyczy: baza, schemat, kopia i odtworzenie bez zmian;
> testy danych zielone bez edycji.

### Automated (`flutter test`: 378 passed · `flutter analyze`: no issues · `dart format`: clean)
| Warunek | Dowód |
|---|---|
| 1 polskie etykiety | `app_start_test.dart` „ISSUE-030: Flutter's own widgets speak Polish”: `locale` = `pl`, `backButtonTooltip` = „Wstecz”, `menuDismissLabel` = „Zamknij menu”, bariera menu w drzewie dostępności „Zamknij menu”, żadnego „Dismiss”; na „Stanie danych” podpowiedź „Wstecz”, żadnego „Back” |
| 2 bez „Wszystkie tabele” | `data_state_screen_test.dart` „ISSUE-030: no "Wszystkie tabele"”: przy ekranie wysokim na całą listę — „Kopia zapasowa” jest, „Wszystkie tabele”, `ExpansionTile`, „Uczestnictwa”, „Pliki zdjęć” nie; `DataState` liczy 15 tabel, odcisk na ekranie = odcisk z bazy |
| 3 „dziś” pod datą | `backup_section_test.dart` „B — fresh…”: `textAlign: end`, góra dopisku ≥ dół daty, prawe krawędzie równe |
| 4 twarde spacje | `hard_spaces_test.dart`: skan **całych linii** `lib/app/*.dart` (także tekst wewnątrz `${…}`) i końców literałów, gdy zdanie ciągnie się w następnym; reguła sprawdzona na przykładach w obie strony |
| 5 „najnowszy” | `restore_screen_test.dart` „ISSUE-030: " · najnowszy" in the helper colour…”: w wierszu #15 i w arkuszu #16 dopisek `onSurfaceVariant`, data bez własnego koloru (wiersz: `onSurface`); starszy dzień bez dopisku |
| 6 łącznik | `restore_screen_test.dart` „ISSUE-030: sentence #2…”: `(friendsheet‑kopia.age)` i `(friendsheet‑klucz.age)` z U+2011, zwykłego łącznika brak |

**Znalezione przez testy i poprawione:** „(w tle)” przy dacie kopii siedziało w literale wewnątrz `${…}`, którego skrypt `dev` nie widział —
poprawione w `data_state_screen.dart`, a test skanuje teraz całe linie. Testy dostały te same twarde spacje co ekrany; komunikaty
z `lib/backup` i `lib/import` (np. „Pliku kopii nie ma już w Dysku…”, „Otwarta kopia zniknęła z telefonu…”) zostały ze zwykłymi spacjami,
jak w kodzie (poza zakresem). `tester.pageBack()` szuka angielskiej podpowiedzi „Back” — w jednym teście zastąpione dotknięciem „Wstecz”.

### Release build (APK, `aapt`)
`flutter build apk --release` (55,2 MB): uprawnienia `WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` —
te same co od [[ISSUE-006-backup]]; **bez `INTERNET`** po dodaniu `flutter_localizations`.

### Emulator (`Medium_Phone_API_36.1`, wymyślone dane)
- Przejście `dev` (*Smoke checks*) powtórzone w części: „Stan danych” w trybie ciemnym (zrzuty), bez listy, „dziś” pod datą.
- `adb logcat -d` po przejściu: 122 993 linie, **0** linii z rdzeniami wymyślonych osób ani ze słowem „notatk”.
- Zrzuty (poza repo): `e-stan1.png`, `e-stan-dark.png`, `e-stan-dark2.png`, `e-rest200.png`, `e-row-light.png`, `e-row-dark.png`,
  `e-sheet-dark.png` w katalogu tymczasowym sesji.

### ui review (subagent, 2026-12-15)
- **Usterek w kodzie i na zrzutach brak.** Sześć poprawek widocznych i zgodnych ze specyfikacją; elementy i kolejność „Stanu danych” #2–#10
  i „Odtwórz z kopii” #11–#17 zgodne; tryb ciemny; cele dotyku bez zmian (zniknął tylko `ExpansionTile`); na zrzutach tylko liczby, daty
  i nazwy plików wymyślonej kopii.
- **Pomiar:** piksele zrzutów = tokeny (data `#1D1B20` / `#E6E0E9`, dopisek `#49454F` / `#CAC4D0`); kontrast dopisku `onSurfaceVariant`
  na `surface` 8,88:1 (jasny) i 10,91:1 (ciemny), w arkuszu na `surfaceContainerLow` 8,47:1 i 10,02:1. Różnica data–dopisek 1,83:1 (jasny)
  i 1,32:1 (ciemny) — tak dają tokeny, znaczenie niesie słowo.
- **Łącznik przy 200 %:** najdłuższy niełamliwy kawałek ok. 280 dp przy linii ok. 328 dp na telefonie 360 dp — mieści się.
- **Usterka w specyfikacji, poprawiona:** szkic [[stan-danych]] miał „3 dni temu” pod etykietą — przesunięty pod datę, do prawej.
- **Uwagi poza zakresem (dla `docs`, do *Parked*):** (1) komunikaty z `lib/backup/` i `lib/import/` pokazywane na tych ekranach mają
  jeszcze wiszące „w”, „z” (np. „Trwa kopia w tle…”, „Pliku kopii nie ma już w Dysku…”, odmowy odtworzenia, „spotkania z notatką”) —
  zdania w trzech specyfikacjach zawężone do `lib/app/` z odsyłaczem do *Parked*; (2) nieaktywna strzałka wstecz w trakcie kroków nie ma
  etykiety dla czytnika (sprzed tego zadania): `data_state_screen.dart`, `restore_screen.dart`, `backup_setup_screen.dart` — poprawka jednej
  linii (`tooltip: backButtonTooltip`).

### Manual (stop #2) — **„pomiń”** (autor, 2026-12-15)
Krok „wygląd” (lista zniknęła, „dziś” pod datą, „najnowszy” szarszy, jednoliterowe słowa i nazwy plików nie wiszą) — pominięty; zapisane,
nie blokuje. Zrzuty i przegląd `ui` wyżej.

### Not checked live
- Wygląd na telefonie autora — po instalacji ze sklepu (ISSUE-022).
- Czytnik ekranu TalkBack mówiący „Wstecz” na głos — sprawdzone drzewo dostępności (`uiautomator`) i test, nie mowa.
- Arkusz #16 w trybie jasnym — brak zrzutu; ten sam kod co w ciemnym, kolory z motywu, kontrast policzony przez `ui`.

### Package for docs (files this task wrote)
- **`friendsheet-code`:** `lib/app/backup_setup_screen.dart`, `lib/app/data_state_screen.dart`, `lib/app/friendsheet_app.dart`,
  `lib/app/restore_notice.dart`, `lib/app/restore_screen.dart`, `lib/app/start_screen.dart`, `pubspec.yaml`, `pubspec.lock`,
  `test/app/backup_section_test.dart`, `test/app/backup_setup_screen_test.dart`, `test/app/data_state_screen_test.dart`,
  `test/app/restore_screen_test.dart`, `test/app/hard_spaces_test.dart` (nowy), `test/app_start_test.dart`.
- **`friendsheet-vault`:** `backlog/issues/ISSUE-030-review-fixes.md` (nowy), `backlog/issues/ISSUE-008-style.md` (nowy — plan stylu
  i podział), `05_DESIGN/brand/kierunki.md` (nowy — zapis kierunków i celu ludka), `05_DESIGN/stan-danych.md`, `05_DESIGN/odtworzenie.md`,
  `05_DESIGN/konfiguracja-kopii.md`, `backlog/BACKLOG.md`; przy zamknięciu `docs`: `00_START_HERE/CURRENT_STATE.md`, `00_START_HERE/DOC_MAP.md`.
- **`friendsheet-agents`:** nic.

## Closure
> `docs`, 2026-12-15. Zamknięte: sześć warunków ma dowody w *Verification* (testy, emulator, przegląd `ui`); stop #2 „pomiń”. Nie dotyka
> danych — bramka „Dotyka danych” nie dotyczy.

- ✅ `BACKLOG.md`: wiersz ISSUE-030 (`done`), nowy ISSUE-031 (prototyp awatarów, `draft`), ISSUE-008 → `draft` (czeka na ISSUE-031),
  *Parked*: komunikaty z `lib/backup`/`lib/import` z wiszącymi „w”, „z” · etykieta nieaktywnej strzałki wstecz; wiersz ISSUE-022: z ISSUE-030.
- ✅ `CURRENT_STATE.md` (następne: ISSUE-031; retro 8 z 10) · `DOC_MAP.md` (`05_DESIGN/brand/kierunki.md`).
- ✅ Decyzja autora o celu ludka → `kickoff/SESSION_STATE.md` D-012.
- ✅ Specyfikacje [[stan-danych]], [[odtworzenie]], [[konfiguracja-kopii]] aktualne (`ui`).
