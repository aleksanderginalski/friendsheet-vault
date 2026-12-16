---
title: "ISSUE-008 — Styl: kierunki z ludkiem, jasny i ciemny, makieta dodawania"
type: issue
stage: 2
priority: MUST
created: 2026-12-15
updated: 2026-12-16
---

# ISSUE-008 — Styl: kierunki z ludkiem, jasny i ciemny, makieta dodawania

## Scope
Pierwsze zadanie etapu 2. Aplikacja dostaje własny wygląd zamiast domyślnego Material: `ui` pokazuje 2–3 kierunki stylu z postacią
przewodnią (głowa jak pianka, zielone ciało — D-004 w [[SESSION_STATE]]), każdy w trybie jasnym i ciemnym, na makiecie dodawania spotkania.
Autor wybiera jeden. Na tej samej makiecie liczymy dotknięcia typowego spotkania i porównujemy ze starą aplikacją (hipoteza H2 w
[[PROJECT_BRIEF]] §4: **przed** budową ekranu dodawania). Wybrany styl trafia do kodu i obejmuje ekrany, które już są.

**2026-12-15 — podział (decyzja autora):** drobiazgi z przeglądów ekranów (dawne warunki 5–10) przeszły do [[ISSUE-030-review-fixes]].
Styl czeka na prototyp awatarów znajomych (ISSUE-031), bo styl awatarów najpewniej wyznaczy styl aplikacji ([[kierunki]] → *End goal of
the figure*). Status: `draft`.

**2026-12-16 — ISSUE-031 zamknięte (D-013):** awatary znajomych i ludek-pianka to pixel art w stylu osadników z Settlers II — mała postać
ok. 11 × 19 px, płaskie kolory bez konturu ([[awatary]]). To wejście do wyboru kierunku stylu (D1); ludek na makietach tego zadania
powinien być już w tym stylu.

**2026-12-16 — wybór autora:** *„Duolingo, z pikselowymi awatarami jako akcentem”* → kierunek **D** ([[kierunki]] → *Choice*). Awatary
i ludek trafiają do aplikacji dopiero w etapie 4 (ISSUE-024–026, ISSUE-033); kod tego zadania to motyw D na czterech istniejących ekranach.

## Acceptance Criteria
- [x] **Kierunek wybrany:** 2–3 kierunki (po uwadze autora na stopie #1 — cztery), każdy jasny i ciemny, z ludkiem, na makiecie dodawania
      spotkania. Wybór autora zapisany z datą
      w `05_DESIGN/brand/`.
- [x] **Wytyczne stylu** w `05_DESIGN/brand/`: role kolorów, krój, ikony, progi z pomiarem kontrastu w obu trybach. Wartości kolorów żyją
      tylko w kodzie (`vault-as-sot.md` → *Ownership*).
- [x] **H2 — dotknięcia:** typowe spotkanie (trzy osoby, dwie aktywności, nazwa, kilka słów notatki — definicja `ui`; [[PROJECT_BRIEF]] §3a)
      policzone w starej aplikacji i na makiecie. Wynik zapisany przy makiecie. Makieta nie jest krótsza → to wynik, który idzie do autora
      przed ISSUE-009.
- [x] **Styl w aplikacji:** ekran startowy, „Stan danych”, „Konfiguracja kopii” i „Odtwórz z kopii” w wybranym stylu, jasnym i ciemnym;
      tryb wybiera telefon. Kontrast tekstu ≥ 4,5:1 i elementów ≥ 3:1 w obu trybach.
- Dawne warunki 5–10 (polskie etykiety, „Wszystkie tabele”, „dziś” pod datą, twarde spacje, „najnowszy”, łącznik) →
  [[ISSUE-030-review-fixes]] (2026-12-15).

## Out of Scope
- **Ekran dodawania spotkania w kodzie** i jego pełna specyfikacja → ISSUE-009. Tu powstaje tylko makieta do wyboru stylu i do H2.
- **Ludek w aplikacji:** arkusz póz → ISSUE-024, scena → ISSUE-025, ekran startu, puste ekrany i ikona → ISSUE-026. Tu ludek jest tylko
  szkicem na makietach, żeby było widać, czy pasuje do kierunku.
- **Ikony 43 aktywności i grup** → ISSUE-014. Tu tylko rodzina ikon (np. liniowe czy wypełnione) jako część kierunku.
- **Czas dodawania w starej aplikacji** — mierzy go tylko autor na telefonie (patrz *Technical Notes*), nie blokuje zadania.
- Zmiana danych, schematu, kopii ani odtworzenia — zadanie **nie dotyka danych**.

## Technical Notes
- **Wzór procesu:** Grobing, `{grobing}/grobing-vault/05_DESIGN/brand/` — `references.md` (obrazy z kick-offu jako kanon wyglądu)
  i `style-b.md` (role tokenów, progi z cytowanym źródłem: WCAG 2.2 SC 1.4.3, 1.4.11, 1.4.1, Android 48 dp; jeden dom wartości kolorów:
  `lib/app/theme.dart`). Autor wybierał tam między dwoma stylami na obrazach, nie na opisie.
- **Dziś w kodzie** (`{code}/lib/app/friendsheet_app.dart`): `ThemeData(brightness: …)` jasny i ciemny bez własnych kolorów,
  `ThemeMode.system`. Ekrany biorą kolory z ról `colorScheme` (`onSurface`, `onSurfaceVariant`, `primary`, `outlineVariant`, `error`),
  więc zmiana motywu przejdzie przez nie bez przepisywania ekranów. Własnego `theme.dart` jeszcze nie ma.
- **Specyfikacje do aktualizacji przez `ui`:** [[stan-danych]], [[konfiguracja-kopii]] i [[odtworzenie]] — sekcje wyglądu („domyślny
  Material” → wytyczne) i kontrastu liczone z nowych ról. Zmiany elementów (#6, #7 „Stanu danych”) zrobiło [[ISSUE-030-review-fixes]].
- **Stara aplikacja** (`{old_app}`, tylko do odczytu): dotknięcia dodawania spotkania da się policzyć z kodu ekranu (najkrótsza droga).
  Dawny wygląd i ludek z Midjourney są punktem odniesienia, nie wzorem — wygląd powstaje od nowa ([[PROJECT_BRIEF]] §2).
- **Czas w starej aplikacji** (H2 mówi „dotknięcia i czas”, wiersz tabeli — tylko dotknięcia): autor może zmierzyć stoperem najbliższe
  typowe spotkanie wpisywane w starej aplikacji (do ISSUE-023 i tak wpisuje tylko tam). Wynik przyda się na stopie #2 ISSUE-009.
- **Z [[ISSUE-002-code-repo]]:** możliwe białe mignięcie przy starcie w trybie ciemnym — kolor tła okna Androida w obu trybach do
  sprawdzenia przy stylu; obraz ekranu startu zostaje dla ISSUE-026.
- **Z [[ISSUE-003-data-model]]:** wygląd ikon aktywności i grup ustalają ISSUE-008 (rodzina) i ISSUE-014 (konkretne ikony).
- **Dane osobowe:** makiety i zrzuty tylko z wymyślonymi osobami z jawnie zmyślonych rdzeni (`personal-data.md`). Makieta HTML leży poza
  repozytoriami.

## Implementation plan
> `planning`, 2026-12-15, **przepisany 2026-12-16** (auto-flow) po wyborze autora i D-013 — dawne kroki 3–6 i warunki 5–10 są
> w [[ISSUE-030-review-fixes]]. **Nie dotyka danych:** schemat, kopia, odtworzenie i import bez zmian.
> Kierunki, wybór, pomiar i H2: [[kierunki]]. Makieta wersja 9 (nietrwała, poza repo):
> `file:///C:/Users/user/AppData/Local/Temp/claude/s/491988545661/scratchpad/styl9/makieta-styl9.html` (`#demo` — wypełnione i po
> zapisie, `#demo0` — to samo z inicjałami). Wzór: Grobing — `05_DESIGN/brand/style-b.md` (role, progi ze źródłem)
> i `grobing-code/lib/app/theme.dart` (jeden dom wartości; tło okna Androida w `values/colors.xml` jako lustro motywu).

### Already done before stop #1
- **Wersje 1–8 (2026-12-15):** cztery kierunki (A, B, C, D) na ekranie „Nowe spotkanie”, kontrast ośmiu palet, osiem rund ludka →
  [[kierunki]] → *History*. Ludka rozstrzygnęło ISSUE-031 (D-013: głowa-pianka na bazie awatara, styl osadników).
- **Kierunek wybrany (2026-12-16):** autor do `pm`: *„Duolingo, z pikselowymi awatarami jako akcentem”* → **D — Pianka**, zapis z datą
  w [[kierunki]] → *Choice* (warunek 1; odhacza `docs` przy zamknięciu).
- **Wersja 9 (`ui`, 2026-12-16):** D z awatarami z rundy 3 w dwóch odmianach (popiersia, scena) i B do porównania, jasny i ciemny,
  z przełącznikiem „inicjały — do etapu 4” → [[kierunki]] → *Version 9*. Pomiar tła awatara: w jasnym trybie kółko odcina jasne piksele
  barwą, nie jasnością (pianka 1,12 na kółku, 1,13 na bieli) — awatar stoi obok imienia, więc to nie jest próg dostępności.
- **H2 (warunek 3):** stara aplikacja **15 dotknięć · 7 wpisywań** (z kodu), makieta **9 · 2** przy wyborze z list; przy wpisywaniu z palca,
  czyli drodze autora (stop #1), **11 · 7** — [[kierunki]] → *H2*. Czasu nie mierzono.
- **Drobiazgi z przeglądów** (dawne warunki 5–10) → [[ISSUE-030-review-fixes]], `done` 2026-12-15. Polskie etykiety
  (`flutter_localizations`) są już w kodzie.

### Decisions for stop #1
| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | Kierunek stylu | — | ✅ **D** (autor, 2026-12-16) |
| D2 | **Awatary jako akcent** — ✅ **popiersia** (autor, 2026-12-16: *„tak, popiersia”*; [[kierunki]] → *Choice*). Nie zmienia kodu tego zadania: ustala, co `style.md` mówi o postaciach i co dostanie specyfikacja ISSUE-009 | **popiersia** — twarz na kółku w chipie osoby, para i grupa jako nakładające się kółka · **scena** — „Ostatnio widziani” jako pięć stojących postaci na kafelkach z wargą, imię pod spodem | **Popiersia.** To jest „akcent” z Twojego zdania: postać tylko tam, gdzie jest osoba, i na miejscu inicjału, więc ekran z ISSUE-009 nie zmieni układu, gdy w ISSUE-033 przyjdą awatary. Scena daje więcej gry przy tej samej liczbie dotknięć, ale mieści pięć osób w rzędzie i ucina długie imię |

**Stop #1 — 2026-12-16: „tak, popiersia”.** Uwaga autora przy tym: w „Kto” i „Co robiliście” wpisuje z palca, bo ostatnio widziani
i częste rzadko pasują. Kodu tego zadania nie zmienia; H2 przeliczone dla tej drogi w [[kierunki]] → *H2* — **11 · 7 wobec 15 · 7**
(wcześniej 9 · 2 przy wyborze z list). Wejście do specyfikacji ISSUE-009 (wiersz w BACKLOG przy zamknięciu).

### What you will see after this task
Cztery ekrany, które już są — start, „Stan danych”, „Konfiguracja kopii”, „Odtwórz z kopii” — w stylu D, jasnym i ciemnym według telefonu:
biel (w ciemnym — bardzo ciemna zieleń), gruby krągły krój Nunito, główne przyciski zielone z „wargą” na dole, które przy dotknięciu się
wciskają, napisy przycisków wersalikami, pełne zaokrąglone ikony. Start w trybie ciemnym bez białego mignięcia. **Awatarów, ludka i ekranu
dodawania jeszcze nie ma** — żaden z tych ekranów nie pokazuje osób.

### Technical choices (not for decision)
- **Jeden dom wartości:** nowy `lib/app/theme.dart` — `FriendsheetColors` (wartości D z [[kierunki]] → *Proposed values*, jasne i ciemne)
  i `FriendsheetTheme.light` / `.dark`: `ColorScheme` z rolami, których używają ekrany (`primary`, `onPrimary`, `surface`, `onSurface`,
  `onSurfaceVariant`, `outline`, `outlineVariant`, `error`), `TextTheme` w Nunito, kształty pól i przycisków. `friendsheet_app.dart` bierze
  motyw stamtąd, `ThemeMode.system` zostaje. Ekrany czytają role `colorScheme`, więc się ich nie przepisuje.
- **Role bez pomiaru z 15.12:** `error` (komunikaty na „Stanie danych” i „Odtwórz z kopii”) i `outlineVariant` (dzielniki) — kierunki mierzyły
  tekst, pola, przyciski i wybór. `ui` podaje je w `style.md` z pomiarem (krok 1); wartości idą do `theme.dart`.
- **Krój:** Nunito, statyczne odmiany 400/600/700/800/900 z oficjalnego wydania, w `assets/fonts/` z licencją OFL obok i wpisem
  w `LicenseRegistry` (`main.dart`, jak Grobing z krojem ikon). Nie plik zmienny — Flutter nie mapuje sam `FontWeight` na oś `wght`.
  Polskie znaki są w zestawie latin-ext. Blokada danych przepuszcza `.ttf` (`$KnownBinary`), bez wyjątku. Kroju nic nie pobiera
  w aplikacji; rozmiar wydania zmierzony przy `aapt`.
- **Przycisk z wargą:** motyw Fluttera nie rysuje grubszej dolnej krawędzi, więc powstaje jeden widżet w `lib/app/` (pełny i obrysowany),
  który zastępuje `FilledButton` i `OutlinedButton` na trzech ekranach (`data_state_screen.dart`, `backup_setup_screen.dart`,
  `restore_screen.dart`). `TextButton` (linki, przyciski okien) zostaje z motywu. Wciśnięcie przesuwa przycisk o wargę; przy wyłączonych
  animacjach zmienia tylko kolor. Wyłączony: szary, bez wargi (rola `off` z [[kierunki]]). Cel dotyku ≥ 48 dp jak dziś.
- **Wersaliki tylko na ekranie:** czytnik dostaje zwykły zapis (`Semantics` z etykietą w zwykłej pisowni), bo wersaliki bywają czytane litera
  po literze. Testy, które szukają przycisku po tekście, przechodzą na zwykły zapis przez semantykę — zmienia je `qa`.
- **Ikony:** pełne zaokrąglone warianty z SDK (`Icons.*_rounded`) zamiast obrysowanych (`check_circle_outline`, `error_outline`, `block`,
  `expand_more`). Bez nowego kroju ikon.
- **Nie teraz:** kafelek wyboru z wargą (pierwszy ekran, który wybiera — ISSUE-009) i rola „tło awatara” (pierwszy ekran z postacią —
  ISSUE-033). Oba opisuje `style.md`, w kodzie nie ma ich, bo żaden z czterech ekranów ich nie używa.
- **Tło okna Androida** w obu trybach = tło motywu: `values/colors.xml` i `values-night/colors.xml`, z których biorą je `launch_background.xml`
  (`drawable` i `drawable-v21`) oraz `NormalTheme` w obu `styles.xml` — start w ciemnym nie miga bielą ([[ISSUE-002-code-repo]]). Wartość
  lustrzana do `theme.dart` z komentarzem po obu stronach, jak w Grobingu. Obraz ekranu startu zostaje dla ISSUE-026.

### Steps
0. **Falsyfikator** (`dev`, przed resztą): `theme.dart` z wartościami D i Nunito na ekranie startowym oraz jeden przycisk z wargą na „Stanie
   danych”. Zrzuty z emulatora w obu trybach: „Zażółć gęślą jaźń” we wszystkich pięciu odmianach, przycisk wciśnięty i puszczony, start
   w ciemnym (seria zrzutów). Złe znaki, odmiana, warga albo białe mignięcie → stop, zanim reszta.
1. **`ui`** (subagent, po kroku 0): `05_DESIGN/brand/style.md` — kierunek D słowami autora, role w obu trybach (także `error`, `outlineVariant`,
   `off`, panel, kafelek, tło awatara), krój i odmiany, ikony, odstępy, ton tekstów, reguły postaci z *Version 9* z wyborem D2, pomiar z datą.
   W [[stan-danych]], [[konfiguracja-kopii]] i [[odtworzenie]]: sekcje wyglądu („domyślny Material” → `style.md`) i kontrastu liczone
   z nowych ról.
2. **`dev`:** `theme.dart` w całości + `friendsheet_app.dart`; kroje w `assets/fonts/`, `pubspec.yaml`, licencja w `main.dart`.
3. **`dev`:** przycisk z wargą na trzech ekranach; ikony zaokrąglone.
4. **`dev`:** tło okna Androida w obu trybach.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 kierunek wybrany | ✅ [[kierunki]] → *Choice* (D, 2026-12-16); D2 dopisane tam po stopie #1 |
| 2 wytyczne | `style.md` od `ui` (krok 1); przegląd `ui` przed stopem #2 porównuje go z `theme.dart` |
| 3 H2 | ✅ [[kierunki]] → *H2* i *Version 9* |
| 4 styl w aplikacji | test kontrastu liczony z `FriendsheetTheme.light` / `.dark` — pary z [[kierunki]] → *Contrast* i z `style.md` (`error`, `outlineVariant`), progi 4,5 i 3 · test widżetu przycisku: warga, wciśnięcie, bez ruchu przy wyłączonych animacjach, etykieta czytnika w zwykłej pisowni · test `repo_invariants`: tło okna = tło motywu w obu trybach · zrzuty czterech ekranów × dwa tryby · testy danych bez edycji i zielone |

### When the task touches data
Nie dotyka: zmienia wygląd. Baza, schemat, kopia i odtworzenie bez zmian; testy danych mają zostać zielone bez edycji. Bramka „Dotyka
danych” nie obowiązuje; przerwanie w połowie zostawia najwyżej niespójny wygląd w kodzie, nie w danych.

### Verification steps
**Agent na emulatorze** (wymyślone dane): `flutter test`, `flutter analyze`, `dart format` · zrzuty: start, „Stan danych”, „Konfiguracja kopii”,
„Odtwórz z kopii” (obie fazy) w jasnym i ciemnym · tekst 200 % na czterech ekranach (Nunito jest szersze od Roboto — nic się nie ucina) ·
start w trybie ciemnym bez białego mignięcia (seria zrzutów) · drzewo dostępności: przyciski czytane zwykłym zapisem · `aapt` na wydaniu:
dalej bez `INTERNET`, rozmiar · przegląd `ui` jako subagent.

**Autor: odczucie** (stop #2, jeden krok): **wygląd** — zrzuty czterech ekranów w obu trybach i to samo na emulatorze: czy to D, który
wybrałeś?

### Closing (docs)
- **Kod:** `lib/app/theme.dart`, `friendsheet_app.dart`, `main.dart` (licencja kroju), widżet przycisku z wargą, trzy ekrany, `pubspec.yaml`,
  `assets/fonts/` (Nunito i OFL), `android/app/src/main/res/` (`values/colors.xml`, `values-night/colors.xml`, oba `styles.xml`, oba
  `launch_background.xml`), testy.
- **Vault:** ten plik · `BACKLOG.md` · `CURRENT_STATE.md` (licznik retro: to dziesiąte zamknięte zadanie → retro przed następnym) ·
  `05_DESIGN/brand/kierunki.md` i `style.md` · [[stan-danych]], [[konfiguracja-kopii]], [[odtworzenie]] · `DOC_MAP.md`: wiersz `05_DESIGN/`
  z `brand/style.md` · wiersz ISSUE-009: układ „Nowe spotkanie” i decyzje projektowe z [[kierunki]] → *Version 9* (wynik D2, ✓ po prawej
  stronie chipa) jako propozycja do specyfikacji, **i droga autora: wpisywanie z palca w „Kto” i „Co robiliście” jako główna droga, H2
  11 · 7 wobec 15 · 7** ([[kierunki]] → *H2*); czas typowego spotkania w starej aplikacji autor może zmierzyć stoperem przed stopem #2
  ISSUE-009 (opcjonalnie, bez blokady).
- **`friendsheet-agents`:** nic.

### What this plan does not give
Awatarów i ludka w aplikacji (ISSUE-033, ISSUE-024–026) · ekranu dodawania i kafelka wyboru z wargą (ISSUE-009) · ikon 43 aktywności
(ISSUE-014) · wyglądu na prawdziwym telefonie autora (ISSUE-022) · czasu dodawania w starej aplikacji (H2 — tylko dotknięcia).

## Dev report
> `dev`, 2026-12-16. Flutter 3.41.1 (przypięty). `flutter analyze` czyste, `dart format` zrobione. Testów nie ruszałem. Nowych bibliotek
> nie ma (kroje to zasoby, `flutter_localizations` był wcześniej); uprawnienia bez zmian.

### What was built
- **`lib/app/theme.dart`** — `FriendsheetPalette` (`ThemeExtension`, jasna i ciemna: jedyny dom wartości) i `FriendsheetTheme.light` /
  `.dark`. `ColorScheme` z rolami ekranów, plus `errorContainer` / `onErrorContainer` (ramka ostrzeżenia), neutralne `surfaceContainer*`
  (menu, okna) i przezroczysty `surfaceTint`. Nunito w wagach 400/600/700/800 (bez 500, której nie ma w plikach). Pola wypełnione,
  ramka 2 dp, promień 14.
- **`lib/app/lip_button.dart`** — `LipButton.filled` / `.outlined` na `TextButton` (`backgroundBuilder`, `clipBehavior: Clip.none`).
  Warga 4 dp to twardy cień; wciśnięcie przesuwa przycisk o wargę. Bez animacji wypełniony ciemnieje, a obrysowany zmienia ramkę na
  `outline`. Wyłączony jest szary, bez wargi. Fokus z klawiatury: ramka 3 dp (`onPrimary` na zielonym, `text` na obrysowanym).
  Wersaliki tylko na ekranie; czytnik dostaje zwykły zapis (`semanticsLabel`).
- **Trzy ekrany:** „Wczytaj kopię”, „Skonfiguruj kopię” i „Zrób kopię teraz” na „Stanie danych”, „Utwórz klucz i pierwszą kopię”
  na „Konfiguracji kopii”, pomocnicze `_filled` / `_outlined` na „Odtwórz z kopii”. `TextButton` (linki, przyciski okien) bez zmian.
- **Ikony pełne zaokrąglone:** `check_circle_rounded`, `error_rounded`, `block_rounded`, `expand_more_rounded`, `warning_rounded`.
  `WarningBox`: promień 12 → 16.
- **Kroje:** `assets/fonts/` — pięć plików Nunito (razem 660 KB) i `OFL-Nunito.txt`; `pubspec.yaml` (`fonts`, `assets`); `main.dart` —
  licencja w `LicenseRegistry`.
- **Tło okna Androida:** `values/colors.xml` i `values-night/colors.xml` (`window_background`, lustro `FriendsheetPalette.*.background`),
  oba `launch_background.xml`, `NormalTheme` w obu `styles.xml`.
- **`friendsheet_app.dart`:** motyw z `FriendsheetTheme`, `ThemeMode.system` bez zmian.

### Deviations from the plan
1. **Kroje nie są z gotowego wydania statycznego, bo go nie ma.** `googlefonts/nunito` i `google/fonts` mają tylko plik zmienny, a paczka
   z fonts.google.com zwraca dziś stronę HTML. Odmiany 400–900 zrobione z oficjalnego `Nunito[wght].ttf` (google/fonts, commit
   `604936664fd6`, SHA-256 `bb55a5ca…5207`) narzędziem fontTools 4.69.1 (`varLib.instancer --static --update-name-table`). OFL bez
   zastrzeżonej nazwy, więc nazwa Nunito zostaje. Polskie znaki sprawdzone w tabeli znaków wszystkich pięciu plików i na emulatorze.
2. **Dwie wartości jasne o krok ciemniejsze niż na makiecie** — po pomiarze `ui`: `primary` `#1A871D` → `#19821C` (etykieta pola
   z fokusem 4,32 → 4,60), `outline` `#8C958F` → `#868F89` (ramka wobec wypełnienia pola 2,87 → 3,10). Zapis: [[style]] → *History*.
3. **Poza planem, z przeglądu `ui`:** widoczny fokus z klawiatury (SC 2.4.7), wciśnięty obrysowany bez animacji zmienia ramkę zamiast
   przyciemniać lico (3,74 → 4,94), `WarningBox` z promieniem 16 (decyzja projektowa w [[style]]).
4. **Piąta ikona:** `warning_amber_rounded` (obrysowany trójkąt) → `warning_rounded`; plan wymieniał cztery, reguła ikon z [[style]]
   obejmuje wszystkie.

### Falsifier (step 0)
- „Zażółć gęślą jaźń”: pięć wyraźnie różnych odmian w obu trybach, komplet polskich znaków.
- **Warga — pierwsza próba nie przeszła:** przycisk z `backgroundBuilder` domyślnie przycina do kształtu (`Clip.antiAlias`), a warga leży
  poza nim. Po `clipBehavior: Clip.none` warga jest, a wciśnięty przycisk zjeżdża o 4 dp i warga znika.
- **Start w ciemnym:** 10 klatek od zimnego startu — systemowy ekran startu Androida 12+ ma tło stylu D, bez bieli. Jasne koło w środku
  to domyślna ikona aplikacji (ISSUE-026).

### Checked on the emulator
`Medium_Phone_API_36.1`, wymyślone dane (odcisk `2e61284c…`, nie odcisk prawdziwej kopii). Zrzuty nietrwałe, poza repo:
`file:///C:/Users/user/AppData/Local/Temp/claude/s/491988545661/scratchpad/dev008/`.
- Start, „Stan danych”, „Konfiguracja kopii”, „Odtwórz z kopii” (faza 1) w jasnym i ciemnym: przyciski z wargą, ramka ostrzeżenia,
  pola, błąd „Wpisz hasło”, wyłączony „Otwórz kopię”.
- Tekst 200 %: nic się nie ucina; „Utwórz klucz i pierwszą kopię” łamie się na dwie linie.
- Wyłączone animacje: wciśnięcie bez ruchu (wypełniony ciemnieje, obrysowany ma ciemniejszą ramkę).
- Cel dotyku: przyciski mają 126 px = 48 dp.
- Czytnik: `content-desc` przycisków w zwykłej pisowni („Utwórz klucz i pierwszą kopię”, „Otwórz kopię”).

### For qa
- **Testy, które pewnie padną** (szukają po typie przycisku, ikonie albo tekście napisu): `backup_section_test`,
  `backup_setup_screen_test`, `data_state_screen_test`, `restore_screen_test`. Napis jest na ekranie wersalikami — `find.text` po zwykłym
  zapisie go nie znajdzie; zostaje semantyka (`find.bySemanticsLabel`) albo `find.byType(LipButton)`. Ikony mają końcówkę `_rounded`.
- **Nowe testy z planu:** kontrast liczony z `FriendsheetTheme` (pary z [[style]] → *Measurement*) · `LipButton`: warga, wciśnięcie,
  bez ruchu przy wyłączonych animacjach, etykieta czytnika, fokus · `repo_invariants`: `window_background` = `FriendsheetPalette.*.background`
  w obu trybach.
- **Nie sprawdzone przez `dev`:** faza 2 „Odtwórz z kopii” (wybór stanu — potrzebna otwarta kopia testowa) w obu trybach · `aapt` na
  wydaniu: bez `INTERNET`, rozmiar (kroje +660 KB).

## Verification
> `qa`, 2026-12-16. Flutter 3.41.1. **`flutter test`: 405 zielonych** (było 329 + 49 padniętych po zmianie przycisków: testy szukały
> `FilledButton`, starych ikon i napisów w zwykłej pisowni; poprawione pomocnikiem `findButton`, który szuka przycisku po etykiecie
> z kodu) · `flutter analyze` czyste · `dart format` bez zmian. Zadanie **nie dotyka danych** — bramka „Dotyka danych” nie dotyczy:
> schemat, kopia, import i odtworzenie bez zmian, ich testy zielone bez edycji.

### Conditions → evidence
| Warunek | Dowód |
|---|---|
| 1 kierunek wybrany | [[kierunki]] → *Choice*: D (autor, 2026-12-16), popiersia (stop #1, 2026-12-16) |
| 2 wytyczne | [[style]] (`ui`): role w obu trybach, krój, ikony, kształty, ton, reguły postaci, pomiar z datą; przegląd `ui` porównał go z `theme.dart` — wszystkie pary z progiem zgodne z tokenami |
| 3 H2 | [[kierunki]] → *H2*: 15 · 7 w starej, 9 · 2 przy wyborze z list, **11 · 7 przy wpisywaniu z palca** (droga autora) |
| 4 styl w aplikacji | `theme_test` (8): każda para z [[style]] → *Measurement* ≥ 4,5 / 3 w obu trybach, role `ColorScheme` = paleta, Nunito tylko w wagach z plików, pięć plików i licencja w paczce, wyłączone pole w kształcie stylu, nakładki trzymają 4,5 · `lip_button_test` (15): warga, wciśnięcie, bez ruchu przy wyłączonych animacjach, wyłączony, ramka fokusu, etykieta czytnika w zwykłej pisowni, cel ≥ 48 dp, warga nie jest ucinana · `repo_invariants`: tło okna i ekranu startu = tło motywu w obu trybach · testy dotyku i kontrastu ekranów (`expectTouchAndContrast`, oba tryby) zielone na nowym motywie |

### Emulator (`Medium_Phone_API_36.1`, wymyślone dane, odcisk `2e61284c…` przed i po)
- Cztery ekrany × dwa tryby; „Odtwórz z kopii” obie fazy: tabela, arkusz „Stan z dnia”, starszy dzień z „≠ 1012” (waga 600), okno
  „Zastąpić dane w telefonie?” zamknięte „Anuluj” (wymyślona kopia z ISSUE-007, hasło testowe; nic nie odtworzono).
- Pole z fokusem (zielona ramka i etykieta), wyłączone pole w trakcie otwierania — w obu trybach w kształcie stylu (po poprawce z przeglądu).
- Tekst 200 %: nic się nie ucina. Wyłączone animacje: wciśnięcie bez ruchu. Przyciski 48 dp.
- Zimny start w ciemnym: 10 klatek bez bieli.
- `aapt` na wydaniu: **bez `INTERNET`**; cztery uprawnienia WorkManagera jak od ISSUE-006. APK 55,5 MB (wszystkie architektury), kroje 665 KB.
- `logcat` aplikacji: same wiersze silnika, bez danych.
- Zrzuty (nietrwałe, poza repo): `file:///C:/Users/user/AppData/Local/Temp/claude/s/491988545661/scratchpad/dev008/` i `…/qa008/`.

### ui review (subagent, 2026-12-16)
- **Błąd, poprawiony przed stopem:** wyłączone pole (w trakcie scryptu) wracało do kształtu Material (promień 4, ramka 1 dp) →
  `disabledBorder` w motywie, bez `OutlineInputBorder()` w trzech polach.
- **Drobiazgi poprawione w kodzie:** nakładki przycisków tekstowych i wierszy 6 % (zielony napis wciśnięty 4,30 → ≥ 4,5), także fokus
  i najechanie (domyślne 12 % czerni dawało tekst pomocniczy 4,26 → 5,07) · zdania postępu
  w tekście pomocniczym · wskaźnik 24 dp · wnętrze ramki ostrzeżenia 14 dp · komentarze bez skopiowanych liczb.
- **Drobiazgi zapisane przez `ui` w [[style]] i specyfikacjach:** menu ⋮ jako wyjątek (kształt i cień Material 3) · fokus z klawiatury
  tylko na przycisku z wargą — luka do ISSUE-009 · nazwa pliku pod etykietą już przy zwykłym tekście (Nunito szersze) · „(w tle)” w kolorze
  tekstu.
- Poza zakresem (z przeglądu): komunikat pod polem chowa się za klawiaturą (zachowanie z ISSUE-006 — warto przy formularzu ISSUE-009) ·
  reguła 60 % na telefonie 360 dp (ISSUE-022).

### Stop #2 — author
**Wygląd: „ok”** (autor, 2026-12-16) — zrzuty czterech ekranów w obu trybach i emulator z ostateczną wersją.

### Not checked live
- Wygląd na telefonie autora: kroje, kolory, ekran startu — do sprawdzenia po instalacji (ISSUE-022).
- Ramka fokusu z klawiatury fizycznej — tylko test.
- Wciśnięcie przycisku w trybie ciemnym na żywo — tylko test i zrzut próby.
- „Konfiguracja kopii” w trakcie tworzenia klucza — na żywo nie (to by nadpisało konfigurację emulatora); ten sam motyw pola sprawdzony
  na „Odtwórz z kopii”, stan w testach widżetu.
- Panel wyniku wczytania (#12), komunikat po odtworzeniu (#1a), odmowy — tylko testy widżetu z kontrastem w obu trybach.
- Zimny start w trybie jasnym — kod i test, bez serii zrzutów.
- TalkBack na głos — drzewo dostępności (etykiety w zwykłej pisowni), nie mowa.

### Package files (for `docs`)
- **`friendsheet-code`:** `lib/app/theme.dart` (nowy) · `lib/app/lip_button.dart` (nowy) · `lib/app/friendsheet_app.dart` ·
  `lib/app/data_state_screen.dart` · `lib/app/backup_setup_screen.dart` · `lib/app/restore_screen.dart` · `lib/app/restore_notice.dart` ·
  `lib/app/warning_box.dart` · `lib/main.dart` · `pubspec.yaml` · `assets/fonts/Nunito-Regular.ttf`, `Nunito-SemiBold.ttf`, `Nunito-Bold.ttf`,
  `Nunito-ExtraBold.ttf`, `Nunito-Black.ttf`, `OFL-Nunito.txt` (nowe) · `android/app/src/main/res/values/colors.xml`,
  `values-night/colors.xml` (nowe) · `values/styles.xml`, `values-night/styles.xml`, `drawable/launch_background.xml`,
  `drawable-v21/launch_background.xml` · `test/app/theme_test.dart`, `test/app/lip_button_test.dart` (nowe) · `test/repo_invariants_test.dart` ·
  `test/support/screen_helpers.dart` · `test/app/backup_section_test.dart`, `backup_setup_screen_test.dart`, `data_state_screen_test.dart`,
  `restore_screen_test.dart`.
- **`friendsheet-vault`:** `backlog/issues/ISSUE-008-style.md` · `backlog/BACKLOG.md` · `05_DESIGN/brand/kierunki.md` · `05_DESIGN/brand/style.md`
  (nowy) · `05_DESIGN/stan-danych.md`, `konfiguracja-kopii.md`, `odtworzenie.md` · przy zamknięciu `docs`: `00_START_HERE/CURRENT_STATE.md`,
  `00_START_HERE/DOC_MAP.md`.
- **`friendsheet-agents`:** nic.
