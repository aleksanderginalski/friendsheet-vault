---
screen: "Osoba (szczegóły)"
tasks: ["[[ISSUE-012-persons]]", "[[ISSUE-013-pairs-groups]]", "[[ISSUE-014-activities]] (ikony aktywności i grup)"]
journey-step: "PROJECT_BRIEF §3a, krok 4 — widget urodzin otwiera osobę (ISSUE-021); krok 5 — przed świętami autor wybiera osobę (wspólny rok: ISSUE-019); §3 Must „osoby, ksywki”"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/osoby/makieta-osoby.html, 2026-12-17 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1 z wariantami O1–O6; prawdą jest ten plik) · ISSUE-013: file:///C:/Programowanie/Friendsheet/_prototypy/pary-grupy/makieta-pary-grupy.html, 2026-12-17 — trwała kopia w _prototypy/"
updated: 2026-12-18
---

# Osoba — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-013 para i grupy, ISSUE-015 tematy, ISSUE-017 zdjęcie,
> ISSUE-019 wspólna historia, ISSUE-021 wejście z widgetu, ISSUE-033 awatar). Prawdą o ekranie jest ten plik; makieta to podgląd. Reguły ze
> starej aplikacji: [[ISSUE-012-persons]] → *Technical Notes*. Lista: [[lista-osob]].
> Usuwanie według wzoru aplikacji: okno, potem „Cofnij” 4 s (D3 = U1 [[ISSUE-010-meeting-list]], P-i [[spotkanie]]; ADR-022 Grobinga).

## Purpose
Wszystko, co dziennik wie o jednej osobie: kim jest (imię, nazwisko, ksywki), kiedy ma urodziny i ile was łączy (spotkania, para, grupy).
Stąd autor dopisuje ksywki i urodziny i poprawia imię — a przy bliźniakach bez ksywki dostaje prośbę o ksywkę.

## Navigation
- **Wejście:** wiersz na [[lista-osob]] · **osoba na szczegółach spotkania** ([[spotkanie]] #P4 — O2 = ten ekran, stop #1
  [[ISSUE-012-persons]] 2026-12-17; P-d przewidziało tę zmianę) · po dodaniu osoby ([[lista-osob]] #LO9) · później widget urodzin (ISSUE-021).
- **Wstecz** → ekran, z którego przyszedłeś, czytany od nowa.
- **„Spotkania razem” (#R4)** → osobny ekran **„Spotkania”**: [[lista-spotkan]] bez nagłówka startu, z filtrem tej osoby od początku (#2);
  wstecz najpierw czyści pole, potem wraca tutaj. **Tytuł „Spotkania”** — odstępstwo `dev` 3, przyjęte w przeglądzie `ui` 2026-12-17: bez
  tytułu pasek był pusty, a czyje to spotkania, mówi kafelek filtra pod polem („Testyna Wymyślińska · 34”).
- **Para (#R7)** → ekran drugiej osoby (nowy na stosie; wstecz wraca tutaj). **„Połącz w parę”** → arkusz #R15 · **„Rozłącz parę”** →
  okno #R13 (ISSUE-013).
- **Wiersz grupy (#R8)** → [[grupa]] (nowy na stosie) · **„Zmień grupy”** → arkusz #R16 (ISSUE-013).
- **„Popraw” (#R1)** → arkusz „Popraw osobę” (#R12). **Urodziny (#R5)** → arkusz #R11. **Ksywka i „Dopisz ksywkę” (#R6)** → arkusz #R10.
- **Arkusze #R10–#R12 zamykają się bez pytania** (✕, przeciągnięcie, przyciemnienie, „wstecz”) — trzymają kilka liter albo dwa dotknięcia,
  a nie notatkę (decyzja R-d).
- **⋮ → „Usuń osobę”** — tylko O1 = b albo c (*Open*); po usunięciu → [[lista-osob]] z paskiem #LO10.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| R1 | **Pasek:** ← „Wróć” · z prawej przycisk tekstowy **„Popraw”** z ikoną ołówka · menu ⋮ z pozycją „Usuń osobę” (ikona kosza) — **⋮ tylko przy O1 = b albo c** | pasek · przycisk · menu | jak w *Navigation* | — | — | warunek 4 · jak [[spotkanie]] #P1 (P-a) |
| R2 | **Nagłówek:** kółko 56 dp z inicjałem imienia w kolorze osoby (miejsce popiersia 3×, ISSUE-033) i obok **„Imię Nazwisko”** (waga 800, `headlineSmall`, łamie się bez ucinania); bez nazwiska samo imię | nagłówek | — | — | — | warunek 2 · [[style]] → *Pixel figures* 2 (3× w nagłówku) |
| R2a | **Przypomnienie do przejścia** — ikona `info_rounded` i to samo zdanie co [[ekran-startowy]] S5 (O6 = „wszystko”), tekst pomocniczy — jedna stała i jeden widżet dla obu ekranów. Widoczne, dopóki istnieje „Wczytaj kopię” (do ISSUE-023) — w kodzie zawsze, jak S5; oba znikają razem z „Wczytaj kopię” (odstępstwo `dev` 9, przyjęte w przeglądzie `ui` 2026-12-17: to ten sam warunek, bo „Wczytaj kopię” jest na ekranie aż do ISSUE-023) | tekst | — | widoczne | — | warunek 9 · *Non-code — author*: daty urodzin autor uzupełnia w starej, więc tu najłatwiej o zmianę, która zatrzyma import · decyzja R-b |
| R3 | **Panel bliźniaka** — tylko gdy ta osoba nie ma ksywki, a inna ma to samo imię i nazwisko (bez wielkości liter i polskich znaków) i też jej nie ma. Powierzchnia, promień 16 dp, wnętrze 14 dp, ikona `info_rounded`: „Jest druga osoba „Testyna Wymyślińska”, też bez ksywki. Na kafelkach „Nowego spotkania” obie wyglądają tak samo.” Pod tekstem przyciski tekstowe **„Dopisz ksywkę”** i **„Pokaż drugą”** na licu tła (promień 14 dp), w zawijanym rzędzie co 8 dp (*Style rules applied*). **Dwie i więcej innych osób:** „Są jeszcze 2 osoby „Testyna Wymyślińska”, też bez ksywki. Na kafelkach „Nowego spotkania” wszystkie wyglądają tak samo.” (5 i więcej: „Jest jeszcze 5 osób …”) i **„Pokaż wszystkie”** zamiast „Pokaż drugą” — odstępstwo `dev` 6, przyjęte w przeglądzie `ui` 2026-12-17: specyfikacja podała tylko przycisk, a zdanie o jednej drugiej osobie byłoby nieprawdą | panel · przyciski | „Dopisz ksywkę” → #R10; „Pokaż drugą” → ekran tamtej osoby; „Pokaż wszystkie” → [[lista-osob]] z filtrem #LO4a | widoczny przy bliźniaku | — | warunek 7 · stara: ostrzeżenie w oknie poprawki · wzór: [[lista-osob]] #LO3 |
| R4 | **„Spotkania razem”** — wiersz min. 64 dp: ikona `event_rounded` (tekst pomocniczy), „34 spotkania · od 2009” (waga 700), pod nim tekstem pomocniczym „ostatnio 2026-11-03 · miesiąc temu” (odległość jak [[spotkanie]] #P3; „ostatnio” to ostatnie do dziś, zaplanowane się liczą, ale nie są „ostatnio”), z prawej ›. **Zero:** „Jeszcze bez spotkań.” (tekst pomocniczy), bez › i bez dotknięcia | wiersz | dotknięcie → [[lista-spotkan]] z filtrem osoby | — | — | warunek 2 · stara: „Meetings together” z liczbą i lupą · decyzja R-a |
| R5 | **„Urodziny”** — wiersz min. 56 dp: ikona `cake_rounded`, etykieta „Urodziny” (tekst pomocniczy), wartość **„14 marca”** (waga 700) i dopisek „za 87 dni” / „jutro” / „dziś”. **Brak daty:** wartość „nie wpisane” (tekst pomocniczy) i z prawej przycisk tekstowy „Dodaj”, a cały wiersz ma wtedy nakładkę dotyku i fokusu jak przycisk tekstowy — akcent 6 %, kursor 4 % (*Style rules applied*); z datą z prawej › jak w #R4 (wiersz prowadzi do arkusza — przegląd `ui` 2026-12-17, według zbudowanego ekranu). Czytnik: „Urodziny: 14 marca, za 87 dni, przycisk” z podpowiedzią „zmienić” | wiersz | dotknięcie → #R11 | — | — | warunek 6 · stara: wiersz „Birthday” z ołówkiem, „Not set” · dopisek dni: decyzja R-a |
| R6 | **„Ksywki”** (nagłówek sekcji, akcent 700) — wariant O4: **K2 (rekomendacja):** wiersze 48 dp w kolejności: tekst ksywki (400), przy pierwszej, gdy jest ich więcej — dopisek „pierwsza · na kafelkach” (tekst pomocniczy; przy dużym tekście schodzi pod ksywkę), z prawej ✎ (`edit_rounded`, 18 dp, tekst pomocniczy); cały wiersz to przycisk → #R10 (poprawianie), czytnik: „Zmyślka, pierwsza, na kafelkach, przycisk” z podpowiedzią „poprawić”. **✎** — odstępstwo `dev` 1, przyjęte w przeglądzie `ui` 2026-12-17: znak, że wiersz się dotyka, jak panel notatki ([[spotkanie]] #P6, P-g); bez niego ksywka wygląda jak zwykły tekst. Pomiar ✎ (element): tekst pomocniczy / tło 5,63 · 8,50, pod palcem z rozbłyskiem 4,58 · 6,17 (próg 3). **K1 (jak stara):** kafelki ksywek z ✕ (cel 48 dp) w jednym zawijanym rzędzie; ✕ → okno #R13. Pod spodem w obu: przycisk tekstowy **„+ Dopisz ksywkę”**. Bez ksywek: „Bez ksywki.” (tekst pomocniczy) i ten sam przycisk | lista · przycisk | K2: wiersz → #R10 popraw; „Dopisz ksywkę” → #R10 dopisz | — | — | warunek 5 · stara: kafelki z „✕” i pole „Add nickname” · K2: *Open* O4 |
| R7 | **„Para”** (nagłówek sekcji) — **od ISSUE-013 zawsze widoczna** (decyzja R-h). **Z parą:** jeden wiersz 56 dp: kółko z inicjałem, „Przykładek Wymyślny”, › (jak w ISSUE-012, G1); pod nim przycisk tekstowy **„Rozłącz parę”** z ikoną `link_off_rounded`. **Bez pary:** „Bez pary.” (tekst pomocniczy) i przycisk tekstowy **„Połącz w parę”** z ikoną `link_rounded` | wiersz · przyciski | wiersz → ekran tej osoby; „Rozłącz parę” → okno #R13; „Połącz w parę” → arkusz #R15 | — | — | ISSUE-012 warunek 2 · [[ISSUE-013-pairs-groups]] warunki 1, 2 · stara: kafelek „Link as couple” / „Couple” z „Unlink” · bez daty: `linked_at` to chwila połączenia w starej aplikacji, nie „od kiedy razem” |
| R8 | **„Grupy”** (nagłówek sekcji) — **od ISSUE-013 zawsze widoczna i dotykana** (R-h, R-g zastąpione). Wiersze min. 56 dp (cel dotyku): kółko 28 dp z białą ikoną grupy ([[nowe-spotkanie]] N12; od [[ISSUE-014-activities]] ikona z jej klucza) wyśrodkowane w kolumnie 40 dp jak ikony i kółka #R4–#R7, 12 dp do nazwy; nazwa, dopisek „8 osób”, z prawej ›. Kolejność alfabetyczna (jak [[lista-grup]]). **Bez grup:** „W żadnej grupie.” (tekst pomocniczy). Pod spodem przycisk tekstowy **„Zmień grupy”** z ikoną `group_add_rounded` | lista · przycisk | wiersz → [[grupa]]; „Zmień grupy” → arkusz #R16 | — | — | [[ISSUE-013-pairs-groups]] warunki 4, 6 · stara: wszystkie grupy z polami wyboru na ekranie osoby |

**Arkusze** — wzór [[spotkanie]] #P10 (uchwyt, tytuł i ✕ w jednym rzędzie, kontekst, przycisk z wargą na całą szerokość nad klawiaturą):

| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| R10 | **Arkusz „Dopisz ksywkę” / „Popraw ksywkę”** — kontekst: imię i nazwisko osoby (tekst pomocniczy); pole „Ksywka” **aktywne od razu**, jedna linia; przy poprawianiu wypełnione, kursor na końcu. *Tylko przy poprawianiu (K2):* przycisk tekstowy **„Ustaw jako pierwszą”** z ikoną `vertical_align_top_rounded` (nie przy pierwszej; zapisuje od razu, arkusz znika, pasek „Ksywka jest teraz pierwsza.”) i **„Usuń ksywkę”** (ikona `delete_rounded`, akcent) → #R13. **„Zapisz ksywkę”** — przycisk z wargą, wyłączony przy pustym polu, bez zmiany albo przy powtórzeniu | arkusz · pole · przyciski | klawiatura tekstowa, wielka litera na początku; „Gotowe” = zapisz, gdy można | puste · ksywka | spacje na brzegach obcięte; pusta — nie; **ta sama ksywka tej osoby** (bez wielkości liter i polskich znaków) — pod polem „Ta ksywka już jest.”, przycisk wyłączony | warunek 5 · stara: obcięcie, pusta i dokładnie powtórzona pomijane po cichu → tu zdanie zamiast ciszy |
| R11 | **Arkusz „Urodziny”** — kontekst: imię i nazwisko. **„Miesiąc”:** 12 kafelków wyboru w 6 kolumnach („sty”, „lut” … „gru”; czytnik pełne nazwy). **„Dzień”:** kafelki 1…N w 6 kolumnach — N z wybranego miesiąca (luty 29), bez miesiąca 31. Wybrane w roli *wybrane* z ✓. Przy ustawionej dacie oba wybrane od początku. **„Zapisz urodziny”** — przycisk z wargą przyklejony do dołu arkusza; wyłączony bez obu wyborów i bez zmiany. *Tylko przy ustawionej dacie:* przycisk tekstowy **„Usuń datę”** → #R13. Arkusz rośnie do pełnej wysokości i przewija się w środku | arkusz · kafelki · przyciski | dotknięcie = wybierz; zmiana miesiąca, w którym wybranego dnia nie ma → dzień odznaczony i pod dniami „Ten miesiąc nie ma 31. dnia — wybierz dzień.” | ustawiona data albo nic | miesiąc i dzień oba albo żaden; 29 lutego tak, 31 kwietnia nie | warunek 6 · [[data-model]] → `persons` · stara: dwie listy rozwijane, „Wyczyść”, luty 29, zmiana miesiąca przycinała dzień → tu bez cichej zmiany (R-e) |
| R12 | **Arkusz „Popraw osobę”** — „Imię” (aktywne, kursor na końcu), „Nazwisko · można zostawić puste”, oba z wielką pierwszą literą. **Gdy nowe imię i nazwisko ma już inna osoba, a ta nie ma ksywki:** zdanie (waga 700) „Taka osoba już jest: Testyna Wymyślińska (ostatnio 2026-11-03).” i pole „Ksywka — żeby ich odróżnić”; zapis wymaga ksywki. **„Zapisz zmiany”** — przycisk z wargą, wyłączony bez zmiany, przy pustym imieniu i przy brakującej ksywce | arkusz · pola | klawiatura tekstowa; „Dalej” → nazwisko → (ksywka) → „Gotowe” = zapisz | imię i nazwisko osoby | imię niepuste po obcięciu; puste nazwisko = brak; nowy bliźniak wymaga ksywki. **Pole, którego nie ruszono, zostaje co do znaku** (także spacje z importu), a „Zapisz zmiany” liczy zmianę z tym samym założeniem — odstępstwo `dev` 2, przyjęte w przeglądzie `ui` 2026-12-17: inaczej obcięcie spacji przepisałoby rekord, którego autor nie zmieniał (jak nazwa spotkania przy poprawce — [[data-model]]) | warunek 4 · stara: okno z dwoma polami, ostrzeżenie bez blokady → tu blokada jak [[nowe-spotkanie]] #15 (R-c) |
| R13 | **Okna usunięcia** (przyciski tekstowe „Zostaw” · „Usuń”, „Usuń” w akcencie — P-e): **ksywka** — „Usunąć ksywkę „Zmyślka”?” · „Osoba zostaje.” (przy ostatniej ksywce, gdy ktoś inny ma to samo imię i nazwisko — z ksywką czy bez: „Bez niej „Testyna Wymyślińska” będzie wyglądać tak samo jak druga osoba o tym imieniu.” — odstępstwo `dev` 8, przyjęte w przeglądzie `ui` 2026-12-17: reguła dodania osoby wymaga ksywki od każdego, kto ma cudze imię i nazwisko, niezależnie od ksywki tamtej osoby — [[data-model]] → *Rules*; okno ostrzega, nie blokuje) · **urodziny** — „Usunąć urodziny?” · „Data 14 marca zniknie. Osoba zostaje.” · **osoba** (O1 = b) — „Usunąć osobę?” · zdanie mówi tylko o tym, co jest: „Testyna Wymyślińska zniknie z dziennika razem z ksywkami i urodzinami.”, z jedną ksywką „… razem z ksywką”, bez ksywek „… razem z urodzinami.”, bez obu „Testyna Wymyślińska zniknie z dziennika.” (odstępstwo `dev` 5, przyjęte w przeglądzie `ui` 2026-12-17: osoba dodana przez pomyłkę zwykle nie ma ani ksywki, ani daty). Osoba z łączami — „Tej osoby nie da się usunąć” · „Jest w 15 spotkaniach, w parze i w grupie. Usunąć można tylko osobę, której nigdzie nie ma.” z „OK” · **para** (ISSUE-013) — „Rozłączyć parę?” · „Testyna Wymyślińska i Przykładek Wymyślny nie będą już parą. Obie osoby i ich spotkania zostają.”, przyciski „Zostaw” · „Rozłącz” | okno | „Usuń” → arkusz znika, pasek #R14 z „Cofnij”; „Rozłącz” → pasek #R14 z „Cofnij” | — | — | warunki 5, 6, 8 · [[ISSUE-013-pairs-groups]] warunek 2 · P-i [[spotkanie]] · stara: „Unlink partner? You can re-link them at any time.” |
| R14 | **Pasek komunikatu** od dołu: „Zapisano zmiany.” · „Zapisano ksywkę.” · „Zapisano urodziny.” · „Ksywka jest teraz pierwsza.” (4 s, bez działania) · „Usunięto ksywkę.” · „Usunięto urodziny.” + **„Cofnij”** (4 s; przy czytniku i dłuższym „Czasie na działanie” nie znika sam) → „Przywrócono ksywkę.” / „Przywrócono urodziny.” (2 s). **ISSUE-013:** „Połączono w parę: Przykładek Wymyślny.” + „Cofnij” → „Cofnięto połączenie.” · „Rozłączono parę.” + „Cofnij” → „Przywrócono parę.” · „Zapisano grupy.” + „Cofnij” → „Przywrócono grupy.” Imiona tylko w mianowniku ([[grupa]] G-g). **Nieudane „Cofnij” połączenia:** „Nie udało się cofnąć połączenia. Parę rozłączysz przyciskiem „Rozłącz parę”.” — odstępstwo `dev` 8, przyjęte w przeglądzie `ui` 2026-12-17: po nieudanym cofnięciu para po prostu jest, nic nie zginęło, więc wskazanie kopii byłoby złą radą. Reguły: [[spotkanie]] #P8 | pasek | „Cofnij” = ksywka wraca na swoje miejsce / data wraca / para wraca z tym samym `id` i `linked_at` albo znika / członkostwa wracają z kolejnością | — | — | warunki 5, 6 · [[ISSUE-013-pairs-groups]] warunki 1, 2, 4 · ADR-022 Grobinga |
| R15 | **Arkusz „Połącz w parę”** (ISSUE-013) — kontekst: imię i nazwisko osoby. **„Najczęściej razem”** (etykieta, tekst pomocniczy 700): do 5 osób bez pary (poza tą), z którymi ta osoba ma najwięcej wspólnych spotkań (remis — świeższe wspólne spotkanie pierwsze; tylko z co najmniej jednym wspólnym), jako wiersze 56 dp: kółko z inicjałem, „Imię Nazwisko” (etykieta bliźniaka jak [[lista-osob]] #LO6), dopisek „34 spotkania razem”. **Pole „Szukaj: imię, nazwisko albo ksywka”** — reguły [[lista-osob]] #LO4; z tekstem zamiast „Najczęściej razem” wyniki alfabetycznie (wiersz jak #LO6, bez trzeciej linii). **Osoba, która już jest w parze,** stoi w wynikach bez działania: dopisek „w parze: Zmyślan Testowy” (tekst pomocniczy), bez ›, czytnik „…, jest już w parze”. Bez wyników: „Nikt nie pasuje do „xyz”. Nową osobę dodasz na liście osób.” **Bez przycisku zapisu:** dotknięcie kandydata łączy. **Według zbudowanego ekranu** (przegląd `ui` 2026-12-17): wiersze kandydatów i wyników to wiersz #LO6, **64 dp**, nie 56 dp (odstępstwo `dev` 5 — jeden widżet osoby na liście, w grupie i tutaj); **bez wpisywania pole stoi pod „Najczęściej razem”, przyklejone do dołu arkusza, a z pierwszą literą przechodzi na górę, pod imię osoby**, wyniki pod nim; klawiatura zostaje (odstępstwo `dev` 3, jak w makiecie — wyniki stoją nad klawiaturą, nie pod nią) | arkusz · wiersze · pole | pole nieaktywne na starcie; **aktywne od razu, gdy „Najczęściej razem” jest puste**. Dotknięcie kandydata → zapis, arkusz znika, pasek #R14 z „Cofnij” | — | kandydat: nie ta osoba, nie w parze (reguła starej) | [[ISSUE-013-pairs-groups]] warunek 1 · stara: okno z szukaniem wśród osób bez pary, potem pytanie o tematy (→ O1) · „Najczęściej razem”: decyzja R-i |
| R16 | **Arkusz „Grupy”** (ISSUE-013) — kontekst: imię i nazwisko osoby. Wszystkie grupy alfabetycznie jako **kafelki wyboru** z kółkiem 28 dp z białą ikoną grupy i nazwą; grupy tej osoby w roli *wybrane* z ✓. **Dotknięcie przełącza;** odznaczony zostaje na miejscu (jak [[grupa]] #G9, G-c). **Pod spodem, przyklejone do dołu:** zdanie tekstem pomocniczym „Dołączy do 1 grupy · odejdzie z 1” (tylko przy zmianie) i **„Zapisz grupy”** — przycisk z wargą, wyłączony bez zmiany. **Bez grup w dzienniku:** „Jeszcze nie ma grup. Założysz je w „Osoby” → „Grupy”.” bez przycisku. Czytnik przy kafelku zmienionym w arkuszu: „Planszówkowicze, odejdzie po zapisie” / „…, dołączy po zapisie” (odstępstwo `dev` 6, przyjęte w przeglądzie `ui` 2026-12-17 — jak [[grupa]] #G9) | arkusz · kafelki · przycisk | „Zapisz grupy” → arkusz znika, pasek #R14 z „Cofnij”. Osoba dochodzi **na koniec** każdej grupy | grupy osoby | — | [[ISSUE-013-pairs-groups]] warunek 4 · stara: pola wyboru wszystkich grup, zmiana od razu, bez cofania · O3 |

## States
| Stan | Co widać |
|---|---|
| pusty | n/a — ekran zawsze pokazuje istniejącą osobę. **Osoba „pusta”** (nowa, bez spotkań, ksywek i urodzin): R2, R2a, „Jeszcze bez spotkań.”, „Urodziny · nie wpisane · Dodaj”, „Bez ksywki. + Dopisz ksywkę”; od ISSUE-013 także „Bez pary. Połącz w parę” i „W żadnej grupie. Zmień grupy” (do ISSUE-013 — bez R7, R8) |
| typowy | „Testyna Wymyślińska”, „34 spotkania · od 2009 / ostatnio 2026-11-03 · miesiąc temu”, „Urodziny · 14 marca · za 87 dni”, dwie ksywki (pierwsza z dopiskiem), para, dwie grupy |
| skrajny | **bliźniak bez ksywki:** panel R3 pod R2a · **długie imię i nazwisko:** nagłówek w kilku liniach · **bez nazwiska:** samo imię, inicjał z imienia · **10 ksywek:** wiersze (K2) albo kafelki w kilku rzędach (K1) · **800 spotkań:** „800 spotkań · od 2006” · **dziś urodziny:** „14 marca · dziś” · **29 lutego w roku nieprzestępnym:** dopisek liczy do 1 marca, jak stara (dzień obchodzenia ustali ISSUE-021) · **osoba tylko w zaplanowanym spotkaniu:** „1 spotkanie · od 2027”, bez linii „ostatnio” · **10 grup:** 10 wierszy · **ISSUE-013 — „Najczęściej razem” puste** (osoba bez spotkań albo wszyscy jej współuczestnicy są w parach): bez etykiety, pole aktywne od razu · **wszyscy w parach:** każdy wynik szukania bez działania, z dopiskiem „w parze: …” · **arkusz #R16 przy 40 grupach:** kafelki w wielu rzędach, arkusz przewija się w środku, „Zapisz grupy” zostaje widoczny · **tekst 200 %:** nagłówek łamie się, wiersze rosną, dopisek „pierwsza · na kafelkach” schodzi pod ksywkę, w arkuszu urodzin kafelki w 4, potem 3 kolumnach, dni przewijają się w środku, a „Zapisz urodziny” zostaje widoczny; „Popraw” z ikoną, dopóki się mieści — słowo zostaje zawsze (przegląd `ui` 2026-12-17: przy 360 dp i 200 % mieści się z ikoną) |
| zapis w toku | przyciski arkusza nieaktywne, bez wskaźnika; pole zostaje, tylko do odczytu (jak [[spotkanie]] → *States*, zapis notatki) |
| błąd | osoby już nie ma → powrót na listę · błąd odczytu: „Nie udało się odczytać osoby.” w kolorze błędu · nieudany zapis w arkuszu: arkusz zostaje z tym, co wpisane, pod przyciskiem w kolorze błędu „Nie zapisano. Spróbuj jeszcze raz.” (czytnik ogłasza) · nieudane usunięcie: arkusz zostaje, „Nie usunięto. Spróbuj jeszcze raz.” · nieudane „Cofnij”: „Nie udało się przywrócić. Jest w kopii: ⋮ → Odtwórz z kopii.” z „OK” |
| tryb ciemny | role z [[style]] w wartościach ciemnych; arkusze w kolorze tła, od ekranu odcina je przyciemnienie |
| tryb pokazywania (ISSUE-020) | bez „Popraw”, ⋮, R2a, R3, „Dodaj” przy urodzinach, „Dopisz ksywkę”; arkusze się nie otwierają. **Czy widać ksywki** — do ISSUE-020 (bywają prywatnymi żartami, jak notatki — [[PROJECT_BRIEF]] §3c) |

## Sketch
```
┌──────────────────────────────────┐   arkusz „Urodziny”
│ ←                ✎ Popraw    ⋮  │   ┌──────────────────────────────────┐
│ ╭──╮ Testyna                     │   │ (osoba, przyciemniona)           │
│ │T │ Wymyślińska                 │   │ ╭──────────────────────────────╮ │
│ ╰──╯                             │   │ │            ───               │ │
│ ⓘ Do przejścia wpisuj i poprawiaj│   │ │ Urodziny                   ✕ │ │
│   wszystko w starej aplikacji. … │   │ │ Testyna Wymyślińska          │ │
│ ┌──────────────────────────────┐ │   │ │ Miesiąc                      │ │
│ │ⓘ Jest druga osoba „Testyna   │ │   │ │ [sty][lut][mar✓][kwi][maj][cze]│
│ │Wymyślińska”, też bez ksywki. │ │   │ │ [lip][sie][wrz][paź][lis][gru]│
│ │Dopisz ksywkę    Pokaż drugą  │ │   │ │ Dzień                        │ │
│ └──────────────────────────────┘ │   │ │ [ 1][ 2][ 3][ 4][ 5][ 6]     │ │
│ 📅 34 spotkania · od 2009      › │   │ │ [ 7][ 8][ 9][10][11][12]     │ │
│    ostatnio 2026-11-03 · miesią… │   │ │ [13][14✓][15][16][17][18]    │ │
│ 🎂 Urodziny                      │   │ │ …                  [31]      │ │
│    14 marca · za 87 dni          │   │ │ 🗑 Usuń datę                  │ │
│ Ksywki                           │   │ │ [     ZAPISZ URODZINY      ] │ │
│ Zmyślka     pierwsza · na kafel… │   │ ╰──────────────────────────────╯ │
│ Testka                           │   └──────────────────────────────────┘
│ + Dopisz ksywkę                  │
│ Para                             │
│ (P) Przykładek Wymyślny        › │
│ ⊘ Rozłącz parę                   │
│ Grupy                            │
│ (♟) Planszówkowicze · 8 osób   › │
│ 👥+ Zmień grupy                  │
└──────────────────────────────────┘
```
(Panel R3 i druga ksywka naraz się nie zdarzą — na szkicu razem, żeby pokazać oba. „Rozłącz parę”, › przy grupie i „Zmień grupy” —
od ISSUE-013.)

```
arkusz „Połącz w parę” (#R15)          arkusz „Grupy” (#R16)
╭──────────────────────────────╮       ╭──────────────────────────────╮
│            ───               │       │            ───               │
│ Połącz w parę              ✕ │       │ Grupy                      ✕ │
│ Testyna Wymyślińska          │       │ Testyna Wymyślińska          │
│ Najczęściej razem            │       │ [(♟)Działkowicze ]           │
│ (P) Przykładek Wymyślny      │       │ [(♟)Planszówkowicze ✓]       │
│     34 spotkania razem       │       │ [(♟)Wymyślona drużyna ✓]     │
│ (Z) Zmyślan Testowy          │       │                              │
│     12 spotkań razem         │       │ Dołączy do 1 grupy           │
│ ┌──────────────────────────┐ │       │ [       ZAPISZ GRUPY       ] │
│ │🔍 Szukaj: imię, nazwisko…│ │       ╰──────────────────────────────╯
│ └──────────────────────────┘ │
╰──────────────────────────────╯
```

## Taps
Ekran do oglądania z drobnymi wpisami. Stara: wejście z zakładki „Osoby”, sekcje po kolei, ksywki na samym dole (pod tematami i parą).

| Działanie | Stara | Ten ekran |
|---|---|---|
| ustawienie urodzin | 6 · 0: „Birthday” · lista miesięcy · miesiąc · lista dni · dzień · „Save” | **4 · 0:** „Urodziny” · miesiąc · dzień · „Zapisz urodziny” |
| dopisanie ksywki | 2 · 1 + przewinięcie na dół: pole · tekst · „Add” | **2 · 1:** „Dopisz ksywkę” · tekst · „Zapisz ksywkę” (przy bliźniaku z R3 — od razu na górze) |
| poprawka ksywki (literówka) | 3 · 1: „✕” · pole · tekst od nowa · „Add” — i ksywka trafia na koniec | **K2: 2 · 1:** ksywka · zmiana · „Zapisz ksywkę” — miejsce zostaje · K1: jak stara, plus okno usunięcia (4 · 1) |
| ksywka na pierwsze miejsce | nie da się (usuń i dopisz pozostałe od nowa) | **K2: 2:** ksywka · „Ustaw jako pierwszą” · K1: nie da się |
| poprawka imienia lub nazwiska | 3 · 1: ołówek · pole · zmiana · „Save” | **3 · 1:** „Popraw” · pole · zmiana · „Zapisz zmiany” (imię aktywne od razu: 2 · 1) |
| usunięcie ksywki | 1: „✕”, bez pytania i cofnięcia | K2: 3 (ksywka · „Usuń ksywkę” · „Usuń”) · K1: 2 („✕” · „Usuń”); cofnięcie +1 |
| spotkanie → osoba | — (stara: uczestnik nie prowadził do osoby) | **1** (#P4, O2 = ten ekran); stamtąd jej spotkania +1 (#R4) |
| połączenie w parę (ISSUE-013) | 3 + przewinięcie na dół: „Link as couple” · osoba z listy (albo szukanie: +1 · 1) · pytanie o tematy | **2:** „Połącz w parę” · osoba z „Najczęściej razem”; przez szukanie 3 · 1 (pole · kilka liter · osoba). Bez pytania o tematy (O1) |
| rozłączenie pary (ISSUE-013) | 2 + przewinięcie: „Unlink” · „Unlink” (+ okno tematów, gdy są tematy z czasu pary) | **2:** „Rozłącz parę” · „Rozłącz”; cofnięcie +1 |
| dołączenie do grupy (ISSUE-013) | 1 + przewinięcie: pole wyboru (zapis od razu) | **3:** „Zmień grupy” · kafelek · „Zapisz grupy” — krok więcej za podsumowanie i „Cofnij” (G-d) |
| wyjście z grupy (ISSUE-013) | 1 + przewinięcie: odznaczenie, bez pytania i cofania | **3:** „Zmień grupy” · kafelek · „Zapisz grupy”; cofnięcie +1 |
| osoba → grupa (ISSUE-013) | — (stara: grupy na osobie tylko jako pola wyboru) | **1:** wiersz grupy |

## Style rules applied
- **Bez nowych ról.** Tło, tekst, tekst pomocniczy (etykiety, dopiski, R2a), akcent (nagłówki sekcji, „Popraw”, przyciski tekstowe, ›),
  powierzchnia (panel R3, pola), kolory osób (kółka), *wybrane / na wybranym / obrys wybranego* (kafelki miesiąca i dnia — „niebieski to
  wybór”, z ✓), przycisk z wargą (zapis w arkuszach; wyłączony — *nieaktywne*), pasek komunikatu (R14), menu ⋮ (wyjątek od płaskości).
- **Kafelek wyboru** w arkuszu urodzin: kształt z [[style]] → *Spacing and shapes* (promień 14, 44 dp wysokości, cel 48 dp, krawędź i warga
  kafelka); szerokość z siatki (6 kolumn po ok. 51 dp przy 360 dp ekranu, odstęp 4 dp). Bez kółka, tekst wyśrodkowany.
- **Panel R3 w roli powierzchni, nie uwagi** — jak [[lista-osob]] LO-b.
- **Kółko 56 dp w nagłówku** to nowy rozmiar tej samej roli (kolory osób, biały inicjał ≥ 4,5:1 — [[style]] → *Roles described now*).
- **Zielony napis pod nakładką — dwie decyzje z przeglądu `ui` 2026-12-17** (bez nowych wartości; to samo na [[lista-osob]]): (1) **przyciski
  panelu R3 stoją na licu tła** — wprost na powierzchni panelu zielony napis pod nakładką przycisku tekstowego (akcent 6 %) miał w jasnym
  4,26; na licu tła ma 4,56 jak każdy przycisk tekstowy, a samo lico na panelu (1,07 · 1,14) jest dekoracją; mniejsza nakładka nie pomagała
  (2 % → 4,48). (2) **Wiersz R5 bez daty ma nakładkę przycisku tekstowego**, nie wierszy — pod nakładką wierszy (tekst 6 %) zielone „Dodaj”
  miało 4,45, z rozbłyskiem 4,02.
- **Pomiar 2026-12-17, przegląd `ui` przed stopem #2** (wartości z `theme.dart` po poprawkach `dev`, wzór WCAG 2.2, skrypt poza repo;
  nakładka zmieszana z kolorem pod nią przy kryciu 6 % — 8-bitowo 15/255 daje 4,57 jak w [[style]]). Rozbłysk przycisków tekstowych liczony
  jak w [[style]] → *Measurement* — bez niego; wiersze — z nim:

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| tekst / tło | nagłówek R2, „34 spotkania · od 2009”, data urodzin, ksywki, para, grupy, zdanie R-e, napis niewybranego kafelka | 11,84 | 15,42 | 4,5 | ✅ |
| tekst / tło + dotyk 6 % · + rozbłysk | wiersze R4, R6, R7 pod palcem albo z fokusem | 10,67 · 9,64 | 13,25 · 11,19 | 4,5 | ✅ |
| tekst / powierzchnia | zdanie panelu R3; ikona `info_rounded` w panelu (element) | 11,02 | 13,51 | 4,5 | ✅ |
| tekst pomocniczy / tło | R2a, etykieta „Urodziny”, dopiski, „Miesiąc” i „Dzień”, kontekst arkusza; ikony R4, R5, ›, ✎ (element) | 5,63 | 8,50 | 4,5 | ✅ |
| tekst pomocniczy / tło + dotyk 6 % · + rozbłysk | dopiski, ✎ i › w wierszach pod palcem | 5,07 · 4,58 | 7,30 · 6,17 | 4,5 | ✅ |
| tekst pomocniczy / tło + akcent 6 % · + rozbłysk | „Urodziny”, „nie wpisane” w R5 bez daty | 5,19 · 4,81 | 7,70 · 6,92 | 4,5 | ✅ |
| akcent / tło · + nakładka 6 % · kursor 4 % | nagłówki sekcji, „Popraw”, „Dopisz ksywkę”, „Usuń datę”, „Ustaw jako pierwszą”, „Usuń ksywkę”, przyciski okien w jasnym, przyciski R3 na licu tła, „Dodaj” w R5 z nakładką akcentu | 4,94 · 4,56 · 4,68 | 7,80 · 7,08 · 7,33 | 4,5 | ✅ |
| akcent / powierzchnia + nakładka 6 % | przyciski okien w ciemnym (okno w ciemnym = powierzchnia) | — | 6,16 ([[style]]) | 4,5 | ✅ |
| (odrzucone w przeglądzie) akcent / powierzchnia + nakładka 6 % | przyciski R3 wprost na panelu | 4,26 | 6,14 | 4,5 | ❌ → lico tła |
| (odrzucone w przeglądzie) akcent / tło + nakładka wierszy 6 % · + rozbłysk | „Dodaj” w R5 z nakładką wierszy | 4,45 · 4,02 | 6,71 · 5,66 | 4,5 | ❌ → nakładka akcentu |
| na wybranym / wybrane | kafelki miesiąca i dnia (#R11) | 7,69 | 11,37 | 4,5 | ✅ |
| obrys wybranego / wybrane (element) | ✓ 14 dp w kafelku siatki | 3,07 | 5,75 | 3 | ✅ najciaśniej |
| obrys wybranego / tło (element) | krawędź i warga wybranego kafelka | 3,57 | 7,30 | 3 | ✅ |
| biały inicjał / kolor osoby | kółko 56 dp (26 sp) w R2, 28 dp przy parze; biała ikona grupy (element); kolory te same w obu trybach | 4,64–6,05 | 4,64–6,05 | 4,5 | ✅ |
| lico tła / powierzchnia | lico przycisków R3 na panelu | 1,07 | 1,14 | — | dekoracja |

Pasek R14 — pomiar w [[spotkanie]] → *Style rules applied* (najciaśniej „Cofnij” pod nakładką i rozbłyskiem 4,90 · 5,28). Przelicz przy każdej
zmianie palety.
- Cele: wiersze R4–R7 ≥ 56 dp, wiersz ksywki (K2) 48 dp, ✕ na kafelku ksywki (K1) 48 dp, kafelki w arkuszu urodzin 48 dp, przyciski
  tekstowe 48 dp. Wiersze grup (R8) nie są celem — **od ISSUE-013 są: ≥ 56 dp**, jak wiersz pary; wiersze #R15 64 dp (wiersz #LO6, przegląd `ui` 2026-12-17), kafelki #R16 48 dp.
- **ISSUE-013 bez nowych ról:** #R15 — wiersze jak #R7 i [[lista-osob]] #LO6, pole szukania; wiersz osoby w parze to zwykły tekst
  i tekst pomocniczy bez nakładki (nie jest celem, więc nie ma stanu dotyku). #R16 — kafelek wyboru z kółkiem jak [[nowe-spotkanie]] #4
  (pomiar w #R11 i [[nowe-spotkanie]]), biała ikona na kolorze grupy (pomiar wyżej). „Rozłącz parę”, „Połącz w parę”, „Zmień grupy” —
  przyciski tekstowe w akcencie (pomiar wyżej: 4,94 · 4,56 · 4,68).

## Criteria → element
| Warunek [[ISSUE-012-persons]] | Element | Jak widać spełnienie |
|---|---|---|
| 2 szczegóły osoby | R2, R4–R8 | imię, nazwisko, ksywki w kolejności, urodziny po polsku, liczba spotkań z przejściem do nich; czytelne stany pustej osoby |
| 4 poprawka imienia i nazwiska | R1, R12, R14 | zapis tylko po zmianie; nowy bliźniak wymaga ksywki |
| 5 ksywki | R6, R10, R13, R14 | dopisanie na koniec, powtórzenie zatrzymane zdaniem, usunięcie z oknem i „Cofnij”, (K2) poprawka i pierwsza |
| 6 urodziny | R5, R11, R13, R14 | miesiąc i dzień, luty 29, bez 31 kwietnia, usunięcie daty z „Cofnij” |
| 7 bliźniacy bez ksywki | R3, R12, R13 (zdanie przy usuwaniu ostatniej ksywki) | panel prowadzi do dopisania |
| 8 usuwanie osoby | R1 ⋮, *Open* O1 | według rozstrzygnięcia |
| 9 ponowny import | R2a | autor widzi, że zmiana tutaj zatrzyma wczytanie kopii |
| 11 wygląd i dostępność | *Style rules applied*, *States*, R5 (czytnik), R14 (czas) | — |

| Warunek [[ISSUE-013-pairs-groups]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 łączenie pary | R7, R15, R14 | kandydaci bez pary, z „Najczęściej razem” i szukaniem; osoba w parze widoczna, ale bez działania |
| 2 rozłączenie pary | R7, R13, R14 | okno mówi, że osoby i spotkania zostają; „Cofnij” przywraca parę |
| 4 członkowie grupy | R8, R16, R14 | z osoby do wielu grup naraz; odchodzące widoczne do zapisu; „Cofnij” |
| 6 gdzie to widać | R7, R8 | para i grupy z akcjami; grupa prowadzi do [[grupa]] |
| 7 ponowny import | R2a | jak w ISSUE-012 |
| 9 wygląd i dostępność | *Style rules applied*, *States*, R15 (czytnik), R14 (czas) | — |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| R-a | „od 2009” i „ostatnio … · miesiąc temu” przy spotkaniach; „za 87 dni” przy urodzinach | Ekran osoby to wspomnienie i przypomnienie: jak długo się znacie, kiedy się widzieliście, kiedy złożyć życzenia (sygnał 3 z §1). Stara pokazywała samą liczbę i samą datę | autor uzna za szum |
| R-b | Przypomnienie do przejścia (S5) także tutaj | Osoby i ich urodziny to pierwsze, co autor zechce tu poprawić — a do ISSUE-023 każda zmiana zatrzyma import; S5 jest tylko na starcie, który przy wejściu z listy osób dawno odjechał | autor ani razu nie zmieni tu niczego przed przejściem |
| R-c | Nowy bliźniak przy poprawce imienia wymaga ksywki (stara tylko ostrzegała) | Ta sama reguła co przy nowej osobie ([[nowe-spotkanie]] #15, [[data-model]] → *Rules*); poprawka nie może obejść tego, czego pilnuje dodanie | autor ma powód zostawić dwie jednakowe osoby |
| R-d | Arkusze ksywki, urodzin i poprawki zamykają się bez pytania | W środku jest kilka liter albo dwa dotknięcia; okno „Odrzucić?” jest dla notatki ([[spotkanie]] #P15), która bywa długa | autor straci wpisaną ksywkę i będzie zły |
| R-e | Zmiana miesiąca na krótszy odznacza dzień ze zdaniem, zamiast cicho przyciąć (stara: 31 → 30) | Urodziny to fakt: cicha zmiana dnia zapisałaby datę, której autor nie wybrał | — |
| R-f | Usunięcie ksywki i daty urodzin z oknem i „Cofnij”, jak notatki i spotkania | Jeden wzór usuwania w aplikacji (P-i, D3 = U1); ksywka bywa jedynym, co odróżnia bliźniaków, a datę urodzin trudno odtworzyć z pamięci | autor uzna okno za przeszkodę przy drobnych danych — wtedy samo „Cofnij” |
| R-g | Grupy bez dotykania, para z › do drugiej osoby — **do ISSUE-013**, potem R-h | Ekranu grupy nie ma (ISSUE-013); para to osoba, więc jej ekran już jest | autor dotyka grupy i nic się nie dzieje — wtedy ISSUE-013 |
| R-h | Sekcje „Para” i „Grupy” zawsze widoczne, ze stanem („Bez pary.”, „W żadnej grupie.”) i akcją pod spodem; grupy prowadzą do [[grupa]] | Ten sam wzór co ksywki („Bez ksywki. + Dopisz ksywkę”): każda rzecz, którą da się zapisać o osobie, ma tu swoje miejsce, a akcja stoi tam, gdzie jej szukasz. Stara też zawsze pokazywała „Link as couple” | ekran osoby bez pary i grup za długi przy 200 % — wtedy akcje do ⋮ |
| R-i | „Najczęściej razem” w arkuszu pary; dotknięcie kandydata łączy od razu, bez przycisku zapisu i bez okna | Druga osoba pary to prawie zawsze ktoś, z kim ta osoba bywa na spotkaniach — wtedy połączenie to 2 dotknięcia, bez wpisywania. Łączenie niczego nie usuwa, a pomyłkę cofa „Cofnij” | autor łączy pary osób bez wspólnych spotkań — wtedy pole aktywne od razu |
| R-j | W wynikach szukania pary osoba w parze stoi bez działania, z dopiskiem, z kim jest | Stara ją chowała; autor, który jej szuka, nie wiedziałby, dlaczego jej nie ma. Dopisek mówi, co zrobić: najpierw rozłączyć tamtą parę | — |

## Open
**Przegląd `ui` 2026-12-17 (przed stopem #2 [[ISSUE-013-pairs-groups]]):** odstępstwa `dev` 3, 5, 6 i 8 przyjęte i wpisane wyżej (#R15,
#R16, #R14, *Style rules applied*); 9 (zapis zwraca cały wiersz pary) i 10 (wymyślona kopia) — przyjęte bez wpisu, nie dotyczą ekranu.
Pomiar: bez nowych par ról — wiersz osoby w parze w #R15 to tekst / tło 11,84 · 15,42 i tekst pomocniczy / tło 5,63 · 8,50, bez nakładki;
arkusze mają lico tła.

**Rozstrzygnięte na stopie #1 [[ISSUE-013-pairs-groups]] (2026-12-17) — było `⚠️ OPEN`:** autor przyjął rekomendacje (O1 = a, O2 = GR-a, O3 = S-a, O4 jak niżej, O5 = odmowa, O6 = płaska). Lista zostaje jako zapis wariantów odrzuconych; jedna dla [[osoba]], [[grupa]], [[lista-grup]] i [[lista-osob]]:

- **O1 — tematy przy łączeniu i rozłączeniu pary** (decyzja autora: zakres). **(a) rekomendacja — nie tutaj, w ISSUE-015:** #R15 łączy bez
  pytania o tematy, a okno #R13 rozłącza bez ich podziału; tematów nowa aplikacja jeszcze nigdzie nie pokazuje, a do ISSUE-023 pary
  i tak zmieniasz w starej. ISSUE-015 dokłada pytanie i podział razem z ekranem tematów. **(b) tutaj:** po „Rozłącz” drugie okno z tematami
  z czasu pary (osoba A · wspólny · osoba B · usuń, jak stara) — wymaga najpierw rozstrzygnięcia, czy temat pary to dwie kopie, czy jeden
  wspólny; `ui` go nie projektuje, dopóki (b) nie zostanie wybrane.
- **O2 — gdzie żyją grupy.** **GR-a (rekomendacja): wiersz „Grupy” na liście osób** ([[lista-osob]] #LO2a) → [[lista-grup]] → [[grupa]].
  **GR-b:** przełącznik „Osoby | Grupy” na górze listy osób. **GR-c:** bez listy grup — grupa tylko przez osobę (#R8). Szczegóły
  i koszty: [[lista-grup]] → *Open*.
- **O3 — skąd zmienia się skład.** **S-a (rekomendacja): z obu stron** — „Zmień skład” na [[grupa]] (#G9: wiele osób naraz, z szukaniem)
  i „Zmień grupy” tutaj (#R16: wiele grup naraz); oba z podsumowaniem, „Zapisz” i „Cofnij”. **S-b:** tylko z [[grupa]] — z osoby do grupy
  jedno dotknięcie, potem tam. **S-c: jak stara** — kafelki grup na ekranie osoby zapisują się od razu, każde dotknięcie z paskiem
  „Cofnij” (1 dotknięcie zamiast 3, ale każde to osobny zapis, a odznaczenie przez pomyłkę zabiera osobę z grupy).
- **O4 — zabezpieczenia.** **Rekomendacja:** rozłączenie pary i usunięcie grupy — okno, potem „Cofnij” 4 s (wzór aplikacji); skład
  i połączenie — bez okna, z „Cofnij”, bo arkusz z podsumowaniem „odejdzie 1” już jest krokiem potwierdzenia ([[grupa]] G-d). **Druga
  opcja:** okno także przy zapisie składu, który kogoś zabiera.
- **O5 — powtórzona nazwa grupy.** **Rekomendacja: odmowa** — pod polem „Taka grupa już jest.” (bez wielkości liter i polskich znaków), jak
  powtórzona ksywka (#R10); na „Nowym spotkaniu” dwie grupy o jednej nazwie wyglądałyby tak samo. **Druga:** ostrzeżenie, zapis dozwolony.
  **Trzecia: jak stara** — bez sprawdzania. Grupy z importu o tej samej nazwie (jeśli są) zostają nietknięte.
- **O6 — lista osób po grupach** (stara: sekcje grup i „bez grupy”). **Rekomendacja: zostaje płaska** — alfabet z suwakiem znajduje osobę
  szybciej, a sekcje powtarzały osobę w każdej jej grupie; grupy mają własną listę (O2). **Druga:** sekcje grup nad alfabetem, jak stara.

**Przegląd `ui` 2026-12-17 (przed stopem #2 [[ISSUE-012-persons]]):** odstępstwa `dev` 1, 2, 3, 5, 6, 8 i 9 przyjęte i wpisane wyżej
(#R6, #R12, *Navigation*, #R13, #R3, #R2a); 7 (odmowa importu po dodaniu osoby komunikatem o wpisie spoza kopii) przyjęte bez wpisu —
to komunikat importera, nie tego ekranu, a zdanie #R2a zostaje prawdziwe. › przy urodzinach (#R5), ikona przy „Ustaw jako pierwszą”
(#R10) i „Popraw” przy 200 % (*States*) — według zbudowanego ekranu. Po poprawkach `dev` z przeglądu (ten sam dzień, zrzuty 41, 42, 44):
przyciski R3 na licu tła, nakładka akcentu w R5 bez daty, kolumna 40 dp w R8, „razem z ksywką” i „Jest jeszcze 5 osób” — sprawdzone; pomiar
w *Style rules applied*.

**Stop #1 [[ISSUE-012-persons]], 2026-12-17 („Róbmy jak rekomendujesz”): O1 = (b), O2 = ekran osoby (i E-b na starcie), O4 = K2,
O5 = G1, O6 = „wszystko”.** Budujemy rekomendowane; pozostałe warianty niżej zostają jako zapis. Rozważane:

- **O1 — usuwanie osoby** (decyzja autora). **(a) nie w tym zadaniu:** bez ⋮; osobę usuwa się w starej, a import ją przeniesie.
  **(b) tylko osoba, która nigdzie nie jest wpisana** (bez spotkań, pary, grup i tematów — np. pomyłka przy dodawaniu z listy): ⋮ → „Usuń
  osobę” → okno „Usunąć osobę?” · „Testyna Wymyślińska zniknie z dziennika razem z ksywkami i urodzinami.”; osoba z łączami → okno „Tej osoby
  nie da się usunąć” · „Jest w 34 spotkaniach i 2 grupach. Usunąć można tylko osobę, której nigdzie nie ma.” z „OK”. **(c) jak stara:** okno
  „Usunąć osobę?” · „Testyna Wymyślińska zniknie z dziennika, z 34 spotkań, z pary i z 2 grup. Spotkania zostają — bez niej.” (zdanie mówi
  tylko o tym, co jest). W (b) i (c) potem [[lista-osob]] z „Cofnij” (#LO10). **Zdanie `ui`:** (c) zmienia uczestników starych spotkań —
  historię, której nie odtworzysz bez kopii; (b) daje to, czego naprawdę brakuje (pomyłka).
- **O2 — osoba na szczegółach spotkania** ([[spotkanie]] #P4): **rekomendacja — ten ekran** (P-d: „ISSUE-012 zmieni cel dotknięcia”);
  lista spotkań z filtrem jest stąd o jedno dotknięcie (#R4). Druga opcja: zostaje jak jest. Wejście ze startu — [[lista-osob]] → *Open*.
- **O4 — ksywki.** **K2 (rekomendacja): wiersze z poprawianiem i „Ustaw jako pierwszą”** — literówkę poprawiasz bez utraty miejsca,
  a pierwsza ksywka jest etykietą na kafelkach („Testyna · Zmyślka”), więc jej wybór ma skutek. **K1: jak stara** — kafelki z ✕, tylko
  dopisanie i usunięcie; mniej kodu, poprawka = usuń i dopisz (ksywka ląduje na końcu).
- **O5 — para i grupy.** **G1 (rekomendacja): widać teraz, tylko do odczytu** — „wszystko, co dziś da się zapisać o osobie” obejmuje parę
  i grupy, a para prowadzi do drugiej osoby; zmiana w ISSUE-013. **G2: nic do ISSUE-013** — ekran krótszy, ale osoba bez śladu, że jest
  w parze.
- **O6 — przypomnienie S5** ([[ekran-startowy]], i R2a tutaj). **Rekomendacja:** „Do przejścia wpisuj i poprawiaj wszystko w starej
  aplikacji. Zmiana zrobiona tutaj zatrzyma następne wczytanie kopii.” — od ISSUE-011 zdanie o samych spotkaniach i tak nie obejmuje notatek.
  Druga opcja: wyliczenie „spotkania, notatki i osoby” (rośnie z każdym ekranem).
