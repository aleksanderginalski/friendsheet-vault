---
screen: "Ekran startowy"
tasks: ["[[ISSUE-005-data-state-screen]] (menu ⋮)", "[[ISSUE-007-restore]] (menu ⋮)", "[[ISSUE-009-quick-add]]", "[[ISSUE-010-meeting-list]] (wejście do listy)", "[[ISSUE-011-notes]] (spotkania bez notatki — O4)", "[[ISSUE-012-persons]] (S1 „Osoby”, S5 — O2, O6)", "[[ISSUE-014-activities]] (menu ⋮ „Aktywności” — O6)", "[[ISSUE-015-topics]] (pasek po pytaniu o tematy)", "[[ISSUE-016-statistics]] (S1 „Statystyki” — O1)", "[[ISSUE-019-shared-story]] (menu ⋮)"]
journey-step: "PROJECT_BRIEF §3a, krok 1 — stąd autor zaczyna dodawanie spotkania"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/nowe-spotkanie/makieta-nowe-spotkanie.html (sekcja „Ekran startowy”), 2026-12-16 — trwała kopia poza repo, w _prototypy/ · ISSUE-011 (O4: B2 / B1): file:///C:/Programowanie/Friendsheet/_prototypy/notatki/makieta-notatki.html, 2026-12-17 — trwała kopia poza repo, w _prototypy/"
updated: 2026-12-30
---

# Ekran startowy — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia. Do [[ISSUE-009-quick-add]] ekran był nazwą i menu ⋮ bez
> własnej specyfikacji (menu: D1 w [[stan-danych]], D17 i O2 w [[odtworzenie]]). **Od [[ISSUE-010-meeting-list]] (O1 = E2) pod nagłówkiem
> stoi lista spotkań** — jej elementy, stany i reguły szukania są w [[lista-spotkan]]; tu tylko to, co należy do startu, i kolejność całości
> (przepisane w przeglądzie `ui` 2026-12-16, według zbudowanego ekranu).

## Purpose
Pierwszy ekran aplikacji: stąd autor dodaje spotkanie, widzi ostatnie spotkania i szuka dawnych, a przy okazji widzi, że dziennik jest na
miejscu (liczba spotkań) i ma kopię (uwaga, gdy nie ma).

## Navigation
- Start aplikacji → ten ekran. Powrót z „Nowego spotkania” (zapis albo odrzucenie), ze „Stanu danych”, z „Odtwórz z kopii”, ze szczegółów
  spotkania i z [[lista-osob]] → ten ekran, czytany od nowa (liczba i lista z jednego odczytu).
- **„Osoby” (S1)** → [[lista-osob]] — jedno dotknięcie (O2 = E-b, [[ISSUE-012-persons]]).
- **„Statystyki” (S1)** → [[statystyki]] — jedno dotknięcie. **Od [[ISSUE-016-statistics]] (O1 = E-a, stop #1
  2026-12-19)**; rozważane warianty wejścia w [[statystyki]] → *Open*.
- Menu ⋮: „Stan danych”, „Odtwórz z kopii”. **Od [[ISSUE-014-activities]] (O6, rekomendacja W-a) na górze menu „Aktywności”**, bez
  ikony, jak pozostałe pozycje (odstępstwo `dev` 4, przyjęte w przeglądzie `ui` 2026-12-18: menu ma same słowa, a ikona tylko przy jednej
  pozycji wyglądałaby na wyróżnienie; wcześniej tu `category_rounded`) → [[aktywnosci]]; warianty wejścia w [[aktywnosci]] → *Open*.
- **Od [[ISSUE-019-shared-story]] na samej górze menu ⋮ „Wspólna historia”** → [[wspolna-historia]], najpierw arkusz „Czyja historia?”.
  Do czasu dolnych zakładek (ISSUE-025); trzeci przycisk w pasku nie mieści się przy dużym tekście.
- **Od [[ISSUE-020-show-mode]] pod nią „Pokaż innym”** → okno [[pokazywanie]] #T1, potem ten ekran w trybie pokazywania.
- Wiersz listy → [[spotkanie]]; systemowe „wstecz” najpierw czyści szukanie — [[lista-spotkan]] → *Navigation*.

## Elements in order
**Nagłówek startu** (S2–S5) leży w liście i **odjeżdża przy przewijaniu**; pasek S1 stoi; pole szukania zostaje przypięte pod S1; S6 jest
w dolnym pasku ekranu.

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| S1 | Górny pasek, bez tytułu: z prawej przyciski tekstowe **„Statystyki”** z ikoną `bar_chart_rounded` i **„Osoby”** z ikoną `group_rounded` (akcent), obok menu ⋮ („Wspólna historia”, „Aktywności”, „Stan danych”, „Odtwórz z kopii”). Gdy przy dużym tekście oba się nie mieszczą, ikony znikają — słowa zostają zawsze (reguła „Dodaj” z [[lista-osob]]) | pasek · przycisk · przycisk · menu | „Statystyki” → [[statystyki]]; „Osoby” → [[lista-osob]]; menu bez zmian | — | — | D1 [[stan-danych]] · D17 · „Osoby”: O2 = E-b (stop #1 [[ISSUE-012-persons]], 2026-12-17) — osoby to codzienny dziennik, nie sprawa techniczna z menu ⋮; przepisane w przeglądzie `ui` 2026-12-17 według zbudowanego ekranu · „Statystyki”: O1 = E-a (stop #1 [[ISSUE-016-statistics]], 2026-12-19) |
| S2 | „Friendsheet” — tytuł ekranu (waga 800); odjeżdża | nagłówek | — | — | — | jak dziś |
| S3 | **Liczba spotkań:** „1029 spotkań w dzienniku” (polska odmiana: 1 spotkanie, 2–4 spotkania, 5+ spotkań; twarda spacja między tysiącami od pięciu cyfr — S-c). Pusta baza: „Jeszcze nie ma spotkań.” Tekst pomocniczy; odjeżdża | tekst | — | z bazy | — | warunek 5 [[ISSUE-009-quick-add]] (po zapisie o jeden więcej) |
| S4 | **Uwaga o kopii** (D16 = tak): ten sam kontener i te same zdania co #8 [[stan-danych]] (nieudana próba; brak kopii; kopia starsza niż 7 dni), pod nim przycisk tekstowy „Stan danych”; odjeżdża | uwaga · przycisk | „Stan danych” → [[stan-danych]] | widoczna, gdy jest zdanie | — | D16 [[stan-danych]] → *Open* niżej |
| S5 | **Przypomnienie do przejścia:** ikona informacji i „Do przejścia wpisuj i poprawiaj wszystko w starej aplikacji. Zmiana zrobiona tutaj zatrzyma następne wczytanie kopii.” Tekst pomocniczy; odjeżdża. To samo zdanie, ta sama stała i ten sam widżet stoją na [[osoba]] #R2a. Widoczne, dopóki istnieje „Wczytaj kopię” (D9 [[stan-danych]] — do ISSUE-023; w kodzie zawsze, bo „Wczytaj kopię” jest do tego czasu zawsze) | tekst | — | widoczne | — | D4 = (a) [[ISSUE-010-meeting-list]] (odmowa importu także po poprawce i usunięciu) · **„wszystko”: O6 = D5 [[ISSUE-012-persons]]** (stop #1 2026-12-17; było „…poprawiaj spotkania…”, a od ISSUE-011 i ISSUE-012 wczytanie zatrzymuje też zmiana notatki i osoby; wyliczenie rosłoby z każdym ekranem) · CURRENT_STATE → *Until the switch* · przepisane w przeglądzie `ui` 2026-12-17 według zbudowanego ekranu |
| S5a | *wariant B1 — odrzucony na stopie #1 [[ISSUE-011-notes]] (O4 = B2), zostaje jako zapis:* **„Bez notatki · 3”** — nagłówek sekcji (akcent, waga 800) i pod nim „Spotkania z ostatnich 7 dni.” (tekst pomocniczy); do **3** wierszy 56 dp od najnowszego dnia: kółko pierwszej osoby, nazwa (waga 700), „wczoraj · Testyna W., Przykładek, Zmyślek” (tekst pomocniczy), z prawej „Dopisz” (przycisk tekstowy z `edit_note_rounded`). Cały wiersz to jeden cel. Okno czasu i spotkania jak w [[lista-spotkan]] #6a (7 dni licząc dziś, bez zaplanowanych). Odjeżdża z nagłówkiem startu; **nie ma jej, gdy takich spotkań nie ma** | nagłówek · lista | wiersz → arkusz „Dopisz notatkę” nad startem (W1) albo [[spotkanie]] z aktywnym polem (W2) | — | — | warunek 1 [[ISSUE-011-notes]] · stara: Buddy „Zapisz wspomnienia” — do 3 spotkań bez notatki · L-g |
| L | **Lista spotkań** — [[lista-spotkan]] #1–#7 i #9: pole szukania przypięte pod S1 (przy dotknięciu jedzie na górę, nagłówek startu odjeżdża), filtr osoby, podpowiedzi, liczba wyników, przypięty miesiąc, wiersze od najnowszego, suwak z rokiem, pasek komunikatu. Pusta baza: zamiast pola i listy „Pierwsze spotkanie dodasz przyciskiem na dole.” | lista | [[lista-spotkan]] | — | — | O1 = E2 (stop #1 [[ISSUE-010-meeting-list]]) |
| S6 | **„Nowe spotkanie”** — wypełniony przycisk z wargą na całą szerokość, **w dolnym pasku ekranu** pod listą (strefa kciuka), z ikoną dodawania. **Schowany, gdy pole szukania ma fokus**; pasek komunikatu ([[lista-spotkan]] #9) stoi nad nim, nie na nim | przycisk | → [[nowe-spotkanie]] | — | — | warunek 1 [[ISSUE-009-quick-add]] (H2: wejście = 1 dotknięcie) · decyzja S-d |

## States
| Stan | Co widać |
|---|---|
| pusty (nowa instalacja) | S2, „Jeszcze nie ma spotkań.”, uwaga „kopii jeszcze nie było…” (D16), S5, „Pierwsze spotkanie dodasz przyciskiem na dole.”, S6; bez pola szukania |
| typowy | S2, „1029 spotkań w dzienniku”, S5 (uwaga tylko przy problemie z kopią), pole szukania, lista od najnowszego z przypiętym miesiącem, S6 w dolnym pasku |
| przewinięty / szukanie | nagłówek startu odjechał; pole i miesiąc przypięte pod S1; przy fokusie pola klawiatura zamiast S6 — stany listy w [[lista-spotkan]] → *States* |
| skrajny | 9999 spotkań — liczba w całości („9999”), od 10 000 z twardą spacją („10 000”, S-c); tekst 200 % — tytuł, uwaga i przypomnienie łamią się, podpowiedź w polu w dwóch liniach, wiersze listy rosną, S6 zostaje w dolnym pasku |
| błąd | Błąd odczytu bazy: zamiast S3 „Nie udało się odczytać dziennika. Szczegóły: ⋮ → Stan danych.” w kolorze błędu, bez pola szukania i bez listy (jeden odczyt, jedno zdanie); S6 działa dalej (zapis pokaże własny błąd) |
| tryb ciemny | Role z [[style]] w wartościach ciemnych |
| tryb pokazywania ([[ISSUE-020-show-mode]]) | [[pokazywanie]] #T3: S2 i S3, z paska tylko „Osoby”, bez ⋮, S4 i S5; w miejscu S6 „Wspólna historia”; lista bez liczby notatek i bez „Dopisz” — [[lista-spotkan]] → *States* |
| bez notatki ([[ISSUE-011-notes]]) | **zbudowane B2:** „Dopisz” w wierszach listy ([[lista-spotkan]] #6a) · B1: sekcja S5a nad polem szukania, lista o tyle niżej (przy 3 wierszach ok. 200 dp — na telefonie 360 × 800 widać wtedy 1–2 wiersze listy zamiast 4). Po zapisie notatki pasek „Zapisano notatkę.” nad S6, spotkanie traci „Dopisz” |
| po pytaniu o tematy ([[ISSUE-015-topics]]) | Po „Odhacz omówione” w [[nowe-spotkanie]] #13a: nowe spotkanie na górze listy i pasek „Odhaczono 2 tematy.” + „Cofnij” nad S6 (reguły [[lista-spotkan]] #9: 4 s, przy czytniku nie znika sam) → „Tematy wróciły do otwartych.” Po „Dalej” — bez paska |

## Sketch
Stan zbudowany (E2, przegląd `ui` 2026-12-16); wnętrze listy — [[lista-spotkan]] → *Sketch*.
```
┌──────────────────────────────────┐
│         📊 Statystyki 👥 Osoby  ⋮ │  S1 — stoi (Statystyki od ISSUE-016, O1)
│ Friendsheet                      │  S2 ┐
│ 1029 spotkań w dzienniku         │  S3 │
│ ┌──────────────────────────────┐ │     │
│ │ ⚠ Uwaga: ostatnia kopia ma   │ │  S4 │ nagłówek startu:
│ │ 9 dni. Zmiany z tego czasu…  │ │     │ odjeżdża przy przewijaniu
│ └──────────────────────────────┘ │     │ (S4 tylko przy problemie z kopią)
│ Stan danych                      │     │
│ ⓘ Do przejścia wpisuj i poprawiaj│  S5 ┘
│   wszystko w starej aplikacji. … │
│ ┌──────────────────────────────┐ │
│ │ 🔍 Szukaj: nazwa albo osoba  │ │  L — pole przypięte pod S1
│ └──────────────────────────────┘ │
│ Grudzień 2026 · 7                │  L — przypięty miesiąc
│ (T)(P) Planszówki u Testyny      │  L — wiersze od najnowszego
│        2026-12-14 · 1 notatka    │
├──────────────────────────────────┤
│ [  +  NOWE SPOTKANIE          ]  │  S6 — dolny pasek; schowany przy fokusie pola
└──────────────────────────────────┘
```

## Taps
Wejście do dodawania: 1 dotknięcie (S6). Szukanie: 1 dotknięcie do pola; spotkanie sprzed lat po osobie i słowie — **3 · 2**
([[lista-spotkan]] → *Taps*). Notatka do wczorajszego spotkania ([[ISSUE-011-notes]]): **2 · 1** w B2 i B1 (stara 4 · 1 + przewijanie) —
[[spotkanie]] → *Taps*.

## Style rules applied
Tło, tekst, tekst pomocniczy (S3, S5), uwaga (S4 — `WarningBox` jak na [[stan-danych]]), błąd (stan błędu), przycisk z wargą (S6),
przycisk tekstowy („Stan danych” pod uwagą), menu ⋮ jako wyjątek od płaskości. Margines 16 dp. Role listy i paska komunikatu —
[[lista-spotkan]] i [[spotkanie]] → *Style rules applied*; pomiar par jak w [[style]] → *Measurement*.

## Criteria → element
| Warunek [[ISSUE-009-quick-add]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 H2 — wejście | S6 | 1 dotknięcie |
| 5 po zapisie | S3 | liczba o jeden większa po powrocie z panelu „Zapisane!” |
| 7 ponowny import | S5 | przypomnienie przy wariancie „odmowa” |
| 8 uwaga o kopii (D16) | S4 | ten sam kontener co na „Stanie danych” |

| Warunek [[ISSUE-010-meeting-list]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 lista — wejście z ekranu startowego | L | lista jest na starcie (E2), bez dotknięcia |
| 6 ponowny import (D4 = a) | S5 | „Do przejścia wpisuj i poprawiaj…” |

| Warunek [[ISSUE-011-notes]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 pod ręką | L ([[lista-spotkan]] #6a, O4 = B2) | spotkania bez notatki z 7 dni widać po otwarciu aplikacji, bez szukania; 2 · 1 do zapisanej notatki |
| 6 ponowny import | S5 bez zmian | zdanie „Zmiana zrobiona tutaj zatrzyma następne wczytanie kopii” obejmuje też notatki — bez nowego tekstu |

| Warunek [[ISSUE-012-persons]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 lista osób — wejście z istniejących ekranów | S1 „Osoby” | jedno dotknięcie ze startu do [[lista-osob]] (O2 = E-b) |
| 9 ponowny import | S5 (i [[osoba]] #R2a) | „Do przejścia wpisuj i poprawiaj wszystko…” — obejmuje też zmianę osoby |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| S-a | ~~Sama liczba spotkań, bez „ostatniego spotkania”~~ — **zastąpiona przy E2** ([[ISSUE-010-meeting-list]]): ostatnie spotkania widać od razu, więc zapis potwierdza też wiersz na górze listy; liczba zostaje | Lista spotkań to ISSUE-010; zdanie o ostatnim spotkaniu poszłoby do kosza razem z nią. Liczba potwierdza zapis i import bez nowego elementu | autor po zapisie nie jest pewien, że spotkanie jest w dzienniku |
| S-b | „Nowe spotkanie” jako przycisk z wargą na całą szerokość, a nie okrągły „+” w rogu | Styl D: główne działanie jest zieloną wargą z napisem; napis mówi, co się stanie, a cel jest duży | — |
| S-c | Twarda spacja między tysiącami dopiero od pięciu cyfr („1029”, „10 000”) | Odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-16: polska norma zostawia liczby czterocyfrowe w całości; wcześniejsze „9 999” przeczyło przykładowi „1029” w S3 | — |
| S-d | S6 w dolnym pasku ekranu, nie nad listą, i schowany, gdy pole szukania ma fokus | Odstępstwo `dev` 5 ([[ISSUE-010-meeting-list]]), przyjęte w przeglądzie `ui` 2026-12-16: przycisk leżący nad listą zasłaniał pasek „Cofnij” (krok 0); przy wpisywaniu klawiatura i wyniki potrzebują jego miejsca (tak było na makiecie) | autor szuka przycisku „Nowe spotkanie” w czasie szukania |

## ISSUE-010 — entry to the meeting list (O1 = E2, stop #1 2026-12-16)
> [[lista-spotkan]] → *Open* O1. **Wybrane i zbudowane E2: lista na starcie** — *Elements in order*, *States* i *Sketch* wyżej przepisane
> w przeglądzie `ui` 2026-12-16 według zbudowanego ekranu (S6 w dolnym pasku — S-d). Tabela niżej zostaje jako zapis wariantów ze stopu #1.

| Element | **E2 (rekomendacja): lista na starcie** | **E1: osobny ekran** |
|---|---|---|
| S1–S2 | bez zmian | bez zmian |
| S3 liczba spotkań | zostaje pod tytułem jako tekst pomocniczy; odjeżdża razem z nagłówkiem | staje się obrysowanym przyciskiem z wargą „Spotkania · 1029” (ikona listy) nad „Nowe spotkanie”; pusta baza — nieaktywny „Spotkania · 0” |
| S4 uwaga, S5 przypomnienie | bez zmian, pod liczbą; odjeżdżają przy przewijaniu | bez zmian |
| nowe | pod nagłówkiem: pole szukania (przyklejone u góry przy przewijaniu) i lista — [[lista-spotkan]] #1–#7 | — (lista na osobnym ekranie) |
| S6 „Nowe spotkanie” | bez zmian, przyklejony do dołu nad listą | bez zmian |
| decyzja S-a | **zastąpiona:** ostatnie spotkania widać od razu, więc zapis potwierdza też wiersz na górze listy | zostaje |

**S5 przypomnienie** — przy D4 = (a) zdanie z S5 wyżej (było: „Do przejścia wpisuj spotkania w starej aplikacji. Spotkanie dodane tutaj
zatrzyma następne wczytanie kopii.”).

## Open
**[[ISSUE-012-persons]] — stop #1 2026-12-17 („Róbmy jak rekomendujesz”): O2 = E-b, O6 = „wszystko”** — S1, S5, *Navigation*,
*Sketch* i *Criteria → element* przepisane w przeglądzie `ui` 2026-12-17 według zbudowanego ekranu. Były dwie zmiany tego ekranu, warianty
w [[lista-osob]] → *Open* i [[osoba]] → *Open*:
- **O2 — wejście do listy osób:** E-b (rekomendacja) — przycisk tekstowy „Osoby” z ikoną `group_rounded` w S1, z lewej od ⋮ · E-a — pozycja
  „Osoby” w menu ⋮.
- **O6 — zdanie S5:** rekomendacja „Do przejścia wpisuj i poprawiaj wszystko w starej aplikacji. Zmiana zrobiona tutaj zatrzyma następne
  wczytanie kopii.” (to samo zdanie stanie na [[osoba]] R2a). Po decyzji S1 i S5 w *Elements in order* dostają nową treść.

**Stop #1 [[ISSUE-011-notes]], 2026-12-17 („Róbmy jak rekomendujesz”): O4 = B2.** Zbudowane i sprawdzone na stopie #2 („ok”). Rozważane:
- **O4 — gdzie na starcie są spotkania bez notatki.** **B2 (rekomendacja): „Dopisz” w wierszu
  listy** ([[lista-spotkan]] #6a) — ostatnie spotkania i tak są na górze listy, więc nic nie dochodzi do ekranu, każde spotkanie jest
  w jednym miejscu, a przycisk znika razem z brakiem notatki. **B1: osobna sekcja „Bez notatki · 3” nad szukaniem** (S5a) — bardziej
  na widoku i działa też wtedy, gdy spotkań z tygodnia jest tyle, że starsze zjechały w dół listy; kosztuje ok. 200 dp, więc lista zaczyna
  się niżej. W obu: 7 dni licząc dziś, bez zaplanowanych, bez przypomnień (L-g). Oba na makiecie.

**O1 (ISSUE-010) = E2** — wyżej i w [[lista-spotkan]] → *Open*.

Z [[ISSUE-009-quick-add]]: **D16 = tak** (stop #1 [[ISSUE-009-quick-add]], 2026-12-16); S4 jest na ekranie. Rozważane:
- **D16 (z [[stan-danych]]): uwaga o kopii także na starcie?** **Tak (rekomendacja):** start staje się ekranem codziennym
  (dodawanie), a „Stan danych” otwiera się rzadko — nieudaną kopię w tle autor zobaczyłby dopiero tam. Ten sam kontener i te same zdania,
  więc to jeden element, nie nowy projekt. **Nie:** uwaga tylko na „Stanie danych”, jak dziś; start zostaje czystszy.
