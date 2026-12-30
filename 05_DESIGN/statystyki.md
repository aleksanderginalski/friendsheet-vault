---
screen: "Statystyki (z „Kto przy: …”)"
tasks: ["[[ISSUE-016-statistics]]"]
journey-step: "PROJECT_BRIEF §3 Must „proste podsumowanie roku” — z kim i co najczęściej, rok do roku; zakres trzech kart starej aplikacji (odpowiedź autora 2026-12-18, [[ISSUE-016-statistics]] → Scope)"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/statystyki/makieta-statystyki.html, 2026-12-18 (sekcja A — rekomendacja, telefon 2 klikalny; B — warianty O1–O6; C — stany). Trwała kopia poza repo, w _prototypy/"
updated: 2026-12-30
---

# Statystyki — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-020 tryb pokazywania, ISSUE-033 awatary). Prawdą
> o ekranie jest ten plik; makieta to podgląd. Reguły liczenia (suma wag, porównanie, kolejność) są w [[ISSUE-016-statistics]] →
> *Acceptance Criteria* i *Technical Notes*; tu — co widać i jak się tego dotyka.

## Purpose
Autor sprawdza, **z kim i co** wypełniało jego rok, i porównuje to z poprzednim rokiem albo z całą historią. Ekran do oglądania, nie do
wpisu. W starej aplikacji te karty leżały na ekranie głównym; tu mają własny ekran, a ekran główny czeka na mapę więzi (ISSUE-025), która
pokaże tę samą liczbę jako odległość. Ten ekran zostaje wtedy odpowiedzią na „kto dokładnie”.

## Navigation
- **Wejście (O1):** rekomendacja **E-a** — przycisk tekstowy **„Statystyki”** z ikoną `bar_chart_rounded` w pasku startu (S1), z lewej od
  „Osoby” → ten ekran. Jedno dotknięcie ([[ekran-startowy]] S1).
- Wiersz osoby (#ST8) → [[osoba]]. Wiersz aktywności (#ST9) → **„Kto przy: …”** (#ST11) z tym samym rokiem.
- Strzałka wstecz i systemowe „wstecz”: z „Kto przy” → „Co”; ze „Statystyk” → start. Arkusz (#ST3, #ST7) zamyka się „wstecz”, ✕
  i dotknięciem obok.
- **Nic się nie zapisuje, także ustawienia:** rok, kafelek, tryb i filtr trzymają się, dopóki ekran jest na stosie (także po powrocie
  z [[osoba]]); po wyjściu na start i ponownym wejściu — znów rok domyślny, „Z kim”, „W {rok}”, „Wszystkie osoby” (decyzja ST-f).

## Elements in order
Przypięte: pasek (#ST1) u góry i **rok (#ST2) na dole ekranu, pod kciukiem** — także przy tekście 200 % (ST-h). Jeden rząd kafelków
(#ST4, #ST5, wybrana grupa #ST6), lista i stopka jadą razem między nimi (runda 2 stopu #2, 2026-12-19: autor — kafelki zajmowały za dużo
miejsca, a lata chce zmieniać palcem na dole, nie zasłaniając wyników).

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| ST1 | **Pasek:** strzałka wstecz i tytuł „Statystyki”; na „Kto przy” — „Kto przy”, a nazwa aktywności jest nagłówkiem w treści (#ST11, od [[ISSUE-035-bar-title]]) | pasek | wstecz | — | — | wzór [[lista-grup]] |
| ST2 | **Rok — na dole ekranu, przypięty** (nad paskiem systemu, kreska 1 dp nad nim): z lewej ‹ (starszy rok), w środku rok (waga 800, 24 sp — `headlineSmall` ze skali M3, [[style]] → *Typography*; przegląd `ui` 2026-12-19, było 26 sp) z ⌄ i pod nim „205 spotkań · 87 osób” (tekst pomocniczy, polska odmiana, twarda spacja w tysiącach), z prawej › (nowszy). Strzałka na końcu listy lat — nieaktywna (rola *nieaktywne*). Cele 48 dp. Czytnik: „Poprzedni rok, 2025”, „Rok 2026, 205 spotkań, 87 osób, wybierz rok”, „Następny rok, 2027” | przycisk · przycisk · przycisk | ‹ › zmieniają rok o jeden z listy lat; dotknięcie roku → #ST3; **przeciąganie palcem w poziomie po pasku roku: co 48 dp rok dalej, od razu** — w prawo starszy, w lewo nowszy, na końcu listy lat staje (ST-k) | rok bieżący, jeśli ma spotkania, inaczej najnowszy | lata = lata dni spotkań | warunek „Rok” · stara: `YearStepper` (strzałki, przesunięcie palcem, przeciąganie) · liczby pod rokiem — **decyzja ST-a** |
| ST3 | **Arkusz „Rok”:** lata od najnowszego, w wierszu rok (700) i „189 spotkań” (tekst pomocniczy, z prawej); wybrany — rola *wybrane* i ✓ | arkusz · lista | wiersz → ten rok, arkusz się zamyka | wybrany rok widoczny (lista przewinięta do niego) | — | decyzja ST-b (skok o 10 lat jednym dotknięciem) |
| ST4 | **Kafelki „Z kim” · „Co”** (O2 = U-a): dwa kafelki wyboru **szerokości napisu**, z lewej w jednym rzędzie z #ST5 (runda 2; było: na całą szerokość), wybrany z ✓ | wybór | dotknięcie przełącza; lista od góry | „Z kim” (autor: najczęściej rozkład interakcji) | — | warunki rozkład i podział · O2 |
| ST5 | **Tryb** (tylko „Z kim”): **jeden kafelek „Łącznie”** w tym samym rzędzie, 16 dp za „Co” — włączony (✓, rola *wybrane*): suma do końca roku; wyłączony: sam rok, a w miejscu ✓ **puste kółko** w kolorze tekstu pomocniczego (przegląd `ui` rundy 2: bez niego włączenie dokładało ✓ i przy 200 % na 360 dp kafelek przeskakiwał do drugiego rzędu spod palca; kółko daje stałą szerokość i mówi „przełącznik”) (runda 2; było: dwa kafelki „W 2026” · „Łącznie do 2026”). Czytnik: „Łącznie do 2026” ze stanem wybrania, jak każdy kafelek | przełącznik | dotknięcie przełącza bez zmiany roku | wyłączony — „W {rok}” (stara: „Roczne” na starcie) | — | warunki rozkład roczny i skumulowany · stara: „Roczne” / „Skumulowane” |
| ST6 | **Filtr grupy** (O3 = F-a), tylko przy „Z kim” i na „Kto przy” — grupa wybrana w „Z kim” przechodzi do „Kto przy” (przegląd `ui` 2026-12-19): **przycisk tekstowy „Grupa” z ikoną `groups_rounded` w pasku #ST1**, jak „Nowa” na [[aktywnosci]] (czytnik: „Grupa, pokaż w rankingu tylko jej osoby”); po wyborze grupy — w rzędzie kafelków **kafelek wybrany z ikoną grupy, jej nazwą i ✕** (wzór: filtr osoby na [[lista-spotkan]] #2), dotknięcie zdejmuje filtr; czytnik „Tylko grupa: {nazwa}, zdjąć filtr”. Bez miejsca w rzędzie przechodzi do drugiego (runda 2; było: przycisk tekstowy „Wszystkie osoby ⌄” we własnym rzędzie) | przycisk · kafelek | ikona → #ST7; ✕ → „Wszystkie osoby” | „Wszystkie osoby” (bez kafelka) | — | O3 · „statystyki po grupach” z [[ISSUE-013-pairs-groups]] |
| ST7 | **Arkusz „Pokaż w rankingu”:** „Wszystkie osoby”, potem grupy w kolejności [[lista-grup]] — nazwa (700) i „6 osób” (tekst pomocniczy); wybrany wiersz w roli *wybrane* z ✓ | arkusz · lista | wiersz → ranking zawężony do członków grupy, arkusz się zamyka | „Wszystkie osoby” | — | O3 |
| ST8 | **Wiersz osoby** (O5 = W-a, O6 = L-a): kółko 40 dp z inicjałem w kolorze osoby (od ISSUE-033 — popiersie na tym miejscu); **imię i nazwisko** (700, 16 sp, do dwóch linii, potem wielokropek; bez nazwiska — samo imię); pod nim **słupek** 8 dp (K-a: rola *obrys*, zaokrąglony koniec 4 dp, długość = wartość / wartość pierwszego wiersza listy; wartość 0 — bez słupka); pod słupkiem **linia porównania** (tekst pomocniczy, 12 sp, waga 600 — `bodySmall` jak linia #LO6; przegląd `ui` 2026-12-19, było 13 sp): „▲ 18 % wobec 2025” · „▼ 11 % wobec 2025” · „bez zmian” · „nowa w 2026”; bliźniak bez rozróżnienia nazwiskiem dostaje przed nią „ksywka: Zmyślka · ” (reguła #LO6 [[lista-osob]]); bliźniak **bez** ksywki — bez dopisku (decyzja ST-j). W trybie „Łącznie” — bez linii porównania (poza ksywką). Z prawej **wartość** (800, 18 sp, cyfry tabelaryczne; 0 — kolorem tekstu pomocniczego). Cały wiersz jednym celem, min. 68 dp | wiersz | → [[osoba]] | — | — | warunki rozkład, kto przy · stara: pionowe słupki 56 dp, imię 9 sp |
| ST9 | **Wiersz aktywności** (O4 = P-a): rodzina — kółko 40 dp z białą ikoną w kolorze rodziny, nazwa (700), słupek, linia porównania, wartość; **podrzędne pod swoją nadrzędną** z wcięciem i linią drzewa jak na [[aktywnosci]] — kółko 28 dp, nazwa (600, 15 sp), słupek, porównanie, wartość (700, 16 sp). Rodziny w kolejności wartości nadrzędnej, podrzędne w kolejności swoich wartości; aktywność bez podrzędnych stoi jak rodzina. Słupki wszystkich wierszy liczone wobec największej wartości na liście | wiersz | → #ST11 dla tej aktywności | — | — | warunek podział · O4 · ikony i kolory: [[aktywnosci]] → *Icons* |
| ST10 | **Stopka** (tekst pomocniczy): „Z kim”: „Liczba to suma wag spotkań. Spotkanie liczy się w całości każdej osobie, która na nim była.” · „Co”: „Liczba to suma wag spotkań z tą aktywnością. Nadrzędna liczy też spotkania zapisane z podrzędną.” · „Kto przy”: „Suma wag spotkań z tą aktywnością, na których ta osoba była.” (odstępstwo `dev` 4, przyjęte w przeglądzie `ui` 2026-12-19: nazwy aktywności nie da się odmienić, a pasek już ją podaje) | tekst | — | — | — | stara: okno „i” przy rozkładzie — **decyzja ST-c** |
| ST11 | **„Kto przy: {aktywność}”:** #ST1 z tytułem „Kto przy” i ikoną grupy, na górze listy **kółko 56 dp i nazwa aktywności jako nagłówek** (24 sp, 800, zawija się; [[ISSUE-035-bar-title]]), pod nią „w: Gry · 23 spotkania w 2026” (dla aktywności bez nadrzędnej — samo „23 spotkania w 2026”), pod nim kafelek wybranej grupy (#ST6), #ST2 na dole; rok i grupa **własne** — na starcie te ze „Statystyk”, wstecz wraca do „Co” z jego rokiem (przegląd `ui` 2026-12-19), wiersze #ST8 **bez linii porównania** (stara: bez porównania), #ST10 | ekran | wiersz → [[osoba]]; zmiana roku zostawia aktywność | — | — | warunek „Kto przy aktywności” · stara: wybór aktywności nad wykresem — tu przejście z #ST9 (**decyzja ST-d**) |

**Czytnik ekranu** (wiersz jednym węzłem, przecinki zamiast kropek): „Testyna Wymyślińska, 72, więcej o 18 % niż w 2025” · „…, mniej
o 11 % niż w 2025” · „…, tyle samo co w 2025” · „…, nowa w 2026” · „…, 0, mniej o 100 % niż w 2025” · „Zmyśla Testowa, ksywka Zmyślka, 21, …” ·
„Kawa, w: Jedzenie i picie, 80, więcej o 7 % niż w 2025”. Strzałek ▲▼ czytnik nie dostaje — słowa „więcej / mniej” niosą kierunek.

**Ruch (O5): R-a — decyzja autora na stopie #2, runda 1** (na stopie #1 przeszła rekomendacja R-b: same słupki). Przy zmianie roku,
trybu i filtra **wiersze jadą na nowe miejsca i mijają się**, wartości liczą się do nowej liczby, słupki rosną i maleją — wszystko razem
w **1 s**, łagodny start i koniec (jak w starej: `chartAnimationDuration` 1000 ms, `easeInOut`). Wiersz, który wchodzi na listę,
wyjeżdża spod jej końca; wiersz, który z niej wypada, znika od razu, a reszta zamyka lukę. Szybka zmiana w trakcie ruchu (kilka lat
strzałką albo przeciąganiem) **zawraca z miejsca, w którym wiersze są**, bez skoku. Zmiana kafelka „Z kim” ↔ „Co” podmienia listę bez
ruchu (inne wiersze). Telefon z wyłączonymi animacjami — lista, liczby i słupki od razu na miejscu. R-b i R-c — historia (makieta).

**W trakcie liczenia:** zmiana roku, trybu i filtra nie czyta bazy (plan: odczyt raz na otwarcie), więc nie czeka. Czytanie od nowa po powrocie
z [[osoba]] albo „Kto przy” zostawia poprzednią listę **bez przygaszenia**, aż przyjdzie nowa — zwykle ta sama, więc przygaszenie tylko by
mignęło (przegląd `ui` 2026-12-19; było: przygaszona).
Pierwsze otwarcie bez listy: wskaźnik 24 dp i „Liczę statystyki…” (tekst pomocniczy), jak każde działanie w toku ([[style]]).

## States
| Stan | Co widać |
|---|---|
| pusty | Baza bez spotkań: #ST1 i jedno zdanie „Statystyki pojawią się po pierwszym spotkaniu.” — bez roku, kafelków i filtra |
| typowy | Rok bieżący, „Z kim”, „W 2026”, „Wszystkie osoby”; ok. 150 wierszy przewijanych palcem; na telefonie 360 × 800 widać 7–8 wierszy |
| łącznie | Wiersze bez linii porównania (niższe); wartości rosną z każdym rokiem — przewijanie lat pokazuje, jak rośnie historia |
| rok bez poprzedniego (pierwszy rok dziennika) | Każda linia porównania: „nowa w {rok}” |
| osoba albo aktywność tylko w poprzednim roku | Na końcu listy: wartość 0 kolorem tekstu pomocniczego, bez słupka, „▼ 100 % wobec 2025” (reguła starej) |
| spotkania bez osób (w kopii 17) | Liczą się w „Co”; w „Z kim” ich nie widać. Rok, w którym wszystkie spotkania są bez osób: „Z kim” pokazuje tylko osoby z poprzedniego roku (wartość 0) albo zdanie „W 2026 nie zapisano osób na spotkaniach.” („Łącznie”: „Do końca 2026 nie zapisano osób na spotkaniach.”) |
| „Co” w roku bez aktywności | „W 2026 nie zapisano aktywności.” (przegląd `ui` 2026-12-19) |
| „Kto przy” bez osób | Pod rokiem jak zwykle, zamiast listy: „Na spotkaniach z tą aktywnością w 2026 nie zapisano osób.” |
| „Kto przy” w roku bez tej aktywności | „W 2024 nie było spotkań z tą aktywnością.” — strzałki roku działają dalej |
| filtr grupy | Lista tylko członków; słupki liczone wobec pierwszego z nich. Grupa, której nikt nie ma spotkań w tym roku: „Nikt z grupy „{nazwa}” nie był na spotkaniu w 2026.” („Łącznie”: „… do końca 2026.”) |
| zaplanowany rok | Rok tylko z zaplanowanym spotkaniem (w kopii 2027 — jedno) jest na liście lat jak każdy inny (reguła starej) |
| skrajny (157 osób, 80 osób na spotkaniu, długa nazwa, brak nazwiska) | Lista płynnie przewijana (wiersze budowane w miarę przewijania); długie imię i nazwisko — dwie linie, potem wielokropek; bez nazwiska — samo imię; wartość do 5 cyfr („10 000” z twardą spacją); porównanie do „▲ 2200 % wobec 2025” (cztery cyfry bez odstępu — polska norma, jak w całej aplikacji; odstęp od pięciu; przegląd `ui` 2026-12-19). Spotkanie z 80 osobami liczy się każdej z nich |
| tekst 200 % | Rok przypięty na dole (ST-h); rząd kafelków łamie się w dwa; imię do dwóch linii; wartość zostaje z prawej; linia porównania łamie się |
| błąd | Błąd odczytu bazy: zamiast listy „Nie udało się odczytać dziennika. Szczegóły: ⋮ → Stan danych.” kolorem błędu (jak start) |
| tryb ciemny | Te same role w palecie ciemnej; słupki w roli *obrys* (4,33:1 z tłem); kółka osób i aktywności bez zmian (biały znak ≥ 4,5:1) |
| tryb pokazywania | n/a — na ekranie nie ma notatek ani tematów. Czy ranking znajomych w ogóle widać przy pokazywaniu innym — do decyzji w ISSUE-020 |

## Sketch
Runda 2 (stop #2, 2026-12-19): rok na dole, jeden rząd kafelków, R-a. Makieta z rundy 1 — historia.
```
┌──────────────────────────────────┐
│ ←  Statystyki         👥 Grupa   │  ST1 — stoi; „Grupa” = ST6 → arkusz ST7
│ [Z kim ✓] [Co]   [Łącznie]       │  ST4 + ST5 — jeden rząd, jedzie z listą
│ (T) Testyna Wymyślińska      72  │  ST8 — wiersz → osoba
│     ██████████████████           │      słupek: obrys, 8 dp
│     ▲ 18 % wobec 2025            │      porównanie: tekst pomocniczy
│ (P) Przykładek Zmyślony      66  │
│     ████████████████             │
│     ▲ 38 % wobec 2025            │
│ (Z) Zmyśla Testowa           21  │
│     █████                        │
│     ksywka: Zmyślka · ▼ 19 % …   │  bliźniak
│ …                                │
│ Liczba to suma wag spotkań. …    │  ST10
├──────────────────────────────────┤
│  ‹          2026 ⌄            ›  │  ST2 — stoi na dole; przeciąganie ↔
│       205 spotkań · 87 osób      │
└──────────────────────────────────┘
Z wybraną grupą:  [Z kim ✓] [Co]   [Łącznie ✓]
                  [👥 Planszówkowicze ✕]        ← drugi rząd, gdy nie ma miejsca

„Co” (P-a):                          „Kto przy: Planszówki”:
│ (🍴) Jedzenie i picie       126  │  │ ←  Kto przy              👥 Grupa│
│      ▼ 3 % wobec 2025            │  │ Planszówki                       │
│   │ (☕) Kawa                80  │  │ w: Gry · 23 spotkania w 2026     │
│   │ (🍽) Obiad               39  │  │ (P) Przykładek Zmyślony      34  │
│ (🎲) Gry                    118  │  │ (T) Testyna Wymyślińska      29  │
│   │ (🧩) Planszówki ───────→ 101 │  │ …        (rok ST2 na dole)       │
```

## Taps
n/a — ekran do oglądania. Dla porównania ze starą (karty na ekranie głównym):

| Co autor chce zobaczyć | Stara | Tu (rekomendacja) |
|---|---|---|
| z kim najczęściej w tym roku | 0 (ekran główny) | **1** (S1 „Statystyki”) |
| to samo łącznie | 1 („Roczne” → „Skumulowane”) | **2** |
| rok wcześniej | +1 strzałka | +1 strzałka; 10 lat wstecz: 2 (arkusz roku) zamiast 10 |
| kto przy planszówkach w 2025 | 4 (przesunięcie karuzeli, wybór aktywności 2, rok 1) | **4** (S1, „Co”, ‹, wiersz) |
| co najczęściej w tym roku | 0–1 (karuzela) | **2** |

## Style rules applied
Z [[style]]: tło ekranu i arkusza, tekst, tekst pomocniczy; **kafelek wyboru** (#ST4, #ST5) — 44 dp, krawędź i warga kafelka, wybrany
w roli *wybrane* z ✓ („niebieski to wybór”); **przycisk tekstowy** (#ST6) w akcencie z ikoną; strzałki roku — ikony działań w akcencie,
nieaktywna w roli *nieaktywne*; **kolory osób i aktywności** na kółkach (biały znak ≥ 4,5:1 — [[aktywnosci]] → *Style rules applied*);
wiersz arkusza wybrany — rola *wybrane*; błąd jak na starcie; ikony `*_rounded`; margines 16 dp; wartości z cyframi tabelarycznymi (kolumna
liczb w wierszach); bez wykrzykników.

**Bez nowych ról przy K-a.** Słupek bierze istniejącą rolę *obrys* (dotąd „ramka pola”; *Nigdy: tekst* — słupek tekstem nie jest).
Pomiar 2026-12-18 (wzór WCAG 2.2, wartości z `lib/app/theme.dart`, skrypt poza repo):

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| obrys / tło | słupek (K-a) | 3,33 | 4,33 | 3 (element; słupek jest dekoracją, bo wartość stoi obok tekstem — próg trzymany mimo to) | ✅ |
| tekst pomocniczy / tło | linia porównania, liczby pod rokiem, stopka | 5,63 | 8,50 | 4,5 | ✅ (pomiar [[style]]) |
| tekst / tło | imię, wartość, rok | 11,84 | 15,42 | 4,5 | ✅ (pomiar [[style]]) |
| na wybranym / wybrane | wybrany kafelek, wybrany wiersz arkusza | 7,69 | 11,37 | 4,5 | ✅ (pomiar [[style]]) |
| kolory osób (8) / tło — **K-b** | słupek w kolorze osoby | 4,64–6,05 | **2,87–3,75** | 3 | ⚠️ ciemny: 2 z 8 poniżej 3 |
| kolory aktywności (12) / tło — **K-b** | słupek w kolorze rodziny | 4,64–6,12 | **2,84–3,75** | 3 | ⚠️ ciemny: 4 z 12 poniżej 3 |

**Wzrost i spadek nigdy samym kolorem** (SC 1.4.1): ▲ / ▼ i słowa; tekst w roli *tekst pomocniczy*, nie zieleń ani czerwień (ST-e).

## Criteria → element
| Warunek ([[ISSUE-016-statistics]]) | Element | Jak widać spełnienie |
|---|---|---|
| Wejście | [[ekran-startowy]] S1 „Statystyki” (O1) | jedno dotknięcie ze startu |
| Rok | #ST2, #ST3 | lata ze spotkań od najnowszego, domyślny bieżący albo najnowszy; zmiana roku zmienia wszystko |
| Rozkład interakcji — roczny | #ST4 „Z kim”, #ST5 „W {rok}”, #ST8 | wartość, porównanie, kolejność; osoby z poprzedniego roku z 0 na końcu |
| Rozkład interakcji — skumulowany | #ST5 „Łącznie do {rok}”, #ST8 | suma do końca roku, bez porównania; przełączenie bez zmiany roku |
| Podział aktywności | #ST4 „Co”, #ST9 | rodziny i podrzędne, wartość, porównanie, kolejność |
| Kto przy aktywności | #ST9 → #ST11 | osoby ze spotkań roku z tą aktywnością, malejąco, bez porównania; rok zmienia się, aktywność zostaje |
| Zgodność ze starą | — (liczby) | sprawdza skrypt `qa`; ekran pokazuje te same liczby |
| Stany brzegowe | *States* | każdy stan ma zdanie albo wiersz |
| Tylko odczyt | *Navigation* („nic się nie zapisuje”) | ekran nie ma żadnego działania zapisu |
| Tempo | *W trakcie liczenia* · *Ruch* | poprzednia lista zostaje do nowej; zmiana roku bez czekania, wiersze jadą na nowe miejsca |
| Wygląd i dostępność | *Style rules applied*, czytnik pod tabelą, *States* (200 %, ciemny), ruch | kontrast, cele 48 dp, wiersz jednym zdaniem, kolor nie jedynym nośnikiem, ruch staje |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| ST-a | Pod rokiem „205 spotkań · 87 osób” | „Proste podsumowanie roku” z briefu w jednej linii; liczby i tak są w zapytaniu | autor tego nie czyta albo chce tu coś innego |
| ST-b | Dotknięcie roku otwiera arkusz lat z liczbą spotkań | 20 lat w dzienniku: skok o 10 lat to 2 dotknięcia, nie 10 strzałek; stara miała przeciąganie | autor przewija tylko o rok |
| ST-c | Miara wyjaśniona w stopce, nie w oknie „i” | ekran do czytania; zdanie widać bez dotykania | stopka nieczytana, pytanie „co znaczy ta liczba?” zostaje |
| ST-d | „Kto przy” jako przejście z wiersza „Co”, zamiast osobnej karty z wyborem aktywności | ta sama funkcja bez wyboru z listy 52 aktywności; pytanie „kto przy X” pada zwykle, gdy widać X | autor chce przełączać aktywności w miejscu, bez wracania |
| ST-e | Porównanie tekstem pomocniczym z ▲ / ▼, bez zieleni i czerwieni (stara: zielony / czerwony) | w stylu D zieleń to działanie, a czerwień błąd; mniej spotkań z kimś nie jest błędem | autor nie widzi wzrostu na pierwszy rzut oka |
| ST-f | Ustawienia ekranu nie przeżywają wyjścia na start | brak zapisu = brak pliku i stanu do pilnowania; stara pamiętała filtry, nie rok ani tryb | autor co wejście ustawia to samo |
| ST-g | Bez numerów miejsc w rankingu | wartość i kolejność już mówią; mniej szumu w wierszu | autor pyta „którym jest X?” |
| ST-h | Rok przypięty na dole przy każdej wielkości tekstu (runda 2; było: przy ≥ 150 % rok jechał z listą) | autor zmienia rok kciukiem i patrzy na ranking; nad rokiem nic już nie stoi, więc przy 200 % lista ma dość miejsca | pomiar przy 200 % w `qa`: lista węższa niż połowa ekranu |
| ST-k | Przeciąganie po pasku roku zmienia rok **od razu**, co 48 dp (stara: rok-podgląd kursywą, zmiana po puszczeniu, co 50 px). **Od roku, nie od krawędzi ekranu:** przy nawigacji gestami przeciągnięcie od samej krawędzi to systemowe „wstecz” i zamyka ekran (emulator, 2026-12-19) — wyłączenie krawędzi wymagałoby kodu natywnego | „time-lapse”: przeciągnięcie przez kilka lat pokazuje, jak ranking się przestawia (R-a), bez odrywania palca | autor przypadkiem zmienia rok przy przewijaniu listy albo zamyka ekran gestem od krawędzi |
| ST-l | Filtr grupy jako przycisk „Grupa” w pasku, wybrana grupa jako kafelek z ✕ w rzędzie (runda 2) | bez grupy nie zajmuje rzędu; z grupą widać, że lista jest zawężona, i zdejmuje się ją jednym dotknięciem — jak filtr osoby na [[lista-spotkan]] | autor nie znajduje filtra w pasku |
| ST-i | Słupki wobec pierwszego wiersza listy (także po filtrze) | długość pokazuje proporcję w tym, co widać | — |
| ST-j | Bliźniak bez ksywki w rankingu — bez dopisku: dwa jednakowe wiersze (odstępstwo `dev` 5, przegląd `ui` 2026-12-19) | W prawdziwym dzienniku 0 takich par ([[ISSUE-012-persons]], krok 0); nowa osoba i poprawka imienia wymagają ksywki ([[lista-osob]] #LO9, [[osoba]] R-c) — zostaje tylko usunięcie ostatniej ksywki, a na to jest panel #LO3 listy osób. Dotknięcie wiersza otwiera właściwą [[osoba]] | pierwsza para bez ksywki w prawdziwym dzienniku (panel #LO3 > 0) — wtedy linia `twinLine` „bez ksywki — jest druga taka osoba” jak #LO6 |

**Przegląd `ui` 2026-12-19 (przed stopem #2 [[ISSUE-016-statistics]]):** odstępstwa `dev` 4 i 5 przyjęte i wpisane wyżej (#ST10, ST-j);
1–3 i 6 nie dotyczą specyfikacji. Wpisane też według zbudowanego ekranu: rozmiary ze skali M3 (#ST2, #ST8), filtr grupy tylko w „Z kim”
i „Kto przy” (#ST6), własny rok i grupa „Kto przy” (#ST11), lista bez przygaszenia (*W trakcie liczenia*), zdania stanów „Co” i „Łącznie”,
procent czterocyfrowy bez odstępu (*States*, skrajny).

**Runda 2 stopu #2 (2026-12-19, autor):** kafelki za duże względem statystyk; lata na dole, pod palcem; przejście, w którym liczby się
zmieniają, a ludzie mijają (R-a). Zmienione: *Elements in order* (wstęp), #ST2, #ST4, #ST5, #ST6, #ST11, *Ruch*, *Sketch*, ST-h; nowe
ST-k, ST-l. Bez zmian: wiersze, kolory, liczenie, arkusze.

## Open
**Rozstrzygnięte na stopie #1 [[ISSUE-016-statistics]], 2026-12-19 („Działaj”):** O1 = E-a · O2 = U-a · O3 = F-a **bez** „Ukryj
w statystykach” (pytanie niżej zostało bez odpowiedzi — dodatek w BACKLOG → *Parked*) · O4 = P-a · O5 = W-a + K-a + R-b, **ruch zmieniony
na R-a w rundzie 2 stopu #2** (autor, 2026-12-19; *Ruch*) · O6 = L-a. Rozważane warianty (makieta, sekcja B):
- **O1 — wejście:** **E-a (rekomendacja):** „Statystyki” w pasku startu obok „Osoby” — 1 dotknięcie; przy braku miejsca ikony znikają, słowa
  zostają (jak „Dodaj” w [[lista-osob]]) · **E-b:** pierwsza pozycja menu ⋮ — start bez zmian, 2 dotknięcia, ale w menu rzadkich spraw ·
  **E-c:** dolny pasek z zakładkami „Spotkania · Osoby · Statystyki” — dziś odrzucone ([[lista-osob]] → *Stop #1*: „wrócić, gdy będą trzy
  cele” — są trzy, ale dolny pasek zajmuje „Nowe spotkanie”); wraca przy ISSUE-025, gdy zmieni się ekran główny.
- **O2 — układ:** **U-a (rekomendacja):** kafelki „Z kim” · „Co”, „Kto przy” jako przejście (#ST11) · **U-b:** jeden długi ekran z trzema
  częściami po 5 wierszy i „Wszystkie (N)” · **U-c:** karuzela jak w starej.
- **O3 — filtry:** **F-a (rekomendacja):** filtr grupy, niezapamiętany · **F-b:** filtr starej (widoczne osoby z szukaniem, grupami,
  „Wszyscy / Nikt / Pierwsze 10”, osobno dla „Z kim” i „Kto przy”; ukryte aktywności z dziesiątką na start), zapamiętany w pliku obok bazy ·
  **F-c:** bez filtrów. **Pytanie:** czy w starej ukrywałeś konkretne osoby — np. kogoś, kto jest prawie na każdym spotkaniu i zawsze stoi
  pierwszy? Jeśli tak: F-a + „Ukryj w statystykach” przy osobie, zapamiętane.
- **O4 — dwa poziomy aktywności:** **P-a (rekomendacja):** rodziny z podrzędnymi pod spodem · **P-b:** płaska lista jak w starej · **P-c:**
  tylko liście.
- **O5 — wykres, kolor, ruch:** **W-a (rekomendacja):** wiersze jak tablica wyników z cienkim słupkiem · **W-b:** pionowe słupki w poziomym
  pasku jak w starej. Kolor: **K-a (rekomendacja):** jeden — *obrys* · **K-b:** kolor osoby / rodziny (ciemny tryb poniżej 3:1, *Style rules
  applied*). Ruch: **R-b (rekomendacja)** · R-a · R-c (*Elements in order* → *Ruch*).
- **O6 — etykieta osoby:** **L-a (rekomendacja):** imię i nazwisko, ksywka u bliźniaka · **L-b:** pierwsza ksywka, inaczej imię.
