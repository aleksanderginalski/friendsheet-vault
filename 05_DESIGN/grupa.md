---
screen: "Grupa (szczegóły)"
tasks: ["[[ISSUE-013-pairs-groups]]", "[[ISSUE-014-activities]] (ikona grupy, #G8a)", "[[ISSUE-019-shared-story]] (#G3a)"]
journey-step: "PROJECT_BRIEF §3a, krok 5 — przed świętami autor wybiera osobę, parę albo grupę (wspólny rok: ISSUE-019); §3 Must „pary, grupy”; skrót grupy na [[nowe-spotkanie]] #6a, #6c"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/pary-grupy/makieta-pary-grupy.html, 2026-12-17 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1 z wariantami O1–O6; prawdą jest ten plik)"
updated: 2026-12-30
---

# Grupa — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-014 ikona grupy, ISSUE-019 wspólna historia grupy,
> ISSUE-020 tryb pokazywania). Prawdą o ekranie jest ten plik; makieta to podgląd. Reguły ze starej aplikacji: [[ISSUE-013-pairs-groups]] →
> *Technical Notes*. Lista grup: [[lista-grup]]. Wzór ekranu: [[osoba]] (nagłówek, przypomnienie, arkusze, okna, pasek).

## Purpose
Kto jest w grupie i zmiana tego: autor widzi ludzi grupy, dodaje kilka osób naraz, zabiera tych, którzy odeszli, poprawia nazwę albo usuwa
grupę. Grupa służy potem jako skrót na „Nowym spotkaniu” (#6c) i do wyboru we wspólnej historii (ISSUE-019).

## Navigation
- **Wejście:** wiersz na [[lista-grup]] (#GL3) · wiersz grupy na [[osoba]] (#R8) · po założeniu grupy (#GL1 → #G8) — od razu ten ekran.
- **Wstecz** → ekran, z którego przyszedłeś, czytany od nowa (zmiana nazwy przesuwa wiersz na [[lista-grup]], skład zmienia #R8 osoby).
- **Wiersz osoby (#G5)** → [[osoba]] (nowa na stosie; wstecz wraca tutaj).
- **„Popraw” (#G1)** → arkusz #G8. **„Zmień skład” (#G4) i „Dodaj osoby” (#G6)** → arkusz #G9.
- **Arkusze #G8 i #G9 zamykają się bez pytania** (✕, przeciągnięcie, przyciemnienie, „wstecz”) — jak [[osoba]] R-d; w #G9 to kilka dotknięć
  (decyzja G-d).
- **⋮ → „Usuń grupę”** → okno #G10; po usunięciu → [[lista-grup]] z paskiem #G11 i „Cofnij”. Grupa otwarta z [[osoba]] #R8 wraca na
  ekran osoby z tym samym paskiem — według zbudowanego ekranu, przyjęte w przeglądzie `ui` 2026-12-17: to reguła „wstecz → ekran, z którego
  przyszedłeś”, a „Cofnij” działa tak samo.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| G1 | **Pasek:** ← „Wróć” · z prawej przycisk tekstowy **„Popraw”** z ikoną `edit_rounded` · menu ⋮ z pozycją **„Usuń grupę”** (ikona `delete_rounded`) | pasek · przycisk · menu | jak w *Navigation* | — | — | warunki 3, 5 · wzór [[osoba]] #R1 |
| G2 | **Nagłówek:** kółko 56 dp z **białą ikoną grupy** — od [[ISSUE-014-activities]] ikona klucza z importu albo z #G8a (mapa [[aktywnosci]] → *Icons*), bez klucza `groups_rounded` — w kolorze grupy (ten sam kolor co jej kafelek na [[nowe-spotkanie]] N12 i wiersz #R8) i obok **nazwa** (waga 800, `headlineSmall`, łamie się bez ucinania); pod nazwą tekstem pomocniczym „12 osób” (1 osoba, 2–4 osoby, 5+ osób; twarda spacja) | nagłówek | — | — | — | warunek 6 · N12 · ikona ze starej → ISSUE-014 |
| G3 | **Przypomnienie do przejścia** — ten sam widżet i ta sama stała co [[osoba]] #R2a i [[ekran-startowy]] S5: „Do przejścia wpisuj i poprawiaj wszystko w starej aplikacji. Zmiana zrobiona tutaj zatrzyma następne wczytanie kopii.” Widoczne przy tym samym warunku | tekst | — | widoczne | — | warunek 7 · decyzja R-b z [[osoba]] — tu też każda zmiana zatrzymuje import |
| G3a | **„Wspólna historia”** ([[ISSUE-019-shared-story]]) — ten sam wiersz co [[osoba]] #R4a; pusta grupa go nie ma | wiersz | dotknięcie → [[wspolna-historia]] tej grupy | — | — | [[ISSUE-019-shared-story]] warunek 1 |
| G4 | **Nagłówek sekcji „Osoby”** (akcent 700) i w tym samym rzędzie z prawej przycisk tekstowy **„Zmień skład”** z ikoną `person_add_rounded`. Przy tekście 200 %, gdy się nie mieści, przycisk schodzi pod nagłówek. Przy pustej grupie przycisku nie ma (jest #G6) | nagłówek · przycisk | „Zmień skład” → #G9 | — | — | warunek 4 · decyzja G-b (akcja w nagłówku, bo lista bywa długa) |
| G5 | **Wiersze osób w kolejności grupy** (dołączeni na końcu — kolejność `position`, ta sama co rząd [[nowe-spotkanie]] #6c): **wiersz osoby jak [[lista-osob]] #LO6** — kółko 40 dp z inicjałem, „Imię Nazwisko”, dopisek „34 spotkania · ostatnio …” (ksywka na początku dopisku przy bliźniaku imienia i nazwiska), trzecia linia bliźniaka bez ksywki; **bez ›** — odstępstwo `dev` 4, przyjęte w przeglądzie `ui` 2026-12-17: to ten sam widżet co #LO6 (G-a), a #LO6 strzałki nie ma; wiersz osoby wygląda tak samo wszędzie. Cały wiersz to jeden cel | lista | dotknięcie → [[osoba]] | — | — | warunek 6 · stara: sekcja grupy na liście osób w kolejności `personIds` · decyzja G-a |
| G6 | *pusta grupa:* „Jeszcze nikogo tu nie ma.” (tekst pomocniczy) i pod nim **„Dodaj osoby”** — przycisk z wargą na całą szerokość (z marginesami 16 dp) | tekst · przycisk | → #G9 z aktywnym polem | — | — | warunek 4 · pierwsza rzecz po założeniu grupy |

**Arkusze** — wzór [[spotkanie]] #P10 (uchwyt, tytuł i ✕ w jednym rzędzie, kontekst, przycisk z wargą na całą szerokość nad klawiaturą):

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| G8 | **Arkusz „Nowa grupa” / „Popraw grupę”** — przy poprawce pod tytułem kontekst: obecna nazwa grupy (tekst pomocniczy), przy nowej — nic (odstępstwo `dev` 7, przyjęte w przeglądzie `ui` 2026-12-17: wzór arkusza #P10 ma kontekst, a przy poprawce mówi, którą grupę zmieniasz, zanim pole się zmieni). Pole **„Nazwa”** aktywne od razu, jedna linia, wielka pierwsza litera; przy poprawce wypełnione, kursor na końcu. Licznik „N/50” pod polem od 40 znaków (jak [[nowe-spotkanie]] #10). **Powtórzona nazwa** (O5): pod polem „Taka grupa już jest.” i przycisk wyłączony. Przycisk z wargą **„Załóż grupę”** / **„Zapisz zmiany”** — wyłączony przy pustym polu, bez zmiany i przy powtórzeniu | arkusz · pole · przycisk | klawiatura tekstowa; „Gotowe” = zapisz, gdy można. „Załóż grupę” → ten ekran nowej grupy (#G6) z paskiem „Założono grupę.”; „Zapisz zmiany” → pasek „Zapisano zmiany.” | puste · nazwa | spacje na brzegach obcięte; niepusta; najwyżej 50 znaków; **inna grupa o tej nazwie** (bez wielkości liter i polskich znaków) — nie (rekomendacja O5). Pole nietknięte zostaje co do znaku, a „Zapisz zmiany” liczy zmianę z tym samym założeniem (jak [[osoba]] #R12) | warunek 3 · stara: okno „Add Group” z nazwą (limit 50) i ikoną; ikona → #G8a |
| G8a | **„Ikona”** w arkuszu #G8, pod nazwą — **według O5 [[ISSUE-014-activities]] (rekomendacja a)**: ta sama siatka co [[aktywnosci]] #A7, ale pierwsza pozycja to **„bez ikony”** (`groups_rounded`, w bazie pusto) zamiast „inna”; kółka w kolorze grupy (nowa grupa nie ma jeszcze numeru, więc kółka w pierwszym z ośmiu kolorów — po zapisie kolor może być inny; odstępstwo `dev` 7, przyjęte w przeglądzie `ui` 2026-12-18: kolor to dekoracja, nazwa stoi obok). Wybrana z obrysem wybranego i ✓; czytnik: „Ikona: bez ikony, wybrana”. Zmiana samej ikony włącza „Zapisz zmiany” | siatka | dotknięcie = wybierz | nowa: „bez ikony”; poprawka: obecna (klucz nieznany — „bez ikony” nie jest zaznaczone, żadna nie jest, dopóki autor nie wybierze) | — | O5 · stara: ikona opcjonalna z zestawu ikon aktywności |
| G9 | **Arkusz „Skład grupy”** — kontekst: nazwa grupy. **„W grupie”:** kafelki osób grupy w jej kolejności — kafelek wyboru z kółkiem 28 dp i imieniem według reguły etykiety [[nowe-spotkanie]] *Search rules* 7, w roli *wybrane* z ✓. **Dotknięcie przełącza:** odznaczony kafelek **zostaje na miejscu** jako niewybrany (lico tła, bez ✓) — to ktoś, kto odejdzie; drugie dotknięcie go przywraca (decyzja G-c). Osoby dodane w arkuszu dochodzą na koniec jako wybrane. **Pole „Dodaj: imię, nazwisko albo ksywka”** (lupa) — reguły szukania [[lista-osob]] #LO4; z tekstem pod polem wiersze podpowiedzi 56 dp jak [[nowe-spotkanie]] #6b (do 6), **bez osób już wybranych**; dotknięcie dodaje kafelek, pole czyści się i zostaje aktywne. Bez wyników: „Nikt nie pasuje do „xyz”. Nową osobę dodasz na liście osób.” **Pod spodem, przyklejone do dołu:** zdanie tekstem pomocniczym „Dołączą 2 osoby · odejdzie 1” (tylko przy zmianie; liczby z odmianą) i **„Zapisz skład”** — przycisk z wargą, wyłączony bez zmiany. Arkusz rośnie do pełnej wysokości i przewija się w środku. **Według zbudowanego ekranu** (odstępstwa `dev` 1 i 2, przyjęte w przeglądzie `ui` 2026-12-17 — falsyfikator kroku 0: przy 25 kafelkach, 360 dp i 200 % pole pod kafelkami uciekało za ekran, a przy klawiaturze dół przelewał się o 46 px): **pole stoi nad „W grupie”, nieruchomo**, kafelki przewijają się pod nim; **w czasie wpisywania podpowiedzi zajmują miejsce kafelków**, a zdanie i „Zapisz skład” stoją pod podpowiedziami i przewijają się z nimi; po dodaniu osoby pole się czyści, kafelki wracają, a lista przewija się do nowego kafelka. Przy pustym polu i schowanej klawiaturze zdanie i „Zapisz skład” są przyklejone do dołu; **przy otwartej klawiaturze stoją na końcu kafelków** i przewijają się z nimi, a kafelek mieści imię i nazwisko w dwóch liniach (poprawki po przeglądzie `ui` 2026-12-17, punkty 6 i 1: przy 360 dp, 200 % i klawiaturze dół nie miał miejsca; dwa ucięte nazwiska wyglądały tak samo). Czytnik przy kafelku zmienionym w arkuszu: „Zmyślan Testowy, odejdzie po zapisie” i — odstępstwo `dev` 6, przyjęte: kafelek dodany w arkuszu inaczej brzmiałby jak ktoś, kto już jest — „…, dołączy po zapisie” | arkusz · kafelki · pole · przycisk | pole nieaktywne na starcie (widać skład), **aktywne od razu przy pustej grupie** (#G6); „Dalej” na klawiaturze dodaje pierwszą podpowiedź. „Zapisz skład” → arkusz znika, pasek #G11 z „Cofnij” | skład grupy | — (grupa może zostać pusta) | warunek 4 · stara: arkusz z szukaniem i polami wyboru tylko do dodawania; zabranie — odznaczenie na ekranie osoby · wzór kafelków: [[nowe-spotkanie]] #4–#6b |
| G10 | **Okno usunięcia** (przyciski tekstowe „Zostaw” · „Usuń”, „Usuń” w akcencie — P-e): „Usunąć grupę „Planszówkowicze”?” · „Grupa zniknie z dziennika. 12 osób i ich spotkania zostają.” (pusta grupa: „Grupa zniknie z dziennika.”) | okno | „Usuń” → [[lista-grup]] z paskiem #G11 | — | — | warunek 5 · stara: „Delete group? Persons will not be deleted.”, bez cofania |
| G11 | **Pasek komunikatu** od dołu: „Założono grupę.” · „Zapisano zmiany.” (4 s, bez działania) · **„Zapisano skład grupy.”** + „Cofnij” → „Przywrócono skład grupy.” · na [[lista-grup]]: **„Usunięto grupę „Planszówkowicze”.”** + „Cofnij” → „Przywrócono grupę.” (2 s). „Cofnij” 4 s; przy czytniku i dłuższym „Czasie na działanie” nie znika sam. Reguły: [[spotkanie]] #P8 | pasek | „Cofnij” = skład wraca z tą samą kolejnością / grupa wraca z tym samym `id`, członkami i kolejnością | — | — | warunki 4, 5 · ADR-022 Grobinga |

## States
| Stan | Co widać |
|---|---|
| pusty | **grupa bez osób** (świeżo założona albo po zabraniu wszystkich): #G1–#G3, pod nazwą „jeszcze nikogo” zamiast liczby, sekcja „Osoby” bez „Zmień skład”, #G6 |
| typowy | „Planszówkowicze”, „12 osób”, przypomnienie, „Osoby · Zmień skład”, 12 wierszy w kolejności grupy |
| skrajny | **80 osób:** długa lista (budowanie wierszy w miarę przewijania); w #G9 kafelki w wielu rzędach — arkusz przewija się w środku, pole i „Zapisz skład” zostają widoczne · **długa nazwa (50 znaków):** nagłówek w kilku liniach · **osoba bez nazwiska:** samo imię · **bliźniacy w grupie:** dopisek z ksywką, a bez ksywki trzecia linia (jak #LO6) · **dwie grupy o tej samej nazwie z importu:** obie działają; poprawka może zostawić nazwę bez zmiany (nietknięte pole), ale nie wpisać cudzej · **tekst 200 %:** nagłówek łamie się, „Zmień skład” schodzi pod „Osoby”, kafelki w #G9 rosną, zdanie nad „Zapisz skład” w dwóch liniach |
| zapis w toku | przyciski arkusza nieaktywne, bez wskaźnika; pole i kafelki tylko do odczytu (jak [[osoba]] → *States*) |
| błąd | grupy już nie ma → powrót na [[lista-grup]] · błąd odczytu: „Nie udało się odczytać grupy.” w kolorze błędu · nieudany zapis w arkuszu: arkusz zostaje z tym, co wpisane i zaznaczone, pod przyciskiem „Nie zapisano. Spróbuj jeszcze raz.” (czytnik ogłasza) · nieudane usunięcie: okno znika, pasek „Nie usunięto. Spróbuj jeszcze raz.” · nieudane „Cofnij”: „Nie udało się przywrócić. Jest w kopii: ⋮ → Odtwórz z kopii.” z „OK” |
| tryb ciemny | role z [[style]] w wartościach ciemnych; arkusze w kolorze tła, od ekranu odcina je przyciemnienie |
| tryb pokazywania ([[ISSUE-020-show-mode]]) | bez „Popraw”, ⋮, #G3, „Zmień skład”, #G6; wiersze osób prowadzą dalej, bez liczby spotkań ([[pokazywanie]]). Ekran pokazuje, nie zmienia |

## Sketch
```
┌──────────────────────────────────┐   arkusz „Skład grupy”
│ ←                ✎ Popraw    ⋮  │   ┌──────────────────────────────────┐
│ ╭──╮ Planszówkowicze             │   │ (grupa, przyciemniona)           │
│ │♟♟│ 12 osób                     │   │ ╭──────────────────────────────╮ │
│ ╰──╯                             │   │ │            ───               │ │
│ ⓘ Do przejścia wpisuj i poprawiaj│   │ │ Skład grupy                ✕ │ │
│   wszystko w starej aplikacji. … │   │ │ Planszówkowicze              │ │
│ Osoby               👤+ Zmień skład│ │ │ W grupie                     │ │
│ (T) Testyna Wymyślińska        › │   │ │ [(T)Testyna ✓][(P)Przykładek✓]│ │
│     34 spotkania · ostatnio 20…  │   │ │ [(Z)Zmyślan  ] [(W)Wymyślon ✓]│ │
│ (P) Przykładek Wymyślny        › │   │ │ [(K)Testka ✓]                 │ │
│     12 spotkań · ostatnio 2026…  │   │ │ ┌──────────────────────────┐ │ │
│ (Z) Zmyślan Testowy            › │   │ │ │🔍 Dodaj: imię, nazwisko…  │ │ │
│     jeszcze bez spotkań          │   │ │ └──────────────────────────┘ │ │
│ …                                │   │ │ Dołączy 1 osoba · odejdzie 1 │ │
│                                  │   │ │ [       ZAPISZ SKŁAD       ] │ │
└──────────────────────────────────┘   │ ╰──────────────────────────────╯ │
                                       └──────────────────────────────────┘
```
(„Zmyślan” bez ✓ — odznaczony, odejdzie po zapisie; „Testka” — dodana w arkuszu.) **Od przeglądu `ui` 2026-12-17 według zbudowanego
ekranu:** pole stoi nad „W grupie”, a wiersze osób (#G5) są bez › — szkic zostaje jako zapis makiety.

## Taps
Ekran do oglądania z rzadkimi zmianami. Stara: grupy tylko jako rozwijane sekcje na liście osób; poprawka i usunięcie po przytrzymaniu sekcji.

| Działanie | Stara | Ten ekran |
|---|---|---|
| nowa grupa z trzema osobami (z listy grup) | 8 · 1 + przewijanie: „+” · „Dodaj grupę” · nazwa · „Zapisz” · „dodaj osobę” przy sekcji · 3 pola wyboru (przewijanie listy 157 osób albo szukanie) · „Gotowe” | **7 · 4:** „Nowa grupa” · nazwa · „Załóż grupę” · „Dodaj osoby” (pole aktywne) · 3 × (kilka liter · podpowiedź) · „Zapisz skład” |
| dodanie jednej osoby do istniejącej grupy | 3 · 1: „dodaj osobę” · szukanie · pole wyboru · „Gotowe” | **4 · 1:** „Zmień skład” · pole · kilka liter · podpowiedź · „Zapisz skład” (z ekranu osoby — [[osoba]] *Taps*) |
| zabranie osoby z grupy | 1 + przewinięcie na ekranie osoby: odznaczenie, bez pytania i cofnięcia | **3:** „Zmień skład” · kafelek · „Zapisz skład”; cofnięcie +1 |
| poprawka nazwy | przytrzymanie · „Edytuj” · pole · „Zapisz” = 3 · 1 | **2 · 1:** „Popraw” (pole aktywne) · zmiana · „Zapisz zmiany” |
| usunięcie grupy | przytrzymanie · „Usuń” · „USUŃ” = 3 | **3:** ⋮ · „Usuń grupę” · „Usuń”; cofnięcie +1 |
| start → grupa | 2: zakładka „Osoby” · sekcja | **3:** „Osoby” · „Grupy” ([[lista-osob]] #LO2a) · grupa; przez osobę: 3 + szukanie |

## Style rules applied
- **Bez nowych ról i kształtów.** Tło, tekst, tekst pomocniczy (liczba w nagłówku, dopiski, zdanie nad „Zapisz skład”), akcent (nagłówek
  sekcji, „Popraw”, „Zmień skład”, ›), kolory osób (kółka osób, **kółko grupy z białą ikoną** — ta sama rola, [[nowe-spotkanie]] N12),
  kafelek wyboru *wybrane / na wybranym / obrys wybranego* z ✓ i niewybrany (lico tła, krawędź i warga kafelka) — [[style]] → *Spacing and
  shapes*, przycisk z wargą (#G6, zapis w arkuszach; wyłączony — *nieaktywne*), pole, okno, pasek komunikatu, menu ⋮.
- **Odznaczony kafelek w #G9 to zwykły niewybrany kafelek** — bez przekreślenia i bez nowego koloru; to, że ktoś odejdzie, mówi zdanie nad
  „Zapisz skład” i brak ✓ (kolor nie jest jedynym nośnikiem — SC 1.4.1). Czytnik: „Zmyślan, niezaznaczone, odejdzie po zapisie”.
- **Pomiar:** wszystkie pary już zmierzone przy tych samych rolach — wiersz osoby [[lista-osob]] → *Style rules applied*; kafelek wyboru,
  ✓ i kółko 28 dp — [[nowe-spotkanie]] i [[osoba]] (#R11: na wybranym / wybrane 7,69 · 11,37, ✓ 3,07 · 5,75, obrys wybranego / tło 3,57 ·
  7,30); biała ikona na kolorze grupy 4,64–6,05 ([[osoba]]); pasek — [[spotkanie]] (najciaśniej 4,90 · 5,28). `qa` sprawdza zbudowany
  ekran `expectTouchAndContrast`; `ui` przelicza w przeglądzie z wartości w `theme.dart`.
- Cele: wiersze #G5 ≥ 64 dp, „Popraw”, „Zmień skład”, kafelki w #G9 ≥ 48 dp, wiersze podpowiedzi 56 dp.

## Criteria → element
| Warunek [[ISSUE-013-pairs-groups]] | Element | Jak widać spełnienie |
|---|---|---|
| 3 grupa — zakładanie i poprawka | #G1, #G8, #G11 | nazwa wymagana, do 50 znaków, bez powtórzenia (O5); zapis tylko po zmianie |
| 4 członkowie grupy | #G4, #G6, #G9, #G11 | wiele osób naraz z szukaniem; zabrani widoczni do zapisu; „Cofnij” przywraca skład i kolejność |
| 5 usunięcie grupy | #G1 ⋮, #G10, #G11 | okno mówi, że osoby zostają; „Cofnij” przywraca grupę z członkami |
| 6 gdzie to widać | #G2, #G5, [[lista-grup]], [[osoba]] #R8 | grupa ma swój ekran; z osoby do grupy i z grupy do osoby jednym dotknięciem |
| 7 ponowny import | #G3 | autor widzi, że zmiana tutaj zatrzyma wczytanie kopii |
| 9 wygląd i dostępność | *Style rules applied*, *States*, #G9 (czytnik), #G11 (czas) | — |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| G-a | Osoby w kolejności grupy (dołączeni na końcu), nie alfabetycznie; wiersz jak na liście osób | Ta sama kolejność co rząd grupy na „Nowym spotkaniu” (#6c) i w starej; grupa ma średnio 12 osób, więc nie trzeba alfabetu. Wiersz z dopiskiem odróżnia bliźniaków i mówi, czy znajomość żyje — jeden widżet z listą osób | autor szuka w grupie kogoś po imieniu i nie znajduje — wtedy alfabetycznie |
| G-b | „Zmień skład” w rzędzie nagłówka sekcji, nie pod listą (na ekranie osoby akcje stoją pod listą) | Lista bywa długa (do 80 osób); przycisk na dole byłby kilka ekranów niżej | — |
| G-c | W „Składzie grupy” odznaczony kafelek zostaje na miejscu do zapisu; na „Nowym spotkaniu” odznaczony znika | Tu zmiana dotyka zapisanych danych: autor widzi, kto odejdzie, i cofa pomyłkę jednym dotknięciem, zanim cokolwiek się zapisze | — |
| G-d | Skład zapisuje „Zapisz skład”, a po zapisie „Cofnij”; bez okna przy zabraniu osoby. Arkusz zamyka się bez pytania | Arkusz z podsumowaniem „odejdzie 1” jest już krokiem potwierdzenia; okno nad nim byłoby trzecim. Stara zabierała jednym odznaczeniem bez cofania | autor zamknie arkusz przeciągnięciem i straci zaznaczenia — wtedy okno „Odrzucić zmiany?” |
| G-e | Bez spotkań grupy na tym ekranie (liczby, „ostatnio razem”) | Co jest „spotkaniem grupy” („co najmniej N z M”) rozstrzyga wspólna historia, ISSUE-019 ([[PROJECT_BRIEF]] §3c) — liczba dziś przesądziłaby tamtą decyzję | autor wchodzi w grupę po to, żeby zobaczyć wspólne spotkania — wtedy ISSUE-019 wcześniej |
| G-f | W #G9 nie da się dodać nowej osoby, tylko istniejące | Osobę zakłada się przy spotkaniu albo na liście osób (reguła bliźniaka, arkusz „Nowa osoba”); drugi wpis osoby tutaj to drugi kod tej samej reguły | autor zakłada grupę dla ludzi, których jeszcze nie ma w dzienniku |
| G-g | W tekstach imiona i nazwy tylko w mianowniku („Usunąć grupę „Planszówkowicze”?”, „Połączono w parę: Przykładek Wymyślny.”) | Aplikacja nie odmienia imion: odmiana nieznanych imion i nazw psuje się po cichu | — |

## Open
**Przegląd `ui` 2026-12-17 (przed stopem #2 [[ISSUE-013-pairs-groups]]):** odstępstwa `dev` 1, 2, 4, 6 i 7 przyjęte i wpisane wyżej
(#G9, #G5, #G8); powrót na ekran osoby po usunięciu grupy otwartej z #R8 — według zbudowanego ekranu (*Navigation*). Pomiar: bez nowych par
ról — arkusz ma lico tła (Material 3: `surfaceContainerLow` = tło), więc tekst pomocniczy w arkuszu to 5,63 · 8,50 jak na ekranie; reszta par
— *Style rules applied*.

**Rozstrzygnięte na stopie #1 [[ISSUE-013-pairs-groups]] (2026-12-17): wszystkie rekomendacje przyjęte** (lista O1–O6 — [[osoba]] → *Open*):
- **O2 — gdzie żyją grupy** → [[lista-grup]] i wejście [[lista-osob]] #LO2a (rekomendacja GR-a).
- **O3 — skąd skład** → rekomendacja S-a: ten arkusz (#G9) i arkusz „Grupy” na ekranie osoby ([[osoba]] #R16).
- **O4 — zabezpieczenia** → rekomendacja: usunięcie grupy — okno i „Cofnij” (#G10); skład — „Zapisz” i „Cofnij” (G-d).
- **O5 — powtórzona nazwa grupy** → rekomendacja: odmowa ze zdaniem (#G8).
