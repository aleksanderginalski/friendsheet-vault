---
screen: "Lista osób"
tasks: ["[[ISSUE-012-persons]]", "[[ISSUE-013-pairs-groups]]"]
journey-step: "PROJECT_BRIEF §3a, krok 4 i 5 — osoba, do której wracasz (widget urodzin otworzy jej szczegóły: [[osoba]]); §3 Must „osoby, ksywki”"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/osoby/makieta-osoby.html, 2026-12-17 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1 z wariantami O1–O6; prawdą jest ten plik)"
updated: 2026-12-30
---

# Lista osób — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-013 pary i grupy, ISSUE-020 tryb pokazywania,
> ISSUE-033 awatary). Prawdą o ekranie jest ten plik; makieta to podgląd. Reguły ze starej aplikacji: [[ISSUE-012-persons]] →
> *Technical Notes*. Szczegóły osoby: [[osoba]].

## Purpose
Wszyscy ludzie z dziennika w jednym miejscu: autor znajduje osobę po imieniu, nazwisku albo ksywce i wchodzi w jej szczegóły. Stąd dodaje
osobę bez spotkania (np. żeby wpisać jej urodziny) i widzi osoby, których „Nowe spotkanie” nie umie odróżnić.

## Navigation
- **Wejście:** przycisk „Osoby” w górnym pasku startu ([[ekran-startowy]] S1, z lewej od ⋮) — O2 = E-b (stop #1 [[ISSUE-012-persons]],
  2026-12-17); wariant E-a (menu ⋮) zostaje jako zapis w *Open*.
- **Wiersz osoby (#LO6)** → [[osoba]]. Powrót → lista na tym samym miejscu, czytana od nowa (zmiana imienia przesuwa wiersz).
- **Wiersz „Grupy” (#LO2a, ISSUE-013)** → [[lista-grup]]; powrót → lista osób na tym samym miejscu, czytana od nowa.
- **„Dodaj” (#LO1)** i **„Dodaj „…” jako nową osobę” (#LO8)** → arkusz „Nowa osoba” (#LO9); po „Dodaj” → [[osoba]] nowej osoby z paskiem
  „Dodano osobę.”; wstecz z niej → lista z nową osobą na jej miejscu.
- **Systemowe „wstecz”** najpierw czyści szukanie (pole), potem zdejmuje filtr #LO4a, potem wraca na start — jak [[lista-spotkan]] →
  *Navigation* („pole, potem filtr”). Przegląd `ui` 2026-12-17: kolejność według zbudowanego ekranu (było: najpierw filtr) — jedna reguła
  dla obu list, a „Pokaż” czyści pole, więc tekst przy włączonym filtrze wpisano później i zdejmuje się go pierwszy.
- Po usunięciu osoby (tylko O1 = c albo b) [[osoba]] wraca tutaj z paskiem #LO10.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| LO1 | **Pasek:** ← „Wróć” · tytuł „Osoby” (waga 800) · z prawej przycisk tekstowy **„Dodaj”** z ikoną `person_add_rounded` | pasek · przycisk | „Dodaj” → #LO9 z pustymi polami | — | — | warunek 3 · stara: „+” w pasku listy osób · decyzja LO-a |
| LO2 | **Liczba:** „157 osób w dzienniku” (1 osoba, 2–4 osoby, 5+ osób; twarda spacja w parze liczba–słowo) — tekst pomocniczy; odjeżdża przy przewijaniu | tekst | — | z bazy | — | jak [[ekran-startowy]] S3 |
| LO2a | **Wiersz „Grupy”** (ISSUE-013, O2 = GR-a — rekomendacja) — min. 56 dp: ikona `groups_rounded` (tekst pomocniczy) wyśrodkowana w kolumnie 40 dp jak kółka wierszy osób, **„Grupy”** (waga 700), obok tekstem pomocniczym „10 grup” (bez grup: „jeszcze nie ma”), z prawej ›. Pod #LO2, nad #LO3; odjeżdża przy przewijaniu. **Przy szukaniu i filtrze #LO4a go nie ma** (jak nagłówek). Cały wiersz to jeden cel; czytnik: „Grupy, 10 grup, przycisk” | wiersz | dotknięcie → [[lista-grup]] | widoczny | — | [[ISSUE-013-pairs-groups]] warunek 6 · stara: grupy jako sekcje tej listy · decyzja LO-f |
| LO3 | **Panel „bez ksywki”** — tylko gdy co najmniej dwie osoby o tym samym imieniu i nazwisku (bez wielkości liter i polskich znaków) nie mają ksywki. Powierzchnia, promień 16 dp, wnętrze 14 dp, ikona `info_rounded` w kolorze tekstu. **Jedno takie imię:** „Testyna Wymyślińska jest w dzienniku dwa razy, bez ksywki. Na kafelkach „Nowego spotkania” obie wyglądają tak samo.” (trzy razy — „trzy razy”, „wszystkie”). **Kilka:** „3 imiona i nazwiska powtarzają się bez ksywki (7 osób). Na kafelkach „Nowego spotkania” te osoby wyglądają tak samo.” Pod tekstem przycisk tekstowy **„Pokaż”** na licu tła (promień 14 dp; *Style rules applied*). Odjeżdża przy przewijaniu. **Znika, gdy filtr #LO4a jest włączony** — odstępstwo `dev` 4, przyjęte w przeglądzie `ui` 2026-12-17: kafelek filtra i liczba pod polem mówią to samo, a panel nad polem tylko spychałby wyniki w dół | panel · przycisk | „Pokaż” → filtr #LO4a, lista tylko tych osób | widoczny, gdy są takie osoby i filtr jest zdjęty | — | warunek 7 · z [[ISSUE-009-quick-add]] (przegląd `ui`) · działa przy każdej liczbie (O3) · decyzja LO-b |
| LO4 | **Pole szukania:** „Imię, nazwisko, ksywka” (od [[ISSUE-033-avatars-in-app]]; dłuższa podpowiedź ucinała się przy 200 %), ikona lupy; z tekstem ✕ „Wyczyść”. Przyklejone pod paskiem przy przewijaniu; **po dotknięciu jedzie na górę**, nagłówek (#LO2, #LO3) odjeżdża — jak [[lista-spotkan]] #1. Pod polem przy szukaniu liczba: „3 osoby” (tekst pomocniczy; czytnik ogłasza po zmianie) | pole | klawiatura tekstowa, bez wielkich liter; „Szukaj” chowa klawiaturę. Wyniki od pierwszej litery | puste, bez fokusu | — | warunek 1 · reguły [[nowe-spotkanie]] → *Search rules* 1–3 (imię, nazwisko, „imię nazwisko”, każda ksywka; fragment; bez wielkości liter i polskich znaków; każde słowo początkiem słowa osoby) · stara: lupa w pasku |
| LO4a | *po „Pokaż” z #LO3:* **filtr „Bez ksywki · 7”** — kafelek w roli *wybrane* z ✕ po prawej, jak filtr osoby [[lista-spotkan]] #2; pod polem. ✕ zdejmuje. Po dopisaniu ksywki osoba znika z filtra przy powrocie; pusty filtr zdejmuje się sam | kafelek | ✕ = zdejmij | brak | — | warunek 7 · wzór: [[lista-spotkan]] #2 |
| LO5 | **Nagłówek litery:** „A”, „B”… „Ł” po „L”, „Ś” po „S” (polski alfabet); osoby, których imię nie zaczyna się literą — „#” na końcu. Tekst pomocniczy, waga 700, 32 dp. **Nieprzypięty.** Przy szukaniu i filtrze nagłówków nie ma | nagłówek | — | — | — | warunek 1 · decyzja LO-c |
| LO6 | **Wiersz osoby**, min. 64 dp (rośnie z tekstem): kółko 40 dp z inicjałem imienia (kolor osoby; od ISSUE-033 popiersie); **„Imię Nazwisko”** (waga 700, do dwóch linii; bez nazwiska samo imię); pod nim tekstem pomocniczym jedna linia z wielokropkiem: „34 spotkania · ostatnio 2026-11-03” albo „jeszcze bez spotkań”. **Ksywka na początku tej linii** — „ksywka: Zmyślka · 34 spotkania · …” — gdy pasowała szukaniu albo gdy osoba ma bliźniaka imienia i nazwiska (jak [[nowe-spotkanie]] #6b). **Bliźniak bez ksywki** (#LO3): trzecia linia z ikoną `info_rounded` 16 dp: „bez ksywki — jest druga taka osoba”. Cały wiersz to jeden cel; czytnik: „Testyna Wymyślińska, 34 spotkania, ostatnio 3 listopada 2026, przycisk” | wiersz | dotknięcie → [[osoba]] | — | — | warunek 1, 2, 7 · stara: kółko z inicjałami, imię i nazwisko, strzałka · L-d (imię zamiast liczby) · decyzja LO-d |
| LO7 | **Szybki suwak** przy prawej krawędzi — pokazuje się przy przewijaniu, uchwyt 48 dp, dymek z literą pierwszego widocznego wiersza („T”; akcent / na akcencie). Przy szukaniu i filtrze nie ma | suwak | przeciągnięcie = przewiń | ukryty | — | warunek 1 · wzór: [[lista-spotkan]] #7 · decyzja LO-c |
| LO8 | *przy szukaniu, ostatni wiersz:* **„Dodaj „Zmyślan Testowy” jako nową osobę”** (ikona `person_add_rounded`, tekst w akcencie, 56 dp) — zawsze na końcu wyników, także przy braku wyników. Nakładka dotyku i fokusu jak przycisku tekstowego — akcent 6 %, kursor 4 % (*Style rules applied*) | wiersz | → #LO9 z pierwszym słowem w „Imię”, resztą w „Nazwisko” | — | — | warunek 3 · wzór: [[nowe-spotkanie]] #6b (ostatni wiersz) |
| LO9 | **Arkusz „Nowa osoba”** — ten sam co [[nowe-spotkanie]] #15: „Imię” (aktywne, z klawiaturą), „Nazwisko · można zostawić puste”, oba z wielką pierwszą literą; „Dodaj” — przycisk z wargą, wyłączony przy pustym imieniu. Bliźniak imienia i nazwiska: zdanie „Taka osoba już jest: Testyna Wymyślińska (ostatnio 2026-11-03).”, pole „Ksywka — żeby ich odróżnić”, „Dodaj” wyłączone do wpisania ksywki. **Zamiast „Wybierz ją” — „Otwórz ją”** (→ [[osoba]] istniejącej, arkusz znika, nic się nie zapisuje). Zamyka się ✕, przeciągnięciem, „wstecz” — bez okna (dwa krótkie pola) | arkusz | „Dodaj” → zapis, [[osoba]] nowej z paskiem „Dodano osobę.” | — | imię niepuste po obcięciu spacji; bliźniak wymaga ksywki | warunek 3 · [[data-model]] → *Rules* (ta sama ścieżka zapisu) · „Otwórz ją”: decyzja LO-e |
| LO10 | **Pasek komunikatu** od dołu (tylko O1 = b albo c): „Usunięto osobę „Testyna Wymyślińska”.” + „Cofnij”; po „Cofnij” — „Przywrócono osobę.” (2 s). Reguły czasu i czytnika: [[spotkanie]] #P8 | pasek | „Cofnij” → osoba wraca z tymi samymi `id` i łączami | — | — | warunek 8 · ADR-022 Grobinga |

## States
| Stan | Co widać |
|---|---|
| pusty | #LO1, „Jeszcze nie ma osób.” (#LO2), zamiast pola i listy: „Dodasz je przy spotkaniu albo przyciskiem „Dodaj”.” (tekst pomocniczy); bez #LO3 i suwaka |
| typowy | „157 osób w dzienniku”, od ISSUE-013 wiersz „Grupy · 10 grup” (#LO2a), pole szukania, nagłówki liter, wiersze alfabetycznie; panel #LO3 tylko przy bliźniakach bez ksywki |
| szukanie | pole na górze, klawiatura, „3 osoby”, wyniki **alfabetycznie** bez nagłówków liter (LO-c), ostatni wiersz #LO8. Bez wyników: „Nikt nie pasuje do „xyz”.” (tekst pomocniczy) i pod nim #LO8 |
| filtr „bez ksywki” | kafelek #LO4a, pod nim „7 osób”, bliźniacy alfabetycznie — obok siebie, bo mają to samo imię i nazwisko; panel #LO3 schowany |
| skrajny | **1000 osób:** płynne przewijanie (budowanie wierszy w miarę przewijania, jak lista spotkań), suwak z literą · **długie imię i nazwisko:** dwie linie, potem wielokropek · **bez nazwiska:** samo imię · **imię od cyfry albo znaku:** grupa „#” na końcu · **osoba z 80 ksywkami:** w dopisku tylko pierwsza pasująca · **tekst 200 %:** wiersze rosną, dopisek do dwóch linii, podpowiedź pola w dwóch liniach z wielokropkiem (jak na starcie), panel #LO3 łamie się; „Dodaj” w pasku z ikoną, dopóki się mieści — słowo zostaje zawsze (przegląd `ui` 2026-12-17: przy 360 dp i 200 % mieści się z ikoną) |
| błąd | błąd odczytu: zamiast #LO2 „Nie udało się odczytać osób. Szczegóły: ⋮ → Stan danych.” w kolorze błędu, bez pola i listy (jak [[ekran-startowy]] → *States*, błąd) · nieudany zapis w #LO9: arkusz zostaje z tekstem, pod przyciskiem w kolorze błędu „Nie dodano osoby. Spróbuj jeszcze raz.” |
| tryb ciemny | role z [[style]] w wartościach ciemnych; panel #LO3 na powierzchni ciemnej |
| tryb pokazywania (ISSUE-020) | bez „Dodaj”, bez #LO3, #LO8 i #LO9 — pokazuje się, nie zmienia. **Wiersz to samo imię i nazwisko:** bez ksywki (także szukanie jej nie znajduje) i bez liczby spotkań, bo wiersz pod wierszem to ranking ([[pokazywanie]]) |

## Sketch
```
┌──────────────────────────────────┐   szukanie „zmy”
│ ←  Osoby               👤+ Dodaj │   ┌──────────────────────────────────┐
│ 157 osób w dzienniku             │   │ ←  Osoby               👤+ Dodaj │
│ ┌──────────────────────────────┐ │   │ ┌──────────────────────────────┐ │
│ │ ⓘ Testyna Wymyślińska jest w │ │   │ │ 🔍 zmy                      ✕ │ │
│ │ dzienniku dwa razy, bez      │ │   │ └──────────────────────────────┘ │
│ │ ksywki. Na kafelkach …       │ │   │ 3 osoby                          │
│ │ Pokaż                        │ │   │ (Z) Zmyślana Przykładowska       │
│ └──────────────────────────────┘ │   │     12 spotkań · ostatnio 2026-… │
│ ┌──────────────────────────────┐ │   │ (Z) Zmyślek Testowski            │
│ │ 🔍 Imię, nazwisko, ksywka    │ │   │     ksywka: Zmyś · 4 spotkania … │
│ └──────────────────────────────┘ │   │ (T) Testowit Zmyślny             │
│ P                                │   │     jeszcze bez spotkań          │
│ (P) Przykładek Wymyślny          │   │ 👤+ Dodaj „zmy” jako nową osobę  │
│     34 spotkania · ostatnio 20…  │   │          klawiatura              │
│ T                                │   └──────────────────────────────────┘
│ (T) Testyna Wymyślińska          │
│     8 spotkań · ostatnio 2026-…  │
│     ⓘ bez ksywki — jest druga t… │
│ (T) Testyna Wymyślińska        ▐ │  ← suwak z dymkiem „T”
│     jeszcze bez spotkań          │
│     ⓘ bez ksywki — jest druga t… │
└──────────────────────────────────┘
```
Od ISSUE-013 między „157 osób w dzienniku” a panelem stoi wiersz `👥 Grupy  10 grup  ›` (#LO2a); przy szukaniu go nie ma.

## Taps
Ekran do oglądania; wpisywanie tylko w szukaniu i w arkuszu nowej osoby.

| Działanie | Stara | Ten ekran |
|---|---|---|
| start → szczegóły osoby przez szukanie | 3 · 1: zakładka „Osoby” · lupa · tekst · wiersz | **E-b: 3 · 1** — „Osoby” · pole · tekst · wiersz · E-a: 4 · 1 (⋮ · „Osoby” · pole · wiersz) |
| start → osoba bez szukania | 2 + przewijanie | E-b: 2 + przewijanie albo suwak |
| nowa osoba bez spotkania | 5 · 0: „+” · „Dodaj osobę” · imię · nazwisko · „Zapisz” (imię i nazwisko wpisane) | **2 · 1:** „Dodaj” · imię (pole aktywne) · nazwisko 1 · „Dodaj” 1 → 3 · 1 z nazwiskiem; po „Dodaj” od razu szczegóły (urodziny +4, [[osoba]] → *Taps*) |
| start → grupa (ISSUE-013) | 2: zakładka „Osoby” · sekcja grupy | **3:** „Osoby” · „Grupy” (#LO2a) · grupa ([[grupa]] → *Taps*) |
| bliźniak bez ksywki → ksywka dopisana | — (stara nie pokazywała, kto jest bez ksywki) | 5 · 1: „Pokaż” · wiersz · „Dopisz ksywkę” ([[osoba]] #R3) · tekst · „Zapisz ksywkę” |

## Style rules applied
- **Bez nowych ról.** Tło (ekran do czytania), tekst (imię i nazwisko), tekst pomocniczy (#LO2, dopiski, nagłówki liter), akcent (#LO1
  „Dodaj”, #LO3 „Pokaż”, #LO8), powierzchnia (panel #LO3, pole), kolory osób (kółka), *wybrane* (kafelek filtra #LO4a), pasek komunikatu
  (#LO10), przycisk z wargą (#LO9 „Dodaj”).
- **Panel #LO3 nie jest uwagą** (`WarningBox`, *uwaga / na niej*): nic się nie zepsuło, a czerwony kontener na liście ludzi straszyłby
  (decyzja LO-b). Panel niesie ikona i słowa; powierzchnia / tło 1,07 to dekoracja ([[style]] → *Decoration*).
- **Zielony napis pod nakładką — dwie decyzje z przeglądu `ui` 2026-12-17** (bez nowych wartości): (1) **„Pokaż” na panelu stoi na licu
  tła** — wprost na powierzchni panelu zielony napis pod nakładką przycisku tekstowego (akcent 6 %) miał w jasnym 4,26; na licu tła ma 4,56
  jak każdy przycisk tekstowy, a samo lico na panelu (1,07 · 1,14) jest dekoracją. Mniejsza nakładka nie pomagała (2 % → 4,48). (2) **#LO8
  ma nakładkę przycisku tekstowego**, nie wierszy — pod nakładką wierszy (tekst 6 %) zielony napis miał 4,45, z rozbłyskiem 4,02.
- **Pomiar 2026-12-17, przegląd `ui` przed stopem #2** (wartości z `theme.dart` po poprawkach `dev`, wzór WCAG 2.2, skrypt poza repo;
  nakładka zmieszana z kolorem pod nią przy kryciu 6 % — 8-bitowo 15/255 daje 4,57 jak w [[style]]). Rozbłysk przycisków tekstowych liczony
  jak w [[style]] → *Measurement* — bez niego; wiersze — z nim:

| Para | Gdzie | Jasny | Ciemny | Próg | Wynik |
|---|---|---|---|---|---|
| tekst / tło | imię i nazwisko w wierszu, „Osoby” w pasku | 11,84 | 15,42 | 4,5 | ✅ |
| tekst / tło + dotyk 6 % · + rozbłysk | imię w wierszu pod palcem albo z fokusem | 10,67 · 9,64 | 13,25 · 11,19 | 4,5 | ✅ |
| tekst / powierzchnia | zdanie panelu #LO3; ikona `info_rounded` w panelu (element) | 11,02 | 13,51 | 4,5 | ✅ |
| tekst pomocniczy / tło | #LO2, dopiski, litery #LO5, liczba wyników; ikona w trzeciej linii wiersza (element) | 5,63 | 8,50 | 4,5 | ✅ |
| tekst pomocniczy / tło + dotyk 6 % · + rozbłysk | dopiski w wierszu pod palcem | 5,07 · 4,58 | 7,30 · 6,17 | 4,5 | ✅ |
| tekst pomocniczy / powierzchnia | podpowiedź pola szukania | 5,24 | 7,44 | 4,5 | ✅ |
| akcent / tło · + nakładka 6 % · kursor 4 % | „Dodaj” w pasku, „Pokaż” na licu tła, #LO8 z nakładką akcentu (napis i ikona) | 4,94 · 4,56 · 4,68 | 7,80 · 7,08 · 7,33 | 4,5 | ✅ |
| (odrzucone w przeglądzie) akcent / powierzchnia + nakładka 6 % | „Pokaż” wprost na panelu | 4,26 | 6,14 | 4,5 | ❌ → lico tła |
| (odrzucone w przeglądzie) akcent / tło + nakładka wierszy 6 % · + rozbłysk | #LO8 z nakładką wierszy | 4,45 · 4,02 | 6,71 · 5,66 | 4,5 | ❌ → nakładka akcentu |
| na wybranym / wybrane | napis filtra #LO4a | 7,69 | 11,37 | 4,5 | ✅ |
| obrys wybranego / wybrane (element) | ✕ filtra | 3,07 | 5,75 | 3 | ✅ najciaśniej |
| obrys wybranego / tło (element) | krawędź i warga filtra | 3,57 | 7,30 | 3 | ✅ |
| biały inicjał / kolor osoby | kółko 40 dp, inicjał 18,6 sp, waga 900; kolory te same w obu trybach | 4,64–6,05 | 4,64–6,05 | 4,5 | ✅ |
| na akcencie / akcent | dymek suwaka #LO7 | 4,94 | 6,99 | 4,5 | ✅ |
| lico tła / powierzchnia | lico „Pokaż” na panelu | 1,07 | 1,14 | — | dekoracja |

Przelicz przy każdej zmianie palety. Pasek #LO10 — pomiar w [[spotkanie]] → *Style rules applied* (najciaśniej 4,90 · 5,28).
- Cele: wiersz ≥ 64 dp, „Dodaj”, „Pokaż”, ✕ filtra ≥ 48 dp. Fokus z klawiatury na wierszu — nakładka 6 % ([[style]] → *Known gaps*).

## Criteria → element
| Warunek [[ISSUE-012-persons]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 lista osób | #LO4–#LO7, *States* | wszyscy alfabetycznie po polsku; szukanie po imieniu, nazwisku i ksywce bez ogonków; liczba dotknięć w *Taps* |
| 3 dodanie osoby | #LO1, #LO8, #LO9 | arkusz z regułą bliźniaka; po zapisie szczegóły nowej osoby |
| 7 bliźniacy bez ksywki | #LO3, #LO4a, #LO6 (trzecia linia) | panel przy każdej liczbie takich osób, filtr prowadzi do nich, wiersz mówi, czego brakuje |
| 8 usuwanie osoby | #LO10 (tylko O1 = b, c) | pasek z „Cofnij” po powrocie z [[osoba]] |
| 11 wygląd i dostępność | *Style rules applied*, *States* (200 %, ciemny), #LO6 (czytnik) | — |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| LO-a | „Dodaj” jako przycisk tekstowy w pasku, nie przycisk z wargą na dole | Osoby powstają zwykle przy spotkaniu ([[nowe-spotkanie]] #15); dodanie z listy jest rzadkie, a duży zielony przycisk mówiłby, że to główne działanie ekranu | autor dodaje tu osoby często |
| LO-b | Panel „bez ksywki” nad listą, z liczbą i „Pokaż”, w roli powierzchni | Problem widać tylko na kafelkach „Nowego spotkania” — bez panelu autor nie wie, że ma bliźniaków. Działa przy każdej liczbie (O3), a przy zerze znika | autor uzna panel za natrętny — wtedy zostaje sama linia w wierszu (#LO6) |
| LO-c | Alfabetycznie, nagłówki liter bez przypinania, suwak z literą; wyniki szukania też alfabetycznie | Lista osób to spis, nie historia (tam liczy się świeżość — [[nowe-spotkanie]] *Search rules* 4). ~160 wierszy to kilkanaście ekranów — suwak z literą skraca drogę; przypięta litera nie mówi nic, czego nie mówi wiersz pod nią | autor szuka częściej najświeżej widzianych niż po alfabecie |
| LO-d | Dopisek „34 spotkania · ostatnio …” w każdym wierszu | Odróżnia bliźniaków bez ksywki (jak `personHint`) i mówi, czy znajomość żyje; stara pokazywała samo imię | wiersz za gęsty przy 200 % |
| LO-f | Grupy jako jeden wiersz nad listą (ISSUE-013), nie sekcje jak w starej (O6) | Lista osób to spis osób: sekcje grup powtarzały osobę w każdej jej grupie i spychały alfabet w dół. Grupy to ok. 10 wierszy na osobnym ekranie, o jedno dotknięcie stąd | autor szuka osoby przez jej grupę częściej niż po imieniu |
| LO-e | „Otwórz ją” zamiast „Wybierz ją” w arkuszu nowej osoby | Na liście nie ma czego wybierać; najczęściej autor wpisał kogoś, kto już jest (np. bez ogonków), więc chce do niego przejść | — |

## Open
**Rozstrzygnięte na stopie #1 [[ISSUE-013-pairs-groups]] (2026-12-17) — było `⚠️ OPEN`:** GR-a i płaska lista przyjęte. O2 (gdzie żyją grupy — #LO2a przy GR-a) i O6 (lista po grupach — rekomendacja: zostaje
płaska, LO-f). Pełna lista O1–O6: [[osoba]] → *Open*.

**Przegląd `ui` 2026-12-17 (przed stopem #2 [[ISSUE-012-persons]]):** odstępstwo `dev` 4 przyjęte i wpisane (#LO3, *States*); kolejność
„wstecz” i „Dodaj” przy 200 % przepisane według zbudowanego ekranu (*Navigation*, *States*). Pozostałe odstępstwa dotyczą [[osoba]].
Po poprawkach `dev` z przeglądu (ten sam dzień, zrzuty 40, 43): „Pokaż” na licu tła (#LO3), nakładka akcentu w #LO8, przecinki w etykiecie
czytnika #LO6, ✕ w arkuszu #LO9 — sprawdzone; pomiar w *Style rules applied*.

**Stop #1 [[ISSUE-012-persons]], 2026-12-17 („Róbmy jak rekomendujesz”): O2 = E-b, O1 = (b) (#LO10 jest).** Rozważane:
- **O2 — wejście do listy osób** ([[ISSUE-012-persons]] → *Open*): **E-b (rekomendacja): „Osoby” w pasku startu** — przycisk tekstowy
  z ikoną `group_rounded` w S1, z lewej od ⋮; 1 dotknięcie, widać od razu. Start zyskuje jeden element w pasku, który dziś jest pusty.
  **E-a: „Osoby” w menu ⋮** — start bez zmian, 2 dotknięcia, ale menu ma dziś tylko rzadkie sprawy techniczne („Stan danych”, „Odtwórz
  z kopii”), a osoby to codzienny dziennik. **Odrzucone: dolny pasek z zakładkami** „Spotkania · Osoby” — dolny pasek zajmuje „Nowe spotkanie”
  (S6, strefa kciuka), a druga instancja wejścia (podsumowanie roku ISSUE-016, wspólna historia ISSUE-019) jeszcze nie istnieje; wrócić do
  tego, gdy będą trzy cele.
- **O1 — usuwanie osoby** → [[osoba]] → *Open*; tu tylko #LO10.
- **O3 — liczba bliźniaków bez ksywki** — projekt działa przy każdej (#LO3).
