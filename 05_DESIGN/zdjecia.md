---
screen: "Zdjęcia — sekcja „Zdjęcia” i podgląd na cały ekran"
tasks: ["[[ISSUE-017-photos]]"]
journey-step: "PROJECT_BRIEF §3a, krok 2 („dopisuje kilka słów albo zdjęcie — od razu albo następnego dnia”) · §1 („jak to wyglądało”; sygnał 2: spotkanie z notatką albo zdjęciem)"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/zdjecia/makieta-zdjecia.html, 2026-12-19 — od razu w trwałym miejscu poza gitem (warianty O2 i O4)"
updated: 2026-12-30
---

# Zdjęcia — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które zmienia zdjęcia (ISSUE-018 zdjęcia z folderu, ISSUE-019 wspólna historia,
> ISSUE-020 tryb pokazywania). **Jeden opis dla wszystkich miejsc ze zdjęciami:** sekcja „Zdjęcia” (siatka, dodawanie, błędy) i podgląd na
> cały ekran. Gdzie stoi sekcja i jakie ma teksty, mówi specyfikacja ekranu: [[spotkanie]] #P17, [[osoba]] #R20, [[nowe-spotkanie]] #11a.
> Usuwanie według wzoru aplikacji: okno, potem „Cofnij” 4 s ([[spotkanie]] P-i). Wzór techniczny: Grobing ADR-008 (kopia dostępowa 2048 px,
> systemowe okno wyboru) — [[ISSUE-017-photos]] → *Technical Notes*. Stara aplikacja zdjęć nie miała.

## Purpose
Zdjęcie dodane do spotkania albo osoby, żeby po latach zobaczyć, jak to wyglądało. Autor dodaje zdjęcia z galerii telefonu, ogląda je na cały
ekran, przybliża i — rzadko — usuwa z możliwością cofnięcia. Oryginał zostaje w galerii; aplikacja trzyma zmniejszoną kopię.

## Navigation
- **Wejście do sekcji:** szczegóły spotkania ([[spotkanie]] #P17), ekran osoby ([[osoba]] #R20). Na [[nowe-spotkanie]] (#11a) jest tylko wybór
  przed zapisem, bez podglądu.
- **Miniatura (#Z2)** → podgląd (#V1–#V4) na tym zdjęciu. **Wstecz** → ekran, z którego przyszedłeś, na tym samym miejscu przewinięcia.
- **„Dodaj zdjęcia” (#Z3)** → systemowe okno wyboru zdjęć (Android Photo Picker). Anulowane albo bez wyboru → powrót bez zmian.
- **Podgląd → ⋮ → „Usuń zdjęcie”** → okno #V5 → „Usuń” → podgląd się zamyka, ekran pod nim pokazuje pasek #V6.

## Elements in order
**Sekcja „Zdjęcia”** — ta sama na szczegółach spotkania i na ekranie osoby:

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| Z1 | **„Zdjęcia”** — nagłówek sekcji (akcent, 700), jak „Notatki” i „Para” | nagłówek | — | — | — | warunek 3 |
| Z2 | **Siatka miniatur:** 3 kolumny, kwadraty, odstęp 8 dp, promień 14 dp; zdjęcie przycięte ze środka do kwadratu (całe — w podglądzie). Kolejność dodania (`position`). Miniatura dekodowana w rozmiarze kafelka, nie z pliku 2048 px. W trakcie wczytywania kafelek ma kolor powierzchni. Każda miniatura to przycisk; czytnik: „Zdjęcie 2 z 5, przycisk” z podpowiedzią „pokazać”. Fokus z klawiatury: ramka 3 dp w kolorze tekstu, 1 dp **na zewnątrz** krawędzi, na tle (nie na zdjęciu — tam kontrast byłby przypadkowy) | siatka | dotknięcie → podgląd | — | — | warunek 3 · decyzje F-a, F-c |
| Z3 | **„Dodaj zdjęcia”** — przycisk tekstowy z ikoną `add_photo_alternate_rounded`, pod siatką; bez zdjęć sam pod nagłówkiem (zdanie „Bez zdjęć.” znika, bo przycisk mówi to samo — jak [[spotkanie]] #P6a) | przycisk | → systemowe okno wyboru; **wiele naraz, najwyżej 20** | — | — | warunek 1 · F-g |
| Z4 | **Dodawanie w toku:** po wyborze na końcu siatki stają kafelki zastępcze (powierzchnia, wskaźnik 24 dp w środku), pod siatką „Dodaję zdjęcia: 2 z 5…” (tekst pomocniczy, ze wskaźnikiem — [[style]] → *działanie w toku*). Każde zdjęcie zapisuje się osobno i od razu zastępuje swój kafelek; nieudane nie blokuje następnych. „Dodaj zdjęcia” wyłączone do końca. Wyjście z ekranu nie przerywa dodawania. **W trakcie dodawania miniatury nie otwierają podglądu** (odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-19: lista rośnie co zdjęcie, a podgląd pokazuje listę z chwili otwarcia, więc „2 z 5” przestałoby się zgadzać; dodawanie trwa sekundy) | kafelki · tekst | — | — | — | warunki 1, 2 |
| Z5 | **Pasek „Dodano 3 zdjęcia.”** (jedno: „Dodano zdjęcie.”) — rola paska komunikatu, 4 s, bez działania; czytnik ogłasza (jak „Zapisano notatkę.”) | pasek | — | — | — | warunek 1 · [[spotkanie]] #P9 |
| Z6 | **Błąd dodawania** — pod siatką w kolorze błędu, zostaje do następnego dodania albo wyjścia z ekranu: „Nie dodano 1 zdjęcia — nie da się go otworzyć.” (uszkodzone albo nieobsługiwany format; pozostałe dodane) · „Nie dodano zdjęć — w telefonie brakuje miejsca.” · „Nie dodano zdjęcia. Spróbuj jeszcze raz.” (reszta). Czytnik ogłasza. **Kilka naraz** — liczba i odmiana: „Nie dodano 3 zdjęć — nie da się ich otworzyć.”, „Nie dodano 3 zdjęć. Spróbuj jeszcze raz.”; dwa powody — oba zdania po kolei. Stoi pod „Dodaj zdjęcia”, jak komunikat pod przyciskiem ([[style]] → rola *błąd*) (przegląd `ui` 2026-12-19, według zbudowanego ekranu: specyfikacja podawała tylko jedno zdjęcie) | tekst | — | — | — | warunek 2 · [[style]] → *Tone* 3 |
| Z7 | **Zdjęcie bez pliku** (np. kopia odtworzona bez zdjęć) — kafelek w kolorze powierzchni z ikoną `broken_image_rounded` (tekst pomocniczy); czytnik „Zdjęcie 2 z 5, nie da się go pokazać”. Dotknięcie otwiera podgląd z tym samym zdaniem — da się je usunąć | kafelek | → podgląd | — | — | warunek 7 · stan błędu |

**Podgląd na cały ekran** — nowy ekran; **zawsze w wartościach trybu ciemnego** (tło, tekst, tekst pomocniczy, akcent), także paski systemowe
(F-b):

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| V1 | **Pasek:** ← „Wróć” · tytuł **„2 z 5”** (tekst, 700), pod nim kontekst w jednej linii z wielokropkiem (tekst pomocniczy): przy spotkaniu „Planszówki u Testyny · 2015-06-12”, przy osobie „Testyna Wymyślińska” · menu ⋮ z pozycją **„Usuń zdjęcie”** (ikona kosza); pasek rośnie z tekstem telefonu (56 → 75 dp, [[ISSUE-035-bar-title]]). **Bez ⋮:** zdjęcie ze spotkania pokazane u osoby (O2 = Z-b) i tryb pokazywania | pasek · menu | ⋮ → #V5 | — | — | warunek 4 · [[spotkanie]] P-a |
| V2 | **Zdjęcie** — całe w ekranie, bez przycinania. **Przesunięcie w bok** → następne / poprzednie (bez zawijania z ostatniego na pierwsze). **Dwukrotne dotknięcie** przybliża 2× w miejscu dotknięcia, drugie oddala; **rozsunięcie palców** do 4×; przybliżone przesuwa się palcem, a do następnego zdjęcia przechodzi się po oddaleniu. Przy wyłączonych animacjach zdjęcie zmienia się bez przesuwania. Czytnik: „Zdjęcie 2 z 5 ze spotkania „Planszówki u Testyny”” (przy osobie: „… osoby Testyna Wymyślińska”) | obraz | jak obok | pierwsze dotknięte | — | warunek 3 · F-h |
| V3 | **Dół:** przyciski tekstowe **„‹ Poprzednie”** i **„Następne ›”** (akcent, 48 dp), na końcach wyłączone. *Tylko przy zdjęciu ze spotkania pokazanym u osoby (Z-b):* między nimi „Pokaż spotkanie” → [[spotkanie]]. **Gdy słowa się nie mieszczą** — liczone z szerokości napisów przy danym ekranie i wielkości tekstu, nie tylko przy 200 % — oba przyciski schodzą do „‹” i „›” (cel 64 × 48 dp, dla czytnika „Poprzednie” / „Następne”, ta sama nazwa w podpowiedzi po przytrzymaniu), a „Pokaż spotkanie” bierze resztę miejsca i może zejść do dwóch linii (odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-19: stały próg 200 % przepuściłby wąski ekran przy 115 %, gdzie trzy napisy też się nie mieszczą; zrzuty `qa`: 411 dp / 100 % — słowa razem z „Pokaż spotkanie”, 360 dp / 200 % — słowa bez niego, strzałki z nim) | przyciski | dotknięcie, klawiatura | — | — | WCAG 2.2 SC 2.5.7 (przeciąganie ma zamiennik jednym dotknięciem) · F-h |
| V4 | **Zdjęcie bez pliku** (#Z7): w miejscu zdjęcia ikona `broken_image_rounded` 48 dp i „Nie da się pokazać tego zdjęcia.” (tekst pomocniczy); ⋮ działa | tekst | — | — | — | stan błędu |
| V5 | **Okno „Usunąć zdjęcie?”** — przy spotkaniu: „Zdjęcie zniknie ze spotkania „Planszówki u Testyny”. Oryginał w galerii telefonu zostaje.”; przy osobie: „Zdjęcie zniknie z ekranu osoby Testyna Wymyślińska. Oryginał w galerii telefonu zostaje.” Przyciski tekstowe „Zostaw” · „Usuń” (akcent, P-e). Okno w wartościach ciemnych, bo stoi nad podglądem | okno | „Usuń” → podgląd się zamyka → #V6 | — | — | warunek 4 · [[spotkanie]] P-i |
| V6 | **Pasek „Cofnij”** na ekranie pod podglądem: „Usunięto zdjęcie.” + „Cofnij” — reguły [[spotkanie]] #P8 (4 s; przy czytniku i dłuższym „Czasie na działanie” nie znika sam). Po „Cofnij” zdjęcie wraca **na swoje miejsce** — „Przywrócono zdjęcie.” (2 s). Nieudane „Cofnij”: „Nie udało się przywrócić zdjęcia. Jest w kopii: ⋮ → Odtwórz z kopii.” z „OK”, bez czasu | pasek | „Cofnij” = zdjęcie wraca z tym samym `id` i miejscem | — | — | warunek 4 · [[spotkanie]] #P8, #P8n |

## States
| Stan | Co widać |
|---|---|
| pusty | nagłówek „Zdjęcia” i pod nim „Dodaj zdjęcia” — nic więcej |
| typowy | 1–2 rzędy miniatur (3–6 zdjęć), pod nimi „Dodaj zdjęcia” |
| skrajny | **40 zdjęć:** 14 rzędów, ekran się przewija, każda miniatura dekodowana w rozmiarze kafelka · **zdjęcie pionowe albo panorama:** miniatura — środek, podgląd — całe z pasami tła · **zdjęcie mniejsze niż 2048 px:** plik bez powiększania, podgląd dopasowany do ekranu · **wybrane 20 naraz:** 20 kafelków zastępczych, „Dodaję zdjęcia: 7 z 20…” · **wybrane ponad 20:** okno wyboru nie pozwala wybrać więcej (limit przekazany oknu) · **tekst 200 %:** miniatury tej samej wielkości (to nie tekst), „Dodaj zdjęcia” i zdania w kilku liniach; w podglądzie tytuł i kontekst w dwóch liniach, „‹ Poprzednie” i „Następne ›” mogą zejść do samych strzałek z etykietami dla czytnika — przy każdym rozmiarze, gdy się nie mieszczą (#V3, przegląd `ui` 2026-12-19) |
| błąd | #Z6 (dodawanie) · #Z7 / #V4 (brak pliku) · nieudane usunięcie: pasek „Nie usunięto zdjęcia. Spróbuj jeszcze raz.” na ekranie pod podglądem; zdjęcie zostaje |
| tryb ciemny | sekcja w rolach ekranu (tło, akcent, tekst pomocniczy); kafelek zastępczy i zdjęcie bez pliku — powierzchnia ciemna. Podgląd **taki sam w obu trybach** |
| tryb pokazywania (ISSUE-020) | **zdjęcia widać** — pokazywanie innym to właśnie „jak to wyglądało” (§3a krok 6 ukrywa notatki, nie zdjęcia); **bez „Dodaj zdjęcia” i bez ⋮** w podglądzie. Pojedynczego zdjęcia nie da się ukryć — pytanie na sesję oceny ([[pokazywanie]] → *Open*) |
| poziomo, od 720 dp ([[ISSUE-020-show-mode]]) | podgląd: zdjęcie na całą wysokość, a ←, „2 z 5”, podpis, „Pokaż spotkanie”, ‹ i › w kolumnie po lewej; numer zdjęcia zostaje po obróceniu ([[pokazywanie]] → *Wide layout*) |

## Sketch
```
sekcja (spotkanie, M1 — pod notatkami)     podgląd (zawsze ciemny)
┌──────────────────────────────────┐       ┌──────────────────────────────────┐
│ Notatki                          │       │ ←   2 z 5                     ⋮  │
│ ┌──────────────────────────────┐ │       │     Planszówki u Testyny · 201…  │
│ │ Wymyślona notatka…         ✎ │ │       │                                  │
│ └──────────────────────────────┘ │       │  ┌────────────────────────────┐  │
│ + Dopisz notatkę                 │       │  │                            │  │
│ Zdjęcia                          │       │  │        (zdjęcie,           │  │
│ ┌────────┐ ┌────────┐ ┌────────┐ │       │  │       całe w ekranie)      │  │
│ │  img   │ │  img   │ │  img   │ │       │  │                            │  │
│ └────────┘ └────────┘ └────────┘ │       │  └────────────────────────────┘  │
│ ┌────────┐ ┌────────┐            │       │                                  │
│ │  img   │ │   ◌    │ ← w toku   │       │ ‹ Poprzednie        Następne ›   │
│ └────────┘ └────────┘            │       └──────────────────────────────────┘
│ ◌ Dodaję zdjęcia: 2 z 3…         │
│ 🖼+ Dodaj zdjęcia (wyłączone)     │
└──────────────────────────────────┘
```

## Taps
Ekran do oglądania; wpisywania nie ma. Okno wyboru zdjęć jest systemowe — na Androidzie 16 wymaga „Gotowe” także przy jednym zdjęciu
(pomiar Grobinga, ADR-008 → *Follow-ups*), więc liczę je zawsze.

| Działanie | Stara | Tutaj |
|---|---|---|
| **zdjęcie od razu**, przy „Nowym spotkaniu” (N-a, [[nowe-spotkanie]] #11a) | — (nie było zdjęć) | **+3 · 0** do typowego wpisu: „Dodaj zdjęcia” · zdjęcie · „Gotowe”; każde następne w tym samym oknie +1. Typowy wpis bez zdjęcia: **+0** (11 · 7 bez zmian) |
| **zdjęcie następnego dnia**, ze startu | — | **4 · 0:** spotkanie na liście · „Dodaj zdjęcia” · zdjęcie · „Gotowe” (M1 przy spotkaniu z 3 osobami — bez przewijania na ekranie 411 dp; przy wielu osobach i notatkach + przewinięcie; M2 — zawsze bez) |
| zdjęcie przy osobie | — | 2 · 0 od ekranu osoby + okno: „Dodaj zdjęcia” · zdjęcie · „Gotowe” = 3 · 0 |
| obejrzenie | — | 1 (miniatura); następne — przesunięcie albo „Następne ›” |
| usunięcie | — | 4: miniatura · ⋮ · „Usuń zdjęcie” · „Usuń”; cofnięcie +1 |

## Style rules applied
- **Bez nowych wartości kolorów.** Sekcja: tło, akcent (nagłówek, „Dodaj zdjęcia”), tekst pomocniczy (#Z4, #Z7), powierzchnia (kafelek zastępczy),
  błąd (#Z6), pasek komunikatu (#Z5, #V6). Kształt miniatury: promień 14 dp jak pole i kafelek wyboru ([[style]] → *Spacing and shapes*).
- **Podgląd w wartościach trybu ciemnego w obu trybach** (F-b): to wzór przeglądarek zdjęć — ciemne tło nie konkuruje ze zdjęciem i nie razi
  wieczorem. Pary są już zmierzone dla trybu ciemnego, więc nic nowego nie dochodzi do palety; dochodzi **reguła** do [[style]] (rola „podgląd
  zdjęcia” = role ciemne) — dopisuje ją `ui` po stopie #1.
- **Ramka fokusu miniatury na zewnątrz** (#Z2): ramka na zdjęciu miałaby kontrast zależny od zdjęcia; na tle to para tekst / tło.
- **Pomiar 2026-12-19** (wartości z `theme.dart`, wzór WCAG 2.2; pary już zmierzone w [[spotkanie]] i [[style]] → *Measurement*, nic nowego):

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| tekst / tło (element) | ramka fokusu miniatury | 11,84 | 15,42 | 3 | ✅ |
| akcent / tło · + nakładka 6 % | „Dodaj zdjęcia”; w podglądzie „‹ Poprzednie”, „Następne ›”, „Pokaż spotkanie” (ciemne) | 4,94 · 4,57 | 7,80 · 7,08 | 4,5 | ✅ |
| tekst pomocniczy / tło | „Dodaję zdjęcia…”, kontekst w pasku podglądu (ciemny), #V4 | 5,63 | 8,50 | 4,5 | ✅ |
| tekst / tło | tytuł podglądu „2 z 5”, ← i ⋮ (ciemne) | — | 15,42 | 4,5 | ✅ |
| tekst pomocniczy / powierzchnia (element) | ikona `broken_image_rounded` na kafelku #Z7 | 5,24 | 7,44 | 3 | ✅ |
| akcent / powierzchnia (element) | wskaźnik na kafelku zastępczym #Z4 | 4,60 | 6,84 | 3 | ✅ |
| błąd / tło | #Z6 | 5,62 | 7,61 | 4,5 | ✅ |
| pasek komunikatu, „Cofnij” | #Z5, #V6 | jak [[spotkanie]] → pomiar 2026-12-16 (najciaśniej 4,90) | | 4,5 | ✅ |

Kafelek zastępczy (powierzchnia na tle, 1,07–1,2:1) nie jest granicą niczego, co się dotyka — dotyka się dopiero zdjęcia.

## Criteria → element
| Warunek [[ISSUE-017-photos]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 dodanie z galerii | #Z3, #Z4, #Z5; [[nowe-spotkanie]] #11a | systemowe okno, wiele naraz, każde zdjęcie pojawia się po zapisie |
| 2 zapis | #Z4 (każde osobno), #Z6 | nieudane zdjęcie nie zatrzymuje reszty i mówi, dlaczego |
| 3 pokazanie | #Z1, #Z2, #V1–#V3 | siatka w kolejności dodania, podgląd całego zdjęcia z przybliżaniem |
| 4 usuwanie zdjęcia | #V1 ⋮, #V5, #V6 | okno, potem „Cofnij” przez 4 s; zdjęcie wraca na swoje miejsce |
| 5 usunięcie spotkania ze zdjęciami | [[spotkanie]] #P7 | okno mówi, ile zdjęć zniknie |
| 7 kopia i odtworzenie | #Z7, #V4 | zdjęcie bez pliku widać jako takie, nie znika po cichu |
| 12 wygląd i dostępność | *Style rules applied*, #Z2 (czytnik, fokus), #V3 (zamiennik przeciągania), *States* (200 %, ciemny) | pomiar wyżej |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| F-a | Miniatura to kwadrat ze środka, podgląd — całe zdjęcie | Równa siatka czyta się szybciej niż kafelki różnych kształtów; nic nie ginie, bo całe jest o jedno dotknięcie | autor nie rozpoznaje zdjęć po środku (np. twarze na brzegu) |
| F-b | Podgląd zawsze ciemny, z wartości trybu ciemnego | Wzór przeglądarek zdjęć; bez nowych kolorów | autor chce jasnego podglądu w jasnym trybie |
| F-c | Kolejność dodania, bez przestawiania | Przestawianie to przeciąganie (gest i zamiennik dla dostępności) dla rzadkiej potrzeby; zdjęcia ze spotkania zwykle dodaje się naraz, w kolejności z galerii | autor chce wybrać zdjęcie „pierwsze” (np. do wspólnej historii, ISSUE-019) |
| F-d | Usuwanie w podglądzie, przez ⋮ (jak „Usuń spotkanie”, P-a), okno i „Cofnij” (P-i) | Jeden wzór usuwania w aplikacji; w siatce przytrzymanie byłoby ukrytym gestem | autor nie znajduje usuwania |
| F-e | Po usunięciu podgląd się zamyka, pasek stoi na ekranie pod nim | Pasek i „Cofnij” są tam, gdzie zdjęcie zniknęło — widać, że wróciło na swoje miejsce | — |
| F-f | **O3 rozstrzygnięte: bez zdjęcia w kółku osoby** — kółko zostaje miejscem inicjału, a od ISSUE-033 awatara (D-013) | Zdjęcie w kółku potrzebuje kadru twarzy (Grobing ADR-010 — nowe kolumny, czyli pierwsza migracja schematu) i konkurowałoby z awatarem, który autor wybrał zamiast zdjęć | autor chce widzieć twarz w nagłówku osoby przed ISSUE-033 |
| F-g | Najwyżej 20 zdjęć naraz | Przygotowanie zdjęcia 2048 px trwa ok. sekundy — 20 to kilkanaście sekund z widocznym postępem; więcej wygląda jak zawieszenie | autor dodaje więcej niż 20 zdjęć do jednego spotkania |
| F-h | „‹ Poprzednie” i „Następne ›” obok przesuwania | WCAG 2.2 SC 2.5.7: przeciąganie musi mieć zamiennik jednym dotknięciem; to też droga z klawiatury | — |
| F-i | W tym zadaniu zdjęcie należy do jednego miejsca: spotkania **albo** osoby | Schemat pozwala na więcej, ale „kto jest na zdjęciu” (wzór Grobinga) to osobny ekran i więcej dotknięć; O2 = Z-b daje zdjęcia spotkań u osoby bez łączy | autor chce oznaczać osoby na zdjęciach grupowych |
| F-j | „Dopisz” na starcie ([[lista-spotkan]] #6a) bez zmian — dalej tylko notatka | Zdjęcie następnego dnia to 4 dotknięcia przez szczegóły; drugi przycisk w wierszu listy to więcej celów w małym miejscu | autor nie dodaje zdjęć następnego dnia, bo to za daleko |
| F-k | Wiersz listy spotkań bez znaku „ma zdjęcia” | Zakres zadania; lista szuka po nazwie i osobie | autor szuka spotkań ze zdjęciami po liście |

## Open
**Rozstrzygnięte na stopie #1 [[ISSUE-017-photos]] (2026-12-19, „tak, bierzemy rekomendacje”) — było `⚠️ OPEN`: O2 = Z-b,
O4 = M1 + N-a.** Zbudowane i sprawdzone na stopie #2 („ok, ok, ok”). Lista zostaje jako zapis wariantów (makieta
`_prototypy/zdjecia/makieta-zdjecia.html`):
- **O2 — zdjęcia na ekranie osoby** ([[osoba]] #R20). **Z-b (rekomendacja): własne zdjęcia osoby i, pod nimi, „Ze spotkań · N”** — zdjęcia
  spotkań, na których była, od najnowszego spotkania, 6 miniatur i „Pokaż wszystkie · N”; w podglądzie kontekst spotkania i „Pokaż
  spotkanie”, bez usuwania (zdjęcie należy do spotkania). Zdjęcie dodane raz przy spotkaniu widać u każdej osoby z tego spotkania — bez
  dodawania drugi raz. Ale zdjęcie grupowe stoi też u osoby, której na nim nie widać. **Z-a: tylko zdjęcia dodane do osoby** — mniej do
  zbudowania; zdjęcia ze spotkań są o dwa dotknięcia („Spotkania razem” → spotkanie), a sekcja u większości osób zostanie pusta.
- **O4 — miejsce zdjęć** ([[spotkanie]] #P17 i [[nowe-spotkanie]] #11a):
  - **szczegóły spotkania — M1 (rekomendacja): sekcja pod „Notatkami”** — kolejność z wizji („kto był, co się działo, jak to wyglądało”),
    „Dodaj zdjęcia” tak jak „Dopisz notatkę” · **M2: zdjęcia na górze, pod dniem** — pierwsze, co widać po otwarciu; „Kto” zjeżdża niżej
    o 1–2 rzędy miniatur, a spotkanie bez zdjęć ma tam jedną linię „Dodaj zdjęcia”;
  - **„Nowe spotkanie” — N-a (rekomendacja): wiersz „Zdjęcia · można później” pod notatką**, widoczny od razu, jak pole notatki (krok 2
    z §3a: „kilka słów albo zdjęcie”) · **N-b: w „Więcej”**, obok wagi (tak proponowała makieta kierunków) — o jedno dotknięcie dalej
    i łatwo o nim zapomnieć. Typowy wpis bez zdjęcia w obu: +0.
