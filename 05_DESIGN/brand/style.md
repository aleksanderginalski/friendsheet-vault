---
title: "Styl D — wytyczne wizualne (ISSUE-008)"
type: style-guide
status: active
owner: ui
source: "wybór autora 2026-12-16 ([[kierunki]] → Choice) · kierunki.md (The four directions, Contrast 2026-12-15, Version 9) · awatary.md · SESSION_STATE D-004, D-013 · friendsheet-code/lib/app/theme.dart i lip_button.dart (stan 2026-12-16) · Flutter 3.41.1 (domyślne role Material 3) · WCAG 2.2 · Android accessibility · wzór procesu: Grobing 05_DESIGN/brand/style-b.md"
created: 2026-12-16
updated: 2026-12-30
---

# Styl D — wytyczne wizualne

> Właściciel: `ui`. Każdy ekran Friendsheeta stoi na tym pliku; specyfikacje w `05_DESIGN/` mówią, których ról używają. **Wartości
> kolorów mają jeden dom: `friendsheet-code/lib/app/theme.dart`** (`FriendsheetPalette.light` i `.dark`). Tu są role, reguły, progi
> i pomiar z datą — wartość szesnastkowa pojawia się tylko w zapisie pomiaru. Co autor oglądał przy wyborze: [[kierunki]] (zapis, nie
> źródło do utrzymywania). Jedyne lustro palety: `colors.xml` w kodzie Androida (tło okna i [[widget-urodzin]]) — test pilnuje, żeby się zgadzało.

## Direction — in the author's words
- **2026-12-16, do `pm`:** *„Duolingo, z pikselowymi awatarami jako akcentem”* → kierunek **D — Pianka** ([[kierunki]] → *Choice*).
- **2026-12-16, stop #1 [[ISSUE-008-style]]:** *„tak, popiersia”* → awatary jako popiersia (D2, *Pixel figures* niżej).

Trzy słowa kierunku: **radosny · zachęcający · z ludkiem w roli głównej**. Biel i płaskie kolory, gruby krągły krój, przyciski z wargą,
które się wciskają; **zieleń to działanie, niebieski to wybór**. Z Duolingo bierzemy język wizualny, a nie postać, krój, dokładne kolory ani
dźwięki; bez serii dni i punktów, bo to dziennik, a nie nauka na czas. **Ekrany do czytania zostają białe, kolor tylko w akcentach**
([[kierunki]] → *The four directions*, wiersz „Ryzyko”).

## Token roles
> **Pułapka nazw:** w `ColorScheme` Fluttera `surface` to **tło** (`FriendsheetPalette.background`), a **powierzchnia**
> (`FriendsheetPalette.surface`) to `surfaceContainer`. Ekrany czytają role `ColorScheme`; przycisk z wargą czyta `FriendsheetPalette`,
> bo `ColorScheme` nie zna wargi ani kafelka.

| Rola | `FriendsheetPalette` | `ColorScheme` | Do czego | Nigdy |
|---|---|---|---|---|
| tło | `background` | `surface`, `surfaceContainerLowest`, `surfaceContainerLow`; `surfaceContainerHigh` w jasnym | tło każdego ekranu i paska, arkusz od dołu (M3: `surfaceContainerLow`), okno w jasnym (M3: `surfaceContainerHigh`; od ekranu odcina je przyciemnienie pod oknem), lico obrysowanego przycisku. **Lustro:** `window_background` w `res/values/colors.xml` i `values-night/colors.xml`, więc start nie miga innym kolorem | — |
| powierzchnia | `surface` | `surfaceContainer`, `surfaceContainerHighest`; `surfaceContainerHigh` w ciemnym | wypełnienie pól, panel wyniku i komunikat po odtworzeniu, menu ⋮ (M3: `surfaceContainer`), okno w ciemnym | granica czegokolwiek — z tłem ma niespełna 1,2:1 (*Measurement*), granicę niesie obrys albo treść |
| tekst | `text` | `onSurface` | treść, wartości, tytuły, wpisywany tekst, pozycje menu; ramka fokusu z klawiatury na obrysowanym przycisku, 3 dp | — |
| tekst pomocniczy | `textMuted` | `onSurfaceVariant` | etykiety, dopiski („dziś”, „najnowszy”), zdania pomocnicze, etykieta pola bez fokusu, niezaznaczony przycisk wyboru | — |
| działanie (akcent) / na nim | `primary` / `onPrimary` | `primary` / `onPrimary`; także `secondary` / `onSecondary` | wypełniony przycisk z wargą i jego ramka fokusu z klawiatury (`onPrimary`, 3 dp), napis obrysowanego przycisku i przycisku tekstowego, nagłówki sekcji, wskaźnik postępu, ramka i etykieta pola z fokusem, zaznaczony przycisk wyboru, ⌄ | wybór (jest niebieski — *Roles described now*) · błąd |
| warga przycisku | `primaryLip` | — | dolna krawędź wypełnionego przycisku, 4 dp; znika przy wciśnięciu | nośnik czegokolwiek (dekoracja) |
| obrys | `outline` | `outline` | ramka pola, 2 dp — jedyna granica pola i tła; krawędź wciśniętego obrysowanego przycisku przy wyłączonych animacjach | tekst |
| dzielnik | `divider` | `outlineVariant`, `DividerTheme` | linie między sekcjami i wiersze tabeli wyniku | jedyna granica czegoś, co się dotyka (dekoracja) |
| kafelek: krawędź / warga | `tileBorder` / `tileLip` | — | obrys 2 dp i warga 4 dp obrysowanego przycisku; od ISSUE-009 także niewybranego kafelka wyboru | nośnik (dekoracja: przycisk rozpoznaje się po napisie) |
| nieaktywne / na nim | `off` / `onOff` | — | wyłączony przycisk z wargą: szary, bez wargi, nie wciska się | — (bez progu, *Thresholds*) |
| błąd | `error` | `error` (`onError` = tło, dziś nieużywane) | komunikat pod polem, ramka i etykieta pola z błędem, komunikat pod „Zrób kopię teraz”, błąd odczytu stanu kopii | działanie, ozdoba |
| uwaga / na niej | `errorContainer` / `onErrorContainer` | to samo | kontener uwagi (`WarningBox`), panel odmowy i przerwania | sam kolor — zawsze ikona i słowo („Uwaga:”, „Nie wczytano”) |

**Podgląd zdjęcia** ([[zdjecia]] F-b, od [[ISSUE-017-photos]]): zawsze **w wartościach trybu ciemnego**, także w jasnym trybie telefonu —
tło, tekst, tekst pomocniczy, akcent, paski systemowe i okno nad podglądem. To reguła, nie nowa rola: wartości i ich pomiar są ciemne
(najciaśniej akcent / tło 7,80, z nakładką 7,08). W kodzie `Theme(data: FriendsheetTheme.dark)` w `photo_viewer_screen.dart`.

### Roles described now, not in code yet
Wchodzą do `theme.dart` z pierwszym ekranem, który ich używa; wtedy `ui` dopisuje pomiar z wartości w kodzie. Wartości pokazane autorowi:
[[kierunki]] → *Proposed values* i *Version 9*; ich pomiar z dziś — *Measurement* → *Candidates*.

| Rola | Pierwszy ekran | Do czego | Reguła |
|---|---|---|---|
| wybrane / na wybranym / obrys wybranego | ISSUE-009 („Nowe spotkanie”) | wybrany kafelek i chip: osoba, aktywność, „Kiedy” | wybór = jasnoniebieskie lico, ciemnoniebieski napis, niebieski obrys **i ✓**, nigdy sam kolor. Od [[ISSUE-020-show-mode]] także pasek „Pokazujesz dziennik” (włączony tryb; słowa i ikona, bez ✓). Niewybrany kafelek: lico tła, krawędź i warga kafelka jak obrysowany przycisk, wciska się tak samo. **Nie przez domyślne role Material:** wybrany `FilterChip` bierze `secondaryContainer`, a ten bez własnej wartości równa się akcentowi (Flutter 3.41.1, `color_scheme.dart`), czyli byłby zielony |
| panel „Zapisane!” / jego tekst | ISSUE-009 | zielony panel po zapisie spotkania, z „Dalej”; znika też sam | jedyne miejsce z wykrzyknikiem (*Tone*); ✓ obok słów; wsuwa się tylko przy włączonych animacjach (*Motion*) |
| tło awatara (`avatarBackground`) — **w kodzie od ISSUE-033** | ISSUE-033 (awatar przy osobie); ludek ISSUE-024–026 | kółko albo kafelek pod pikselową postacią | jasny błękit, w ciemnym granat; reguły w *Pixel figures* |
| kolory osób i aktywności — **w kodzie: osoby od ISSUE-009 (8 kolorów), aktywności od ISSUE-014 (`activityDiscs`, 12 kolorów)** | ISSUE-009 (inicjał na kółku); pełna paleta ISSUE-014 | kółko z białym inicjałem albo białą ikoną | każdy kolor ≥ 4,5:1 z bielą; obok zawsze stoi imię albo nazwa, więc kolor nie jest jedynym nośnikiem. Aktywność: kolor rodziny — podrzędna w kolorze nadrzędnej (K-b); pomiar 12 kolorów (najciaśniej 4,64, najbliższa para ΔE 16,6): [[aktywnosci]] → *Style rules applied* |
| pasek komunikatu / napis na pasku / działanie na pasku (`ColorScheme`: `inverseSurface` / `onInverseSurface` / `inversePrimary`; `snackBarTheme`) — **w kodzie od ISSUE-010** | ISSUE-010 (pasek „Cofnij” po usunięciu, „Zapisano zmiany.”) | krótki komunikat od dołu, z jednym działaniem albo bez | **bez nowych wartości:** pasek = tekst trybu, napis = tło trybu (waga 600); działanie — **jasny: tekst panelu „Zapisane!” trybu ciemnego; ciemny: warga przycisku trybu jasnego** (`primaryLip`). Pływający, promień 16 dp, margines 16 dp, wnętrze jak Material 3 (14 dp w pionie, 16 dp z lewej). Działanie zwykłą pisownią, **waga 700** jak każdy przycisk tekstowy; **nakładka działania — własna `SnackBarAction`** (kolor działania 10 % przy wciśnięciu i fokusie, z rozbłyskiem ok. 20 %), nie 6 % przycisku tekstowego z motywu. Bez ustawienia tych ról Material 3 wziąłby swoje domyślne kolory spoza stylu D. Pomiar: [[spotkanie]] → *Style rules applied* (najciaśniej **4,90** — działanie pod nakładką i rozbłyskiem w jasnym; ciemny 5,28) |

## Typography
- **Krój: Nunito** — gruby, krągły; dołączony do aplikacji w `assets/fonts/`, licencja OFL na liście licencji aplikacji, nigdy pobierany.
  **Statyczne odmiany 400, 600, 700, 800 i 900** — instancje oficjalnego pliku zmiennego z Google Fonts (oficjalne wydanie ma tylko plik
  zmienny; pochodzenie i suma w `pubspec.yaml`), bo Flutter sam nie przekłada `FontWeight` na oś `wght`. **Bez 500:** styl o nią nie prosi.

| Do czego | Waga | Gdzie w kodzie |
|---|---|---|
| tytuły: pasek ekranu (**22 sp**, `BarTitle`), duże nagłówki (nazwa w treści: 24 sp, `screenHeadline`), tytuł okna | 800 | `display*`, `headline*`, `titleLarge` |
| etykiety i nagłówki sekcji, „Uwaga:” | 700 | `titleMedium`, `titleSmall`, `label*`; przycisk tekstowy 15 sp |
| treść | 400 | `body*` |
| wyróżnienie w treści (np. wiersz z różnicą „≠”) | 600 | `data_rows.dart` |
| napis przycisku z wargą | 900, **wersaliki**, 15 sp, odstęp liter 1 | `LipButton` |

- **Wersaliki tylko na ekranie i tylko na przycisku z wargą.** Czytnik dostaje zwykłą pisownię (`semanticsLabel`), bo wersaliki bywają
  czytane litera po literze. Przycisk tekstowy (linki, przyciski okien) i cała reszta tekstu — zwykła pisownia.
- **Odcisk danych:** systemowy krój o stałej szerokości (`monospace`), nie Nunito — odcisk porównuje się znak po znaku. Liczby w wierszach
  mają cyfry tabelaryczne.
- **Tytuł paska to krótki, stały napis aplikacji** („Osoby”, „Kto przy”) w jednej linii 22 sp; gdy brakuje miejsca (wąski ekran, 200 %,
  przycisk obok), zmniejsza się, zamiast tracić litery. **Nazwa z dziennika nie stoi w pasku** — może mieć 50 znaków, więc jest
  nagłówkiem w treści i się zawija (od [[ISSUE-035-bar-title]]). Wyjątek: podgląd zdjęcia, gdzie nazwa jest dopiskiem z wielokropkiem.
- **Wielkość:** skala Material 3 Fluttera bez zmian; tekst rośnie z ustawieniem telefonu. Nunito jest szersze od Roboto — przejście przy
  200 % sprawdza `qa` ([[ISSUE-008-style]] → *Verification steps*).

## Icons
- **Pełne, zaokrąglone:** warianty `Icons.*_rounded` z Material Icons w SDK, bez nowego kroju ikon. Wariantów obrysowanych (`*_outline`,
  `warning_amber*`) nie używamy.
- Ikona ma kolor tekstu, obok którego stoi (w uwadze — tekst uwagi, w panelu wyniku — tekst panelu); ⌄ i ikony działań — akcent. Ikona,
  która coś znaczy, ma obok słowo.
- **W kodzie od [[ISSUE-008-style]]:** `check_circle_rounded`, `error_rounded`, `block_rounded`, `expand_more_rounded`, `warning_rounded`
  (wcześniej warianty obrysowane, a w uwadze trójkąt `warning_amber_rounded`).
- **Osoby i aktywności:** biały inicjał albo biała ikona na kolorowym kółku (kierunek D). **Od [[ISSUE-014-activities]]:** każdy klucz
  ikony starej aplikacji (51 i `category`) ma swoją `Icons.*_rounded`, nieznany i pusty — „inna” (`category_rounded`); grupa bez klucza
  albo z nieznanym — `groups_rounded`. Mapa w kodzie (`lib/app/activity_icons.dart`), tabela ze znaczeniami: [[aktywnosci]] → *Icons*.

## Spacing and shapes
| Element | Miara | Skąd |
|---|---|---|
| margines boczny ekranu | 16 dp | trzy ekrany z listą w kodzie |
| pole | promień 14 dp, ramka 2 dp (obrys; z fokusem akcent, z błędem błąd), wypełnienie — powierzchnia; wysokość 56 dp | `theme.dart` |
| pole wyłączone (np. hasło w trakcie kroków) | ten sam kształt: promień 14 dp, ramka 2 dp w kolorze nieaktywnym (`off`) — nie domyślna ramka Material | `theme.dart` (`disabledBorder`), przegląd `ui` 2026-12-16 |
| przycisk z wargą | promień 16 dp, warga 4 dp; wciśnięty przesuwa się o wargę; pod nim 4 dp miejsca, żeby warga niczego nie dotykała | `lip_button.dart` |
| przycisk z wargą wyłączony | bez wargi, ale **4 dp miejsca pod nim zostaje** — ekran nie podskakuje, gdy przycisk się włącza | `lip_button.dart` (usprawnienie `dev`) |
| panel (wynik, komunikat po odtworzeniu, uwaga) | promień 16 dp, wnętrze 14 dp z każdej strony (także `WarningBox`) | **decyzja projektowa:** jeden promień dla panelu i przycisku (`WarningBox` miał 12 dp, od ISSUE-008 ma 16) |
| działanie w toku | wskaźnik 24 dp, obok zdanie w kolorze tekstu pomocniczego („Wczytuję kopię…”, „Robię kopię…”, kroki konfiguracji i odtworzenia) — na każdym ekranie tak samo | przegląd `ui` 2026-12-16 |
| fokus z klawiatury na przycisku z wargą | ramka 3 dp wewnątrz przycisku | `lip_button.dart`; kolor i pomiar — *Measurement* |
| kafelek wyboru (od [[ISSUE-009-quick-add]]) | promień 14 dp, **wysokość 44 dp** (wnętrze 8 dp u góry i u dołu, z lewej 8 dp przy kółku, 14 dp bez niego, z prawej 12 dp; rośnie z tekstem), cel dotyku 48 dp, rzędy co 4 dp (`runSpacing`), krawędź 2 dp i warga 4 dp; niewybrany — lico tła, krawędź i warga kafelka; wybrany — lico *wybrane*, krawędź i warga w kolorze obrysu wybranego, ✓ po prawej | [[nowe-spotkanie]] |
| fokus z klawiatury na kafelku wyboru i wierszu podpowiedzi | ramka 3 dp **odsunięta o 2 dp od krawędzi**, w kolorze napisu, na którym leży (tekst; na wybranym — *na wybranym*). Bez odsunięcia ramka na wybranym stykałaby się z obrysem wybranego przy 2,50 / 1,98:1. Na kafelku ramka jest nakładką 4 dp od zewnętrznej krawędzi — nie przesuwa treści — a między nią a kółkiem zostaje 1 dp lica (ramka na kółku: 1,47–2,55:1 w jasnym) | [[nowe-spotkanie]] → pomiar 2026-12-16 |
| cel dotyku | ≥ 48 dp: przycisk z wargą (`minimumSize` 48), przycisk tekstowy, wiersz z wyborem, pozycja menu, strzałka wstecz | *Thresholds* |

- **Głębia tylko z wargi:** warga to pas koloru z ostrą krawędzią (w kodzie cień przesunięty o 4 dp, bez rozmycia); rozmytych cieni pod
  przyciskami i panelami nie rysujemy. **Jedyny wyjątek — menu ⋮** (niżej).
- **Wyłączony przycisk:** lico nieaktywne, napis nieaktywny, bez wargi.
- **Nakładka przy dotyku i fokusie** (wiersze, pozycje menu, przycisk tekstowy): lekka, żeby napis pod nią trzymał 4,5:1 — wiersze i menu
  przy dotyku: tekst przy kryciu 6 % (`highlightColor`, `splashColor`); przycisk tekstowy: akcent przy kryciu 6 % przy dotyku i fokusie, 4 %
  przy najechaniu. Domyślne 10 % Material zbijało zielony napis do 4,30 w jasnym (przegląd `ui` 2026-12-16). Fokus z klawiatury i kursor
  na wierszach i w menu — ta sama nakładka co dotyk (`focusColor`, `hoverColor`; pomiar w *Measurement* → *Over press and focus overlays*).
- **Menu ⋮ — wyjątek od płaskości:** zostaje w kształcie Material 3 (promień 4 dp, cień uniesienia 3), pozycje w wadze 700 (`labelLarge`,
  jak każda etykieta działania). **Dlaczego:** menu wysuwa się nad ekran bez przyciemnienia pod spodem, a jego powierzchnia ma z tłem tylko
  1,07 / 1,14:1 — bez cienia jego brzeg by zniknął. Okno i arkusz mają przyciemnienie, więc cienia nie potrzebują. Menu ma dwie rzadkie
  pozycje i zamyka się dotknięciem obok, więc własny kształt nie jest wart kodu.

## Tone of texts
1. Krótko, po polsku, rzeczowo. Aplikacja mówi do Ciebie („w Twoim Dysku Google” — [[konfiguracja-kopii]] #2).
2. **Bez wykrzykników**, z jednym wyjątkiem: „Zapisane!” po zapisie spotkania (ISSUE-009) — chwila radości z kierunku D. Bez emotikonów,
   serii dni i punktów.
3. Komunikat mówi, co się stało i co zrobić, bez ścieżek, treści plików i hasła (wzór: [[stan-danych]] → *Komunikaty nieudanej kopii*).
4. **Twarda spacja** po jednoliterowych słowach („a”, „i”, „o”, „u”, „w”, „z”) w stałych tekstach ([[ISSUE-030-review-fixes]]), między liczbą
   a jednostką („2,2 MB”) i w parze „etykieta liczba” ([[odtworzenie]] → *States*, skrajny). Komunikaty z `lib/backup/` i `lib/import/`
   jeszcze nie — `BACKLOG.md` → *Parked*.
5. Cudzysłowy „…”; data `RRRR-MM-DD`, z godziną `RRRR-MM-DD GG:MM`.
6. Wersaliki tylko na przycisku z wargą (*Typography*).

## Pixel figures — avatars and the marshmallow figure
Źródło: [[kierunki]] → *Version 9* i *Choice*; [[awatary]] (D-013: pixel art w stylu osadników z Settlers II, postać ok. 11 × 19 px, płaskie
kolory bez konturu). **Wynik D2 (autor, 2026-12-16): popiersia.** Postać stoi tylko tam, gdzie jest osoba, i na miejscu inicjału: popiersie
11 × 12 px w 2× na kółku w chipie osoby; para i grupa — do trzech nakładających się kółek. Scena (całe postacie na kafelkach) odrzucona.

1. **Postać nigdy na gołym tle** — na kółku albo kafelku w roli *tło awatara*. Postać nie ma konturu, więc potrzebuje własnego pola. W jasnym
   trybie kółko odcina jasne piksele barwą, nie jasnością ([[kierunki]] → *Pomiar tła awatara*).
2. **Tylko całkowite powiększenia**, bez wygładzania: 2× w chipie i na panelu (28 dp), 3× w wierszu listy (40 dp), 4× w nagłówku (56 dp).
   Popiersie ma 14 wierszy ([[awatary]] → *Base*).
3. **Imię zawsze obok:** awatar nie jest jedynym nośnikiem informacji (SC 1.4.1), więc nie podlega progowi 3:1 dla grafiki (SC 1.4.11).
   Wybór pokazuje ✓ i niebieski obrys.
4. **Ruch staje** przy wyłączonych animacjach (*Motion*).
5. **Kolory interfejsu D bez zmian** — postacie dokładają tylko rolę *tło awatara*.

**Od [[ISSUE-033-avatars-in-app]]** popiersie zajmuje miejsce inicjału u osób, które mają awatar; pozostałe zostają z inicjałem na kolorowym kółku.
Piksel postaci to zawsze całkowita liczba pikseli ekranu. Do ISSUE-024–026 tytuł „Kto dziś był?” jest bez ludka, a panel „Zapisane!” z ✓. **Ludek** (D-004, D-013): głowa-pianka na bazie
awatara, zielone ciało; arkusz póz zatwierdza autor przed kodem animacji (ISSUE-024).

## Motion
- **Ruch staje, gdy telefon ma wyłączone animacje** (ustawienie ułatwień dostępu; w kodzie `MediaQuery.disableAnimationsOf`).
- **Przycisk z wargą** wtedy się nie przesuwa: wypełniony ciemnieje pod palcem, obrysowany zostawia lico i dostaje krawędź w kolorze obrysu
  (pomiar: *Measurement*, wciśnięcie bez ruchu).
- **Przycisk z wargą nie ma rozbłysku ani nakładki** — wciśnięcie pokazuje ruch o wargę, a przy wyłączonych animacjach ściemnienie lica
  (wypełniony) albo ciemniejsza krawędź (obrysowany). Dzięki temu napis trzyma kontrast w każdym stanie: nic nie kładzie się na licu pod nim.
- **Panel „Zapisane!”** pojawia się od razu, bez wsuwania; ludek i postacie stoją (ISSUE-009, etap 4).

## Thresholds — with source
| Próg | Wartość | Źródło |
|---|---|---|
| kontrast tekstu | **≥ 4,5:1** w obu trybach. **Także duży tekst** — WCAG pozwala mu 3:1, ale styl trzyma jeden próg (**decyzja projektowa:** jeden zielony do wszystkiego, mniej pomyłek). Tekst nieaktywnej kontrolki — bez progu | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) SC 1.4.3 Contrast (Minimum), AA: *„The visual presentation of text and images of text has a contrast ratio of at least 4.5:1”*; wyjątek *Incidental* — tekst nieaktywnej kontrolki |
| kontrast elementów | **≥ 3:1** wobec sąsiedniego koloru: ramka pola, wskaźnik postępu, przycisk wyboru (zaznaczony i nie), ikona, która coś znaczy. **Przycisk z napisem nie potrzebuje granicy** — krawędź obrysowanego przycisku i warga to dekoracja. **Ramkę pola liczy się wobec tła na zewnątrz pola**; nieaktywne kontrolki bez progu | WCAG 2.2 SC 1.4.11 Non-text Contrast, AA; [Understanding 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) (odczyt 2026-12-16): *„This success criterion does not require that controls have a visual boundary indicating the hit area”*; w przykładzie pola tekstowego sąsiednim kolorem jest tło na zewnątrz pola |
| fokus z klawiatury | **widoczny**, a jego ramka ma **≥ 3:1** wobec kolorów, z którymi sąsiaduje | WCAG 2.2 SC 2.4.7 Focus Visible, AA; kontrast — SC 1.4.11 (stan kontrolki) |
| kolor jako nośnik | **nigdy jedyny:** uwaga i błąd mają ikonę i słowo, wybór ma ✓, różnica w tabeli ma „≠” | WCAG 2.2 SC 1.4.1 Use of Color, A |
| cel dotyku | **≥ 48 × 48 dp** | [Android — Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps) → *Use large, simple controls* |
| ruch | staje przy wyłączonych animacjach | WCAG 2.2 SC 2.3.3 Animation from Interactions, AAA — miara, nie wymóg |

Kontrast liczy się osobno dla jasnego i ciemnego, z wartości w `theme.dart`, nie z pikseli zrzutu.

## Measurement — 2026-12-16
Wzór WCAG 2.2 (luminancja względna); wartości wczytane z `lib/app/theme.dart` w dniu pomiaru (kod ISSUE-008 przed commitem), skrypt poza
repo. O wyniku decyduje liczba niezaokrąglona; zaokrąglenie do dwóch miejsc jak w [[kierunki]]. **Przelicz przy każdej zmianie palety.**
**Trzeci pomiar tego dnia** — po zmianach `dev` z propozycji niżej (*Below the threshold*): akcent i obrys jasny o krok ciemniejsze, nowe
zachowanie przycisku z wargą (wciśnięcie bez ruchu, ramka fokusu — na wypełnionym w kolorze napisu na akcencie). Pary, których zmiany nie dotknęły, wychodzą jak w pomiarze z 2026-12-15.

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| tekst / tło | treść, tytuły, pasek | 11,84 | 15,42 | 4,5 | ✅ |
| tekst / powierzchnia | wpisywany tekst, panel wyniku, menu, okno w ciemnym | 11,02 | 13,51 | 4,5 | ✅ |
| tekst pomocniczy / tło | etykiety, dopiski, zdania | 5,63 | 8,50 | 4,5 | ✅ |
| tekst pomocniczy / powierzchnia | etykieta pola, dopisek w panelu, treść okna w ciemnym | 5,24 | 7,44 | 4,5 | ✅ |
| na akcencie / akcent | napis wypełnionego przycisku | 4,94 | 6,99 | 4,5 | ✅ |
| akcent / tło — tekst | napis obrysowanego i tekstowego przycisku (także wciśniętego bez ruchu), nagłówki sekcji, przyciski okna w jasnym | 4,94 | 7,80 | 4,5 | ✅ |
| akcent / powierzchnia — tekst | etykieta pola z fokusem: Material 3 rysuje ją w akcencie (Flutter 3.41.1, `input_decorator.dart` → `_InputDecoratorDefaultsM3.floatingLabelStyle`), a jej dolna połowa leży na wypełnieniu pola · przyciski okna w ciemnym | 4,60 | 6,84 | 4,5 | ✅ najciaśniej |
| obrys / tło | ramka pola wobec tła na zewnątrz · krawędź wciśniętego obrysowanego przycisku bez ruchu | 3,33 | 4,33 | 3 | ✅ |
| obrys / powierzchnia | ramka pola wobec własnego wypełnienia | 3,10 | 3,79 | 3 | ✅ |
| błąd / tło | komunikat pod polem i pod przyciskiem | 5,62 | 7,61 | 4,5 | ✅ |
| błąd / powierzchnia | etykieta i ramka pola z błędem | 5,23 | 6,67 | 4,5 | ✅ |
| na uwadze / uwaga | tekst i ikona kontenera uwagi, panel odmowy | 7,97 | 12,07 | 4,5 | ✅ |
| akcent / tło — element | wskaźnik postępu, zaznaczony przycisk wyboru, ⌄ | 4,94 | 7,80 | 3 | ✅ |
| akcent / powierzchnia — element | ramka pola z fokusem | 4,60 | 6,84 | 3 | ✅ |
| tekst pomocniczy / tło — element | niezaznaczony przycisk wyboru (arkusz „Stan z dnia”) | 5,63 | 8,50 | 3 | ✅ |
| na akcencie / wciśnięty wypełniony bez ruchu | lico ściemnione tekstem przy kryciu 12 % | 5,52 | 7,60 | 4,5 | ✅ |
| fokus, obrysowany: ramka (tekst) / tło | ramka 3 dp wobec tła na zewnątrz i lica w środku (oba w kolorze tła) | 11,84 | 15,42 | 3 | ✅ |
| fokus, obrysowany: ramka / warga kafelka | dół ramki nad wargą | 7,79 | 11,67 | 3 | ✅ |
| fokus, obrysowany: ramka / krawędź kafelka | zmiana koloru krawędzi przy fokusie | 9,22 | 9,14 | 3 | ✅ |
| fokus, wypełniony: ramka (na akcencie) / akcent | ramka 3 dp wobec zielonego lica, na którym leży | 4,94 | 6,99 | 3 | ✅ |
| fokus, wypełniony: ramka (na akcencie) / warga | dół ramki nad wargą | 8,20 | 3,84 | 3 | ✅ |
| na błędzie / błąd | `onError` (zmapowane, dziś nieużywane) | 5,62 | 7,61 | 4,5 | ✅ |

**Over press and focus overlays** (po przeglądzie `ui`, 2026-12-16; nakładka zmieszana z kolorem pod nią, potem para jak wyżej). Wiersze:
„Stan z dnia”, dni w arkuszu (#16 [[odtworzenie]]), pozycje menu ⋮. Dotknięcie kładzie podświetlenie i rozbłysk naraz, więc liczone są też
oba w jednym miejscu (łącznie ok. 11,6 %). **Fokus z klawiatury i kursor** na wierszach i w menu: ta sama nakładka, tekst przy kryciu 6 %
(`focusColor`, `hoverColor` w `theme.dart` od piątego pomiaru; wcześniej domyślne 12 % Fluttera 3.41.1 — czerń w jasnym, biel w ciemnym).

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| tekst / tło + dotyk 6 % · + dotyk i rozbłysk | wartość w wierszu, data w arkuszu | 10,67 · 9,64 | 13,23 · 11,20 | 4,5 | ✅ |
| tekst pomocniczy / tło + dotyk 6 % · + dotyk i rozbłysk | etykieta wiersza, dopisek „· najnowszy”, liczby dnia w arkuszu | 5,07 · 4,58 | 7,29 · 6,17 | 4,5 | ✅ |
| akcent / tło + dotyk 6 % · + dotyk i rozbłysk — element | ⌄, zaznaczony przycisk wyboru | 4,45 · 4,02 | 6,70 · 5,67 | 3 | ✅ |
| tekst / powierzchnia + dotyk 6 % · + dotyk i rozbłysk | pozycja menu ⋮ | 9,97 · 9,00 | 11,46 · 9,57 | 4,5 | ✅ |
| tekst / tło + fokus 6 % | wiersz z fokusem z klawiatury | 10,67 | 13,23 | 4,5 | ✅ |
| tekst pomocniczy / tło + fokus 6 % | etykieta i dopisek wiersza z fokusem z klawiatury | 5,07 | 7,29 | 4,5 | ✅ (przy domyślnych 12 %: 4,26 w jasnym) |
| akcent / tło + fokus 6 % — element | ⌄, przycisk wyboru w wierszu z fokusem | 4,45 | 6,70 | 3 | ✅ |
| tekst / powierzchnia + fokus 6 % | pozycja menu z fokusem | 9,97 | 11,46 | 4,5 | ✅ |
| akcent / tło + nakładka przycisku tekstowego 6 % · 4 % | przycisk tekstowy wciśnięty albo z fokusem · pod kursorem | 4,57 · 4,69 | 7,08 · 7,30 | 4,5 | ✅ (przed przeglądem: 10 % → 4,30 w jasnym) |
| akcent / powierzchnia + nakładka przycisku tekstowego 6 % | przyciski okna #22 w ciemnym (w jasnym okno leży na tle — wiersz wyżej) | — | 6,16 | 4,5 | ✅ |

Wszystkie pary na nakładkach przechodzą w obu trybach; `theme_test` sprawdza cztery nakładki (dotyk, rozbłysk, fokus, kursor) dla tekstu
i tekstu pomocniczego.

**Decoration — bez progu** (SC 1.4.11 obejmuje tylko to, czego potrzeba, żeby rozpoznać kontrolkę i jej stan):

| Para | Jasny | Ciemny | Dlaczego bez progu |
|---|---|---|---|
| powierzchnia / tło | 1,07 | 1,14 | pole rozpoznaje się po ramce, panel — po ikonie i słowach |
| dzielnik / tło · dzielnik / powierzchnia | 1,28 · 1,20 | 1,69 · 1,48 | wiersze rozróżnia ich tekst, nie linia |
| krawędź kafelka / tło | 1,28 | 1,69 | obrysowany przycisk rozpoznaje się po napisie (*Thresholds*) |
| warga kafelka / tło | 1,52 | 1,32 | jak wyżej |
| warga przycisku / tło · warga / akcent | 8,20 · 1,66 | 4,28 · 1,82 | przycisk niosą lico i napis; warga mówi tylko „da się wcisnąć” |
| ramka pola wyłączonego (nieaktywne) / tło · / wypełnienie | 1,23 · 1,15 | 1,32 · 1,16 | nieaktywna kontrolka — wyjątek SC 1.4.11; pole niesie etykieta |
| uwaga / tło | 1,14 | 1,11 | kontener niosą ikona i słowo „Uwaga:” |
| nieaktywne: napis / lico | 2,56 | 3,28 | nieaktywna kontrolka — wyjątek SC 1.4.3 i SC 1.4.11 |

**Candidates — role jeszcze nie w kodzie** (wartości z [[kierunki]] → *Proposed values* i *Version 9*, przeliczone tym samym skryptem):

| Para | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|
| na wybranym / wybrane | 7,69 | 11,37 | 4,5 | ✅ |
| obrys wybranego / tło | 3,57 | 7,30 | 3 | ✅ |
| tekst panelu „Zapisane!” / panel | 5,71 | 8,40 | 4,5 | ✅ |
| tło awatara / tło ekranu | 1,27 | 1,85 | — | dekoracja (*Pixel figures*, reguła 3) |

### Below the threshold — proposals for `dev` (2026-12-16)
Wartości zmienia `dev` w `theme.dart`, zachowanie przycisku w `lip_button.dart`; po zmianie `ui` przelicza tabelę.

**Rozwiązane tego samego dnia** (pomiar → zmiana `dev` → ponowny pomiar):
1. **Etykieta pola z fokusem w jasnym — 4,32 → 4,60.** To tekst, więc łamała warunek 4 zadania. Akcent jasny o krok ciemniejszy (*History*).
2. **Ramka pola wobec wypełnienia w jasnym — 2,87 → 3,10.** Nie łamała SC 1.4.11 (sąsiedni kolor pola to tło na zewnątrz, 3,08), ale nie
   miała zapasu. Obrys jasny o krok ciemniejszy (*History*).
3. **Wciśnięty obrysowany przycisk bez ruchu w jasnym — 3,74 → 4,94.** Każde przyciemnienie białego lica spychało zielony napis poniżej 4,5.
   Teraz lico zostaje, a krawędź zmienia się na obrys (3,33 / 4,33 wobec tła); wypełniony dalej ciemnieje (5,52 / 7,60).

4. **Ramka fokusu z klawiatury na wypełnionym przycisku — 2,40 / 1,98 → 4,94 / 6,99** (trzeci pomiar tego dnia). Pierwsza wersja ramki
   była w kolorze tekstu i ginęła na zielonym licu (nad wargą 1,44 w jasnym). Teraz ramka na wypełnionym jest w kolorze napisu na akcencie
   (`onPrimary`), wobec wargi 8,20 / 3,84. Z tłem ekranu zlewa się (1,00 / 1,12), więc czyta się jako pas wewnątrz zielonego lica — sąsiaduje
   z licem i wargą, nie z tłem. Obrysowany przycisk ma ramkę w kolorze tekstu (wiersze wyżej).

5. **Zielony napis przycisku tekstowego pod nakładką — 4,30 → 4,57** w jasnym (przegląd `ui`, czwarty pomiar): nakładka akcentu 6 % zamiast
   domyślnych 10 %.

6. **Tekst pomocniczy na wierszu z fokusem z klawiatury w jasnym — 4,26 → 5,07** (piąty pomiar): `focusColor` i `hoverColor` = ta sama
   nakładka co dotyk (tekst 6 %) zamiast domyślnych 12 % Fluttera.

**Otwarte:** nic — wszystkie pary z progiem przechodzą w obu trybach, także pod nakładkami.

## Known gaps
- **Fokus z klawiatury ma ramkę na przycisku z wargą, kafelku wyboru, wierszu podpowiedzi i ikonie w siatce** (kafelek i wiersz od
  [[ISSUE-009-quick-add]], sprawdzone w przeglądzie `ui` 2026-12-16; ikona w siatce od [[ISSUE-014-activities]] — ramka 3 dp w kolorze
  tekstu, przegląd `ui` 2026-12-18). Przycisk tekstowy pokazuje fokus samą nakładką akcentu (6 %), a wiersze „Stanu danych”, przycisk
  wyboru i pozycje menu — samą nakładką tekstu 6 % (*Measurement*). Wystarcza przy dotyku i TalkBacku (własna ramka); wraca, gdy któryś
  z tych elementów trafi na ekran do wpisywania.
- **Wygląd na prawdziwym telefonie** autora — ISSUE-022.

## History
- 2026-12-30 — v1.11 ([[ISSUE-035-bar-title]]): *Typography* — tytuł paska naprawdę ma 22 sp (od [[ISSUE-008-style]] miał ok. 14: motyw
  brał styl bez wielkości), reguła krótkiego tytułu i nazwy jako nagłówka w treści.
- 2026-12-19 — v1.10 (`docs` przy zamknięciu [[ISSUE-017-photos]], według [[zdjecia]] i przeglądu `ui`): reguła *podgląd zdjęcia* —
  role ciemne w obu trybach, także okno usunięcia nad podglądem. Bez nowych ról i bez zmian wartości palety; miniatury mają promień 14 dp
  jak pole i kafelek.
- 2026-12-18 — v1.9 (`docs` przy zamknięciu [[ISSUE-014-activities]], według specyfikacji [[aktywnosci]] i przeglądu `ui`): rola *kolory
  osób i aktywności* — aktywności w kodzie, 12 kolorów, kolor rodziny (K-b); *Icons* — mapa kluczy starej aplikacji; *Known gaps* — ramka
  fokusu na ikonie w siatce. Bez nowych ról i bez zmian wartości dotychczasowej palety.
- 2026-12-16 — v1.8 (`ui`, przegląd [[ISSUE-010-meeting-list]] przed stopem #2): rola *pasek komunikatu* — **działanie na pasku w ciemnym
  trybie = warga przycisku trybu jasnego** (`primaryLip`) zamiast tekstu panelu „Zapisane!” jasnego trybu (zmiana `qa`, przyjęta). **Powód:**
  `SnackBarAction` we Flutterze 3.41.1 ma własną nakładkę — kolor działania przy kryciu 10 %, a z rozbłyskiem dotyku ok. 20 % — a v1.7
  liczyła kolor tła przy 6 %; pod prawdziwą nakładką tekst „Zapisane!” jasnego spadał na jasnym pasku do 4,39. Teraz 5,28 (ciemny), 4,90
  (jasny, bez zmian wartości). Działanie w wadze 700 jak każdy przycisk tekstowy (było 800 — odstępstwo `dev`, przyjęte); wnętrze paska
  jak Material 3. Bez nowych wartości w palecie.
- 2026-12-16 — v1.7 (`ui`, specyfikacje [[lista-spotkan]] i [[spotkanie]], przed stopem #1 [[ISSUE-010-meeting-list]]): rola *pasek komunikatu*
  opisana przed kodem, z istniejących wartości palety; pierwszy kandydat na działanie (akcent przeciwnego trybu) odrzucony — 4,38 w ciemnym.
- 2026-12-16 — v1.6 (`ui`, przegląd [[ISSUE-009-quick-add]] przed stopem #2): kafelek wyboru 40 → **44 dp** z wnętrzem 8 dp i rzędami co 4 dp —
  przy 40 dp kółko 28 dp stało 6 dp od krawędzi i wchodziło pod ramkę fokusu (7 dp), a ramka na kółku ma w jasnym 1,47–2,55:1. Kółko zostaje
  28 dp (miejsce popiersia), ramka 3 dp odsunięta o 2 dp bez zmian. Rola *wybrane / na wybranym / obrys wybranego* także dla wybranego dnia
  i roku w kalendarzu (`datePickerTheme`) — „niebieski to wybór”.
- 2026-12-16 — v1.5 (`ui`, specyfikacja [[nowe-spotkanie]]): kształt kafelka wyboru i ramka fokusu odsunięta o 2 dp na kafelkach i wierszach
  podpowiedzi (pomiar kandydatów w [[nowe-spotkanie]] → *Style rules applied*). Role *wybrane*, panel „Zapisane!” i kolory osób wchodzą do kodu w ISSUE-009.
- 2026-12-16 — v1 (`ui`, [[ISSUE-008-style]] krok 1, po wyborze autora D i D2 = popiersia): role w obu trybach z mapowaniem na
  `FriendsheetPalette` i `ColorScheme`, role opisane przed kodem (wybór, panel „Zapisane!”, tło awatara, kolory osób i aktywności), krój
  i wagi, ikony, kształty, ton, reguły postaci z [[kierunki]] → *Version 9*, ruch, progi ze źródłem, pomiar z `theme.dart`. Trzy pary poniżej
  progu w jasnym trybie — propozycje dla `dev`. Decyzje projektowe: jeden próg 4,5 dla każdego tekstu, promień panelu 16 dp.
- 2026-12-16 — v1.1 (`ui`, drugi pomiar po zmianach `dev`): **dwie wartości jasnej palety są o krok ciemniejsze niż na makiecie**, którą
  autor wybrał ([[kierunki]] → *Proposed values* zostaje zapisem tego, co pokazano): akcent `#1A871D` → `#19821C` i obrys `#8C958F` → `#868F89`,
  każda o 4 % jasności. **Powód:** etykieta pola z fokusem (akcent na wypełnieniu pola, 4,32 → 4,60) i ramka pola wobec wypełnienia
  (2,87 → 3,10); pomiar z 2026-12-15 tych par nie liczył (akcentu na powierzchni nie było, obrys pola tylko wobec tła). Różnicy gołym okiem nie widać; biały napis
  na przycisku zyskał zapas (4,64 → 4,94). Wciśnięty obrysowany przycisk bez ruchu zmienia krawędź, a nie lico. Ikony pełne w kodzie,
  `WarningBox` z promieniem 16 dp. Fokus z klawiatury ma ramkę 3 dp (dawny *Known gap*, SC 2.4.7). Nowy próg w *Thresholds*: fokus z klawiatury.
- 2026-12-16 — v1.2 (`ui`, trzeci pomiar): ramka fokusu na wypełnionym przycisku w kolorze napisu na akcencie zamiast tekstu (2,40 / 1,98 →
  4,94 / 6,99 wobec lica); obrysowany zostaje z ramką w kolorze tekstu. Wszystkie pary z progiem przechodzą w obu trybach.
- 2026-12-16 — v1.3 (`ui`, po przeglądzie przed stopem #2 i poprawkach `dev`): *Spacing and shapes* — pole wyłączone (promień 14, ramka
  2 dp w kolorze nieaktywnym), wyłączony przycisk z wargą zostawia 4 dp miejsca na wargę (ekran nie podskakuje), `WarningBox` 14 dp z każdej
  strony, działanie w toku: wskaźnik 24 dp i zdanie w kolorze tekstu pomocniczego, lekkie nakładki dotyku i fokusu, menu ⋮ jako jedyny
  wyjątek od płaskości (kształt i cień Material 3, bo nie ma przyciemnienia pod spodem); *Motion* — przycisk z wargą bez rozbłysku i nakładki;
  *Measurement* — napisy na nakładkach (czwarty pomiar) i ramka pola wyłączonego jako dekoracja; *Known gaps* — fokus z klawiatury poza
  przyciskiem z wargą. Jedna para poniżej progu: tekst pomocniczy na wierszu z domyślną nakładką fokusu w jasnym (4,26) — propozycja dla `dev`.
- 2026-12-16 — v1.4 (`ui`, piąty pomiar): `focusColor` i `hoverColor` = tekst przy kryciu 6 %, jak dotyk — tekst pomocniczy na wierszu
  z fokusem 4,26 → 5,07 w jasnym (7,29 w ciemnym). Wszystkie pary z progiem przechodzą w obu trybach, także pod nakładkami.
