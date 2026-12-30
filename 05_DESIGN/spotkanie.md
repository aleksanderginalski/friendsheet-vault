---
screen: "Spotkanie (szczegóły)"
tasks: ["[[ISSUE-010-meeting-list]]", "[[ISSUE-011-notes]]", "[[ISSUE-012-persons]] (#P4 → ekran osoby)", "[[ISSUE-014-activities]] (ikony aktywności i grup)", "[[ISSUE-017-photos]] (zdjęcia — #P17)"]
journey-step: "PROJECT_BRIEF §1 („kto był, co się działo”) — szczegóły jednego wspomnienia; §3a, krok 2 (notatki dopisywane później, poprawiane i usuwane — ISSUE-011)"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/lista-spotkan/makieta-lista-spotkan.html (telefony „Spotkanie”), 2026-12-16 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1; prawdą jest ten plik) · ISSUE-011: file:///C:/Programowanie/Friendsheet/_prototypy/notatki/makieta-notatki.html, 2026-12-17 — trwała kopia poza repo, w _prototypy/ (warianty O4 i O5) · ISSUE-017: file:///C:/Programowanie/Friendsheet/_prototypy/zdjecia/makieta-zdjecia.html, 2026-12-19 — od razu w trwałym miejscu poza gitem (warianty O4: M1 / M2)"
updated: 2026-12-30
---

# Spotkanie — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (od ISSUE-011 notatki: dopisywanie, poprawianie, usuwanie;
> ISSUE-017 zdjęcia, ISSUE-012 ekran osoby). Prawdą o ekranie jest ten plik; makieta to podgląd. Reguły ze starej aplikacji:
> [[ISSUE-010-meeting-list]] i [[ISSUE-011-notes]] → *Technical Notes*.
> Usuwanie z „Cofnij” według ADR-022 Grobinga (usunięcie z migawką, pasek przez kilka sekund, bez kosza) — spotkania i notatki.

## Purpose
Jedno spotkanie w całości: kto był, co robiliście, kiedy i notatki. Stąd autor dopisuje i poprawia notatki, poprawia spotkanie i — rzadko —
usuwa notatkę albo całe spotkanie, z możliwością cofnięcia.

## Navigation
- **Wejście:** wiersz na [[lista-spotkan]]. **Wstecz** → lista na tym samym miejscu.
- **Notatka (#P6)** → arkusz „Popraw notatkę” (#P10–#P16). **O5 = W1** (stop #1 [[ISSUE-011-notes]], 2026-12-17; W2 — zapis w #P6b
  i *Open*).
- **„Dopisz notatkę” (#P6a)** → arkusz „Dopisz notatkę”.
- **„Dopisz” przy spotkaniu na starcie** ([[lista-spotkan]] #6a, O4 = B2): ten sam arkusz otwiera się **nad startem**, bez wchodzenia
  tutaj; po zapisie zostajesz na starcie.
- **Arkusz z wpisanym tekstem** zamykany ✕, przeciągnięciem w dół za uchwyt, dotknięciem przyciemnienia obok albo systemowym „wstecz” → okno
  #P15. Bez zmian zamyka się od razu. **Przeciągnięcie zamyka jak „wstecz”, a arkusz nie jedzie za palcem** — odstępstwo `dev` 1, przyjęte
  w przeglądzie `ui` 2026-12-17: Flutter 3.41.1 zamyka przeciągnięty arkusz przez `Navigator.pop` z pominięciem `PopScope`
  (`bottom_sheet.dart` → `onClosing`), więc wpisana notatka zniknęłaby bez okna #P15. Dotknięcie przyciemnienia idzie przez `maybePop`
  (`modal_barrier.dart`) i pyta tak samo.
- **„Popraw”** → [[nowe-spotkanie]] w trybie poprawiania (*Edit mode*); po zapisie powrót tutaj z nowymi danymi i paskiem „Zapisano zmiany.”;
  po odrzuceniu — tutaj bez zmian.
- **Osoba (#P4)** → [[osoba]] (ekran tej osoby; jej spotkania stamtąd jednym dotknięciem — [[osoba]] #R4). Wstecz → tutaj, spotkanie
  czytane od nowa (imię mogło się zmienić). O2 = ekran osoby (stop #1 [[ISSUE-012-persons]], 2026-12-17); do ISSUE-012 osoba prowadziła
  do [[lista-spotkan]] z filtrem (P-d). Przepisane w przeglądzie `ui` 2026-12-17 według zbudowanego ekranu.
- **Zdjęcia (#P17, ISSUE-017):** miniatura → podgląd na cały ekran, „Dodaj zdjęcia” → systemowe okno wyboru — opis w [[zdjecia]].
- **⋮ → „Usuń spotkanie”** → wariant O3 (*Open*): U1 — okno #P7, potem lista z paskiem #P8 · U2 — od razu lista z paskiem #P8.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| P1 | **Pasek:** ← „Wróć” · z prawej przycisk tekstowy „Popraw” z ikoną ołówka · menu ⋮ z jedną pozycją „Usuń spotkanie” (ikona kosza) | pasek · przycisk · menu | jak w *Navigation* | — | — | warunek 4, 5 · stara: kosz w pasku, „Edytuj” na dole · decyzja projektowa P-a |
| P2 | **Nazwa** — tytuł (waga 800), do dwóch linii, potem łamie się dalej | nagłówek | — | — | — | warunek 3 |
| P3 | **Dzień:** „2015-06-12 · piątek · 11 lat temu · waga 5” — tekst pomocniczy. Odległość: „dziś”, „wczoraj”, „N dni temu” (do 30), „N miesięcy temu” (do 11), „rok temu”, „N lat temu”; przyszłość: „jutro”, „za N dni / miesięcy / lat”; polska odmiana | tekst | — | — | — | warunek 3 · decyzja projektowa P-b |
| P4 | **Kto** (nagłówek sekcji) — wiersze 56 dp w kolejności z zapisu: kółko z inicjałem, „Imię Nazwisko”, strzałka › (`chevron_right_rounded`) w tekście pomocniczym. Czytnik: „Imię Nazwisko, przycisk” z podpowiedzią „pokazać osobę”. Bez osób: „Nikt nie jest wpisany.” (tekst pomocniczy) | lista | dotknięcie → [[osoba]] (O2 [[ISSUE-012-persons]]; do ISSUE-012 — [[lista-spotkan]] z filtrem osoby, P-d) | — | — | warunek 3 · stara: lista uczestników, ostrzeżenie przy braku · P-d zastąpiona w ISSUE-012 |
| P5 | **Co robiliście?** — wiersze 40 dp (nie do dotykania): kółko z białą ikoną aktywności w jej kolorze (od [[ISSUE-014-activities]] — [[aktywnosci]] → *Icons*, O4; wcześniej pierwsza litera), nazwa, dopisek z nazwą rodzica („· Wyjścia”). **Rodzic, który stoi w tym spotkaniu razem ze swoim dzieckiem, jest ukryty** (stara pokazywała tylko liście). Bez aktywności: „Bez aktywności.” | lista | — | — | — | warunek 3 · stara: tylko liście drzewa · [[nowe-spotkanie]] *Search rules* 6 |
| P6 | **Notatki** — każda notatka jako panel (powierzchnia, promień 16 dp, wnętrze 14 dp, z prawej 40 dp na ✎), tekst 400, w kolejności. **Od [[ISSUE-011-notes]] cały panel jest przyciskiem:** dotknięcie otwiera poprawianie (W1 — arkusz #P10, W2 — pole #P6b w miejscu panelu); w prawym górnym rogu ikona ✎ (`edit_rounded`, 18 dp, tekst pomocniczy) jako znak, że się da. Zaznaczanie i kopiowanie tekstu przenosi się do pola poprawiania (przytrzymanie). Czytnik: „Notatka 1 z 2: …, przycisk” z podpowiedzią działania „poprawić” — jak wiersze osób #P4 (od ISSUE-012 „pokazać osobę”); przyjęte w przeglądzie `ui` 2026-12-17 zamiast „Popraw” w nazwie, które czytnik czytałby jak dalszy ciąg notatki. **Bez notatek** — sam #P6a; zdanie „Bez notatki.” znika, bo przycisk mówi to samo | przycisk (panel) | dotknięcie → poprawianie | — | — | warunek 3 [[ISSUE-010-meeting-list]] · warunek 3 [[ISSUE-011-notes]] · stara: notatka z „X”, bez poprawiania · decyzja projektowa P-g |
| P6a | **„Dopisz notatkę”** — przycisk tekstowy z ikoną `add_rounded` pod ostatnią notatką (bez notatek — pod nagłówkiem „Notatki”) | przycisk | W1 → arkusz #P10 (dopisywanie); W2 — zamiast przycisku stoi pole #P6b | — | — | warunek 2 [[ISSUE-011-notes]] |
| P6b | *wariant W2 — odrzucony na stopie #1 (O5 = W1), zostaje jako zapis:* **pole na szczegółach** — pod notatkami pole wielowierszowe „Dopisz kilka słów…”; po dotknięciu klawiatura, pod polem „Anuluj” i „Dopisz” (wyłączone, dopóki pole puste). Poprawianie: dotknięta notatka zamienia się w to samo pole z jej tekstem, pod nim „Usuń” · „Anuluj” · „Zapisz” | pole · przyciski | jak obok; „Usuń” → #P16 | puste | jak #P12, #P14 | stara: pole pod notatkami i okrągły „+” · wariant O5 |
| P17 | **„Zdjęcia”** ([[ISSUE-017-photos]]) — sekcja z [[zdjecia]] (#Z1–#Z7) z kontekstem spotkania („Planszówki u Testyny · 2015-06-12” w podglądzie, „ze spotkania „Planszówki u Testyny”” w oknie usunięcia). Miejsce — wariant O4: **M1 (rekomendacja): pod #P6a**, ostatnia sekcja ekranu · **M2: pod #P3**, nad „Kto” — ze zdjęciami nagłówek i siatka, bez zdjęć jedna linia „Dodaj zdjęcia”. W trybie poprawiania (*Edit mode* [[nowe-spotkanie]]) zdjęć nie ma — zmienia się je tutaj, od razu | sekcja | jak [[zdjecia]] | — | — | [[ISSUE-017-photos]] warunki 1, 3, 4 · decyzja P-k · O4 |
| P7 | *tylko U1:* **Okno „Usunąć spotkanie?”** — „„Planszówki u Testyny” (2015-06-12) zniknie razem z 2 notatkami. Osoby i aktywności zostają w dzienniku.” (bez notatek: bez „razem z …”; jedna: „razem z notatką”). Przyciski tekstowe: „Zostaw” · „Usuń”. **Od [[ISSUE-017-photos]]** zdanie liczy też zdjęcia: „… zniknie razem z 2 notatkami i 3 zdjęciami. Osoby i aktywności zostają w dzienniku, a oryginały zdjęć — w galerii telefonu.” (same zdjęcia: „razem z 3 zdjęciami”, jedno: „ze zdjęciem”). Przy jednym zdjęciu druga część w liczbie pojedynczej: „… a oryginał zdjęcia — w galerii telefonu.” (przegląd `ui` 2026-12-19, według zbudowanego ekranu) | okno | „Usuń” → usunięcie → [[lista-spotkan]] z #P8 | — | — | warunek 5 · ADR-022 Grobinga (okno mówi, co zniknie i co zostaje) |
| P8 | **Pasek „Cofnij”** — na liście, od dołu, nad dolnym paskiem z „Nowe spotkanie” ([[lista-spotkan]] #8): „Usunięto „Planszówki u Testyny”.” (nazwa skrócona wielokropkiem do jednej linii) + przycisk tekstowy **„Cofnij”** (rola *działanie na pasku*, *Style rules applied*). Znika po **4 s (U1)** albo **8 s (U2)**; **nie znika sam, gdy działa czytnik ekranu** albo gdy w ustawieniach jest dłuższy „Czas na działanie” (wtedy ten czas). Czytnik ogłasza „Usunięto spotkanie Planszówki u Testyny. Cofnij, przycisk”. Po „Cofnij” — „Przywrócono spotkanie.” (2 s, bez działania) i spotkanie jest na swoim miejscu listy | pasek | „Cofnij” = wszystko wraca, z tymi samymi `id` | — | — | warunek 5 · ADR-022 Grobinga (4 s, K2; przy czytniku nie znika — WCAG 2.2 SC 2.2.1) · wzór kodu: Grobing `lib/app/widgets/deletion.dart` — `recommendedTimeout` (kanał do Androida: „Czas na działanie”) i `persist` przy czytniku; Flutter 3.41 trzyma pasek z akcją, więc czas jawnie |
| P9 | **Pasek „Zapisano zmiany.”** po powrocie z poprawiania — ta sama rola, 4 s, bez działania; czytnik ogłasza. **Notatka ([[ISSUE-011-notes]]):** „Zapisano notatkę.” po dopisaniu i po poprawce — tutaj albo na starcie, jeśli arkusz otwarto stamtąd | pasek | — | — | — | warunek 4 · decyzja projektowa P-c |
| P8n | **Pasek „Cofnij” po usunięciu notatki** ([[ISSUE-011-notes]]) — tutaj, od dołu: „Usunięto notatkę.” + „Cofnij”; te same reguły co #P8 (4 s, przy czytniku i dłuższym „Czasie na działanie” nie znika sam). Po „Cofnij” notatka wraca **na swoje miejsce** — „Przywrócono notatkę.” (2 s) | pasek | „Cofnij” = notatka wraca z tym samym `id` i miejscem | — | — | warunek 4 · P-i |

**Arkusz „Notatka”** (O5 = W1, [[ISSUE-011-notes]]) — ten sam z tego ekranu i ze startu:

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| P10 | **Arkusz od dołu** nad klawiaturą: uchwyt 48 dp jak w pozostałych arkuszach (od [[ISSUE-033-avatars-in-app]] ✕ stoi wszędzie w tym samym miejscu), w jednym rzędzie tytuł „Dopisz notatkę” albo „Popraw notatkę” (waga 800) i ✕ „Zamknij” (48 dp). Rośnie z tekstem do pełnej wysokości ekranu. **Uchwyt własny** (odstępstwo `dev` 1, *Navigation*): kreska 32 × 4 dp w kolorze tekstu pomocniczego jak `showDragHandle` w pozostałych arkuszach aplikacji; strefa przeciągania co najmniej 48 dp wysokości — uchwyt razem z wierszem tytułu. Dla czytnika uchwytu nie ma (zamyka ✕), więc kreska jest dekoracją, bez progu | arkusz | ✕, przeciągnięcie w dół za uchwyt, systemowe „wstecz” → #P15 przy zmienionym tekście, inaczej zamyka | — | — | warunki 2–4 · decyzja projektowa P-h |
| P11 | **Kontekst:** nazwa spotkania (waga 700), pod nią tekstem pomocniczym „wczoraj · Testyna W., Przykładek, Zmyślek” — odległość w czasie jak #P3, etykiety osób jak [[lista-spotkan]] #6; każde w jednej linii, z wielokropkiem. **Etykiety osób powtarzają ekran pod arkuszem:** ze startu — te same co w wierszu listy; ze szczegółów — liczone wśród osób tego spotkania (odstępstwo `dev` 4, przyjęte w przeglądzie `ui` 2026-12-17: na szczegółach stoją pełne imiona i nazwiska, więc w arkuszu wystarczy odróżnić osoby jednego spotkania, a szczegóły nie czytają całego dziennika). W rzadkim przypadku arkusz ze szczegółów powie „Testyna”, a lista „Testyna W.” | tekst | — | — | — | P-h: piszesz następnego dnia — widać, kto był |
| P12 | **Pole notatki:** wielowierszowe, „Kilka słów: co się działo?” (jak [[nowe-spotkanie]] #11), **aktywne od razu, z klawiaturą**; rośnie do ok. 8 linii, potem przewija się w środku. Przy poprawianiu wypełnione tekstem notatki, kursor na końcu | pole | klawiatura tekstowa, wielka litera na początku zdania; Enter = nowa linia | puste · tekst notatki | spacje na brzegach obcięte przy zapisie; bez limitu długości (stara nie miała) | warunki 2, 3 · stara: Enter zapisywał — tu Enter to nowa linia, bo notatka bywa w kilku akapitach |
| P13 | *tylko przy poprawianiu:* **„Usuń notatkę”** — przycisk tekstowy z ikoną `delete_rounded` pod polem, z lewej, w akcencie (błąd nie jest działaniem — P-e) | przycisk | → #P16 | — | — | warunek 4 |
| P14 | **„Zapisz notatkę”** — przycisk z wargą na całą szerokość pod polem, nad klawiaturą. Wyłączony, dopóki pole jest puste po obcięciu spacji albo — przy poprawianiu — tekst się nie zmienił. Przy poprawianiu z pustym polem pod polem zdanie: „Pusta notatka się nie zapisze. Żeby ją usunąć: „Usuń notatkę”.” | przycisk | zapis → arkusz znika, pasek #P9 „Zapisano notatkę.” | wyłączony | jak obok | warunki 2, 3 · wyłączony bez zmian jak „Zapisz zmiany” w [[nowe-spotkanie]] *Edit mode* |
| P15 | **Okno „Odrzucić notatkę?”** — „To, co wpisane, nie zostanie zapisane.” Przyciski tekstowe: „Pisz dalej” · „Odrzuć” | okno | „Odrzuć” → arkusz znika, nic nie zapisane | — | — | jak [[nowe-spotkanie]] #14 (N1: najcenniejsza jest notatka) |
| P16 | **Okno „Usunąć notatkę?”** — „Notatka zniknie z „Planszówki u Testyny”. Spotkanie zostaje.” Przyciski tekstowe: „Zostaw” · „Usuń” | okno | „Usuń” → arkusz (albo pole W2) znika, pasek #P8n | — | — | warunek 4 · P-i (jak D3 = U1 [[ISSUE-010-meeting-list]]) |

## States
| Stan | Co widać |
|---|---|
| pusty | n/a — ekran zawsze pokazuje istniejące spotkanie |
| typowy | nazwa, „2026-12-14 · niedziela · 2 dni temu · waga 3”, 3 osoby, 2 aktywności, 1 notatka |
| skrajny | **bez osób (17 z importu):** „Nikt nie jest wpisany.” · **80 osób:** 80 wierszy, ekran się przewija (W2: pole #P6b na samym dole — powód rekomendacji W1) · **nazwa 50 znaków:** dwie linie (w arkuszu #P11 jedna, z wielokropkiem) · **długa notatka:** panel rośnie, ekran się przewija; w arkuszu pole przewija się w środku, „Zapisz notatkę” zostaje widoczny · **kilka notatek:** panele co 8 dp, „Dopisz notatkę” pod ostatnią · **aktywność z drugiego poziomu bez rodzica w spotkaniu:** dopisek rodzica i tak · **zaplanowane:** „2027-04-17 · sobota · za 4 miesiące”; notatkę da się dopisać (np. plan), tylko start nie podsuwa „Dopisz” · **tekst 200 %:** wszystko w pionie, pasek z „Popraw” i ⋮ bez ucinania (ikona ołówka może zniknąć, słowo zostaje); arkusz na pełną wysokość, kontekst #P11 w dwóch liniach, nad klawiaturą widać co najmniej 3 linie pola i „Zapisz notatkę” |
| zapis notatki w toku | „Zapisz notatkę” i „Usuń notatkę” nieaktywne, **bez wskaźnika**; pole zostaje aktywne, tylko do odczytu, żeby przy błędzie klawiatura i tekst zostały. Odstępstwo `dev` 2, przyjęte w przeglądzie `ui` 2026-12-17: zapis w bazie w telefonie trwa milisekundy, wskaźnik by tylko mignął; tak samo zapisuje „Nowe spotkanie” ([[nowe-spotkanie]]). Wskaźnik 24 dp ([[style]] → *działanie w toku*) zostaje dla działań, które widać w czasie (kopia, wczytanie, odtworzenie) |
| błąd | spotkania już nie ma (np. usunięte w innym miejscu) → powrót na listę · błąd odczytu: „Nie udało się odczytać spotkania.” w kolorze błędu · nieudane usunięcie: pasek „Nie usunięto spotkania. Spróbuj jeszcze raz.”, spotkanie zostaje · **nieudane „Cofnij”:** pasek „Nie udało się przywrócić spotkania. Jest w kopii: ⋮ → Odtwórz z kopii.” — bez czasu, z „OK” · **notatka ([[ISSUE-011-notes]]):** nieudany zapis — arkusz zostaje **z tekstem**, pod przyciskiem w kolorze błędu „Nie zapisano notatki. Spróbuj jeszcze raz.”; nieudane usunięcie — arkusz zostaje, w tym samym miejscu i kolorze błędu „Nie usunięto notatki. Spróbuj jeszcze raz.”, czytnik ogłasza (odstępstwo `dev` 3, przyjęte w przeglądzie `ui` 2026-12-17: arkusz jest otwarty, a pasek stanąłby pod przyciemnieniem i pod samym arkuszem; błędy arkusza mają jedno miejsce); nieudane „Cofnij” — „Nie udało się przywrócić notatki. Jest w kopii: ⋮ → Odtwórz z kopii.” z „OK” |
| tryb ciemny | role z [[style]] w wartościach ciemnych; pasek komunikatu jasny na ciemnym (rola niżej); arkusz w kolorze tła, od ekranu odcina go przyciemnienie |
| tryb pokazywania (ISSUE-020) | **bez sekcji „Notatki” (P6, P6a, P6b)** — ani nagłówka, ani „Dopisz notatkę”; arkusz się nie otwiera; bez „Popraw” i ⋮ — pokazuje się, nie zmienia; **zdjęcia (#P17) zostają**, bez „Dodaj zdjęcia” ([[zdjecia]] → *States*); **bez wagi** i bez pustych sekcji ([[pokazywanie]]) |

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
│ │ Wymyślona notatka: wygrała… ✎│ │
│ └──────────────────────────────┘ │
│ + Dopisz notatkę                 │
└──────────────────────────────────┘
```
Arkusz „Notatka” (W1, [[ISSUE-011-notes]]) — dopisywanie i poprawianie:
```
┌──────────────────────────────────┐   ┌──────────────────────────────────┐
│ (start albo spotkanie, przyciem.)│   │ (spotkanie, przyciemnione)       │
│ ╭──────────────────────────────╮ │   │ ╭──────────────────────────────╮ │
│ │            ───               │ │   │ │            ───               │ │
│ │ Dopisz notatkę             ✕ │ │   │ │ Popraw notatkę             ✕ │ │
│ │ Planszówki u Testyny         │ │   │ │ Urodziny Przykładka          │ │
│ │ wczoraj · Testyna W., Przy…  │ │   │ │ 18 dni temu · Przykładek, …  │ │
│ │ ┌──────────────────────────┐ │ │   │ │ ┌──────────────────────────┐ │ │
│ │ │ Kilka słów: co się działo│ │ │   │ │ │ Testyna przyniosła zmyś… │ │ │
│ │ └──────────────────────────┘ │ │   │ │ └──────────────────────────┘ │ │
│ │ [     ZAPISZ NOTATKĘ       ] │ │   │ │ 🗑 Usuń notatkę               │ │
│ ╰──────────────────────────────╯ │   │ │ [     ZAPISZ NOTATKĘ       ] │ │
│          klawiatura              │   │ ╰──────────────────────────────╯ │
└──────────────────────────────────┘   │          klawiatura              │
                                       └──────────────────────────────────┘
```

## Taps
Ekran do oglądania, z notatką jako jedynym wpisywaniem. Działania: poprawka nazwy — „Popraw” 1 · pole nazwy 1 · zmiana · „Zapisz zmiany” 1
= **3 · 1** (stara: „Edytuj” po przewinięciu na dół, pole, „Zapisz” — tyle samo). Usunięcie — ⋮ 1 · „Usuń spotkanie” 1 · (U1: „Usuń”
w oknie 1) = **U1: 3 · U2: 2**; cofnięcie — „Cofnij” 1.

**Notatki ([[ISSUE-011-notes]])** — miara z warunku 1: notatka do wczorajszego spotkania, następnego dnia, od otwarcia aplikacji:

| Działanie | Stara | W1 (arkusz) | W2 (pole) |
|---|---|---|---|
| **dopisanie ze startu** („Dopisz” przy spotkaniu — [[lista-spotkan]] #6a; przy odrzuconym B1 — [[ekran-startowy]] #S5a) | 4 · 1 + przewijanie: „Moje spotkania” · spotkanie · przewinięcie do notatek · pole · tekst · „+” | **2 · 1:** „Dopisz” · tekst · „Zapisz notatkę” | **2 · 1:** „Dopisz” (szczegóły z aktywnym polem) · tekst · „Dopisz” |
| dopisanie na tym ekranie | 2 · 1 (pole · tekst · „+”; po przewinięciu) | 2 · 1: „Dopisz notatkę” · tekst · zapis | 2 · 1: pole · tekst · „Dopisz” |
| poprawka notatki | 3 · 1 — poprawiać się nie da: „X” · pole · tekst od nowa · „+” | 2 · 1: notatka · zmiana · zapis | 2 · 1 |
| usunięcie notatki | 1 — „X”, bez pytania i bez cofnięcia | 3: notatka · „Usuń notatkę” · „Usuń”; cofnięcie +1 | 3 |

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

**Notatki ([[ISSUE-011-notes]]) — bez nowych ról.** Panel notatki jako przycisk: nakładka dotyku i fokusu jak wiersze (tekst 6 %, [[style]] →
*Spacing and shapes*). Arkusz: rola *tło* (M3 `surfaceContainerLow` = tło w [[style]] → *Token roles*), pole jak każde pole, „Zapisz notatkę”
— przycisk z wargą (wyłączony: *nieaktywne*), „Usuń notatkę” i przyciski okien — przycisk tekstowy w akcencie. **Pomiar 2026-12-17**
(wartości z `theme.dart`, wzór WCAG 2.2, skrypt poza repo; dotyk = podświetlenie 6 % i rozbłysk 6 % naraz):

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| tekst / powierzchnia + dotyk 6 % · + dotyk i rozbłysk | tekst notatki w panelu pod palcem albo z fokusem | 9,97 · 9,00 | 11,46 · 9,69 | 4,5 | ✅ |
| tekst pomocniczy / powierzchnia (element) | ✎ w panelu | 5,24 | 7,44 | 3 | ✅ |
| tekst pomocniczy / powierzchnia + dotyk 6 % · + dotyk i rozbłysk (element) | ✎ w panelu pod palcem | 4,74 · 4,28 | 6,32 · 5,34 | 3 | ✅ |
| tekst pomocniczy / tło | kontekst #P11, zdanie pod polem #P14 | 5,63 | 8,50 | 4,5 | ✅ |
| akcent / tło · + nakładka przycisku tekstowego 6 % | „Dopisz notatkę”, „Usuń notatkę”, przyciski okien w jasnym | 4,94 · 4,57 | 7,80 · 7,08 | 4,5 | ✅ |

## Criteria → element
| Warunek [[ISSUE-010-meeting-list]] | Element | Jak widać spełnienie |
|---|---|---|
| 3 szczegóły | P2–P6 | wszystko, co jest w spotkaniu; bez osób — bez błędu |
| 4 poprawianie | P1 „Popraw”, P9 | → *Edit mode* [[nowe-spotkanie]]; po zapisie nowe dane i „Zapisano zmiany.” |
| 5 usuwanie z „Cofnij” | P1 ⋮, P7, P8 | okno (U1) mówi, co zniknie; pasek z „Cofnij”; po „Cofnij” spotkanie na swoim miejscu |
| 8 wygląd i dostępność | *Style rules applied*, P8 (czytnik, czas) | pomiar, pasek nie znika przy czytniku |

| Warunek [[ISSUE-011-notes]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 pod ręką | → [[lista-spotkan]] #6a (O4 = B2), potem #P10–#P14 | 2 · 1 od otwarcia aplikacji (*Taps*) |
| 2 dopisywanie później | #P6a, #P10–#P12, #P14, #P9 | nowa notatka na końcu, pusta się nie zapisuje, pasek „Zapisano notatkę.” |
| 3 poprawianie | #P6 (panel), #P12, #P14 | tekst w polu, zapis dopiero po zmianie; kolejność bez zmian |
| 4 usuwanie | #P13, #P16, #P8n | okno, potem „Cofnij” przez 4 s; notatka wraca na swoje miejsce |
| 5 od razu | [[nowe-spotkanie]] #11 bez zmian | — |
| 8 wygląd i dostępność | *Style rules applied* (pomiar 2026-12-17), *States* (200 %, ciemny), P6 (czytnik), #P8n | — |

| Warunek [[ISSUE-017-photos]] | Element | Jak widać spełnienie |
|---|---|---|
| 1, 3, 4 dodanie, pokazanie, usuwanie | #P17 → [[zdjecia]] | wzór, stany i pomiar w [[zdjecia]] |
| 5 usunięcie spotkania ze zdjęciami | #P7, #P8 | okno mówi, ile zdjęć zniknie i że oryginały zostają w galerii; „Cofnij” przywraca je razem ze spotkaniem |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| P-a | „Usuń spotkanie” w menu ⋮, nie jako ikona w pasku | Usuwanie jest rzadkie; w menu nie wciska się go przypadkiem przy „Popraw” obok | autor nie znajduje usuwania |
| P-b | Odległość w czasie przy dniu („11 lat temu”) i dzień tygodnia | Szczegóły to wspomnienie — „to był piątek, 11 lat temu” przypomina więcej niż sama data | — |
| P-c | Po poprawce pasek „Zapisano zmiany.”, nie panel „Zapisane!” | Panel z wykrzyknikiem to radość z nowego wpisu ([[style]] → *Tone*); poprawka to potwierdzenie | — |
| P-d | ~~Osoba na szczegółach prowadzi do listy jej spotkań~~ — **zastąpiona w [[ISSUE-012-persons]]** (O2, stop #1 2026-12-17): prowadzi do [[osoba]], a lista jej spotkań jest stamtąd o jedno dotknięcie (#R4) | Ekranu osoby jeszcze nie było (ISSUE-012); filtr z [[lista-spotkan]] #2 już był, więc to bez nowego ekranu. ISSUE-012 zmieniło cel dotknięcia | autor oczekuje ekranu osoby — stało się |
| P-e | „Usuń” w oknie w akcencie | [[style]]: błąd nie jest działaniem; zdanie okna mówi o skutku | autor dotyka „Usuń” z rozpędu |
| P-f | W trybie pokazywania bez „Popraw” i ⋮ | Pokazywanie innym to nie chwila na zmiany (ISSUE-020) | — |
| P-g | Cały panel notatki prowadzi do poprawiania; kopiowanie w polu poprawiania ([[ISSUE-011-notes]]) | Jeden cel dotyku na notatkę, duży i bez osobnej ikony do trafiania; zaznaczanie w panelu i dotknięcie panelu gryzłyby się. Kopiowanie jest rzadkie, a w polu działa jak wszędzie | autor przypadkiem otwiera poprawianie przy czytaniu albo nie umie skopiować notatki |
| P-h | Arkusz z kontekstem (nazwa, kiedy, kto) zamiast osobnego ekranu ([[ISSUE-011-notes]]) | Ten sam arkusz działa nad startem i nad spotkaniem, więc dopisanie ze startu nie zmienia ekranu; kontekst przypomina, o czym piszesz, gdy klawiatura zasłania resztę | autor chce przy pisaniu widzieć całe spotkanie (wtedy W2) |
| P-j | „Od razu” bez nowego pytania po zapisie spotkania — [[nowe-spotkanie]] #11 bez zmian ([[ISSUE-011-notes]], warunek 5) | Pole notatki już stoi na „Nowym spotkaniu” (H2 11 · 7). Spotkanie zapisane bez notatki od razu dostaje „Dopisz” na starcie, na który panel „Zapisane!” i tak wraca; drugi przycisk w panelu, który znika po 4 s, byłby celem w ruchu | autor zapisuje bez notatki i do następnego dnia zapomina, co chciał dopisać |
| P-i | Usuwanie notatki jak spotkania: okno, potem „Cofnij” 4 s ([[ISSUE-011-notes]]) | Wybór autora D3 = U1 w [[ISSUE-010-meeting-list]] („dane są niezastąpione, a pasek łatwo przeoczyć”); jeden wzór usuwania w całej aplikacji. Stara usuwała od razu, bez cofnięcia | autor uzna okno za przeszkodę przy notatce — wtedy samo „Cofnij” |
| P-k | Zdjęcia jako ostatnia sekcja, pod notatkami (M1, [[ISSUE-017-photos]]) | Kolejność z wizji: kto był, co się działo, jak to wyglądało; „Dodaj zdjęcia” stoi tak jak „Dopisz notatkę”, więc notatka i zdjęcie — dwie drogi kroku 2 — są w jednym miejscu | autor otwiera spotkanie dla zdjęć i przewija do nich (wtedy M2) |

## Open
**Rozstrzygnięte na stopie #1 [[ISSUE-017-photos]] (2026-12-19) — było `⚠️ OPEN`: O4 = M1** (stop #2 „ok”). Rozważane: **O4 — M1 / M2** (miejsce #P17) — opis i rekomendacja w [[zdjecia]] → *Open*; makieta `_prototypy/zdjecia/makieta-zdjecia.html`.

**[[ISSUE-012-persons]] — stop #1 2026-12-17 („Róbmy jak rekomendujesz”): #P4 → [[osoba]].** #P4, *Navigation* i P-d przepisane
w przeglądzie `ui` 2026-12-17 według zbudowanego ekranu. Było: **O2 — cel #P4.** Rekomendacja: osoba prowadzi do [[osoba]] (P-d przewidziało
tę zmianę; lista spotkań z filtrem jest stamtąd o jedno dotknięcie, [[osoba]] #R4). Druga opcja: zostaje [[lista-spotkan]] z filtrem.

**Stop #1 [[ISSUE-011-notes]], 2026-12-17 („Róbmy jak rekomendujesz”): O5 = W1.** Zbudowane i sprawdzone na stopie #2 („ok”). Rozważane:
- **O5 — gdzie się pisze notatkę.** **W1 (rekomendacja): arkusz od dołu** — ten sam nad startem
  i nad spotkaniem; widać nazwę, kiedy i kto był; poprawianie i usuwanie w jednym miejscu, „Usuń notatkę” z dala od tekstu; po zapisie
  zostajesz tam, skąd zacząłeś. **W2: pole na szczegółach, jak w starej** — pod notatkami pole „Dopisz kilka słów…”, poprawiana notatka
  zamienia się w pole z „Usuń · Anuluj · Zapisz”; całe spotkanie na jednym ekranie, ale przy 80 osobach pole jest na samym dole, a „Dopisz”
  ze startu zawsze przenosi na szczegóły. Dotknięć tyle samo (*Taps*). Oba na makiecie.

**Przegląd `ui` 2026-12-17 (przed stopem #2 [[ISSUE-011-notes]]):** odstępstwa `dev` 1–4 przyjęte i wpisane wyżej (*Navigation*, #P10,
#P11, *States*: zapis w toku i błąd); czytnik przy #P6 według kodu (podpowiedź „poprawić”).

**Przegląd `ui` 2026-12-16 (przed stopem #2 [[ISSUE-010-meeting-list]]):** odstępstwo `dev` 6 („Cofnij” w wadze 700, nakładka
`SnackBarAction`) i zmiana `qa` (ciemne „Cofnij” = warga jasnego trybu) przyjęte; rola i pomiar wyżej przepisane, [[style]] v1.8.
**Stop #1 [[ISSUE-010-meeting-list]], 2026-12-16: O3 = U1** (okno, potem „Cofnij” przez 4 s). Rozważane warianty:
- **O3 — usuwanie.** **U1 (rekomendacja): okno, potem „Cofnij” przez 4 s** — jak w Grobingu, który zatwierdziłeś (ADR-022, K2). Okno
  mówi, ile notatek zniknie; usunięcie kosztuje 3 dotknięcia, a jest rzadkie. Dane są niezastąpione, a pasek łatwo przeoczyć. **U2: bez okna,
  „Cofnij” przez 8 s** — 2 dotknięcia, pasek dłużej, bo jest jedyną siatką. W obu: po pasku zostaje odtworzenie stanu z kopii (30 dni,
  [[ISSUE-007-restore]]). Oba na makiecie.
