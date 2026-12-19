---
screen: "Nowe spotkanie"
tasks: ["[[ISSUE-009-quick-add]]", "[[ISSUE-010-meeting-list]] (tryb poprawiania)", "[[ISSUE-012-persons]] (arkusz #15 wspólny z listą osób: ✕)", "[[ISSUE-014-activities]] (ikony aktywności i grup)", "[[ISSUE-015-topics]] (pytanie o tematy po zapisie — #13a)", "[[ISSUE-017-photos]] (zdjęcia — #11a)"]
journey-step: "PROJECT_BRIEF §3a, krok 1 (wieczorem dodaje spotkanie: kto, co, nazwa), krok 2 (kilka słów od razu) i od ISSUE-015 krok 3 (aplikacja pyta, co z otwartych tematów omówiono)"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/nowe-spotkanie/makieta-nowe-spotkanie.html, 2026-12-16 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1; prawdą jest ten plik) · ISSUE-015: file:///C:/Programowanie/Friendsheet/_prototypy/tematy/makieta-tematy.html (sekcja 3), 2026-12-18" · ISSUE-017: file:///C:/Programowanie/Friendsheet/_prototypy/zdjecia/makieta-zdjecia.html, 2026-12-19 (warianty O4: N-a / N-b)
updated: 2026-12-19
---

# Nowe spotkanie — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia. Prawdą o ekranie jest ten plik; makieta to podgląd.
> Punkt wyjścia: [[kierunki]] → *Version 9* (układ D, popiersia → do etapu 4 inicjał) i *H2* (droga autora: wpisywanie z palca, 11 · 7).
> Reguły ze starej aplikacji: [[ISSUE-009-quick-add]] → *Technical Notes*. Stałe teksty z twardą spacją po jednoliterowych słowach.

## Purpose
Autor wieczorem zapisuje spotkanie — kto był, co robiliście, nazwa i kilka słów — na jednym ekranie, szybciej niż w starej aplikacji. Osoby
i aktywności **wpisuje z palca** (D-014), więc pole wpisywania jest główną drogą, a ostatnio widziani, pary i grupy to skrót przy nim.

## Navigation
- **Wejście:** przycisk „Nowe spotkanie” na ekranie startowym ([[ekran-startowy]] #S6). Ekran otwiera się z „Dziś” zaznaczonym, bez fokusu
  i bez klawiatury: pierwsze dotknięcie wybiera, od czego autor zaczyna.
- **Zapis:** „Zapisz spotkanie” → panel „Zapisane!” (#13) → „Dalej” albo sam po 4 s → ekran startowy z nową liczbą spotkań. **Od
  [[ISSUE-015-topics]] (O2 = Q-a, rekomendacja):** gdy osoby spotkania mają otwarte tematy, a dzień spotkania to dziś albo przeszłość —
  panel rośnie w pytanie #13a i **nie znika sam**; „Odhacz omówione” albo „Dalej” (także systemowe „wstecz”) → ekran startowy.
  **Spotkanie jest zapisane przed pytaniem** — zamknięcie, „wstecz” i zabicie aplikacji niczego w nim nie zmieniają, a tematy zostają otwarte.
- **Wyjście bez zapisu** (✕ albo systemowe „wstecz”, także gest przewidywanego powrotu): nic nie wpisane → ekran zamyka się od razu. Coś
  wpisane (osoba, aktywność, nazwa, notatka, inny dzień albo inna waga) → okno „Odrzucić spotkanie?” (#14). Stara aplikacja nie pytała
  (*Decisions*, N1).
- **Wpis w toku nie przeżywa zabicia aplikacji przez system** (np. przy długiej przerwie na inny program). Szkic to osobne zadanie, jeśli
  autorowi zginie wpis (*Decisions*, N2).
- Nowa osoba i nowa aktywność powstają w bazie **dopiero razem ze spotkaniem**, w tej samej transakcji. Porzucony wpis nie zostawia osób
  ani aktywności (stara zostawiała).

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| 1 | Pasek: ✕ „Zamknij” po lewej, pasek postępu „kto · co · nazwa” (trzy kroki, wypełnia się zielenią) | przycisk · ozdoba | ✕ → *Navigation* (wyjście). Pasek postępu bez semantyki — informację niesie #12a | pusty pasek | — | [[kierunki]] → *D — elementy ekranu dodawania* |
| 2 | Tytuł: „Kto dziś był?” · przy „Wczoraj” — „Kto wczoraj był?” · przy innym dniu — „Kto był?”. Dla czytnika ekran nazywa się „Nowe spotkanie” | nagłówek | — | „Kto dziś był?” | — | [[kierunki]] → *Version 9* (przed etapem 4 bez ludka) · zmiana z dniem: decyzja projektowa |
| 3 | **Kiedy:** trzy kafelki „Dziś” · „Wczoraj” · „Inny dzień…”. Ostatni otwiera systemowy wybór daty (po polsku, 2000-01-01 – 2100-12-31, przyszłość dozwolona); po wyborze kafelek pokazuje datę `RRRR-MM-DD` i ✓ | wybór (jeden z trzech) | dotknięcie | „Dziś” ✓ | — | stara: domyślnie dziś, zakres 2000–2100 · trzy kafelki: [[kierunki]] |
| 4 | **Kto — wybrani:** kafelki wybranych osób w kolejności wyboru: kółko z inicjałem (kolor osoby), imię, ✓ po prawej; osoba dodana na tym ekranie ma dopisek „· nowa” w kolorze napisu. Dotknięcie usuwa osobę z wyboru | kafelki (wybrane) | dotknięcie = usuń | brak | — | warunek 2, 3 · ✓ po prawej: [[kierunki]] → *Version 9* |
| 5 | **Kto — pole:** „Wpisz imię albo ksywkę”, ikona lupy. Po dotknięciu ekran przewija się tak, że nagłówek „Kto” stoi u góry (podpowiedzi mają miejsce nad klawiaturą). Gdy wybrani zepchnęli pole niżej niż na 1/3 widoku, przy wpisywaniu i otwarciu grupy na górę jedzie samo pole (N9). **Po wyborze pole czyści się i zostaje aktywne** | pole | klawiatura tekstowa, bez wielkich liter; akcja klawiatury „Dalej”: z tekstem — wybiera pierwszą podpowiedź osoby, puste — przechodzi do #8 | puste | — | warunek 2 · D-014 · stara: pole osoby zostaje aktywne |
| 6 | **Pod polem #5** — jedno z trzech, zależnie od stanu: | | | | | |
| 6a | *pole aktywne i puste:* **„Ostatnio widziani”** — do 8 osób z najświeższych spotkań, bez już wybranych; **„Pary i grupy”** — do 6, kolejność według ostatniego spotkania, na którym byli co najmniej dwaj ich ludzie; para i grupa w komplecie wybrana — znika; kafelek grupy: kółko z ikoną grupy (N12), nazwa i liczba osób w kolorze tekstu pomocniczego | kafelki | dotknięcie osoby = dodaj; pary = dodaj oboje; grupy → #6c | — | — | warunek 3 · wariant **W2** (*Open*, O1) |
| 6b | *pole z tekstem:* **podpowiedzi** jako wiersze 56 dp: kółko z inicjałem, „Imię Nazwisko”, dopisek (ksywka, gdy pasowała ksywka albo gdy dwie osoby mają to samo imię i nazwisko; bliźniak bez ksywki — „ostatnio RRRR-MM-DD” albo „jeszcze bez spotkań”, przegląd `ui` 2026-12-16). Po osobie z parą — wiersz pary „Testyna i Przykładek”, dopisek „para”. Potem grupy pasujące nazwą: kółko z białą ikoną grupy (N12), dopisek „grupa · 8 osób”. Najwyżej 5 osób i 2 grupy. **Ostatni wiersz zawsze:** „Dodaj „…” jako nową osobę” (ikona dodania osoby) → #15 | lista | dotknięcie wiersza = dodaj (grupa → #6c); pole zostaje aktywne | — | — | warunek 2 · *Search rules* niżej · stara: wiersz „dodaj” zawsze na końcu |
| 6c | *po dotknięciu grupy:* rząd jej ludzi (niewybranych) jako kafelki, na początku kafelek „Wszyscy (N)”; nagłówek „Planszówkowicze — kto był?”, ✕ zwija rząd | kafelki | dotknięcie osoby = dodaj; „Wszyscy” = dodaj resztę grupy i zwiń | — | — | wariant **G3** (*Open*, O2); przy **G1** grupa od razu dodaje wszystkich |
| 7 | **Co robiliście? — wybrane:** kafelki wybranych aktywności w kolejności wyboru: kółko z białą ikoną aktywności w jej kolorze (od [[ISSUE-014-activities]]: [[aktywnosci]] → *Icons*, kolor — O4; wcześniej pierwsza litera), nazwa, ✓; nowa aktywność z dopiskiem „· nowa”. Dotknięcie usuwa | kafelki (wybrane) | dotknięcie = usuń | brak | — | warunek 2 |
| 8 | **Co robiliście? — pole:** „Wpisz aktywność”. Przewijanie jak #5, także N9. Po wyborze czyści się i **zostaje aktywne** (w starej traciło fokus) | pole | klawiatura tekstowa; „Dalej”: z tekstem — pierwsza podpowiedź, puste — #10 | puste | — | warunek 2 · D-014 (H2: −1 dotknięcie) |
| 9 | **Pod polem #8:** *puste i aktywne* — „Częste”: do 6 aktywności najczęstszych w ostatnich 365 dniach, bez wybranych. *Z tekstem* — podpowiedzi jako wiersze: kółko, nazwa, dopisek z nazwą rodzica; najwyżej 6. Ostatni wiersz, gdy żadna aktywność nie ma dokładnie tej nazwy: „Dodaj „…” jako nową aktywność” — dodaje od razu, bez okna, z wielką pierwszą literą (N11) | kafelki · lista | dotknięcie = dodaj | — | nazwa nowej: nie może powtarzać istniejącej aktywności do wyboru (bez wielkości liter i polskich znaków); **od [[ISSUE-014-activities]] — żadnej aktywności**, także spoza „do wyboru” (ta sama reguła co [[aktywnosci]] #A7; aktywność spoza „do wyboru” o tej nazwie: nieaktywny wiersz „„…” jest już w drzewie, ale nie do wyboru”). Taka aktywność niewybrana stoi wśród podpowiedzi, a „Dodaj” się nie pokazuje; już wybrana → nieaktywny wiersz „„Kawa” jest już wśród wybranych” (N10) | warunek 2 · stara: tylko aktywności do wyboru, nowa na pierwszym poziomie, bez okna |
| 10 | **Nazwa:** pole „np. Planszówki u Testyny”, do dwóch linii; licznik „N/50” pod polem od 40 znaków | pole | klawiatura tekstowa, wielka litera na początku zdania; „Dalej” → #11 | puste | niepusta po obcięciu spacji na brzegach; najwyżej 50 znaków (więcej się nie wpisze). Błąd „Wpisz nazwę spotkania.” pod polem po wyjściu z pustego pola | warunek 4 · [[data-model]] · stara: 50 znaków, licznik |
| 11 | **Notatka · można później:** pole wielowierszowe „Kilka słów: co się działo?”, rośnie do 6 linii, potem przewija się w środku | pole | klawiatura tekstowa, zdania; Enter = nowa linia | puste | brak; spacje na brzegach obcięte, pusta = spotkanie bez notatki | warunek 4 · [[PROJECT_BRIEF]] §3a, krok 2 · H2 (−3) |
| 11a | **Zdjęcia · można później** ([[ISSUE-017-photos]], wariant O4 **N-a — rekomendacja**): etykieta jak przy notatce i przycisk tekstowy **„Dodaj zdjęcia”** (`add_photo_alternate_rounded`) → systemowe okno wyboru, wiele naraz, najwyżej 20 ([[zdjecia]] F-g). Wybrane stają w rzędzie miniatur **72 dp** (kwadrat ze środka, promień 14 dp, zawijane co 8 dp), każda z plakietką ✕ (kółko 24 dp w kolorze tekstu, ✕ w kolorze tła, obwódka 2 dp w kolorze tła) w prawym górnym rogu; **cała miniatura to przycisk „usuń z wyboru”** (jak kafelek wybranej osoby #4), czytnik: „Zdjęcie 1 z 2, przycisk” z podpowiedzią „usunąć z wyboru”. „Dodaj zdjęcia” zostaje pod rzędem. Zdjęcie przygotowuje się od razu po wyborze (kafelek zastępczy ze wskaźnikiem, [[zdjecia]] #Z4); pod rzędem „Przygotowuję zdjęcia: 2 z 5…”, a **#12b jest wtedy wyłączony** (czytnik: „Zapisz spotkanie, wyłączony. Przygotowuję zdjęcia”). Błąd jak [[zdjecia]] #Z6. Zdjęcia zapisują się **razem ze spotkaniem**, w kolejności z rzędu. Wybrane zdjęcie to wpis: zamknięcie ekranu pyta oknem #14. **W trybie poprawiania wiersza nie ma** — zdjęcia zmienia się na szczegółach ([[spotkanie]] #P17). **N-b:** tego wiersza nie ma, a ten sam wybór stoi w rozwiniętym #12 pod wagą | przycisk · miniatury | dotknięcie | brak zdjęć | najwyżej 20 naraz | [[ISSUE-017-photos]] warunek 1 · [[PROJECT_BRIEF]] §3a, krok 2 („kilka słów albo zdjęcie”) · O4 |
| 12 | **Więcej: waga 3** — zwinięty wiersz z ⌄. Rozwinięty: „Waga” z przyciskami − i + po ciągu 1, 2, 3, 5, 8, 13, 21 (na końcach wygaszone) i zdaniem „Jak ważne było spotkanie.” | wiersz rozwijany · licznik | dotknięcie | zwinięty, waga 3 | ciąg wag | warunek 4 · stara: domyślnie 3, −/+ · zdjęcie: N-a — #11a; N-b — tutaj, pod wagą, a zwinięty wiersz mówi „Więcej: waga 3 · 2 zdjęcia” ([[ISSUE-017-photos]], O4) |
| 12a | **Brakuje:** zdanie nad przyciskiem w kolorze tekstu pomocniczego: „Brakuje: kto, co, nazwa” (tylko brakujące). Znika, gdy wszystko jest | tekst | — | „Brakuje: kto, co, nazwa” | — | stara: brak osób, aktywności i nazwy blokuje zapis, wszystkie błędy naraz |
| 12b | **„Zapisz spotkanie”** — przycisk z wargą na całą szerokość, przyklejony do dołu (nad klawiaturą, gdy jest). **Razem z #12a chowa się, gdy aktywne jest pole #5 albo #8** — podpowiedzi dostają ok. 75 dp, czyli wiersz więcej nad klawiaturą; wraca przy nazwie i notatce, więc zapis po notatce nie kosztuje dotknięcia. Wyłączony (szary, bez wargi), dopóki czegoś brakuje; czytnik: „Zapisz spotkanie, wyłączony. Brakuje: nazwa” | przycisk | zapis → #13 | wyłączony | jak #12a | [[kierunki]] → *D* (nieaktywne „Zapisz”) · H2: zawsze widoczny |
| 13 | **Panel „Zapisane!”** od dołu: ✓, „Zapisane!”, „3 osoby · 2 aktywności · dziś” (z nową osobą: „· 1 nowa osoba”; od [[ISSUE-017-photos]] ze zdjęciami: „· 2 zdjęcia”), przycisk „Dalej”. Znika sam po 4 s; czytnik ogłasza „Zapisane. 3 osoby, 2 aktywności” | panel | „Dalej” albo 4 s → ekran startowy | — | — | warunek 5 · [[style]] → panel „Zapisane!” (jedyny wykrzyknik) · **od ISSUE-015 bez zmian, gdy osoby nie mają otwartych tematów albo dzień jest w przyszłości** — inaczej #13a |
| 13a | **Pytanie o tematy** ([[ISSUE-015-topics]], O2 = **Q-a, rekomendacja**) — arkusz od dołu nad przyciemnionym ekranem, do ok. 85 % wysokości. **Na górze pas panelu „Zapisane!”** (te same role i treść co #13: ✓, „Zapisane!”, podsumowanie) z przyciskiem tekstowym **„Dalej”** w kolorze tekstu panelu. Pod nim na tle: **„Omówiliście któryś temat?”** (800) i tekstem pomocniczym „Odhaczone znikną z otwartych tematów.” Dalej **otwarte tematy osób z tego spotkania**, w kolejności osób ze spotkania, u każdej od najnowszego: nagłówek osoby (kółko 28 dp i etykieta z *Search rules* 7, waga 700), pod nim kafelki wyboru na całą szerokość — tekst tematu (700, łamie się bez ucinania) i dopisek „kiedy” („w lutym 2027”); wybrany w roli *wybrane* z ✓. **Para, której oboje byli na spotkaniu:** wspólne tematy (O1 = a: kopie o tym samym tekście) **raz**, pod nagłówkiem „Testyna i Przykładek” z dwoma kółkami, przed tematami każdej z osób osobno. Lista przewija się w środku. **Na dole, przyklejone:** zdanie tekstem pomocniczym „Odhaczysz 2 tematy” (tylko przy wyborze) i **„Odhacz omówione”** — przycisk z wargą, wyłączony bez wyboru. Czytnik przy pojawieniu: „Zapisane. 3 osoby, 2 aktywności. Omówiliście któryś temat? 4 otwarte tematy.”; kafelek: „Jak poszła przeprowadzka na Zmyśloną?, Testyna Wymyślińska i Przykładek Wymyślny, w styczniu 2027, niezaznaczone” | arkusz · kafelki · przyciski | dotknięcie kafelka = zaznacz / odznacz. „Odhacz omówione” → zaznaczone (u pary — oboje) omówione jedną transakcją → ekran startowy z paskiem „Odhaczono 2 tematy.” + „Cofnij” ([[lista-spotkan]] #9; 4 s, przy czytniku nie znika sam) → „Tematy wróciły do otwartych.” „Dalej” albo „wstecz” → ekran startowy, nic nie odhaczone, bez pytania. **Nie znika sam** (czeka na odpowiedź — SC 2.2.1). **Według zbudowanego ekranu (przegląd `ui` 2026-12-18):** bez przeciągnięcia w dół — arkusz nie ma uchwytu (na górze stoi pas „Zapisane!”), a przeciągnięcie spierałoby się z przewijaniem kafelków; wyjście daje „Dalej” w pasie i „wstecz”. Dotknięcie przyciemnienia nic nie robi. **Nieudany odczyt tematów** po zapisie → bez pytania, panel #13 jak dotąd — odstępstwo `dev` 4, przyjęte w przeglądzie `ui` 2026-12-18: spotkanie jest już zapisane, tematy zostają otwarte, a błąd odczytu nie może zatrzymać wyjścia z ekranu | nic nie zaznaczone | — | [[ISSUE-015-topics]] warunek 5 · [[PROJECT_BRIEF]] §3a krok 3 · stara: brak (tematy odhaczało się na osobie albo w Friends-Queście) · decyzje N13, N14 |
| 14 | **Okno „Odrzucić spotkanie?”** — „To, co wpisane, nie zostanie zapisane.” Przyciski tekstowe: „Wpisuj dalej” · „Odrzuć” | okno | „Odrzuć” → ekran startowy, nic nie zapisane | — | — | decyzja projektowa N1 |
| 15 | **Arkusz „Nowa osoba”** od dołu; w jednym rzędzie tytuł „Nowa osoba” i ✕ „Zamknij” (`close_rounded`, 48 dp; zamyka bez okna, jak przeciągnięcie i „wstecz”) — dopisane w przeglądzie `ui` 2026-12-17 ([[ISSUE-012-persons]]): arkusz jest wspólny z [[lista-osob]] #LO9, a każdy inny arkusz aplikacji ma ✕ w wierszu tytułu ([[spotkanie]] #P10, [[osoba]] #R10–#R12); bez niego zamykało tylko przeciągnięcie i systemowe „wstecz”. „Imię” (wypełnione pierwszym słowem z pola), „Nazwisko · można zostawić puste” (reszta), oba z wielką pierwszą literą, przycisk „Dodaj”. Gdy imię i nazwisko powtarzają kogoś (bez wielkości liter i polskich znaków): zdanie zwykłym tekstem (waga 700, bez kontenera w roli *wybrane*) z tym samym dopiskiem co w #6b: „Taka osoba już jest: Testyna Wymyślińska (ostatnio 2026-11-03).”, przycisk tekstowy „Wybierz ją” i pole „Ksywka — żeby ich odróżnić”; „Dodaj” wyłączone do wpisania ksywki | arkusz | „Dodaj” → kafelek osoby w #4, arkusz znika, pole #5 aktywne; „Wybierz ją” → dodaje istniejącą | — | imię niepuste po obcięciu spacji; duplikat wymaga ksywki | stara: okno, imię wymagane, podział po spacji, duplikat tylko z ksywką · „Wybierz ją”: decyzja projektowa N4 |

### Search rules — podpowiedzi osób (#6b) i aktywności (#9)
1. **Co pasuje:** imię, nazwisko, „imię nazwisko” i każda ksywka (osoba); sama nazwa (aktywność, bez nazwy rodzica). Fragment w dowolnym
   miejscu, wielkość liter bez znaczenia, spacje na brzegach obcięte — jak w starej.
2. **Polskie znaki zwinięte** (decyzja projektowa N3): „l” znajduje „ł”, „z” — „ż” i „ź”, „a” — „ą” itd., w obie strony. Na telefonie znak
   z ogonkiem to przytrzymanie klawisza.
3. **Kilka słów:** każde słowo musi być początkiem któregoś słowa osoby — „tes wym” znajduje Testynę Wymyślińską („nazwisko imię” też).
4. **Kolejność** (decyzja projektowa N3): najpierw osoby, u których wpisany tekst zaczyna któreś słowo, potem te, u których stoi w środku;
   w każdej grupie — **najświeżej widziani pierwsi** (ostatnie spotkanie), potem nigdy niewidziani alfabetycznie. Aktywności: zaczyna słowo
   → w środku; w każdej grupie najczęstsze w ostatnich 365 dniach pierwsze.
5. **Wybrani nie wracają** w podpowiedziach ani w skrótach — jak w starej. Usunięty z wyboru wraca od razu.
6. **Aktywności:** tylko te „do wyboru przy spotkaniu”. Wybór aktywności z drugiego poziomu zapisuje też jej rodzica (reguła starej,
   [[ISSUE-009-quick-add]]); na ekranie widać tylko wybraną.
7. **Imię na kafelku (#4, #6a, #6c, wiersz pary):** pierwsza z etykiet, której nikt inny w dzienniku nie ma: samo imię → imię i pierwsza
   litera nazwiska („Testyna W.”) → imię i nazwisko → imię i pierwsza ksywka („Testyna · Zmyślka”) → imię i nazwisko. Etykieta zawsze
   zaczyna się od imienia, więc inicjał na kółku do niej pasuje. Czytnik dostaje zawsze imię i nazwisko. *(Przegląd `ui` 2026-12-16: dawna
   reguła kończyła się na „Imię N.”, a to samo imię i ta sama litera nazwiska u kilku osób dawały jednakowe kafelki, które dodają osobę
   jednym dotknięciem.)*
   **Bliźniacy bez ksywki** (to samo imię i nazwisko, żaden poziom ich nie rozróżnia) mają jednakowe kafelki — **przyjęte** (`ui`,
   2026-12-16): rozróżnia ich wiersz podpowiedzi (#6b, dopisek „ostatnio …”), a drugie miejsce na kafelku nie daje pewności (dzień
   ostatniego spotkania też bywa wspólny). Stara aplikacja od pewnego czasu wymaga ksywki przy takim bliźniaku; trwałe rozwiązanie to ksywka
   nadana na ekranie osoby (ISSUE-012).

## Edit mode — poprawianie spotkania ([[ISSUE-010-meeting-list]])
Ten sam ekran, otwierany przyciskiem „Popraw” na [[spotkanie]] (jak w starej: dodawanie i poprawianie to jeden ekran). Reguły wpisywania,
podpowiedzi i zapisu jak wyżej; różnice:

| # | Element w trybie poprawiania | Zamiast | Źródło |
|---|---|---|---|
| E1 | **Pasek:** ✕ „Zamknij” i tytuł „Popraw spotkanie” (waga 800); bez paska postępu | #1, #2 | pasek postępu mówi „ile brakuje”, a poprawiane spotkanie jest pełne · decyzja projektowa E-a |
| E2 | **Kiedy:** zaznaczony kafelek według dnia spotkania — „Dziś”, „Wczoraj” albo „Inny dzień…” z datą `RRRR-MM-DD` ✓ | #3 domyślnie „Dziś” | warunek 4 |
| E3 | **Kto:** kafelki osób spotkania w kolejności z zapisu, bez dopisku „· nowa”; pole, podpowiedzi, skróty i arkusz „Nowa osoba” jak w #5–#6c, #15 | #4 pusty | warunek 4 · stara: formularz wypełniony |
| E4 | **Co robiliście?:** kafelki aktywności spotkania **oprócz rodzica, który stoi w spotkaniu razem ze swoim dzieckiem** (ta sama reguła co [[spotkanie]] #P5). Aktywność spoza „do wyboru”, która jest w spotkaniu bez dziecka, też ma kafelek — można ją usunąć, nie można jej dodać z pola | #7 pusty | warunek 4 (nic nie ginie po cichu) · stara: pokazywała tylko „do wyboru”, resztę trzymała w zapisie |
| E5 | **Nazwa** wypełniona; reguły #10. **Nazwa nietknięta zostaje co do znaku** — także ze spacją na brzegu z importu (stara aplikacja ich nie obcinała); obcina się tylko nazwę zmienioną przez autora, więc sama spacja na brzegu nie jest zmianą („Bez zmian.”) | #10 puste | warunek 4 · E-d · odstępstwo `dev` 7 (narzędzie na wymyślonej kopii: „poprawka bez zmian” zapisywała 5 z 46 spotkań), przyjęte w przeglądzie `ui` 2026-12-16 |
| E6 | **Bez pola notatki** — notatki poprawia się i dopisuje na [[spotkanie]] w ISSUE-011 | #11 | *Out of Scope* [[ISSUE-010-meeting-list]] |
| E7 | **Więcej: waga N** — waga spotkania | #12 waga 3 | warunek 4 |
| E8 | **Bez zmian / Brakuje:** dopóki nic się nie zmieniło — „Bez zmian.” i wyłączony przycisk; po zmianie — „Brakuje: …” jak #12a, z wyjątkiem E-b | #12a | decyzja projektowa E-c |
| E9 | **„Zapisz zmiany”** — przycisk z wargą jak #12b (chowa się przy polach osób i aktywności, N7); czytnik: „Zapisz zmiany, wyłączony. Bez zmian” | #12b | warunek 4 |
| E10 | **Po zapisie:** powrót na [[spotkanie]] z nowymi danymi i paskiem „Zapisano zmiany.” ([[spotkanie]] #P9) — bez panelu „Zapisane!” | #13 | decyzja P-c w [[spotkanie]] |
| E11 | **Okno „Odrzucić zmiany?”** — „Zmiany nie zostaną zapisane.” Przyciski: „Poprawiaj dalej” · „Odrzuć”. Bez zmian ✕ zamyka od razu | #14 | N1 |

**Zapis zmienia tylko to, co autor zmienił** (decyzja E-d): nietknięte osoby i aktywności zostają w kolejności z importu, nazwa i dzień bez
zmian nie są przepisywane; zmienia się `updated_at`. Nowa osoba albo aktywność z pola powstaje razem z poprawką, w tej samej transakcji.

**Dotknięcia** (poprawka, nie wpis): zmiana nazwy — „Popraw” 1 · nazwa 1 · zmiana · „Zapisz zmiany” 1 = **3 · 1**; dopisanie zapomnianej
osoby — „Popraw” 1 · pole „Kto” 1 · litery · podpowiedź 1 · schowanie klawiatury 1 · „Zapisz zmiany” 1 = **5 · 1**. Stara: „Edytuj” na dole
szczegółów (po przewinięciu), potem jak tutaj.

| # | Decyzja projektowa (tryb poprawiania) | Dlaczego | Co ją obali |
|---|---|---|---|
| E-a | Tytuł „Popraw spotkanie” zamiast pytania „Kto dziś był?” | Pytanie prowadzi przez pusty wpis; przy poprawce autor wie, co poprawia | — |
| E-b | **Spotkanie, które przyszło bez osób (albo bez aktywności), można zapisać bez nich**; jeśli je miało — nie można usunąć wszystkich („Brakuje: kto”) | 17 spotkań z importu nie ma osób ([[RECON]]) — stara zmuszałaby do dopisania osoby, żeby poprawić samą nazwę. Spotkanie, które osoby miało, bez nich byłoby pomyłką | autor chce zdjąć wszystkie osoby ze spotkania |
| E-c | „Zapisz zmiany” wyłączony, dopóki nic się nie zmieniło | Zapis bez zmian i tak zmieniłby `updated_at` — a każdy zapis w nowej aplikacji liczy się dla ponownego importu ([[ISSUE-010-meeting-list]]) | — |
| E-d | Zapis tylko zmienionych części | Rekord z importu ma zostać taki, jaki był, wszędzie tam, gdzie autor go nie ruszał — także kolejność osób i aktywności | — |

## States
| Stan | Co widać |
|---|---|
| pusty | Tytuł, „Dziś” ✓, puste pola „Kto” i „Co robiliście?”, nazwa, notatka, „Więcej: waga 3”, „Brakuje: kto, co, nazwa”, szary „Zapisz spotkanie”. Bez klawiatury |
| wpisywanie osoby | Nagłówek „Kto” u góry, pod polem podpowiedzi (#6b), klawiatura; „Zapisz” i „Brakuje” schowane (#12b) |
| pole aktywne, puste | Skróty (#6a albo #9) |
| grupa rozwinięta | Rząd ludzi grupy z „Wszyscy (N)” (#6c) |
| typowy, gotowy | 3 osoby, 2 aktywności, nazwa, notatka; pasek postępu pełny, bez „Brakuje”, zielony „Zapisz spotkanie” |
| po zapisie | Panel „Zapisane!” (#13) na dole ekranu. **Od ISSUE-015, gdy osoby mają otwarte tematy:** arkusz #13a z pasem „Zapisane!” na górze; **80 osób z 40 tematami** — lista przewija się w środku, „Odhacz omówione” zostaje widoczny; **tekst 200 %** — pas rośnie z podsumowaniem (przy 360 dp do czterech linii: „Zapisane!” i podsumowanie w trzech), „Dalej” zostaje w pasie z prawej, tytuł pytania przewija się razem z kafelkami, a na kafelki zostaje ok. półtora kafelka — przewijają się w środku, „Odhacz omówione” widoczne (przegląd `ui` 2026-12-18, według zbudowanego ekranu; było „w dwóch liniach”); **spotkanie w przyszłości** albo nikt z tematami — #13 jak dotąd |
| skrajny | **80 osób:** kafelki łamią się w wiele linii, ekran się przewija, panel „80 osób” · **długie imię i nazwisko:** wiersz podpowiedzi w dwóch liniach, kafelek ucięty wielokropkiem na szerokości ekranu · **bez nazwiska:** samo imię · **to samo imię i nazwisko u dwóch osób:** dopisek „ksywka: …”, bez ksywki „ostatnio RRRR-MM-DD” albo „jeszcze bez spotkań” (#6b, #15; przegląd `ui` 2026-12-16) · **pusta baza:** pod polami tylko „Dodaj „…” jako nową osobę / aktywność”, bez skrótów · **nazwa 50 znaków:** dwie linie, licznik „50/50” · **tekst 200 %:** kafelki i wiersze rosną w pionie, nic nie jest ucięte poza imieniem w kafelku |
| błąd | Pusta nazwa po wyjściu z pola: ramka i etykieta w kolorze błędu, „Wpisz nazwę spotkania.” pod polem — **pole i komunikat przewijają się nad klawiaturę** (przegląd [[ISSUE-008-style]]). Nieudany zapis (błąd bazy): panel uwagi nad przyciskiem „Nie zapisano spotkania. Spróbuj jeszcze raz.” — wpis zostaje na ekranie. **Od [[ISSUE-015-topics]]:** nieudany odczyt tematów po zapisie — bez pytania, panel #13 (odstępstwo `dev` 4, przyjęte w przeglądzie `ui` 2026-12-18); nieudane „Odhacz omówione” — arkusz #13a zostaje z zaznaczeniem, pod przyciskiem w kolorze błędu „Nie zapisano. Spróbuj jeszcze raz.” (czytnik ogłasza) |
| tryb ciemny | Te same role w wartościach ciemnych z `theme.dart`; kółka osób i aktywności w tych samych kolorach co w jasnym (biały inicjał ≥ 4,64:1) |
| tryb pokazywania | n/a — ekran do wpisywania; tryb pokazywania (ISSUE-020) go nie otwiera |

## Sketch
```
┌──────────────────────────────────┐
│ ✕  ████████░░░░░░░░░░░░░░░░░░░░ │  pasek postępu: kto · co · nazwa
│ Kto dziś był?                    │
│ Kiedy                            │
│ [Dziś ✓] [Wczoraj] [Inny dzień…] │
│ Kto                              │
│ [(T) Testyna ✓] [(P) Przykładek ✓]│  wybrani, w kolejności
│ ┌──────────────────────────────┐ │
│ │ 🔍 zm|                        │ │  pole zostaje aktywne
│ └──────────────────────────────┘ │
│ (Z) Zmyślek Testowski            │  podpowiedzi: zaczyna słowo,
│ (Z) Zmyślona Testowa             │  najświeżej widziani pierwsi
│ (Z)(W) Zmyślona i Wymyślan  para │
│ (Ł) Łżyna Zmyślona               │
│ (+) Dodaj „zm” jako nową osobę   │  „Zapisz” schowany przy tym polu
├──────────────────────────────────┤
│        klawiatura                │
└──────────────────────────────────┘
dalej w dół: Co robiliście? · Nazwa · Notatka · Więcej: waga 3 · „Brakuje: …” i ZAPISZ SPOTKANIE przy dolnej krawędzi
```

## Taps
Typowe spotkanie ([[kierunki]] → *H2*): trzy osoby, dwie aktywności, nazwa, kilka słów notatki, dziś. **Droga autora — wpisywanie z palca:**

| Krok | Stara: dotknięcia · wpisywania | Ten ekran |
|---|---|---|
| wejście | 1 · 0 | 1 · 0 („Nowe spotkanie” na starcie) |
| kiedy | 0 · 0 | 0 · 0 („Dziś” domyślnie) |
| kto, 3 osoby | 4 · 3 | 4 · 3 — pole, potem 3× litery i podpowiedź; pole zostaje aktywne |
| co, 2 aktywności | 4 · 2 | 3 · 2 — pole zostaje aktywne |
| nazwa | 1 · 1 | 1 · 1 |
| zapisz | 1 · 0 (po przewinięciu) | 1 · 0 (zawsze widoczny) |
| notatka | 4 · 1 (po zapisie, inny ekran) | 1 · 1 |
| **razem** | **15 · 7** | **11 · 7** |

Akcja klawiatury „Dalej” zamiast dotknięcia następnego pola to ta sama liczba dotknięć. **Skróty:** para wpisana z palca — litery
i wiersz pary = 1 · 1 za dwie osoby; z „Ostatnio widzianych” osoba = 1 · 0. **Grupa** (12 osób, przyszło 3): G3 — 1 + 3 = 4 · 0, cała
grupa 2 · 0; G1 — 1 + 9 usunięć = 10 · 0, cała grupa 1 · 0. **Nowa osoba spoza bazy:** +2 · 0 („Dodaj…” i „Dodaj” w arkuszu; imię jest
już wpisane). Czas — tylko autor, na stopie #2 (opcjonalnie stoperem w starej).

**Po zapisie — pytanie o tematy (#13a, [[ISSUE-015-topics]]):** spotkanie bez osób z otwartymi tematami — **+0** (panel znika sam, jak
dotąd). Z tematami, nic nie omówione — **+1** („Dalej”; dziś panel znika sam). Omówione 2 tematy — **+3** (dwa kafelki · „Odhacz omówione”).
Stara aplikacja nie pytała: odhaczenie 2 tematów u dwóch osób to w niej wyjście do listy osób, osoba, rozwinięcie sekcji, ✓ — razem ok.
8–10 dotknięć i pamięć, u kogo co było. Ile spotkań dostanie pytanie, zależy od liczby osób z otwartymi tematami — policzy skrypt bramki
(sama liczba).

**Zdjęcie ([[ISSUE-017-photos]]):** typowy wpis bez zdjęcia — **+0** w N-a i N-b (11 · 7 bez zmian). Z jednym zdjęciem: **N-a +3 · 0** („Dodaj zdjęcia” · zdjęcie · „Gotowe” w systemowym oknie, które na Androidzie 16 wymaga go także przy jednym), **N-b +4 · 0** (najpierw „Więcej”). Każde następne zdjęcie w tym samym oknie +1. Stara aplikacja zdjęć nie miała.

## Style rules applied
- **Role z [[style]]:** tło, powierzchnia (wypełnienie pól), tekst, tekst pomocniczy (dopiski, „Brakuje”, licznik), akcent (pasek postępu,
  ramka pola z fokusem, ikony −/+ i „dodaj”), obrys (ramka pola), błąd (pusta nazwa), uwaga (nieudany zapis), nieaktywne („Zapisz”, −/+ na
  końcach ciągu).
- **Role opisane przed kodem, wchodzą teraz do `theme.dart`:** **wybrane / na wybranym / obrys wybranego** (kafelki #3, #4, #7) · **panel
  „Zapisane!” / jego tekst** (#13) · **kolory osób i aktywności** (kółka z białym inicjałem). Wartości: [[kierunki]] → *Proposed values*.
- **Kafelek wyboru z wargą:** niewybrany — lico tła, krawędź i warga kafelka 2 / 4 dp, wciska się o wargę (bez ruchu przy wyłączonych
  animacjach — krawędź w kolorze obrysu, jak obrysowany przycisk). Wybrany — lico „wybrane”, obrys wybranego 2 dp, napis „na wybranym”,
  ✓ po prawej, warga w kolorze obrysu wybranego. Promień 14 dp, **wysokość 44 dp** (wnętrze 8 dp u góry i u dołu, z lewej 8 dp przy kółku
  i 14 dp bez niego, z prawej 12 dp), cel dotyku 48 dp; rzędy kafelków co 4 dp (`runSpacing`), więc między wargą a następnym rzędem zostaje
  8 dp. Przy tekście 200 % kafelek rośnie z napisem. *(2026-12-16, przegląd `ui`: było 40 dp — kółko 6 dp od krawędzi wchodziło pod ramkę
  fokusu.)*
- **Wiersz podpowiedzi:** 56 dp, nakładka dotyku 6 % jak wiersze [[stan-danych]].
- **Fokus z klawiatury — koniec *Known gap*:** ramka 3 dp **odsunięta o 2 dp od krawędzi** na kafelkach i wierszach podpowiedzi, w kolorze
  napisu, na którym leży (tekst na niewybranym i wierszu, „na wybranym” na wybranym). Odsunięcie jest potrzebne: ramka w kolorze napisu
  wybranego stykałaby się z niebieskim obrysem przy 2,50 / 1,98:1. Na kafelku ramka jest **nakładką** 4 dp od zewnętrznej krawędzi (obrys
  2 dp + odstęp 2 dp) i nie zmienia ani rozmiaru, ani położenia treści; między ramką a kółkiem zostaje 1 dp lica — ramka nie może dotykać
  kółka, bo w jasnym trybie ma z nim tylko 1,47–2,55:1. Pola: ramka i etykieta w akcencie (już w motywie).
- **Inicjał na kółku:** 28 dp, biały, waga 900; kolor z ośmiu kolorów D po kolei według `id` osoby (aktywności — według `id` aktywności).
  **Od [[ISSUE-014-activities]] aktywność ma na kółku białą ikonę** (16 dp na 28 dp, jak grupa) i kolor z palety 12 kolorów aktywności
  według O4 — pomiar w [[aktywnosci]] → *Style rules applied*. Osoby bez zmian.
  Kółko obok imienia, więc nie niesie informacji samo (SC 1.4.1).
- **Ruch:** panel „Zapisane!” wsuwa się tylko przy włączonych animacjach; pasek postępu rośnie płynnie tylko wtedy.

**Pomiar 2026-12-16** (wzór WCAG 2.2, wartości z `theme.dart` i z [[kierunki]] → *Proposed values* dla ról jeszcze nie w kodzie; skrypt poza
repo):

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| na wybranym / wybrane | napis wybranego kafelka | 7,69 | 11,37 | 4,5 | ✅ |
| obrys wybranego / tło | granica wybranego kafelka (stan) | 3,57 | 7,30 | 3 | ✅ |
| fokus: ramka na wybranym / wybrane | ramka odsunięta od krawędzi | 7,69 | 11,37 | 3 | ✅ |
| fokus: ramka na wybranym / obrys wybranego | gdyby ramka dotykała krawędzi | 2,50 | 1,98 | 3 | ❌ → stąd odsunięcie o 2 dp |
| fokus: ramka (tekst) / tło | niewybrany kafelek i wiersz | 11,84 | 15,42 | 3 | ✅ |
| fokus: ramka / kółko (8 kolorów) | gdyby ramka dotykała kółka — na wybranym · na niewybranym (przegląd 2026-12-16) | 1,47–1,92 · 1,96–2,55 | 3,85–5,02 · 4,12–5,37 | 3 | ❌ → stąd 1 dp lica między nimi |
| ✓ (obrys wybranego) / wybrane | ikona stanu na wybranym kafelku (przegląd 2026-12-16, z `theme.dart`) | 3,07 | 5,75 | 3 | ✅ w jasnym tuż nad progiem |
| tekst panelu / panel „Zapisane!” | #13 | 5,71 | 8,40 | 4,5 | ✅ |
| tekst pomocniczy / tło | „Brakuje”, dopiski, licznik | 5,63 | 8,50 | 4,5 | ✅ |
| biały inicjał / kółko (8 kolorów) | #4, #6, #7, #9 | 4,64 – 6,05 | to samo | 4,5 | ✅ |
| kółko / tło ekranu | dekoracja (imię obok) | 4,64 – 6,05 | 2,87 – 3,75 | — | bez progu |

**Pomiar 2026-12-18 — #13a** (przegląd `ui` przed stopem #2 [[ISSUE-015-topics]]; wartości z `theme.dart`, ten sam wzór, nakładka zmieszana
z kolorem pod nią). Arkusz leży na tle; pas „Zapisane!” to rola panelu #13. „Dalej” w pasie jest przyciskiem tekstowym w kolorze tekstu panelu:

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| tekst panelu / panel „Zapisane!” | pas: „Zapisane!”, podsumowanie (700), ✓ 36 dp (element), „Dalej” | 5,71 | 8,40 | 4,5 | ✅ |
| tekst panelu / panel + nakładka 6 % · 4 % (jak każdy przycisk tekstowy, [[style]]) | „Dalej” wciśnięty albo z fokusem · pod kursorem | 5,28 · 5,43 | 7,30 · 7,62 | 4,5 | ✅ (z rozbłyskiem 4,86 · 6,32) |
| (zbudowane — do poprawki) tekst panelu / panel + nakładka 10 % · 8 % (domyślne `TextButton.styleFrom`) | „Dalej” wciśnięty albo z fokusem · pod kursorem | 4,96 · 5,12 | 6,50 · 6,98 | 4,5 | ✅ bez rozbłysku; z rozbłyskiem 4,32 · 5,15 — ❌ w jasnym przy metodzie paska ([[style]] v1.8) |
| tekst / tło | „Omówiliście któryś temat?”, nagłówek osoby (700), napis niewybranego kafelka (700) | 11,84 | 15,42 | 4,5 | ✅ |
| tekst pomocniczy / tło | „Odhaczone znikną z otwartych tematów.”, druga linia niewybranego kafelka („w lutym 2027”, 13 sp, 600), „Odhaczysz 2 tematy” | 5,63 | 8,50 | 4,5 | ✅ |
| na wybranym / wybrane | napis i druga linia zaznaczonego kafelka | 7,69 | 11,37 | 4,5 | ✅ |
| ✓ (obrys wybranego) / wybrane · obrys wybranego / tło | stan zaznaczonego kafelka (element) | 3,07 · 3,57 | 5,75 · 7,30 | 3 | ✅ |
| panel „Zapisane!” / tło arkusza | granica pasa | 1,16 | 1,39 | — | dekoracja (pas niosą ✓ i słowa) |

Kafelek #13a nie ma nakładki (wciska się o wargę), więc jego pary nie zmieniają się pod palcem. Cele: kafelki 48 dp, „Dalej” 48 × 48 dp,
„Odhacz omówione” — przycisk z wargą.

## Criteria → element
| Warunek | Element | Jak widać spełnienie |
|---|---|---|
| 1 szybciej niż w starej (H2) | całość, *Taps* | 11 · 7 wobec 15 · 7, policzone na zbudowanym ekranie |
| 2 wpisywanie z palca | #5, #6b, #8, #9, *Search rules* | pole zostaje aktywne po wyborze; „ł” po „l” |
| 3 jednym dotknięciem | #6a, #6b (wiersz pary), #6c | osoba, para, grupa (G1 albo G3 — *Open*) |
| 4 zapis według reguł | #3, #10, #11, #12, #12a, #12b, *Navigation* | nazwa obcięta i ≤ 50, waga z ciągu, kolejność wyboru, notatka opcjonalna, jedna transakcja razem z nową osobą i aktywnością |
| 5 po zapisie | #13, [[ekran-startowy]] #S3 | „Zapisane!”, liczba spotkań na starcie o jeden większa |
| [[ISSUE-015-topics]] 5 pytanie po spotkaniu | #13a | po zapisie spotkania z osobami z otwartymi tematami pada pytanie; odhaczone znikają z otwartych z „Cofnij”; „Dalej” nic nie zmienia |
| 6 wygląd i dostępność | *Style rules applied*, *States* (błąd, ciemny) | kafelek z wargą, ramka fokusu, komunikat nad klawiaturą, pomiar |
| 7 ponowny import | — (bez elementu na tym ekranie) | [[ekran-startowy]] #S5 przy wariancie „odmowa” |
| 8 uwaga o kopii na starcie | — | [[ekran-startowy]] #S4 |

| Warunek [[ISSUE-017-photos]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 dodanie z galerii | #11a (N-a) albo #12 (N-b), #13 | zdjęcie wybrane przy wpisie zapisuje się razem ze spotkaniem; panel liczy zdjęcia |
| 12 wygląd i dostępność | #11a (czytnik, plakietka ✕), [[zdjecia]] → *Style rules applied* | plakietka: tekst / tło 11,84 · 15,42 |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| N1 | Okno „Odrzucić spotkanie?” przy wyjściu z wpisanym czymkolwiek | Najcenniejsza jest notatka — w starej nie było jej na tym ekranie, więc nie było czego tracić. Pusty ekran zamyka się bez pytania | autor na stopie #2 uzna okno za przeszkodę |
| N2 | Bez szkicu wpisu na wypadek zabicia aplikacji | Wpis trwa minutę; zapis szkicu to drugi stan w bazie albo w plikach | autorowi zginie wpis |
| N3 | Polskie znaki zwinięte w szukaniu; kolejność: początek słowa → najświeżej widziani | Od kolejności zależy liczba liter do wpisania; stara podawała osoby w przypadkowej kolejności chmury. Zwinięte znaki: „lz” zamiast przytrzymania klawisza | autor dostaje złą osobę na górze częściej niż dobrą |
| N4 | „Wybierz ją” w arkuszu nowej osoby, gdy taka osoba już jest | Chroni przed duplikatem wpisanym bez ogonków („Lzyna” zamiast „Łżyna”); stara pozwalała tylko dodać ksywkę | — |
| N5 | „Zapisz” wyłączony + zdanie „Brakuje: …” zamiast błędów po dotknięciu | Autor widzi, czego brakuje, zanim dotknie; czytnik dostaje to samo w etykiecie przycisku | autor dotyka szarego przycisku i nie wie, czemu nic się nie dzieje |
| N6 | Akcja klawiatury „Dalej” z tekstem wybiera pierwszą podpowiedź | Fizyczna klawiatura i szybkie wpisywanie bez sięgania po listę | zła osoba trafia do wyboru przy przejściu do następnego pola |
| N7 | „Zapisz” chowa się przy polach osób i aktywności | Zrzut makiety 2026-12-16: z paskiem zapisu nad klawiaturą mieściły się trzy podpowiedzi. Zapis następuje po nazwie albo notatce, przy których pasek jest | autor szuka „Zapisz” po wybraniu osób i aktywności, bez nazwy |
| N8 | Tytuł zmienia się z dniem („Kto wczoraj był?”) | Tytuł pyta o to, co autor właśnie robi | — |
| N9 | Przy wielu wybranych na górę jedzie pole, nie nagłówek (#5, #8) | Odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-16: po dodaniu całej grupy (25 osób) podpowiedzi lądowały pod klawiaturą. Typowy wpis bez zmian — nagłówek zostaje u góry | autor przy wielu wybranych nie wie, do którego pola wpisuje |
| N10 | Już wybrana aktywność: nieaktywny wiersz „„Kawa” jest już wśród wybranych”; istniejąca niewybrana po prostu stoi w podpowiedziach (#9) | Odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-16: mówi, co się dzieje, zamiast ogólnego „Taka aktywność już jest”, a istniejącą wybiera się jednym dotknięciem. Brzmienie bez rodzaju, bo nazwa bywa męska („Rower”) | — |
| N11 | Nowa aktywność z wielką pierwszą literą (#9) | Odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-16: pole szukania nie robi wielkich liter (#8), a nazwa wpisana z palca trafia na stałe do drzewa aktywności — tak samo imię i nazwisko w #15. Stara zapisywała tak, jak wpisano | nazwa, która musi zaczynać się małą literą |
| N12 | Grupa na kółku z białą ikoną grupy (#6a, #6b) | Odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-16: inicjał nazwy grupy wyglądałby jak osoba; biała ikona na kółku to wzór z [[style]] → *Icons*. **Od [[ISSUE-014-activities]]:** grupa z kluczem ikony z importu (albo wybranym w [[grupa]] #G8a) pokazuje jego ikonę z mapy [[aktywnosci]] → *Icons*; bez klucza — `groups_rounded` | — |

| N13 | Pytanie o tematy (#13a) wyrasta z panelu „Zapisane!”, a nie przychodzi jako osobny ekran ([[ISSUE-015-topics]]) | Krok 3 briefu: aplikacja pyta w chwili, gdy rozmowa jest świeża. Pas „Zapisane!” zostaje — radość z wpisu i potwierdzenie, że spotkanie już jest; „Dalej” stoi tam, gdzie był. Bez tematów nic się nie zmienia (+0 dotknięć) | autor przy co drugim spotkaniu tylko klika „Dalej” — wtedy Q-b (tematy na szczegółach spotkania) |
| N14 | Bez pytania przy spotkaniu w przyszłości i po poprawce spotkania (E10) | Zaplanowane spotkanie jeszcze się nie odbyło; poprawka to nie nowa rozmowa (P-c). Tematy na przyszłe spotkanie (przygotowanie) — *Out of Scope* [[ISSUE-015-topics]] | autor chce przed spotkaniem zobaczyć tematy jego osób — osobne zadanie |

## Open
**Rozstrzygnięte na stopie #1 [[ISSUE-017-photos]] (2026-12-19) — było `⚠️ OPEN`: O4 = N-a** (stop #2 „ok”). Rozważane: **O4 — N-a / N-b** (miejsce wyboru zdjęć przy wpisie) — opis i rekomendacja w [[zdjecia]] → *Open*; makieta `_prototypy/zdjecia/makieta-zdjecia.html`.

**Rozstrzygnięte na stopie #1 [[ISSUE-015-topics]] (2026-12-18) — było `⚠️ OPEN`: O2 = Q-a.** Na stopie #2 autor przyjął je także przy
liczbie z prawdziwego dziennika (pytanie padłoby po 195 z 205 spotkań z ostatniego roku). Zapis wariantów (makieta
`_prototypy/tematy/makieta-tematy.html`, sekcja 3):
**Q-a (rekomendacja):** #13a — po zapisie panel „Zapisane!” rośnie w pytanie, gdy osoby mają otwarte tematy. **Q-b:** bez pytania;
szczegóły spotkania ([[spotkanie]]) dostają sekcję „Tematy tych osób” z „Omówione” przy każdym — zapis nic nie kosztuje, ale aplikacja nie
pyta (krok 3 briefu). **Q-c:** oba. Pozostałe pytania ISSUE-015 (O3–O5) — [[osoba]] → *Open*.

**Stop #1 [[ISSUE-009-quick-add]], 2026-12-16 („tak, plan z rekomendacjami”): O1 = W2, O2 = G3.** Rozważane warianty:
- **O1 — gdzie stoją skróty (ostatnio widziani, pary i grupy).** **W2 (rekomendacja):** tylko pod aktywnym, pustym polem „Kto” —
  ekran jest krótszy, a autor i tak zaczyna od dotknięcia pola. **W1:** zawsze widoczne pod polem — skrót bez dotykania pola, ale ekran
  dłuższy o ok. 120 dp, a notatka i „Więcej” schodzą niżej. Obie na makiecie.
- **O2 — co robi grupa.** **G3 (rekomendacja):** dotknięcie pokazuje ludzi grupy, a autor dotyka tych, którzy byli, albo
  „Wszyscy”. Grupy mają średnio 12 osób i rzadko są w komplecie ([[PROJECT_BRIEF]] §3c), a typowe spotkanie to 3 osoby — trzy osoby z grupy
  to 4 dotknięcia. **G1:** dotknięcie dodaje wszystkich (dosłownie „grupa jednym dotknięciem” z warunku 3), a nieobecnych usuwa się po
  jednym — trzy osoby z dwunastu to 10 dotknięć. G3 zmienia brzmienie warunku 3 → decyzja autora.
