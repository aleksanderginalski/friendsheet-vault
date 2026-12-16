---
screen: "Spotkanie (szczegóły)"
tasks: ["[[ISSUE-010-meeting-list]]"]
journey-step: "PROJECT_BRIEF §1 („kto był, co się działo”) — szczegóły jednego wspomnienia; §3a, krok 2 (notatki — tu do odczytu, dopisywanie ISSUE-011)"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/lista-spotkan/makieta-lista-spotkan.html (telefony „Spotkanie”), 2026-12-16 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1; prawdą jest ten plik)"
updated: 2026-12-16
---

# Spotkanie — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-011 dopisze tu notatki, ISSUE-017 zdjęcia, ISSUE-012
> ekran osoby). Prawdą o ekranie jest ten plik; makieta to podgląd. Reguły ze starej aplikacji: [[ISSUE-010-meeting-list]] → *Technical Notes*.
> Usuwanie z „Cofnij” według ADR-022 Grobinga (usunięcie z migawką, pasek przez kilka sekund, bez kosza).

## Purpose
Jedno spotkanie w całości: kto był, co robiliście, kiedy i notatki. Stąd autor poprawia spotkanie i — rzadko — je usuwa, z możliwością cofnięcia.

## Navigation
- **Wejście:** wiersz na [[lista-spotkan]]. **Wstecz** → lista na tym samym miejscu.
- **„Popraw”** → [[nowe-spotkanie]] w trybie poprawiania (*Edit mode*); po zapisie powrót tutaj z nowymi danymi i paskiem „Zapisano zmiany.”;
  po odrzuceniu — tutaj bez zmian.
- **Osoba (#P4)** → [[lista-spotkan]] z filtrem tej osoby (decyzja P-d).
- **⋮ → „Usuń spotkanie”** → wariant O3 (*Open*): U1 — okno #P7, potem lista z paskiem #P8 · U2 — od razu lista z paskiem #P8.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| P1 | **Pasek:** ← „Wróć” · z prawej przycisk tekstowy „Popraw” z ikoną ołówka · menu ⋮ z jedną pozycją „Usuń spotkanie” (ikona kosza) | pasek · przycisk · menu | jak w *Navigation* | — | — | warunek 4, 5 · stara: kosz w pasku, „Edytuj” na dole · decyzja projektowa P-a |
| P2 | **Nazwa** — tytuł (waga 800), do dwóch linii, potem łamie się dalej | nagłówek | — | — | — | warunek 3 |
| P3 | **Dzień:** „2015-06-12 · piątek · 11 lat temu · waga 5” — tekst pomocniczy. Odległość: „dziś”, „wczoraj”, „N dni temu” (do 30), „N miesięcy temu” (do 11), „rok temu”, „N lat temu”; przyszłość: „jutro”, „za N dni / miesięcy / lat”; polska odmiana | tekst | — | — | — | warunek 3 · decyzja projektowa P-b |
| P4 | **Kto** (nagłówek sekcji) — wiersze 56 dp w kolejności z zapisu: kółko z inicjałem, „Imię Nazwisko”, strzałka › (`chevron_right_rounded`) w tekście pomocniczym. Bez osób: „Nikt nie jest wpisany.” (tekst pomocniczy) | lista | dotknięcie → [[lista-spotkan]] z filtrem osoby | — | — | warunek 3 · stara: lista uczestników, ostrzeżenie przy braku · P-d |
| P5 | **Co robiliście?** — wiersze 40 dp (nie do dotykania): kółko z pierwszą literą (kolor aktywności), nazwa, dopisek z nazwą rodzica („· Wyjścia”). **Rodzic, który stoi w tym spotkaniu razem ze swoim dzieckiem, jest ukryty** (stara pokazywała tylko liście). Bez aktywności: „Bez aktywności.” | lista | — | — | — | warunek 3 · stara: tylko liście drzewa · [[nowe-spotkanie]] *Search rules* 6 |
| P6 | **Notatki** — każda notatka jako panel (powierzchnia, promień 16 dp, wnętrze 14 dp), tekst 400, w kolejności; tekst do zaznaczenia i skopiowania. Bez notatki: „Bez notatki.” | tekst | przytrzymanie = zaznacz | — | — | warunek 3 · stara: sekcja notatek (dopisywanie → ISSUE-011) |
| P7 | *tylko U1:* **Okno „Usunąć spotkanie?”** — „„Planszówki u Testyny” (2015-06-12) zniknie razem z 2 notatkami. Osoby i aktywności zostają w dzienniku.” (bez notatek: bez „razem z …”; jedna: „razem z notatką”). Przyciski tekstowe: „Zostaw” · „Usuń” | okno | „Usuń” → usunięcie → [[lista-spotkan]] z #P8 | — | — | warunek 5 · ADR-022 Grobinga (okno mówi, co zniknie i co zostaje) |
| P8 | **Pasek „Cofnij”** — na liście, od dołu, nad dolnym paskiem z „Nowe spotkanie” ([[lista-spotkan]] #8): „Usunięto „Planszówki u Testyny”.” (nazwa skrócona wielokropkiem do jednej linii) + przycisk tekstowy **„Cofnij”** (rola *działanie na pasku*, *Style rules applied*). Znika po **4 s (U1)** albo **8 s (U2)**; **nie znika sam, gdy działa czytnik ekranu** albo gdy w ustawieniach jest dłuższy „Czas na działanie” (wtedy ten czas). Czytnik ogłasza „Usunięto spotkanie Planszówki u Testyny. Cofnij, przycisk”. Po „Cofnij” — „Przywrócono spotkanie.” (2 s, bez działania) i spotkanie jest na swoim miejscu listy | pasek | „Cofnij” = wszystko wraca, z tymi samymi `id` | — | — | warunek 5 · ADR-022 Grobinga (4 s, K2; przy czytniku nie znika — WCAG 2.2 SC 2.2.1) · wzór kodu: Grobing `lib/app/widgets/deletion.dart` — `recommendedTimeout` (kanał do Androida: „Czas na działanie”) i `persist` przy czytniku; Flutter 3.41 trzyma pasek z akcją, więc czas jawnie |
| P9 | **Pasek „Zapisano zmiany.”** po powrocie z poprawiania — ta sama rola, 4 s, bez działania; czytnik ogłasza | pasek | — | — | — | warunek 4 · decyzja projektowa P-c |

## States
| Stan | Co widać |
|---|---|
| pusty | n/a — ekran zawsze pokazuje istniejące spotkanie |
| typowy | nazwa, „2026-12-14 · niedziela · 2 dni temu · waga 3”, 3 osoby, 2 aktywności, 1 notatka |
| skrajny | **bez osób (17 z importu):** „Nikt nie jest wpisany.” · **80 osób:** 80 wierszy, ekran się przewija · **nazwa 50 znaków:** dwie linie · **długa notatka:** panel rośnie, ekran się przewija · **kilka notatek:** panele co 8 dp · **aktywność z drugiego poziomu bez rodzica w spotkaniu:** dopisek rodzica i tak · **zaplanowane:** „2027-04-17 · sobota · za 4 miesiące” · **tekst 200 %:** wszystko w pionie, pasek z „Popraw” i ⋮ bez ucinania (ikona ołówka może zniknąć, słowo zostaje) |
| błąd | spotkania już nie ma (np. usunięte w innym miejscu) → powrót na listę · błąd odczytu: „Nie udało się odczytać spotkania.” w kolorze błędu · nieudane usunięcie: pasek „Nie usunięto spotkania. Spróbuj jeszcze raz.”, spotkanie zostaje · **nieudane „Cofnij”:** pasek „Nie udało się przywrócić spotkania. Jest w kopii: ⋮ → Odtwórz z kopii.” — bez czasu, z „OK” |
| tryb ciemny | role z [[style]] w wartościach ciemnych; pasek komunikatu jasny na ciemnym (rola niżej) |
| tryb pokazywania (ISSUE-020) | **bez sekcji „Notatki” (P6)** — ani nagłówka, ani „Bez notatki.”; bez „Popraw” i ⋮ — pokazuje się, nie zmienia |

## Sketch
```
┌──────────────────────────────────┐   po „Usuń” (U1: po oknie)
│ ←                ✎ Popraw    ⋮  │   ┌──────────────────────────────────┐
│ Planszówki u Testyny             │   │ … lista …                        │
│ 2015-06-12 · piątek · 11 lat     │   │                                  │
│ temu · waga 5                    │   │ ┌──────────────────────────────┐ │
│ Kto                              │   │ │ Usunięto „Planszówki u T…”.  │ │
│ (T) Testyna Wymyślińska        › │   │ │                       Cofnij │ │
│ (P) Przykładek Wymyślny        › │   │ └──────────────────────────────┘ │
│ (Z) Zmyślek Testowski          › │   │ [  +  NOWE SPOTKANIE          ]  │
│ Co robiliście?                   │   └──────────────────────────────────┘
│ (P) Planszówki · Gry             │
│ (K) Kawa · Wyjścia               │
│ Notatki                          │
│ ┌──────────────────────────────┐ │
│ │ Wymyślona notatka: wygrała … │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘
```

## Taps
n/a — ekran do oglądania. Działania: poprawka nazwy — „Popraw” 1 · pole nazwy 1 · zmiana · „Zapisz zmiany” 1 = **3 · 1** (stara: „Edytuj”
po przewinięciu na dół, pole, „Zapisz” — tyle samo). Usunięcie — ⋮ 1 · „Usuń spotkanie” 1 · (U1: „Usuń” w oknie 1) = **U1: 3 · U2: 2**;
cofnięcie — „Cofnij” 1.

## Style rules applied
- **Role z [[style]]:** tło (ekran do czytania), tekst (nazwa, osoby, aktywności, notatki), tekst pomocniczy (P3, ›, dopiski, zdania
  „Nikt nie jest wpisany.”), akcent (nagłówki sekcji, „Popraw”, przyciski okna), powierzchnia (panel notatki), błąd (stan błędu), kolory osób
  i aktywności (kółka), menu ⋮ jako wyjątek od płaskości.
- **Okno #P7:** jak „Odrzucić spotkanie?” w [[nowe-spotkanie]] #14. „Usuń” w akcencie, nie w kolorze błędu — [[style]]: błąd nigdy nie jest
  działaniem; o skutku mówi zdanie okna (decyzja P-e).
- **Rola — pasek komunikatu / napis na pasku / działanie na pasku** (P8, P9; w [[style]] od v1.7, w kodzie od ISSUE-010). Material 3
  rysuje pasek w rolach `inverseSurface` / `onInverseSurface` / `inversePrimary` (Flutter 3.41.1, `SnackBarThemeData` M3); bez ustawienia
  wziąłby wartości domyślne Material spoza stylu D. Wszystko z istniejących wartości palety (`theme.dart` → `ColorScheme`, `snackBarTheme`):
  - **pasek** = kolor tekstu trybu (jasny: ciemnozielona szarość; ciemny: prawie biel), pływający, promień 16 dp, margines 16 dp od krawędzi;
    wnętrze jak w Material 3 — 14 dp w pionie, 16 dp z lewej (przegląd `ui` 2026-12-16: zbudowane bez zmiany domyślnego wnętrza, różnica 2 dp
    nie jest warta własnego kodu);
  - **napis na pasku** = kolor tła trybu, waga 600;
  - **„Cofnij”** — **jasny tryb: kolor tekstu panelu „Zapisane!” trybu ciemnego** (jasna zieleń); **ciemny tryb: kolor wargi przycisku trybu
    jasnego** (`primaryLip`, ciemna zieleń). Waga **700**, 15 sp — jak każdy przycisk tekstowy (`textButtonTheme`); zwykła pisownia (wersaliki
    tylko na przycisku z wargą).
  - **Nakładka „Cofnij”** — **własna nakładka `SnackBarAction`**, nie nakładka przycisku tekstowego 6 % z motywu: Flutter 3.41.1
    (`snack_bar.dart` → `SnackBarAction.build`: `TextButton.styleFrom(overlayColor: kolor działania)`; `text_button.dart` → `styleFrom`)
    kładzie kolor działania przy kryciu **10 %** (wciśnięte, fokus) i 8 % (kursor), a rozbłysk dotyku (`ink_well.dart`) dokłada drugie 10 %
    — w chwili dotknięcia razem ok. 19 %; mierzone jako jedna warstwa 20 % (ostrożniej, jak `theme_test`).
  - **Dlaczego ciemny ma wargę, a nie tekst „Zapisane!” jasnego** (zmiana `qa` w ISSUE-010, przyjęta w przeglądzie `ui` 2026-12-16): pierwsza
    propozycja (v1.7) liczyła nakładkę jako kolor tła 6 %; prawdziwa nakładka `SnackBarAction` zbija tekst „Zapisane!” jasnego na jasnym pasku
    do 4,39 w chwili dotknięcia. Warga jasnego trybu to ta sama zieleń o krok ciemniej — nowa wartość nie powstaje.
  - Odrzucone: akcent przeciwnego trybu (4,38 bez nakładki, v1.7) i tekst „Zapisane!” jasnego w ciemnym (4,39 pod nakładką, ISSUE-010).
- **Pomiar 2026-12-16, przegląd `ui` przed stopem #2** (wartości z `theme.dart` po zmianie `qa`, wzór WCAG 2.2, skrypt poza repo; nakładka
  zmieszana z kolorem paska, potem para). Pasek: jasny `#2F3A33`, ciemny `#ECF3EF`; napis: `#FFFFFF` / `#131C1A`; „Cofnij”: jasny `#9BE68F`,
  ciemny `#0F5C14`:

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| napis na pasku / pasek | „Usunięto …”, „Zapisano zmiany.”, „Przywrócono spotkanie.” | 11,84 | 15,42 | 4,5 | ✅ |
| „Cofnij” / pasek | działanie na pasku | 7,95 | 7,27 | 4,5 | ✅ |
| „Cofnij” / pasek + nakładka 10 % | wciśnięte albo z fokusem (kursor 8 %: 6,57 · 6,43) | 6,25 | 6,23 | 4,5 | ✅ |
| „Cofnij” / pasek + nakładka i rozbłysk (20 %; dwie warstwy po 10 %: 5,02 · 5,37) | w chwili dotknięcia | 4,90 | 5,28 | 4,5 | ✅ najciaśniej w jasnym |
| pasek / tło ekranu | granica paska | 11,84 | 15,42 | 3 | ✅ |
| (odrzucone, `qa` ISSUE-010) tekst „Zapisane!” jasnego / pasek ciemny: bez nakładki · 10 % · 20 % | — | — | 5,89 · 5,10 · 4,39 | 4,5 | ❌ |
| (odrzucone, v1.7) akcent przeciwnego trybu / pasek | — | 5,32 | 4,38 | 4,5 | ❌ |
| tekst / powierzchnia | notatka w panelu | 11,02 | 13,51 | 4,5 | ✅ |

Zapas: „Cofnij” spada poniżej 4,5 dopiero przy nakładce ok. 23 % w jasnym i ok. 29 % w ciemnym. **Przelicz przy każdej zmianie palety
albo wersji Fluttera** (stała nakładki `SnackBarAction` jest w kodzie Fluttera, nie w motywie).

## Criteria → element
| Warunek [[ISSUE-010-meeting-list]] | Element | Jak widać spełnienie |
|---|---|---|
| 3 szczegóły | P2–P6 | wszystko, co jest w spotkaniu; bez osób — bez błędu |
| 4 poprawianie | P1 „Popraw”, P9 | → *Edit mode* [[nowe-spotkanie]]; po zapisie nowe dane i „Zapisano zmiany.” |
| 5 usuwanie z „Cofnij” | P1 ⋮, P7, P8 | okno (U1) mówi, co zniknie; pasek z „Cofnij”; po „Cofnij” spotkanie na swoim miejscu |
| 8 wygląd i dostępność | *Style rules applied*, P8 (czytnik, czas) | pomiar, pasek nie znika przy czytniku |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| P-a | „Usuń spotkanie” w menu ⋮, nie jako ikona w pasku | Usuwanie jest rzadkie; w menu nie wciska się go przypadkiem przy „Popraw” obok | autor nie znajduje usuwania |
| P-b | Odległość w czasie przy dniu („11 lat temu”) i dzień tygodnia | Szczegóły to wspomnienie — „to był piątek, 11 lat temu” przypomina więcej niż sama data | — |
| P-c | Po poprawce pasek „Zapisano zmiany.”, nie panel „Zapisane!” | Panel z wykrzyknikiem to radość z nowego wpisu ([[style]] → *Tone*); poprawka to potwierdzenie | — |
| P-d | Osoba na szczegółach prowadzi do listy jej spotkań | Ekranu osoby jeszcze nie ma (ISSUE-012); filtr z [[lista-spotkan]] #2 już jest, więc to bez nowego ekranu. ISSUE-012 zmieni cel dotknięcia | autor oczekuje ekranu osoby |
| P-e | „Usuń” w oknie w akcencie | [[style]]: błąd nie jest działaniem; zdanie okna mówi o skutku | autor dotyka „Usuń” z rozpędu |
| P-f | W trybie pokazywania bez „Popraw” i ⋮ | Pokazywanie innym to nie chwila na zmiany (ISSUE-020) | — |

## Open
Brak. **Przegląd `ui` 2026-12-16 (przed stopem #2 [[ISSUE-010-meeting-list]]):** odstępstwo `dev` 6 („Cofnij” w wadze 700, nakładka
`SnackBarAction`) i zmiana `qa` (ciemne „Cofnij” = warga jasnego trybu) przyjęte; rola i pomiar wyżej przepisane, [[style]] v1.8.
**Stop #1 [[ISSUE-010-meeting-list]], 2026-12-16: O3 = U1** (okno, potem „Cofnij” przez 4 s). Rozważane warianty:
- **O3 — usuwanie.** **U1 (rekomendacja): okno, potem „Cofnij” przez 4 s** — jak w Grobingu, który zatwierdziłeś (ADR-022, K2). Okno
  mówi, ile notatek zniknie; usunięcie kosztuje 3 dotknięcia, a jest rzadkie. Dane są niezastąpione, a pasek łatwo przeoczyć. **U2: bez okna,
  „Cofnij” przez 8 s** — 2 dotknięcia, pasek dłużej, bo jest jedyną siatką. W obu: po pasku zostaje odtworzenie stanu z kopii (30 dni,
  [[ISSUE-007-restore]]). Oba na makiecie.
