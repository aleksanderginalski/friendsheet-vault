---
screen: "Lista spotkań"
tasks: ["[[ISSUE-010-meeting-list]]", "[[ISSUE-011-notes]] (#6a)"]
journey-step: "PROJECT_BRIEF §1 („po latach szybko wracasz do tego, kto był, co się działo”) i §3a, krok 5 (przed świętami autor wybiera osobę i widzi wspólny rok — tu po jednej osobie, wspólna historia to ISSUE-019)"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/lista-spotkan/makieta-lista-spotkan.html, 2026-12-16 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1 z przełącznikami O1–O3; prawdą jest ten plik) · ISSUE-011 (#6a): file:///C:/Programowanie/Friendsheet/_prototypy/notatki/makieta-notatki.html, 2026-12-17 — trwała kopia poza repo, w _prototypy/"
updated: 2026-12-30
---

# Lista spotkań — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia. Prawdą o ekranie jest ten plik; makieta to podgląd.
> Reguły ze starej aplikacji: [[ISSUE-010-meeting-list]] → *Technical Notes*. Szczegóły, poprawianie i usuwanie: [[spotkanie]]; tryb poprawiania
> ekranu dodawania: [[nowe-spotkanie]] → *Edit mode*. Stałe teksty z twardą spacją po jednoliterowych słowach.

## Purpose
Autor wraca do spotkań: przegląda ostatnie i znajduje spotkanie sprzed lat **po słowie z nazwy i po osobie**. W dzienniku jest 1029 spotkań
od 2006 roku ([[RECON]]), więc szukanie jest główną drogą w przeszłość, a lista — osią czasu od najnowszego.

## Navigation
- **Wejście — wariant O1 (*Open*):** **E2** — lista jest ekranem startowym, pod nagłówkiem startu ([[ekran-startowy]] → *ISSUE-010*) · **E1** —
  na starcie przycisk „Spotkania · 1029” otwiera osobny ekran z paskiem „← Spotkania”.
- **Wiersz spotkania** → [[spotkanie]] (szczegóły). Powrót wraca na to samo miejsce listy z tym samym szukaniem, **bez klawiatury**: fokus pola
  zdejmuje się przed otwarciem szczegółów, inaczej wracał i klawiatura zasłaniała pasek „Cofnij” (odstępstwo `dev` 9, przyjęte w przeglądzie `ui`
  2026-12-16).
- **Osoba na szczegółach** ([[spotkanie]] #P4) → powrót tutaj z filtrem tej osoby (#2); poprzednie szukanie znika.
- **Po usunięciu spotkania** szczegóły zamykają się, a tu stoi pasek „Cofnij” (#9).
- **Systemowe „wstecz”:** z tekstem w polu albo z filtrem najpierw czyści szukanie (pole, potem filtr); bez nich — E2: wyjście z aplikacji,
  E1: powrót na start.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| 1 | **Pole szukania:** „Szukaj: nazwa albo osoba” (przy dużym tekście w dwóch liniach), ikona lupy; z tekstem — ✕ „Wyczyść” po prawej. Przyklejone u góry przy przewijaniu (w E2 nagłówek startu odjeżdża, pole zostaje). **Po dotknięciu pole jedzie na górę** — nagłówek startu odjeżdża, a podpowiedzi i wyniki mają miejsce nad klawiaturą; przy szukaniu pod krótkimi wynikami jest zapas, żeby pole mogło tam stanąć (jak [[nowe-spotkanie]] #5) | pole | klawiatura tekstowa, bez wielkich liter; akcja „Szukaj” chowa klawiaturę. Wyniki od pierwszej litery, bez progu (L-e) | puste, bez fokusu | — | warunek 2 · stara: pole szukania nad listą · na górę przy dotknięciu: odstępstwo `dev` 4 (bez tego nagłówek startu zabierał pół miejsca nad klawiaturą), przyjęte w przeglądzie `ui` 2026-12-16 |
| 2 | **Filtr osoby:** kafelek w roli *wybrane* — kółko z inicjałem, „Testyna Wymyślińska · 34”, ✕ po prawej. Jedna osoba naraz; nowa zastępuje poprzednią. Dotknięcie ✕ zdejmuje filtr | kafelek | ✕ = zdejmij | brak | — | warunek 2 (osoba) · *Out of Scope*: jedna osoba, wspólna historia to ISSUE-019 · decyzja projektowa L-c |
| 3 | **Podpowiedzi osób** — tylko przy tekście w polu i bez filtra: nagłówek „Osoby”, najwyżej 3 wiersze 56 dp: kółko z inicjałem, „Imię Nazwisko”, dopisek „34 spotkania · ostatnio 2026-11-03” (ksywka, gdy pasowała ksywka). Tylko osoby, które mają spotkania | lista | dotknięcie = filtr #2, pole się czyści i **zostaje aktywne** — słowo z nazwy wpisuje się od razu (osoba i słowo: 3 · 2, *Taps*) | — | — | warunek 2 · reguły dopasowania z [[nowe-spotkanie]] → *Search rules* 1–4 · aktywne pole: odstępstwo `dev` 4 (bez niego 4 · 2 na emulatorze), przyjęte w przeglądzie `ui` 2026-12-16 |
| 4 | **Liczba wyników** (przy szukaniu albo filtrze): „12 spotkań” — tekst pomocniczy w przypiętym polu, czytnik ogłasza ją po zmianie. **Bez imienia** — osoba stoi w filtrze #2 tuż nad liczbą. **Gdy nad wynikami stoją podpowiedzi osób (#3)**, liczba idzie do nagłówka pod nimi: „Spotkania · 206” (jak nagłówek „Osoby” — akcent, waga 700), a w polu jej nie ma | tekst · nagłówek | — | — | — | decyzja projektowa · bez imienia i „Spotkania · N”: odstępstwa `dev` 2 i 3, przyjęte w przeglądzie `ui` 2026-12-16 — polskich imion nie da się odmienić automatycznie („z Testyną W.”), a „206 spotkań” w polu stało nad nagłówkiem „Osoby”, jakby liczyło osoby |
| 5 | **Nagłówek miesiąca:** „Grudzień 2026 · 7” — tekst pomocniczy, waga 700. Wariant **L1**: przyklejony u góry listy, pod polem #1 · **L2**: wewnątrz roku, nieprzyklejony. **Zbudowane L1:** jedna płaska lista z nagłówkami w środku; przypięty jest **jeden nagłówek, należący do pola** — pokazuje miesiąc pierwszego wiersza pod polem i zmienia napis, kiedy nagłówek następnego miesiąca z listy chowa się pod polem; **bez „wypychania”** w górę. Pierwszy miesiąc listy nie ma nagłówka w środku (pokazuje go pole). Przy podpowiedziach osób (#3) nic nie jest przypięte — każdy miesiąc ma nagłówek w liście | nagłówek | — | — | — | stara: grupy po miesiącach · wariant O2 (*Open*) · bez wypychania: odstępstwo `dev` 1, przyjęte w przeglądzie `ui` 2026-12-16 — krok 0: grupa na każdy miesiąc (ok. 240 przypiętych nagłówków) kosztowała wątek UI ok. 3× płaskiej listy; zbudowana technika ma go na poziomie listy bez przypinania |
| 5a | *tylko L2:* **wiersz roku:** „2019 · 64 spotkania” i ⌄ / ⌃; zwinięty pokazuje tylko siebie. Na starcie rozwinięte: bieżący rok i poprzedni rok ze spotkaniami. Przy szukaniu i filtrze lat nie ma — wyniki z samymi nagłówkami miesięcy | wiersz rozwijany | dotknięcie = rozwiń / zwiń | jak obok | — | stara: lata zwijane (bez zwijania miesięcy — L-b) |
| 6 | **Wiersz spotkania**, 80 dp (rośnie z tekstem): z lewej do trzech nakładających się kółek osób (inicjały; spotkanie bez osób — szare kółko z ikoną osoby); **nazwa** (waga 700, do dwóch linii); pod nią tekstem pomocniczym dwie linie: „2015-06-12 · 2 notatki” (liczba notatek tylko, gdy są) i „Testyna W., Przykładek, Zmyślek +2” (etykiety osób jak [[nowe-spotkanie]] → *Search rules* 7; bez osób — „bez osób”), każda ucięta wielokropkiem do jednej linii | wiersz | dotknięcie → [[spotkanie]] | — | — | warunek 1 · stara: karta z datą, liczbą osób i notatek — tu imiona zamiast liczby (L-d) · makieta 2026-12-16: imiona w linii z datą i liczbą notatek z prawej ucinały się już przy trzech osobach |
| 6a | *O4 = B2 (stop #1 [[ISSUE-011-notes]], 2026-12-17; warianty w [[ekran-startowy]] → *Open*):* **„Dopisz”** — przycisk tekstowy z ikoną `edit_note_rounded` po prawej stronie wiersza, **tylko przy spotkaniu bez notatki z ostatnich 7 dni, licząc dziś** (dzień od dziś − 6 do dziś; zaplanowane go nie mają). Wiersz zostaje 80 dp, nazwa i linie robią mu miejsce; przy tekście 200 % przycisk schodzi pod linie wiersza. Ten sam w wynikach szukania i przy filtrze osoby — reguła należy do spotkania, nie do widoku. Znika po zapisie notatki, a w wierszu pojawia się „· 1 notatka”. Czytnik: „Dopisz notatkę do „Planszówki u Testyny”, przycisk” — osobno od wiersza | przycisk | W1 → arkusz „Dopisz notatkę” nad listą ([[spotkanie]] #P10); W2 → [[spotkanie]] z aktywnym polem #P6b | — | — | warunek 1 [[ISSUE-011-notes]] · stara: Buddy podsuwał do 3 spotkań bez notatki z 60 dni · decyzja projektowa L-g |
| 7 | *tylko L1:* **szybki suwak:** pas przy prawej krawędzi pokazuje się przy przewijaniu; uchwyt 48 dp; przeciąganie pokazuje dymek z rokiem pierwszego widocznego spotkania („2014”, akcent / na akcencie) | suwak | przeciągnięcie = przewiń | ukryty, widoczny przy przewijaniu | — | warunek 1 (przeglądanie lat) · decyzja projektowa L-a |
| 8 | *tylko E2:* **„Nowe spotkanie”** w dolnym pasku ekranu, pod listą (nie nad nią) — [[ekran-startowy]] #S6. **Schowany, gdy pole #1 ma fokus** — klawiatura i wyniki dostają jego miejsce | przycisk | → [[nowe-spotkanie]] | — | — | [[ISSUE-009-quick-add]] · w dolnym pasku i schowany przy fokusie: odstępstwo `dev` 5 (krok 0: pasek „Cofnij” zasłaniał przycisk leżący nad listą; makieta chowała go przy wpisywaniu), przyjęte w przeglądzie `ui` 2026-12-16 |
| 9 | **Pasek komunikatu** od dołu (nad #8): po usunięciu „Usunięto „Planszówki u Testyny”.” + „Cofnij”; po „Cofnij” — „Przywrócono spotkanie.” bez działania. Reguły, czas i czytnik: [[spotkanie]] #P8 | pasek | „Cofnij” → spotkanie wraca na swoje miejsce | — | — | warunek 5 · ADR-022 Grobinga |

### Search rules — lista
1. **Osoby (#3):** jak w [[nowe-spotkanie]] → *Search rules* 1–4 — imię, nazwisko, „imię nazwisko”, ksywka; fragment, bez wielkości liter,
   **polskie znaki zwinięte** („lzy” → Łżyna); kilka słów — każde zaczyna któreś słowo osoby; kolejność: początek słowa → najświeżej widziani.
2. **Spotkania (#6) po nazwie:** każde wpisane słowo musi stać **gdziekolwiek** w nazwie, po zwinięciu polskich znaków i bez wielkości liter
   („plan tes” znajduje „Planszówki u Testyny”). Stara: fragment całego tekstu, od 3 znaków, bez zwijania.
3. **Z filtrem osoby:** lista pokazuje tylko spotkania tej osoby; tekst w polu zawęża je dalej po nazwie (osoba **i** słowo). Podpowiedzi osób
   się wtedy nie pokazują.
4. **Kolejność wyników:** jak lista — od najnowszego dnia; w tym samym dniu ostatnio wpisane pierwsze. Spotkanie zaplanowane (przyszły dzień)
   stoi na górze.
5. **Notatki nie są przeszukiwane** (L-f) — tabela mówi „po nazwie i osobie”.

## States
| Stan | Co widać |
|---|---|
| pusty dziennik | E2: nagłówek startu („Jeszcze nie ma spotkań.” — [[ekran-startowy]] #S3), pod nim „Pierwsze spotkanie dodasz przyciskiem na dole.”, bez pola szukania · E1: przycisk na starcie nieaktywny „Spotkania · 0” |
| typowy | pole #1 z przypiętym miesiącem, nagłówki miesięcy, wiersze od najnowszego (w E2 pod nagłówkiem startu); przy przewijaniu suwak (L1); „Nowe spotkanie” w dolnym pasku |
| wpisywanie | pole na górze, klawiatura, „Nowe spotkanie” schowany (#8). Z pasującymi osobami: „Osoby” (#3), pod nimi „Spotkania · 206” i wyniki z nagłówkami miesięcy, nic nie przypięte. Bez pasujących osób: „12 spotkań” i przypięty miesiąc w polu |
| filtr osoby | kafelek #2 „Testyna Wymyślińska · 34”, pod nim „34 spotkania”, jej spotkania; tekst w polu zawęża (pole zostaje aktywne po wyborze z podpowiedzi) |
| bez wyników | „Nic nie pasuje do „plnsz”.” · z filtrem: „Nic nie pasuje do „plnsz” wśród spotkań tej osoby.” — tekst pomocniczy, czytnik ogłasza; podpowiedzi osób nad nim, jeśli pasują |
| filtr osoby bez spotkań | „Ta osoba nie ma jeszcze spotkań.” — np. po usunięciu jej jedynego spotkania przy włączonym filtrze; ✕ na kafelku zdejmuje filtr (dopisane w przeglądzie `ui` 2026-12-16, stan z kodu `dev`) |
| skrajny | **nazwa 50 znaków:** dwie linie, potem wielokropek · **80 osób:** trzy kółka i „Testyna, Przykładek W. +78” · **bez osób:** szare kółko, „bez osób” · **zaplanowane (2027):** na górze, w swoim miesiącu · **1029 i więcej:** lista leniwa, płynna (warunek 1, build profile) · **tekst 200 %:** wiersz rośnie w pionie, nazwa do trzech linii |
| błąd | E2: liczba spotkań i lista pochodzą z jednego odczytu, więc jest **jedno** zdanie — [[ekran-startowy]] *States* → błąd („Nie udało się odczytać dziennika. Szczegóły: ⋮ → Stan danych.” w kolorze błędu w miejscu S3), bez pola szukania i bez listy; „Nowe spotkanie” działa dalej (przegląd `ui` 2026-12-16: osobne zdanie o spotkaniach pod zdaniem o dzienniku mówiłoby to samo dwa razy) · E1: „Nie udało się odczytać spotkań. Szczegóły: ⋮ → Stan danych.” zamiast listy |
| tryb ciemny | role z [[style]] w wartościach ciemnych; kółka w tych samych kolorach co w jasnym |
| tryb pokazywania (ISSUE-020) | **bez „2 notatki”** w wierszach — liczba notatek też zdradza, gdzie jest prywatny tekst; **bez „Dopisz” (#6a)** z tego samego powodu; znaleziona osoba (#3) bez liczby spotkań ([[pokazywanie]]); reszta bez zmian |
| „Dopisz” w wierszu (B2) | spotkania bez notatki z ostatnich 7 dni mają po prawej „Dopisz”; po zapisie notatki przycisk znika, pasek „Zapisano notatkę.” stoi nad „Nowe spotkanie” (jak #9). Wiersz pod paskiem suwaka (#7) w chwili przewijania: suwak leży nad przyciskiem, dopóki pasek jest widoczny — przycisk działa znowu, gdy suwak zniknie |

## Sketch
Stan zbudowany (E2 + L1, przegląd `ui` 2026-12-16):
```
E2 + L1                                   po wpisaniu „tes” (pole na górze)
┌──────────────────────────────────┐      ┌──────────────────────────────────┐
│                               ⋮  │      │                               ⋮  │
│ Friendsheet                      │ (a)  │ ┌──────────────────────────────┐ │
│ 1029 spotkań w dzienniku         │      │ │ 🔍 tes                     ✕ │ │ (b)
│ ⓘ Do przejścia wpisuj…           │      │ └──────────────────────────────┘ │
│ ┌──────────────────────────────┐ │      │ Osoby                            │
│ │ 🔍 Szukaj: nazwa albo osoba  │ │ (b)  │ (T) Testyna Wymyślińska          │
│ └──────────────────────────────┘ │      │     34 spotkania · ostatnio …    │
│ Grudzień 2026 · 7                │ (c)  │ (T) Testomir Zmyślak             │
│ (T)(P) Planszówki u Testyny      │      │     2 spotkania                  │
│        2026-12-14 · 1 notatka   ▕│      │ Spotkania · 206                  │
│        Testyna W., Przykładek   ▐│ (d)  │ Grudzień 2026 · 1                │
│ (Z)    Rower po Zmyślonym Lesie ▕│      │ (T) Urodziny Testyny             │
├──────────────────────────────────┤      ├──────────────────────────────────┤
│ [  +  NOWE SPOTKANIE          ]  │ (e)  │        klawiatura                │ (f)
└──────────────────────────────────┘      └──────────────────────────────────┘
(a) nagłówek startu odjeżdża przy przewijaniu · (b) pole przypięte · (c) przypięty miesiąc pierwszego wiersza (#5)
(d) suwak z dymkiem roku · (e) dolny pasek ekranu · (f) „Nowe spotkanie” schowany, póki pole ma fokus
```

## Taps
Ekran do szukania, nie do wpisywania; miara z warunku 2: **spotkanie sprzed lat, o którym pamiętasz osobę i słowo z nazwy** (np. planszówki
z Testyną w 2009).

| Droga | Dotknięcia · wpisywania |
|---|---|
| **E2** (lista na starcie): pole 1 · „tes” · osoba 1 · „plan” · spotkanie 1 — pole zostaje aktywne po osobie (#3); bez tego +1 dotknięcie (4 · 2, zmierzone na emulatorze przez `dev`) | **3 · 2** |
| **E1** (osobny ekran): „Spotkania” 1 + jak wyżej | **4 · 2** |
| sama nazwa (osoby nie pamiętasz): pole 1 · „plansz” · spotkanie 1 (+ przewijanie wyników) | E2: 2 · 1 · E1: 3 · 1 |
| przegląd roku bez szukania: L1 — jedno przeciągnięcie suwaka do „2009” · L2 — dotknięcie wiersza „2009” (po przewinięciu do niego) | L1: 0 + przeciągnięcie · L2: 1 + przewijanie |
| **stara:** lista spotkań, lupa, „plansz”, spotkanie — **osoby wpisać się nie da**; wyniki to wszystkie spotkania z tym słowem od 2006 | ≥ 3 · 1 + przewijanie |

## Style rules applied
- **Role z [[style]]:** tło (ekran — „ekrany do czytania zostają białe”), powierzchnia (pole), tekst (nazwy), tekst pomocniczy (data i osoby
  w wierszu, nagłówki miesięcy, liczba wyników, „2 notatki”), akcent (ramka pola z fokusem, dymek roku, ⌄ w L2, nagłówki „Osoby”
  i „Spotkania · N” — jak nagłówki sekcji, akcent / tło 4,94 · 7,80 ✅), błąd (stan błędu),
  *wybrane / na wybranym / obrys wybranego* (filtr osoby #2, ✕ w kolorze obrysu wybranego), kolory osób (kółka).
- **Nowa rola — pasek komunikatu** (#9): opis i pomiar w [[spotkanie]] → *Style rules applied*; do [[style]] jako rola przed kodem.
- **Wiersze:** nakładka dotyku i fokusu 6 % jak wiersze [[stan-danych]]; między wierszami bez linii (wiersze rozróżnia treść), nagłówek miesiąca
  oddziela grupy. Fokus z klawiatury na wierszu — nakładka 6 % (*Known gaps* [[style]]: to ekran do czytania, nie do wpisywania).
- **Kółka:** 28 dp, nakładają się o 10 dp z pierścieniem w kolorze tła (jak para w [[nowe-spotkanie]]); popiersia zajmą ich miejsce w etapie 4.
- **Pomiar 2026-12-16** (wartości z `theme.dart`, skrypt poza repo): nagłówek miesiąca i dopiski — tekst pomocniczy / tło 5,63 · 8,50 ✅ ·
  dymek roku — na akcencie / akcent 4,94 · 6,99 ✅ · uchwyt suwaka (tekst pomocniczy jako element) 5,63 · 8,50 ✅ (próg 3) · filtr osoby —
  na wybranym / wybrane 7,69 · 11,37 ✅ · ✕ filtra (obrys wybranego / wybrane) 3,07 · 5,75 ✅ (próg 3; w jasnym tuż nad progiem, jak ✓ na kafelku).

## Criteria → element
| Warunek [[ISSUE-010-meeting-list]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 lista | #5, #5a, #6, #7, *States* (skrajny) | wszystkie spotkania od najnowszego, płynnie przy 1029+ |
| 2 szukanie po nazwie i osobie | #1–#4, *Search rules*, *Taps* | 3 · 2 do spotkania sprzed lat (E2); „bez wyników” mówi, czego szukano |
| 3 szczegóły | #6 → [[spotkanie]] | — |
| 4 poprawianie | → [[spotkanie]] → [[nowe-spotkanie]] *Edit mode* | — |
| 5 usuwanie z „Cofnij” | #9, [[spotkanie]] #P7–#P8 | pasek z „Cofnij” po powrocie na listę |
| 8 wygląd i dostępność | *Style rules applied*, *States* | pomiar, 200 %, ciemny, czytnik (#4 ogłaszany) |
| [[ISSUE-011-notes]] 1 pod ręką (wariant B2) | #6a | „Dopisz” przy spotkaniach bez notatki z 7 dni; 2 · 1 do zapisanej notatki ([[spotkanie]] → *Taps*). „Dopisz” w akcencie na tle: 4,94 · 7,80, pod nakładką 4,57 · 7,08 ✅ ([[spotkanie]] → pomiar 2026-12-17) |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| L-a | L1: szybki suwak z dymkiem roku zamiast przycisków lat | 21 lat w jednym pasku; przeciągnięcie jest szybsze niż rząd 21 kafelków. Czytnik ekranu ma szukanie i zwykłe przewijanie | autor nie trafia w rok albo nie zauważa suwaka |
| L-b | L2 zwija tylko lata, nie miesiące | Stara zwijała lata i miesiące — do spotkania sprzed roku trzeba było dwóch rozwinięć | — |
| L-c | Filtr jednej osoby, a nie kilku | Kilka osób naraz to wspólna historia (ISSUE-019, „co najmniej N z M”) — tu bez wyprzedzania zakresu | autor chce znaleźć spotkanie po dwóch osobach, zanim przyjdzie ISSUE-019 |
| L-d | W wierszu imiona, nie liczba osób | „Kto był” to połowa wspomnienia; liczba osób nic nie przypomina. Imiona krótkie według reguły etykiet z „Nowego spotkania” | wiersze stają się nieczytelne przy typowych 3 osobach |
| L-e | Wyniki od pierwszej litery, bez progu 3 znaków | Stara czekała na 3 znaki przez chmurę; tu szukanie idzie w pamięci po ok. 1000 nazwach | lista miga przy pisaniu na telefonie |
| L-f | Bez szukania w notatkach | Zakres zadania: „po nazwie i osobie”. Notatki to też prywatne żarty, które wypłynęłyby w wynikach | autor szuka po treści notatki, a nie po nazwie |
| L-g | „Dopisz” tylko przez **7 dni, licząc dziś**, bez zaplanowanych i bez listy zaległości ([[ISSUE-011-notes]]) | Droga z briefu: notatka „od razu albo następnego dnia”; tydzień zostawia zapas na weekend. Stara (Buddy) brała 60 dni — przy notatce w ok. 1/3 spotkań (brief §1: 61 ze 172) to stała lista wyrzutów, a kierunek D jest bez serii i punktów. Zaplanowane jeszcze się nie odbyły | autor chce dopisać do spotkania sprzed 8–14 dni i go nie widzi — wtedy dłuższe okno; albo „Dopisz” przy spotkaniu, do którego notatki nie chce, przeszkadza — wtedy „Pomiń” (dziś bez niego: znika sam po tygodniu) |

## Open
**Stop #1 [[ISSUE-011-notes]], 2026-12-17: O4 = B2** — „Dopisz” w wierszu (#6a), zbudowane i sprawdzone na stopie #2 („ok”); wariant B1
(osobna sekcja na starcie) jako zapis w [[ekran-startowy]] → *Open*.

**Przegląd `ui` 2026-12-16 (przed stopem #2 [[ISSUE-010-meeting-list]]):** odstępstwa `dev` 1–5 i 9 przyjęte i wpisane wyżej
(#1, #3, #4, #5, #8, *Navigation*, *States*, *Sketch*, *Taps*); stany „filtr osoby bez spotkań” i „błąd” (E2) — według kodu.
**Stop #1 [[ISSUE-010-meeting-list]], 2026-12-16 („tak, plan z rekomendacjami”): O1 = E2, O2 = L1.** Rozważane warianty:
- **O1 — gdzie jest lista.** **E2 (rekomendacja): lista na ekranie startowym** — pod nazwą, liczbą spotkań i przypomnieniem, nad
  przyciskiem „Nowe spotkanie”. Ostatnie spotkania widać od razu po otwarciu aplikacji (także to, które właśnie zapisałeś), a szukanie to
  jedno dotknięcie. W etapie 4 scena z ostatnio widzianymi stanie nad listą. **E1: osobny ekran** — start zostaje jak dziś, a liczba spotkań
  staje się przyciskiem „Spotkania · 1029”; do każdego szukania o jedno dotknięcie więcej. Oba na makiecie.
- **O2 — układ listy.** **L1 (rekomendacja): jedna oś czasu** z przyklejonymi nagłówkami miesięcy i suwakiem z rokiem — przewijasz jak
  dziennik, przeszłość znajdujesz szukaniem albo suwakiem. **L2: lata zwijane** jak w starej (rozwinięte bieżący i poprzedni rok), wewnątrz
  nagłówki miesięcy — widać listę lat z liczbą spotkań, do roku jedno dotknięcie. Oba na makiecie.
