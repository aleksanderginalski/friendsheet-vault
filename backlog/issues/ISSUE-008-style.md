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

## Acceptance Criteria
- [ ] **Kierunek wybrany:** 2–3 kierunki (po uwadze autora na stopie #1 — cztery), każdy jasny i ciemny, z ludkiem, na makiecie dodawania
      spotkania. Wybór autora zapisany z datą
      w `05_DESIGN/brand/`.
- [ ] **Wytyczne stylu** w `05_DESIGN/brand/`: role kolorów, krój, ikony, progi z pomiarem kontrastu w obu trybach. Wartości kolorów żyją
      tylko w kodzie (`vault-as-sot.md` → *Ownership*).
- [ ] **H2 — dotknięcia:** typowe spotkanie (trzy osoby, dwie aktywności, nazwa, kilka słów notatki — definicja `ui`; [[PROJECT_BRIEF]] §3a)
      policzone w starej aplikacji i na makiecie. Wynik zapisany przy makiecie. Makieta nie jest krótsza → to wynik, który idzie do autora
      przed ISSUE-009.
- [ ] **Styl w aplikacji:** ekran startowy, „Stan danych”, „Konfiguracja kopii” i „Odtwórz z kopii” w wybranym stylu, jasnym i ciemnym;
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
- **Specyfikacje do aktualizacji przez `ui`:** [[stan-danych]] (#6 usunięte, #7 dopisek, sekcja wyglądu „domyślny Material” → wytyczne),
  [[konfiguracja-kopii]] i [[odtworzenie]] (sekcje kontrastu liczone z nowych tokenów).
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
> `planning`, 2026-12-15, auto-flow. **Nie dotyka danych:** schemat, kopia, odtworzenie i import bez zmian.
> Kierunki, pomiar kontrastu i H2: [[kierunki]] (`05_DESIGN/brand/kierunki.md`, `ui`, 2026-12-15). Makieta (nietrwała):
> `file:///C:/Users/user/AppData/Local/Temp/claude/s/737640841073/scratchpad/makieta-styl.html`.
> Wzór: Grobing — `05_DESIGN/brand/style-b.md` (role, progi ze źródłem) i `grobing-code/lib/app/theme.dart` (jeden dom wartości).

### Already done before stop #1 (`ui`)
- **Wersja 1:** trzy kierunki (A, B, C) na tym samym ekranie „Nowe spotkanie”, jasny i ciemny, ze szkicem ludka 14 × 16 → [[kierunki]].
- **Wersja 2** — uwaga autora na stopie #1 (2026-12-15: „w stronę Duolingo”, ludek „zbyt prosty”): kierunek **D — Pianka** i ludek
  narysowany od nowa z kształtów, w rozdzielczościach 24–56; propozycja 44 piksele szerokości.
- **Wersja 3** — uwaga autora (2026-12-15: „SNES-owy, Sega Genesis vibe”, **tylko maskotka**): ludek jako sprite 16-bit — jedna paleta
  15 kolorów, rampy z przesunięciem barwy, kontur selektywny; palety SNES i Genesis do porównania → [[kierunki]] → *Postać przewodnia*.
  Ekrany kierunków bez zmian; ludek trafia do aplikacji dopiero w ISSUE-024–026, więc wersja 3 nie zmienia kosztu ISSUE-008.
- **Kontrast** 8 palet, wszystkie pary przechodzą (najciaśniej: obrys pola D jasny 3,08 przy progu 3, przycisk D jasny 4,64). Jasna zieleń
  Duolingo z białym napisem miałaby 2,09:1, dlatego przycisk D jest ciemniejszy.
- **H2:** stara aplikacja **15 dotknięć · 7 wpisywań** (z kodu), makieta **9 · 2** (7–9 z parą albo grupą). Warunek 3 spełniony przy
  makiecie; czasu nie mierzono.
- **Kroje:** Fraunces i Pixelify Sans mają polskie znaki (zrzut). Blokada danych przepuszcza `.ttf`/`.otf` (`$KnownBinary` w strażniku),
  więc kroje nie potrzebują wyjątku.

### Scope note
Drobiazgi z przeglądów zostają w tym zadaniu (`pm` pytał o wydzielenie): sześć z siedmiu leży na trzech ekranach, które i tak dostają nowy
motyw, więc jedno przejście `qa` i jeden przegląd `ui` obejmują wszystko. Uwaga z [[ISSUE-005-data-state-screen]] o powtórzonych etykietach
nie wymaga pracy — znika razem z listą „Wszystkie tabele”.

### Decisions for stop #1
**⚠️ STOP (2026-12-15):** autor opisał cel ludka — baza awatarów dla znajomych (jak „Steve” z Minecrafta), w stylu osadników
z Settlers II, do wizualizacji statystyk ([[kierunki]] → *End goal of the figure*). To rozszerzenie zakresu poza ISSUE-008 (model danych,
etap 4, statystyki) — decyzja autora, zanim wygląd ludka i UI pójdą dalej.

**⚠️ D1 otwarte** — autor 2026-12-15 sprostował wcześniejszy zapis „D wybrany”: najpierw kierunek ludka, potem decyzja o UI (A–D).
Ludek w palecie SNES (autor: „Pianka z ludkiem w palecie SNES” — ta część zostaje). Wersje 4–6: warianty ludka,
sześć ujęć i model narysowany metodą sprite'a z RPG na SNES (arkusz 4 kierunki × 4 klatki) jako punkt wyjścia ISSUE-024–025 ([[kierunki]] →
*Figure variants*, *Figure views*, *Figure as an RPG sprite*); nie zmieniają zakresu ISSUE-008. Budowa czeka na „tak” autora.

| # | Decyzja | Opcje | Rekomendacja |
|---|---|---|---|
| D1 | **Kierunek stylu** (⚠️ OPEN w [[kierunki]]) | **D — Pianka** (w stronę Duolingo): biel, płaskie kolory, przyciski i kafelki z wargą, które się wciskają, ludek mówi w dymku i cieszy się po zapisie, wybór niebieski, działanie zielone · **A — Zeszyt:** kartka i atrament, tytuły szeryfowe, ludek wygląda z rogu paska · **B — Piksel:** grube kontury i twarde cienie, tytuły pikselowe · **C — Spokojny Material:** kolory z jednej zieleni, kroje systemowe, ludek tylko w pustych stanach | **D.** Tego chcesz teraz i to samo zapisałeś rok temu w briefie pierwszej wersji („Inspiration: Duolingo”), więc to gust, a nie chwila. D stawia ludka w centrum, czyli tam, gdzie pójdzie praca ISSUE-024–026. Koszt: własny przycisk i kafelek z wargą oraz paleta kolorów aktywności w ISSUE-014. Tracimy spokój A; ekrany do czytania notatek trzymamy białe, z kolorem tylko w akcentach |

### Technical choices (not for decision)
- **Jeden dom wartości:** nowy `lib/app/theme.dart` z `FriendsheetTheme.light` i `.dark` (`ColorScheme`, `TextTheme`, kształty chipów, pól
  i przycisków). `friendsheet_app.dart` bierze motyw stamtąd; `ThemeMode.system` zostaje. Ekrany dalej czytają role `colorScheme`, więc
  się ich nie przepisuje. Przy C: `ColorScheme.fromSeed(seedColor: #43A047)` bez własnych wartości.
- **Kroje (D, A, B)** w `assets/fonts/` z plikiem licencji OFL obok i wpisem w `LicenseRegistry`. **Statyczne odmiany** z oficjalnych
  wydań (D: Nunito 600/700/800/900; A, B: 400/600/700), nie pliki zmienne — Flutter nie mapuje sam `FontWeight` na oś `wght`. Rozmiar
  aplikacji: zmierzony przy wydaniu.
- **Przy D — przycisk i kafelek z wargą:** motyw Fluttera nie rysuje grubszej dolnej krawędzi, więc powstaje jeden własny widżet przycisku
  (pełny i obrysowany) w `lib/app/`, który zastępuje `FilledButton`/`OutlinedButton` na trzech ekranach. Wciśnięcie przesuwa go o wargę;
  przy wyłączonych animacjach bez ruchu. Kafelek wyboru (chip z wargą) powstanie dopiero z pierwszym ekranem, który wybiera (ISSUE-009) —
  dziś żaden ekran go nie ma.
- **Polskie etykiety dostępności:** `flutter_localizations` (SDK, nie pub.dev), `GlobalMaterialLocalizations` i `GlobalWidgetsLocalizations`,
  `supportedLocales` i `locale` = `pl`. Nic nie ściąga z sieci.
- **Twarde spacje:** w stałych tekstach `\u00A0` po „a, i, o, u, w, z” (i wielkich); test skanuje literały tekstowe w `lib/app/`.
- **Łącznik w nazwie pliku:** nierozdzielający (`\u2011`), jeśli krój ma ten znak; inaczej łącznik otoczony `\u2060`. `dev` sprawdza na zrzucie,
  że nie ma pustego prostokąta.
- **Tło okna Androida** w obu trybach = tło motywu (`values/colors.xml`, `values-night/colors.xml`, `launch_background`), żeby start
  w trybie ciemnym nie mignął bielą ([[ISSUE-002-code-repo]]). Obraz ekranu startu zostaje dla ISSUE-026.

### Steps (dev)
> 2026-12-15: kroki 3–6 i dowody warunków 5–10 przeniesione do [[ISSUE-030-review-fixes]]; tu zostają tylko motyw i kroje.

0. **Falsyfikator:** motyw z wybranego kierunku i (D, A, B) krój na ekranie startowym, zrzut na emulatorze w obu trybach, „Zażółć gęślą
   jaźń” we wszystkich odmianach; przy D także przycisk z wargą wciśnięty i puszczony. Złe znaki, odmiana albo warga → stop, zanim reszta.
1. `ui` po „tak”: `05_DESIGN/brand/style.md` (wybrany kierunek słowami autora, role w obu trybach, krój, ikony, odstępy, ton, pomiar) oraz
   sekcje wyglądu i kontrastu w [[stan-danych]], [[konfiguracja-kopii]], [[odtworzenie]]; [[stan-danych]] #6 usunięte, #7 z dopiskiem pod datą.
2. `lib/app/theme.dart` + `friendsheet_app.dart`; kroje i `pubspec.yaml` (D, A, B); przy D przycisk z wargą na trzech ekranach; tło
   okna Androida.
3. `flutter_localizations` i polskie etykiety.
4. „Stan danych”: bez „Wszystkie tabele” (`data_state_screen.dart`; lista tabel w kodzie zostaje tylko tam, gdzie liczy odcisk), „dziś” pod datą
   w wierszu „Ostatnia udana kopia”.
5. „Odtwórz z kopii”: „najnowszy” w kolorze tekstu pomocniczego (#15, #16), łącznik w nazwie pliku (#2).
6. Twarde spacje w stałych tekstach czterech ekranów.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 kierunek wybrany | odpowiedź na stopie #1, zapisana w [[kierunki]] → *Choice* z datą |
| 2 wytyczne | `style.md` od `ui`; przegląd `ui` przed stopem #2 porównuje go z `theme.dart` |
| 3 H2 | [[kierunki]] → *H2* (zrobione) |
| 4 styl w aplikacji | test kontrastu liczony z `FriendsheetTheme.light/dark` (pary z [[kierunki]], progi 4,5 i 3) · test `repo_invariants`: kolory tła okna w obu trybach · zrzuty czterech ekranów × dwa tryby |
| 5 polskie etykiety | test widżetu: `backButtonTooltip` = „Wstecz”, etykieta zamykania menu po polsku · zrzut drzewa dostępności z emulatora |
| 6 bez „Wszystkie tabele” | test: tekst nie występuje; testy odcisku bez zmian i zielone |
| 7 „dziś” pod datą | test widżetu: dopisek niżej niż data i wyrównany do prawej (jak test #13 w `restore_screen_test.dart`) |
| 8 twarde spacje | test skanujący literały w `lib/app/` — zero spacji zwykłej po jednoliterowym słowie |
| 9 „najnowszy” | test widżetu: kolor = `onSurfaceVariant` |
| 10 łącznik | test: nazwa pliku bez zwykłego łącznika · zrzut przy tekście 200 % |

### When the task touches data
Nie dotyka: zmienia wygląd i stałe teksty. Baza, schemat, kopia i odtworzenie bez zmian; testy danych mają zostać zielone bez edycji. Bramka
„Dotyka danych” nie obowiązuje; przerwanie w połowie zostawia najwyżej niespójny wygląd w kodzie, nie w danych.

### Verification steps
**Agent na emulatorze** (wymyślone dane): `flutter test`, `flutter analyze`, `dart format` · zrzuty: start, „Stan danych”, „Konfiguracja kopii”,
„Odtwórz z kopii” (obie fazy) w jasnym i ciemnym · tekst 200 % na „Odtwórz z kopii” · drzewo dostępności po polsku · start w trybie ciemnym
bez białego mignięcia (nagranie ekranu albo seria zrzutów) · `aapt` na wydaniu: dalej bez `INTERNET` · przegląd `ui` jako subagent.

**Autor: odczucie** (stop #2, jeden krok): **wygląd** — zrzuty czterech ekranów w obu trybach i to samo na emulatorze: czy to kierunek,
który wybrałeś?

### Closing (docs)
- **Kod:** `lib/app/theme.dart`, `friendsheet_app.dart`, ekrany z kroków 4–6, `pubspec.yaml`, `assets/fonts/` (D, A, B), przy D widżet
  przycisku z wargą, zasoby Androida z tłem okna, testy.
- **Vault:** ten plik · `BACKLOG.md` · `CURRENT_STATE.md` · `05_DESIGN/brand/kierunki.md` i `style.md` · [[stan-danych]], [[konfiguracja-kopii]],
  [[odtworzenie]] · `DOC_MAP.md`: wiersz `05_DESIGN/` z `brand/` (`kierunki.md`, `style.md`) · wiersz ISSUE-009: układ „Nowe spotkanie”
  z [[kierunki]] jako propozycja do specyfikacji; czas typowego spotkania w starej aplikacji mierzy autor stoperem przed stopem #2 ISSUE-009
  (opcjonalnie, do *Waiting for the author* bez blokady).
- **`friendsheet-agents`:** nic.

### What this plan does not give
Ludka w aplikacji (ISSUE-024–026) · ekranu dodawania (ISSUE-009) · ikon 43 aktywności (ISSUE-014) · wyglądu na prawdziwym telefonie autora
(ISSUE-022) · czasu dodawania w starej aplikacji (H2 — tylko dotknięcia).
