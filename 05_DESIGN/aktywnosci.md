---
screen: "Aktywności"
tasks: ["[[ISSUE-014-activities]]"]
journey-step: "PROJECT_BRIEF §3a, krok 1 — „co” w „kto, co, nazwa”: porządek listy, z której autor wybiera przy każdym spotkaniu; §3 Must „aktywności”"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/aktywnosci/makieta-aktywnosci.html, 2026-12-18 (warianty O4 i O6; prawdą jest ten plik)"
updated: 2026-12-30
---

# Aktywności — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-020 tryb pokazywania; ISSUE-016 tego ekranu nie zmienia —
> statystyki aktywności mają własny ekran [[statystyki]], 2026-12-18). Prawdą
> o ekranie jest ten plik; makieta to podgląd. Wzór listy: [[lista-grup]], [[lista-osob]]. Ikony i kolory aktywności opisane tutaj obowiązują
> też na [[nowe-spotkanie]], [[spotkanie]], [[grupa]], [[lista-grup]] i [[osoba]].

## Purpose
Całe drzewo aktywności w jednym miejscu: autor dodaje aktywność, poprawia nazwę, ikonę i miejsce w drzewie, łączy dwie aktywności w jedną
i usuwa niepotrzebną. Ekran do porządków, nie do codziennego wpisu — wpis zostaje na [[nowe-spotkanie]].

## Navigation
- **Wejście (O6):** rekomendacja **W-a** — menu ⋮ na [[ekran-startowy]] → **„Aktywności”**, pierwsza pozycja, nad „Stan danych” (2 dotknięcia).
  Warianty w *Open*.
- **Wiersz aktywności (#A4, #A5)** → arkusz działań (#A6).
- **„Nowa” (#A1)** → arkusz „Nowa aktywność” (#A7), bez nadrzędnej.
- **„Dodaj podrzędną” (#A6)** → #A7 z wybraną nadrzędną. **„Popraw” (#A6)** → #A7 „Popraw aktywność”.
- **„Połącz z inną…” (#A6)** → ekran wyboru celu (#A8), potem podsumowanie (#A9); po „Połącz” powrót tutaj z paskiem i „Cofnij” (#A11).
- **„Usuń” (#A6)** → okno (#A10); po „Usuń” powrót tutaj z paskiem i „Cofnij”.
- **Wstecz** → ekran startowy. Arkusz z niezapisaną zmianą: wstecz zamyka bez pytania (jedna nazwa i jedna ikona — mniej niż okno pytania).
- Po każdym zapisie lista czytana od nowa (nowa nazwa przesuwa wiersz).

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| A1 | **Pasek:** ← „Wróć” · tytuł „Aktywności” (waga 800) · z prawej przycisk tekstowy **„Nowa”** z ikoną `add_rounded` | pasek · przycisk | „Nowa” → #A7 | — | — | warunek 2 · wzór [[lista-grup]] #GL1 |
| A2 | **Liczba:** „67 aktywności” (1 aktywność, 2+ aktywności; twarda spacja). Przy szukaniu: „3 wyniki” (1 wynik, 2–4 wyniki, 5+ wyników; jak [[lista-spotkan]]) — tekst pomocniczy | tekst | — | z bazy | — | wzór [[lista-osob]] #LO2 |
| A3 | **Pole szukania** „Szukaj aktywności”, ikona `search_rounded`, ✕ czyści; przypięte pod paskiem | pole | klawiatura tekstowa; „Szukaj” chowa klawiaturę | puste | — | warunek 1 · stara: szukanie w drzewie |
| A4 | **Wiersz aktywności pierwszego poziomu**, min. 64 dp: kółko 40 dp z białą ikoną (*Icons*) w kolorze aktywności (O4); **nazwa** (waga 700, do dwóch linii, potem wielokropek); pod nią tekst pomocniczy: „4 podrzędne · 312 spotkań” (1 podrzędna, 2–4 podrzędne, 5+ podrzędnych; „bez spotkań”; aktywność bez dzieci — sama liczba spotkań); aktywność spoza „do wyboru”: dopisek „· nie do wyboru przy spotkaniu”; z prawej ›. Cały wiersz to jeden cel; czytnik: „Sport, 4 podrzędne, 312 spotkań, przycisk” | wiersz | dotknięcie → #A6 | — | — | warunek 1 · decyzje A-a, A-b, A-c |
| A5 | **Wiersz podrzędnej** — jak #A4, wcięty o 28 dp; w wcięciu linia drzewa (dzielnik, 2 dp): pionowa wzdłuż dzieci rodzica, pozioma do kółka (ostatnie dziecko — kształt „L”); linia idzie przez całą wysokość wiersza, więc przy tekście 200 % nie ma przerw (odstępstwo `dev` 9, przyjęte w przeglądzie `ui` 2026-12-18). Pod nazwą sama liczba spotkań. Czytnik: „Bieganie, w: Sport, 48 spotkań, przycisk” | wiersz | dotknięcie → #A6 | — | — | warunek 1 · stara: linia drzewa |
| A6 | **Arkusz działań aktywności** (od dołu): kółko 56 dp, nazwa (waga 800), pod nią „w: Sport” albo „pierwszy poziom” i „312 spotkań · 4 podrzędne”. Pod spodem wiersze działań 56 dp, ikona w akcencie: **„Popraw”** (`edit_rounded`) · **„Dodaj podrzędną”** (`add_rounded`, tylko pierwszy poziom) · **„Połącz z inną…”** (`call_merge_rounded`) · **„Usuń”** (`delete_rounded`, napis i ikona w kolorze błędu). Działanie, którego nie można zrobić, jest wyłączone i ma pod sobą powód (tekst pomocniczy): „Połącz” przy rodzicu z dziećmi — „Najpierw połącz albo przenieś jej podrzędne.”; „Usuń” według O1 (rekomendacja a) — „Jest w 312 spotkaniach — połącz ją z inną.” / „Ma podrzędne.” / oba powody naraz: „Jest w 312 spotkaniach i ma podrzędne.” (zmiana `dev`, przyjęta w przeglądzie `ui` 2026-12-18: aktywności z podrzędnymi nie da się też połączyć, więc rada „połącz” byłaby nieprawdą) | arkusz · wiersze | dotknięcie działania → #A7, #A8, #A10 | — | reguły warunków 3–5 | warunki 3–5 · stara: arkusz po przytrzymaniu · decyzja A-b |
| A7 | **Arkusz „Nowa aktywność” / „Popraw aktywność”**. Na górze **podgląd**: kółko 56 dp z wybraną ikoną w kolorze, jaki aktywność dostanie (O4), obok nazwa z pola na żywo. Nowa pierwszego poziomu: kolor według następnego numeru (największy + 1) — po usunięciu ostatnio dodanej baza może dać inny (odstępstwo `dev` 7, przyjęte w przeglądzie `ui` 2026-12-18: kolor to dekoracja, nazwa stoi obok; podrzędna ma kolor nadrzędnej, więc zawsze trafia). **„Nazwa”** — pole aktywne od razu, wielka pierwsza litera, przy poprawce wypełnione, kursor na końcu; licznik „N/50” od 40 znaków; **powtórzona nazwa:** pod polem „Taka aktywność już jest.” i przycisk wyłączony. **„Należy do”** — kafelki wyboru: „Nic — pierwszy poziom” i każda aktywność pierwszego poziomu (alfabetycznie, z kółkiem), bez niej samej; wybrany kafelek z ✓. Aktywność z podrzędnymi: zamiast kafelków zdanie „Ma podrzędne, więc zostaje na pierwszym poziomie.” Poprawka nadrzędnej przy aktywności ze spotkaniami: zdanie według O3 (rekomendacja a: „Jej spotkania zostaną, jak są.”). **„Ikona”** — siatka ikon (*Icons*) w grupach z nagłówkami, 6 w rzędzie, każda kółko 40 dp w celu 48 dp; wybrana z obrysem wybranego 3 dp (odsuniętym o 2 dp) i ✓ w rogu; czytnik: „Ikona: rower, wybrana”. Przycisk z wargą **„Dodaj aktywność”** / **„Zapisz zmiany”** | arkusz · pole · kafelki · siatka · przycisk | klawiatura tekstowa; „Gotowe” zamyka klawiaturę; przycisk zapisuje | nowa: ikona „inna” (`category`), nadrzędna z #A6 albo „Nic”; poprawka: obecne wartości | nazwa obcięta, niepusta, ≤ 50 znaków, **inna niż każdej innej aktywności** bez wielkości liter, polskich znaków i spacji na brzegach; pole nietknięte zostaje co do znaku; przycisk wyłączony przy pustej, powtórzonej i bez zmiany | warunki 2, 3 · stara: jedno okno z nazwą, nadrzędną i siatką · decyzje A-d, A-g |
| A8 | **Ekran „Połącz z inną”** (pełny ekran): ← · tytuł „Połącz z inną” · kółko 56 dp i nazwa źródła jako nagłówek w treści (24 sp, 800, zawija się; od [[ISSUE-035-bar-title]]); przewija się z listą, a pole szukania zostaje na górze · pole szukania jak #A3 · drzewo jak #A4/#A5 **bez źródła**; pod nazwą zdanie „Wybierz, gdzie trafią jej spotkania.” | ekran · pole · lista | dotknięcie wiersza → #A9 | — | — | warunek 4 · stara: wybór celu na pełnym ekranie |
| A9 | **Podsumowanie scalenia** (arkusz nad #A8): obie aktywności obok siebie: kółko źródła → kółko celu. Zdania: „„Kawa na mieście” zniknie. Jej 12 spotkań dostanie „Kawa”.” (czasownik odmieniony jak rzeczownik: „Jej spotkanie dostanie”, „Jej 2 spotkania dostaną” — odstępstwo `dev` 8, przyjęte w przeglądzie `ui` 2026-12-18) · gdy część już ma cel: „3 z nich już mają „Kawa” — tam „Kawa na mieście” po prostu zniknie.” · gdy cel jest podrzędną, według O2 (rekomendacja: „Spotkania dostaną też „Jedzenie i picie”, jeśli jej nie mają.”). Przycisk z wargą **„Połącz”**, pod nim przycisk tekstowy „Wybierz inną” | arkusz · przycisk | „Połącz” → zapis, powrót do listy z paskiem #A11; „Wybierz inną” → #A8 | — | — | warunek 4 · decyzja A-e |
| A10 | **Okno „Usunąć „Wymyślona gra”?”** — „Nie ma jej w żadnym spotkaniu.” · przyciski tekstowe „Zostaw” · „Usuń”, „Usuń” w akcencie (odstępstwo `dev` 3, przyjęte w przeglądzie `ui` 2026-12-18: wzór okien usunięcia spotkania, grupy i ksywki — [[spotkanie]] P-e; wcześniej tu „Anuluj” i „Usuń” w kolorze błędu) | okno | „Usuń” → zapis, pasek #A11 | — | dostępne według O1 | warunek 5 · stara: okno „Usunąć „…”? Tej operacji nie można cofnąć.” |
| A11 | **Pasek komunikatu:** „Dodano „Planszówki”.”, „Zapisano zmiany.”, „Połączono z „Kawa”.” i „Usunięto „Wymyślona gra”.” — dwa ostatnie z **„Cofnij”** (4 s; przy czytniku nie znika sam) | pasek | „Cofnij” → stan sprzed zmiany | — | — | warunki 4, 5, 10 · wzór [[lista-spotkan]] #9 |

### Search rules
Jak [[lista-osob]]: fragment nazwy w dowolnym miejscu, bez wielkości liter i polskich znaków. **Trafiona aktywność pierwszego poziomu →
sama ona**, bez dzieci; **trafiona podrzędna → jej rodzic** (bez liczby, jako nagłówek) **i trafione dzieci** (reguła starej). Nagłówek ma › i też
otwiera #A6 (A-k). Kolejność jak bez szukania.

### Icons — mapa kluczy starej aplikacji (decyzja A-f)
Klucz z bazy (`activities.icon`, `friend_groups.icon`) → `Icons.<nazwa>_rounded` z Fluttera 3.41.1 (wszystkie sprawdzone w `icons.dart`
przypiętego SDK, 2026-12-18). **Znaczenie** wzięte z obrazka starej aplikacji o tym kluczu; obrazków nie bierzemy (generowane, poza stylem D).
Etykieta czytnika po polsku. Klucz nieznany albo pusty → „inna”. Grupy biorą ikony z tej samej mapy; grupa bez klucza albo z kluczem
nieznanym mapie — `groups_rounded` (A-j).
Kolejność w siatce #A7: „inna”, potem grupy niżej.

| Grupa w siatce | Klucz → ikona (etykieta) |
|---|---|
| — | `category` → `category` (inna) |
| Jedzenie i picie | `coffee` → `local_cafe` (kawa) · `meal` → `restaurant` (jedzenie) · `cook` → `soup_kitchen` (gotowanie) · `cake` → `cake` (tort) · `drink` → `sports_bar` (piwo) · `drink2` → `local_drink` (napój) · `bootles` → `liquor` (butelki) |
| Ruch | `walk` → `directions_walk` (spacer) · `running` → `directions_run` (bieg) · `bicycle` → `directions_bike` (rower) · `gym` → `fitness_center` (siłownia) · `pool` → `pool` (basen) · `ski` → `downhill_skiing` (narty) · `boat` → `rowing` (łódka) · `sport` → `emoji_events` (sport) |
| Wyjścia | `cinema` → `movie` (kino) · `party` → `celebration` (impreza) · `dance` → `nightlife` (taniec) · `sing` → `mic` (śpiew) · `guitar` → `music_note` (muzyka) · `museum` → `museum` (muzeum) · `city` → `location_city` (miasto) · `date` → `favorite` (randka) · `suit` → `checkroom` (elegancko) · `superhero` → `shield` (superbohater) |
| Natura | `forrest` → `forest` (las) · `mountain` → `terrain` (góra) · `mountain2` → `hiking` (góry; A-i) · `fire` → `local_fire_department` (ognisko) · `fire2` → `fireplace` (kominek) · `plant` → `eco` (roślina) · `plant2` → `local_florist` (kwiat) · `sauna` → `hot_tub` (sauna) |
| Podróże | `plane` → `flight` (samolot) · `map` → `map` (mapa) · `map2` → `explore` (zwiedzanie) · `backpack` → `backpack` (plecak) |
| W domu i z bliskimi | `house` → `home` (dom) · `house2` → `cottage` (dom z ogrodem) · `family` → `family_restroom` (rodzina) · `meeting` → `table_restaurant` (przy stole) · `rest` → `weekend` (odpoczynek) · `phone` → `call` (telefon) · `laptop` → `laptop` (komputer) · `game` → `casino` (gra) · `book` → `menu_book` (książka) · `paint` → `brush` (malowanie) · `camera` → `photo_camera` (aparat) · `ring` → `diamond` (pierścionek) · `holiday` → `redeem` (święta) · `money` → `payments` (pieniądze) |

52 klucze → 52 różne ikony. Pary starej (`drink`/`drink2`, `fire`/`fire2`, `house`/`house2`, `map`/`map2`, `mountain`/`mountain2`,
`plant`/`plant2`) dostają różne ikony, bo stare obrazki też się różniły. Nowa aktywność z „Nowego spotkania” dostaje klucz `category`, jak
dziś.

**Cel zasobu** (reguła *Visual asset* skilla `ui`): ikona ma pozwolić rozpoznać aktywność wzrokiem na kafelku, zanim przeczyta się nazwę.
Gotowe, gdy autor na mapie w makiecie przy każdej ikonie widzi to samo, co przy starej. Wzór: znaczenie starych obrazków i rodzina ikon stylu
D ([[style]] → *Icons*). Ikon się nie rysuje, tylko wybiera z SDK, więc runda poprawek to zamiana nazwy w tabeli.

## States
| Stan | Co widać |
|---|---|
| pusty | #A1, „Jeszcze nie ma aktywności.” (#A2), pod spodem „Dodasz ją przyciskiem „Nowa” albo przy spotkaniu.” (tekst pomocniczy); bez pola szukania |
| typowy | „67 aktywności”, pole szukania, drzewo: rodzice alfabetycznie, pod każdym jego dzieci alfabetycznie, wszystko rozwinięte (A-a) |
| szukanie | #A2 „3 wyniki”; wiersze według *Search rules*. Nic: „Nic nie pasuje do „…”.” |
| skrajny | **150 aktywności:** zwykłe przewijanie, bez liter i suwaka · **rodzic z 30 podrzędnymi:** linia drzewa wzdłuż wszystkich · **nazwa 50 znaków:** dwie linie, potem wielokropek; w arkuszu w całości · **dwie aktywności o tej samej nazwie z importu:** obie, różnią się nadrzędną i liczbą spotkań; kolejność między nimi po `id` · **aktywność spoza „do wyboru”:** dopisek w #A4 · **klucz ikony nieznany:** ikona „inna” · **tekst 200 %:** wiersze rosną, dopiski łamią się, „Nowa” z ikoną, dopóki się mieści; siatka ikon 4 w rzędzie zamiast 6 |
| błąd | odczyt: zamiast #A2 „Nie udało się odczytać aktywności. Szczegóły: ⋮ → Stan danych.” w kolorze błędu, bez listy · zapis, scalenie albo usunięcie nieudane: arkusz zostaje otwarty, pod przyciskiem „Nie udało się zapisać. Nic się nie zmieniło.” w kolorze błędu (jedna transakcja — warunek zadania) |
| tryb ciemny | role z [[style]] w wartościach ciemnych; kółka w tych samych kolorach co w jasnym (biała ikona ≥ 4,5:1 w obu) |
| tryb pokazywania (ISSUE-020) | n/a — aktywności nie mają notatek; czy zarządzanie znika w tym trybie, rozstrzyga ISSUE-020 |

## Sketch
```
┌──────────────────────────────────┐
│ ←  Aktywności            + Nowa  │  A1
│ 67 aktywności                    │  A2
│ ┌ 🔍 Szukaj aktywności         ┐ │  A3
│ (☕) Jedzenie i picie          › │  A4
│      3 podrzędne · 402 spotkania │
│  ├ (🍺) Piwo                   › │  A5
│  │      88 spotkań               │
│  ├ (☕) Kawa                   › │
│  │      120 spotkań              │
│  └ (☕) Kawa na mieście        › │
│         12 spotkań               │
│ (🏆) Sport                     › │
│      4 podrzędne · 312 spotkań   │
│  ├ (🏃) Bieganie               › │
│  …                               │
└──────────────────────────────────┘
 Arkusz A6 (dotknięcie „Kawa na mieście”):
┌──────────────────────────────────┐
│ (☕) Kawa na mieście             │
│      w: Jedzenie i picie         │
│      12 spotkań                  │
│ ✎  Popraw                        │
│ ⇉  Połącz z inną…                │
│ 🗑  Usuń  (wyłączone)            │
│    Jest w 12 spotkaniach —       │
│    połącz ją z inną.             │
└──────────────────────────────────┘
```

## Taps
Ekran do porządków, nie do wpisu spotkania — H2 się nie zmienia (ikony zamiast liter nie dokładają dotknięć na [[nowe-spotkanie]]).
Porównanie ze starą (zakładka „Aktywności” w dolnym pasku):

| Działanie | Stara | Tutaj (W-a) |
|---|---|---|
| scalić „Kawa na mieście” z „Kawa” | zakładka · przytrzymanie · „Połącz z…” · szukanie · cel · „POŁĄCZ” = **5** + wpisanie | ⋮ · „Aktywności” · wiersz · „Połącz z inną…” · szukanie · cel · „Połącz” = **6** + wpisanie |
| dodać podrzędną z ikoną | zakładka · „+” przy rodzicu · nazwa · ikona · „Zapisz” = **4** + wpisanie | ⋮ · „Aktywności” · wiersz rodzica · „Dodaj podrzędną” · nazwa · ikona · „Dodaj aktywność” = **6** + wpisanie |

O jedno–dwa dotknięcia więcej niż w starej, bo menu ⋮ zamiast zakładki (W-a), a działania z dotknięcia zamiast z przytrzymania (A-b).
W-b z *Open* oszczędza jedno dotknięcie.

## Style rules applied
- **Bez nowych ról interfejsu.** Tło, tekst, tekst pomocniczy, akcent (#A1, działania #A6), błąd („Usuń”, komunikaty), dzielnik (linia drzewa
  — dekoracja: drzewo niosą wcięcie i czytnik „w: Sport”), kafelek wyboru i *wybrane* (#A7 „Należy do” i siatka ikon), pasek komunikatu.
  Pomiar tych par: [[style]] → *Measurement*, [[lista-osob]] i [[spotkanie]] → *Style rules applied*.
- **Rola *kolory aktywności* dostaje pełną paletę** ([[style]] → *Roles described now*). Propozycja dla `theme.dart` — 12 kolorów zamiast
  8: wartości wychodzą do kodu, tu tylko pomiar.
- **Ikona na kółku:** biała, w proporcji kółka grup (`IconDisc`: 16/28 — 16 dp na 28 dp, 23 dp na 40 dp, 32 dp na 56 dp). Kółko, ikona
  i kolor to dekoracja w rozumieniu SC 1.4.11, bo nazwa zawsze stoi obok i czytnik ją czyta (jak inicjał — [[style]] → *Pixel figures*,
  reguła 3); próg trzyma tylko biała ikona na swoim kółku, 4,5:1 (decyzja stylu D).
- **Wybrana ikona w siatce:** obrys wybranego 3 dp odsunięty o 2 dp od kółka i ✓ — kolor nigdy nie jest jedynym nośnikiem wyboru (SC 1.4.1).
- Cele: wiersz ≥ 64 dp, działanie ≥ 56 dp, ikona w siatce 48 dp, „Nowa” ≥ 48 dp.

**Pomiar palety — 2026-12-18** (wzór WCAG 2.2, skrypt poza repo; różnica kolorów ΔE w CIELAB). Kandydaci do `theme.dart`:

| Kolor | Biała ikona | Uwaga |
|---|---|---|
| `#C93A32` | 5,08 | z obecnych ośmiu |
| `#B05E14` | 4,71 | z obecnych ośmiu |
| `#8A6B00` | 5,02 | nowy (musztarda) |
| `#1A871D` | 4,64 | z obecnych ośmiu — najciaśniej |
| `#0F7C74` | 5,05 | z obecnych ośmiu |
| `#0A6E99` | 5,67 | nowy (morski) |
| `#1A73B8` | 5,01 | z obecnych ośmiu |
| `#4B55C8` | 6,12 | nowy (indygo) |
| `#7B45C2` | 6,05 | z obecnych ośmiu |
| `#A23C8C` | 5,90 | z obecnych ośmiu |
| `#B8325E` | 5,74 | nowy (malina) |
| `#5E6B2E` | 5,80 | nowy (oliwka) |

- Wszystkie ≥ 4,5:1 z bielą — kółko w tym samym kolorze w jasnym i ciemnym, jak dziś.
- **Najbliższa para: ΔE 16,6** (`#0A6E99` / `#1A73B8`). W obecnych ośmiu dwa kolory prawie się pokrywają: `#B05E14` / `#B85A0B`, ΔE 6,2 —
  w nowej palecie aktywności nie ma `#B85A0B`.
- Kółko wobec tła (jasne 4,64–6,12, ciemne 2,84–3,75) — bez progu, dekoracja (wyżej).

## Criteria → element
| Warunek [[ISSUE-014-activities]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 drzewo | #A2–#A5, *Search rules* | dwa poziomy, liczba podrzędnych, alfabet, szukanie z regułą starej, aktywności spoza „do wyboru” z dopiskiem |
| 2 dodawanie | #A1, #A6 „Dodaj podrzędną”, #A7 | nazwa, nadrzędna, ikona; powtórzenie odrzucone pod polem |
| 3 poprawka | #A6 „Popraw”, #A7 | nazwa, ikona, nadrzędna; aktywność z podrzędnymi bez wyboru nadrzędnej |
| 4 scalanie | #A6, #A8, #A9, #A11 | źródło i cel, ile spotkań dostanie cel, ile już go ma; „Cofnij” |
| 5 usuwanie | #A6, #A10, #A11 | według O1; powód przy wyłączonym „Usuń” |
| 6 ikony | *Icons*; zmiany w [[nowe-spotkanie]] #7, #9, [[spotkanie]] #P5, [[grupa]] #G2, [[lista-grup]] #GL3, [[osoba]] #R8 | ikona zamiast litery; ikona grupy z importu |
| 7 kolory | *Style rules applied* → pomiar palety | 12 kolorów ≥ 4,5:1 z bielą; zasada według O4 |
| 8 ponowny import | — (bez ekranu) | zdanie [[ekran-startowy]] S5 mówi już „wszystko” — bez zmiany tekstu |
| 10 wygląd i dostępność | *Style rules applied*, *States*, #A4, #A5, #A7 (czytnik), #A11 (czas) | — |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| A-a | Drzewo **zawsze rozwinięte**, bez zwijania sekcji (stara: zwijane) | 67 aktywności to kilka ekranów, a szukanie dociera do każdej; zwijanie dokłada dotknięcie i stan do pamiętania | autor gubi się przy przewijaniu albo prosi o zwijanie |
| A-b | **Dotknięcie wiersza otwiera arkusz działań** (stara: przytrzymanie) | przytrzymania nie widać i czytnik go nie ogłasza; reszta aplikacji działa dotknięciem | — |
| A-c | W wierszu **liczba spotkań** | porządki to decyzje „co z czym połączyć”: rzadko używana aktywność jest kandydatem do scalenia albo usunięcia | autor nie patrzy na liczby |
| A-d | **Domyślna ikona nowej aktywności: „inna”** (stara: pierwsza z siatki, plecak) | plecak przy „Planszówkach” byłby pomyłką; „inna” mówi „jeszcze nie wybrano” | — |
| A-e | **Scalanie: podsumowanie w arkuszu zamiast okna**, potem „Cofnij” (stara: okno bez cofania) | podsumowanie mówi, ile spotkań się zmieni, i jest krokiem potwierdzenia; okno nad nim byłoby trzecim krokiem (wzór D4 [[ISSUE-013-pairs-groups]]) | — |
| A-f | **Mapa kluczy → ikony Material** (*Icons*) | obrazki starej to generowane postacie poza stylem D ([[style]] → *Icons*; ISSUE-026: bez obrazów z Midjourney); znaczenie klucza zostaje | autor nie rozpoznaje którejś ikony na makiecie — zamiana w tabeli |
| A-g | **Siatka ikon w grupach z nagłówkami** (stara: 51 ikon w kolejności alfabetycznej kluczy) | 52 ikony bez porządku trzeba przeglądać całe; w grupie „Ruch” rower znajduje się od razu | — |
| A-h | **Osoby zostają przy ośmiu kolorach** | zmiana koloru osób to nie ten ekran, a w etapie 4 inicjał ustąpi popiersiu (ISSUE-033) | — |
| A-i | **`mountain2` (góry) → `hiking`**, nie `landscape` (*Icons*) | Odstępstwo `dev` 1, przyjęte w przeglądzie `ui` 2026-12-18: w kroju zaokrąglonym `landscape` i `terrain` to ten sam rysunek dwóch gór (zrzut siatki z emulatora i rysunek z fontu SDK 3.41.1), więc para `mountain`/`mountain2` znów miałaby jedną ikonę. `filter_hdr` to też ten sam rysunek; wędrowiec mówi „w góry”. Makieta pokazuje jeszcze `landscape` — prawdą jest ten plik | autor na stopie #2 nie widzi „gór” w wędrowcu albo myli go ze „spacerem” (`directions_walk`) |
| A-j | **Grupa z kluczem nieznanym mapie → `groups_rounded`**, nie „inna” | Odstępstwo `dev` 2, przyjęte w przeglądzie `ui` 2026-12-18: „inna” to zastępstwo aktywności; przy grupie ikona grupy mówi więcej, a stara pokazywała ją przy grupie bez ikony. W [[grupa]] #G8a żadna ikona nie jest wtedy zaznaczona, jak dotąd | — |
| A-k | **Nagłówek przy szukaniu** (rodzic trafionej podrzędnej) ma › i otwiera #A6 | Odstępstwo `dev` 6, przyjęte w przeglądzie `ui` 2026-12-18: wiersz, który wygląda jak wiersz, nie jest martwy, a czytnik ogłasza go jak każdy inny; liczby rodzica są w arkuszu | — |

## Open
Brak. **Stop #1 [[ISSUE-014-activities]], 2026-12-18 („bierzemy rekomendacje”): O4 = K-b, O6 = W-a; O1 = a, O2 = a, O3 = a, O5 = a.**
Warianty zostają jako zapis:
- **O4 — kolor aktywności** ([[ISSUE-014-activities]]). Warianty na makiecie, sekcja „Kolory”:
  - **K-a: kolor według ikony** — ta sama ikona, ten sam kolor wszędzie. Wszystkie nowe z „Nowego spotkania” (ikona „inna”) wyglądają tak
    samo, różni je tylko nazwa.
  - **K-b (rekomendacja): podrzędne w kolorze nadrzędnej** — rodzina ma jeden kolor, ikona mówi, co w niej; aktywność pierwszego poziomu
    bierze kolor po kolei według swojego `id` (nowa nie przestawia innych). Na „Nowym spotkaniu” kolor podpowiada rodzinę: piwo i kawa
    w jednym kolorze, bieganie i basen w innym. Obali: autor przenosi podrzędną do innej nadrzędnej i nie poznaje jej po zmianie koloru.
  - **K-c: po kolei według `id`** (dziś) — kolor nic nie mówi, sąsiednie kafelki bywają w tym samym kolorze.
- **O6 — gdzie żyją aktywności.** Warianty na makiecie, sekcja „Wejście”:
  - **W-a (rekomendacja): menu ⋮ na starcie → „Aktywności”** — 2 dotknięcia. Porządki w drzewie to rzadka sprawa, a pasek startu ma miejsce
    tylko na jedno słowo przy tekście 200 %.
  - **W-b: przycisk „Aktywności” w pasku startu obok „Osoby”** — 1 dotknięcie, ale przy tekście 200 % oba słowa się nie mieszczą (zostają
    same ikony, a ikona, która coś znaczy, ma mieć słowo — [[style]] → *Icons*).
  - **W-c: link „Wszystkie aktywności” pod „Częste” na „Nowym spotkaniu”** — blisko wyboru, ale porządki w środku wpisu spotkania psują
    „zapis w minutę”, a wyjście z wpisu pytałoby o odrzucenie.
- **O1, O2, O3, O5** — reguły danych i zakres, pytania w [[ISSUE-014-activities]]; od nich zależą tylko zdania w #A6, #A7, #A9 i arkusz
  [[grupa]] #G8.
