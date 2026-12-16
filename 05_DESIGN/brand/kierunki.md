---
title: "Kierunki stylu — cztery propozycje i wybór autora (ISSUE-008)"
type: design-directions
status: active
owner: ui
source: "PROJECT_BRIEF §1, §3, §4 (H2) · SESSION_STATE D-004 (postać przewodnia), D-013 (awatary i ludek w stylu osadników) · wybór autora 2026-12-16 · dawny design brief pierwszej wersji ({old_app}/docs/friendsheet_design_brief.md: „Inspiration: Duolingo”) · uwaga autora na stopie #1 (2026-12-15) · Grobing 05_DESIGN/brand/ (wzór procesu) · WCAG 2.2 · Android 48 dp"
created: 2026-12-15
updated: 2026-12-16
---

# Kierunki stylu

> Zapis tego, co autor dostał do wyboru na stopie #1 [[ISSUE-008-style]], i jego wyboru. **Po wyborze powstaje `style.md`**
> (wytyczne: role, krój, ikony, progi, pomiar), a **wartości kolorów mają jeden dom — plik motywu w kodzie**. Tabele wartości niżej
> są zapisem tego, co pokazano, nie źródłem do utrzymywania.
>
> **Makieta aktualna — wersja 9** (trwała kopia poza repo od retro 1, 2026-12-16): `file:///C:/Programowanie/Friendsheet/_prototypy/styl9/makieta-styl9.html`
> — D z pikselowymi awatarami (*Version 9* niżej); `#demo` pokazuje wypełnione i po zapisie, `#demo0` to samo z inicjałami. Źródło obok:
> `template9.html` i `build9.py` (awatary z `_prototypy/awatary-runda3/r3/avatar.json`).
> Wersje 1–8 (cztery kierunki i ludek): `file:///C:/Users/user/AppData/Local/Temp/claude/s/737640841073/scratchpad/makieta-styl.html`.
> Wyłącznie wymyślone osoby.

## History
- **Wersja 1 (2026-12-15):** kierunki A, B, C i ludek 14 × 16.
- **Wersja 2 (2026-12-15), uwaga autora na stopie #1:** *„coś w stronę Duolingo”* i *„postać … dużo więcej pikseli, bo teraz wydaje się zbyt
  prosta”* → doszedł kierunek **D — Pianka**, a ludek jest narysowany od nowa, z cieniowaniem, we wszystkich kierunkach.
- **Wersja 3 (2026-12-15), uwaga autora:** *„spróbuj, aby wyglądało to tak, jakby było z SNES-a”*, doprecyzowane: *„tylko ta maskotka miałaby taki
  SNES-owy, Sega Genesis vibe”* → ludek jako sprite 16-bit (*Postać przewodnia* niżej); kierunki ekranów bez zmian.
- **Wersja 4 (2026-12-15):** autor wybrał D z ludkiem w palecie SNES (*Choice*) i poprosił o alternatywne wersje ludka → siedem wariantów
  (*Figure variants* niżej).
- **Wersja 5 (2026-12-15):** autor pytał o ujęcie postaci, nie tylko przód → sześć ujęć z gier, w każdym sześć wariantów (*Figure views* niżej).
- **Wersja 6 (2026-12-15):** autor z obrazem referencyjnym: problem jest w samym modelu → ludek przerysowany metodą sprite'a z RPG na SNES
  (*Figure as an RPG sprite* niżej).
- **Wersja 7 (2026-12-15):** autor z kolażem postaci 16-bit: „dalej źle wygląda”; plan autora: najpierw styl ludka, potem UI → ludek
  narysowany ręcznie w czterech technikach (*Figure in 16-bit styles* niżej); zapis „D wybrany” sprostowany (*Choice*).
- **Wersja 8 (2026-12-15):** autor poprosił o sześć stylów spoza samego pixel artu → *Figure in six art styles* niżej.
- **2026-12-16, D-013:** ludek i awatary to pixel art w stylu osadników ([[awatary]]) — wersje 3–8 ludka są historią.
- **Wersja 9 (2026-12-16):** autor wybrał UI: *„Duolingo, z pikselowymi awatarami jako akcentem”* → D z awatarami z rundy 3 w dwóch
  odmianach i B do porównania (*Version 9* niżej).

## Inputs — what every direction respects
- **Wizja** ([[PROJECT_BRIEF]] §1): prywatny dziennik znajomości jednej osoby — zapis w minutę, powrót po latach.
- **Postać przewodnia** (D-004): głowa jak pianka, zielone ciało, pixel art. Żadnych obrazów z Midjourney. Od D-013 (2026-12-16): ludek to
  głowa-pianka na bazie awatara znajomych, w tym samym stylu ([[awatary]]).
- **Tryb ciemny jest Must** ([[PROJECT_BRIEF]] §3); tryb wybiera telefon.
- **Bez internetu:** krój spoza systemu jest dołączony do aplikacji (licencja OFL), nigdy pobierany. Blokada danych przepuszcza `.ttf`/`.otf`.
- **Pierwsza wersja** (dawny brief: „ciepły, zabawny, godny zaufania”, „dziennik przyjaciela”, inspiracja Duolingo, zieleń `#43A047`, krój
  Nunito) jest punktem odniesienia, nie wzorem — wygląd powstaje od nowa ([[PROJECT_BRIEF]] §2).
- **Progi** — każdy kierunek zmierzony w obu trybach, *Contrast* niżej.

## Postać przewodnia — sprite 16-bit, wersja 3
> **Historia — zastąpione przez D-013 (2026-12-16):** ludek to głowa-pianka na bazie awatara, styl osadników ([[awatary]], *Version 9* niżej).

**Tylko ludek** ma wygląd z konsoli 16-bitowej (SNES, Sega Genesis); ekrany zostają takie, jak w wybranym kierunku (autor, 2026-12-15).
Ludek jest rysowany z kształtów, więc ten sam projekt da się wyrysować w dowolnej liczbie pikseli: na makiecie 14 (było), 32, **44
(propozycja)** i 56. Na telefonie jeden piksel ludka to 1–2 dp (44–88 dp szerokości). **To nie jest arkusz póz** — zatwierdzasz go
w ISSUE-024, przed kodem animacji; tu trzy pozy na próbę: „macha”, „cieszy się”, „stoi”.

**Co daje 16-bitowy wygląd** — ograniczenia sprzętu, nie filtr:
- **Jedna paleta sprite'a: 15 kolorów i przezroczysty.** Tak było na obu konsolach: SNES — kolor 15-bitowy, palety sprite'ów po 16 kolorów,
  jeden przezroczysty; Genesis — kolor 9-bitowy (3 bity na kanał, 512 kolorów), 4 palety po 16, jeden przezroczysty
  ([List of video game console palettes](https://en.wikipedia.org/wiki/List_of_video_game_console_palettes),
  [Sega Retro: Palette](https://segaretro.org/Palette)).
- **Rampy z przesunięciem barwy:** cienie pianki idą w fiolet, cienie ciała w morski, światła w żółć — zamiast przyciemniania tego samego koloru.
- **Kontur selektywny:** jaśniejszy po stronie światła (góra, lewo), ciemny po stronie cienia; 1 px na krawędzi części stojącej z przodu.
- **Ręczny antyaliasing** na schodkach krzywizn (piksel narożny o ton ciemniejszy).
- **Oczy:** ciemna góra, kolorowy dół, odbłysk 1 × 2 px w lewym górnym rogu. Rumieniec z jaśniejszym pikselem.
- **Cień na ziemi** półprzezroczysty — na konsoli robiła to matematyka kolorów pod sprite'em, nie paleta.

**Dwie palety tej samej postaci** (role → kolor). SNES: 32 poziomy na kanał (wielokrotności 8), przejścia miękkie. Genesis: 8 poziomów na kanał
(`00 24 49 6D 92 B6 DB FF`), kolory mocniejsze. Na makiecie telefony używają palety SNES; wybór palety zapada przy arkuszu póz (ISSUE-024).

| Rola | SNES | Genesis |
|---|---|---|
| H0 wierzch pianki, odbłysk | `#F8F8F8` | `#FFFFFF` |
| H1 pianka | `#F8F0E0` | `#FFFFDB` |
| H2 pianka, półcień, krawędź wierzchu | `#E0D0D0` | `#DBB6B6` |
| H3 pianka, cień | `#B8A0B0` | `#B692B6` |
| H4 pianka, najciemniej; kontur po stronie światła | `#806880` | `#6D496D` |
| O1 kontur pianki, oczy, uśmiech | `#483048` | `#492449` |
| B1 · B2 rumieniec · jego światło | `#F89078` · `#F8C0A0` | `#FF926D` · `#FFB692` |
| G0 ciało, światło | `#C8F080` | `#B6FF49` |
| G1 ciało, jasne | `#80D058` | `#6DDB49` |
| G2 ciało | `#48A850` | `#24B649` |
| G3 ciało, cień | `#288058` | `#24926D` |
| G4 ciało, najciemniej, stopy; kontur po stronie światła | `#185848` | `#006D49` |
| O2 kontur ciała | `#102830` | `#002424` |
| I1 dół oka | `#5060A0` | `#494992` |

**Kształty w jednostkach siatki 44 × 52** (superelipsa `|u|^n + |v|^n ≤ 1`; rączka to elipsa wzdłuż kierunku `d`). Światło z lewej góry
i z przodu (−0,5; −0,6; 0,62); ton liczony z normalnej zaokrąglonej bryły.

| Część | Środek | Półosie | n / kierunek | Rampa |
|---|---|---|---|---|
| głowa | 22 · 15 | 19 · 13,2 | n 3,6 | H0–H4; płaski wierzch powyżej v = −0,58 z krawędzią H2 |
| ciało | 22 · 37,6 | 11,2 · 9,8 | n 3,2 | G0–G4; cień głowy G4/G3 tuż pod nią |
| rączka w dół | 10,6 · 36,6 (lustrzanie 33,4) | 2,5 · 4,2 | d (−0,35; 0,94) | G0–G4 |
| rączka w górę | 35 · 30,4 (lustrzanie 9) | 2,5 · 4,2 | d (0,70; −0,71) | G0–G4 |
| stopy | 17,2 i 26,8 · 47,6 | 3,9 · 2,3 | n 2,4 | G3, spód G4 |
| oczy | 15 i 29 · 14,2 | 1,95 · 3,0 | elipsa | O1, dół I1, odbłysk H0 |
| rumieńce | 9,6 i 34,4 · 19,3 | 3,0 · 1,3 | elipsa | B1, światło B2 |
| uśmiech | łuk, środek 22 · 17,4, r 2,7, 20°–160° | — | 1 px | O1 |
| cień na ziemi | 22 · 50,4 | 13 · 1,5 | elipsa | czerń 18 % |

W trybie ciemnym kontur dostaje cienką jasną poświatę, inaczej ginie na tle.
## The four directions

| | **D — Pianka** (w stronę Duolingo) | **A — Zeszyt** | **B — Piksel** | **C — Spokojny Material** |
|---|---|---|---|---|
| Trzy słowa | radosny · zachęcający · z ludkiem w roli głównej | ciepły · osobisty · spokojny | zabawny · wyrazisty · jak z gry | nowoczesny · przejrzysty · „androidowy” |
| Wygląd | białe tło, płaskie kolory; przyciski i kafelki z „wargą” na dole, które się wciskają; wybór niebieski, działanie zielone; każda aktywność i osoba ma swój kolor | kartka papieru i atrament; zieleń ludka jedynym akcentem; pole notatki w linie | grube ciemne kontury i twarde cienie jak kontur ludka | kolory liczone przez Fluttera z jednej zieleni, powierzchnie tonalne |
| Ludek | na górze ekranu, mówi w dymku („Kto dziś był?”); po zapisie podskakuje na zielonym panelu „Zapisane!” | wygląda z rogu paska | na własnej kartce na górze | tylko w pustych stanach i na starcie |
| Krój | Nunito (gruby, krągły; przyciski wersalikami) | Fraunces (tytuły) + Nunito Sans | Pixelify Sans (tytuły, przyciski) + Nunito | systemowy (Roboto) |
| Ikony | pełne, zaokrąglone, białe na kolorowym kółku | liniowe | pełne, zaokrąglone | liniowe |
| Koszt w kodzie | 1 krój · własny przycisk i kafelek z wargą (motyw Fluttera nie robi grubszej dolnej krawędzi) · kolory dla 43 aktywności w ISSUE-014 | 2 kroje · kilka własnych kształtów | 2 kroje · obrys i cień na każdym elemencie | prawie domyślny motyw, 0 krojów |
| Ryzyko | głośniejszy przy czytaniu starych notatek — ekrany do czytania zostają białe, kolor tylko w akcentach | szeryf w drobnym tekście — dlatego tylko tytuły | krój pikselowy męczy w dłuższym tekście | wygląda jak wiele innych aplikacji |

**D — co bierzemy z Duolingo, a czego nie.** Bierzemy język wizualny: wargę przycisków i kafelków, postać mówiącą w dymku, zielony panel
po udanym działaniu, pasek postępu, niebieski wybór i zielone działanie, gruby krągły krój, biel i płaskie kolory. **Nie bierzemy** ich postaci,
kroju (Feather jest ich własny), dokładnych kolorów ani dźwięków — repo jest publiczne, a aplikacja ma być własna. **Ich jasna zieleń
`#58CC02` z białym napisem ma 2,09:1** (próg 4,5:1), dlatego przycisk D w trybie jasnym jest ciemniejszy (`#1A871D`, 4,64:1), a w ciemnym
jasna zieleń ma ciemny napis (6,99:1). Bez serii dni, punktów i przypominania: to dziennik, a nie nauka na czas.

**D — elementy ekranu dodawania** (pasek postępu „kto · co · nazwa”, szary „Zapisz”, dopóki czegoś brakuje, panel „Zapisane!” z „Dalej”)
to propozycje do specyfikacji ISSUE-009, nie część ISSUE-008. Ruch (podskok, wsuwanie panelu) staje przy wyłączonych animacjach.

Polskie znaki w Fraunces i Pixelify Sans sprawdzone na zrzucie 2026-12-15; Nunito i Nunito Sans mają je w zestawie latin-ext.

### Proposed values — as shown (record, not a source)
| Rola | D jasny | D ciemny | A jasny | A ciemny | B jasny | B ciemny | C jasny | C ciemny |
|---|---|---|---|---|---|---|---|---|
| tło | `#FFFFFF` | `#131C1A` | `#F7F2E8` | `#1C1915` | `#EEF6EA` | `#0F1712` | `#F7FBF1` | `#10140F` |
| powierzchnia (pola) | `#F6F7F6` | `#1C2825` | `#FFFDF8` | `#26221D` | `#FFFFFF` | `#1A281F` | `#EBEFE6` | `#1C211B` |
| tekst | `#2F3A33` | `#ECF3EF` | `#2B2620` | `#EFE8DC` | `#1B2A1E` | `#E8F3E9` | `#191D17` | `#E0E4DA` |
| tekst pomocniczy | `#5F6A64` | `#A9B9B2` | `#6B6157` | `#B3A99B` | `#4C5F50` | `#A3B8A7` | `#424940` | `#C2C8BD` |
| akcent / na akcencie | `#1A871D` / `#FFFFFF` | `#58C452` / `#0A2A0C` | `#2F6B3A` / `#FFFFFF` | `#8CCB8F` / `#10240F` | `#2E7D32` / `#FFFFFF` | `#7BD67F` / `#0B1F0E` | `#2E6B30` / `#FFFFFF` | `#96D88F` / `#003909` |
| warga przycisku | `#0F5C14` | `#3C8F37` | — | — | — | — | — | — |
| wybrane / na wybranym | `#DDF1FF` / `#0D4E73` | `#0F3047` / `#D3EEFF` | `#DCEBD9` / `#1E4A27` | `#2E4A31` / `#CDEBCB` | `#BFE8BF` / `#123A16` | `#2C5A32` / `#DDF5DD` | `#B6F0AE` / `#002106` | `#135220` / `#B6F0AE` |
| obrys pola / wybranego | `#8C958F` / `#1C8FD0` | `#71837B` / `#3DB2F0` | `#8C8174` | `#857B6E` | `#1B2A1E` | `#9DB8A2` | `#72796F` | `#8C9388` |
| kafelek: krawędź / warga | `#E0E4E1` / `#CDD3CF` | `#33443F` / `#26332F` | — | — | — | — | — | — |
| panel „Zapisane!” / tekst | `#DDF5D4` / `#1A6B1D` | `#1E3A1E` / `#9BE68F` | — | — | — | — | — | — |

Kolory D dla aktywności i osób na makiecie (białe ikony i inicjały, każdy ≥ 4,5:1 z bielą): `#B05E14`, `#1A871D`, `#7B45C2`, `#C93A32`,
`#1A73B8`, `#B85A0B`, `#0F7C74`, `#A23C8C`. Pełna paleta dla 43 aktywności → ISSUE-014.
C to przybliżenie `ColorScheme.fromSeed` z `#43A047`; przy wyborze C wartości bierze się z Fluttera. Powierzchnia C to `surfaceContainer`.

## Contrast — measured 2026-12-15
Wzór WCAG 2.2 (luminancja względna), skrypty poza repo. Progi: tekst ≥ 4,5:1 (SC 1.4.3), elementy ≥ 3:1 (SC 1.4.11).

| Para | D jasny | D ciemny | A jasny | A ciemny | B jasny | B ciemny | C jasny | C ciemny |
|---|---|---|---|---|---|---|---|---|
| tekst / tło | 11,84 | 15,42 | 13,44 | 14,38 | 13,61 | 16,00 | 16,29 | 14,42 |
| tekst pomocniczy / tło | 5,63 | 8,50 | 5,42 | 7,56 | 6,21 | 8,66 | 8,87 | 10,89 |
| tekst pomocniczy / powierzchnia | 5,24 | 7,44 | 5,95 | 6,82 | 6,86 | 7,29 | 7,98 | 9,58 |
| na akcencie / akcent (przycisk) | 4,64 | 6,99 | 6,39 | 8,63 | 5,13 | 9,67 | 6,44 | 7,88 |
| na wybranym / wybrane | 7,69 | 11,37 | 8,20 | 7,64 | 9,44 | 6,95 | 13,17 | 7,12 |
| obrys pola / tło | 3,08 | 4,33 | 3,42 | 4,22 | 13,61 | 8,52 | 4,28 | 5,88 |
| obrys wybranego / tło (D) · akcent / tło (A–C) | 3,57 | 7,30 | 5,73 | 9,22 | 4,64 | 10,22 | 6,14 | 11,09 |
| panel „Zapisane!” (D) | 5,71 | 8,40 | — | — | — | — | — | — |

Wszystkie pary przechodzą. Najciaśniej: obrys pola w D jasnym (3,08) i przycisk D jasny (4,64). Krawędź niewybranego kafelka D (`#E0E4E1`) jest
ozdobą, nie nośnikiem: kafelek rozpoznaje się po napisie, a wybór po ikonie ✓ i obrysie 3,57:1 (SC 1.4.11 nie wymaga granicy przycisku
z napisem). Wybór zawsze ma ikonę, nie tylko kolor (SC 1.4.1). Cele dotyku ≥ 48 dp; w kodzie pilnuje ich `MaterialTapTargetSize.padded`.

## H2 — taps for a typical meeting
Typowe spotkanie: **trzy osoby, dwie aktywności, nazwa, kilka słów notatki**, wpisane tego samego wieczoru. Stara aplikacja: najkrótsza droga
z kodu (`add_meeting_screen.dart`, `person_autocomplete.dart`, `activity_autocomplete.dart`, `meeting_notes_section.dart`, `main_screen.dart`).
Kierunek nie zmienia liczby dotknięć, bo układ jest wspólny.

| Krok | Stara: dotknięcia · wpisywania | Makieta: dotknięcia · wpisywania |
|---|---|---|
| wejście „+” | 1 · 0 | 1 · 0 |
| kiedy (dziś domyślnie) | 0 · 0 | 0 · 0 |
| kto, 3 osoby | 4 · 3 (pole, potem 3× litery i podpowiedź) | 3 · 0 z „Ostatnio widzianych” (para + osoba: 2, grupa: 1) |
| co, 2 aktywności | 4 · 2 (pole traci fokus po każdym wyborze) | 2 · 0 z częstych |
| nazwa (wymagana w starej) | 1 · 1 | 1 · 1 |
| waga (domyślnie 3) | 0 · 0 | 0 · 0 (w „Więcej”) |
| zapisz | 1 · 0 (na niskim ekranie po przewinięciu) | 1 · 0 (przycisk zawsze widoczny) |
| notatka | 4 · 1 (zakładka „Spotkania”, spotkanie, pole po przewinięciu, „+”) | 1 · 1 (pole na tym samym ekranie) |
| **razem** | **15 · 7**, trzy ekrany i lista | **9 · 2** (7–9), jeden ekran |

**Wynik:** na makiecie H2 się trzyma — o 6 dotknięć i 5 wpisywań mniej. „Dalej” na panelu D to dotknięcie dodatkowe, ale panel znika też sam.
**Warunek:** osoby i aktywności są wśród ostatnich i częstych; osoba spoza kosztuje +2 dotknięcia i 1 wpisywanie, jak w starej. **Czego to nie
mówi:** czasu (w starej aplikacji mierzy go tylko autor, na telefonie) ani tego, jak często typowe osoby są naprawdę „ostatnio widziane” — to ISSUE-009.

**Droga autora — 2026-12-16, przy „tak” na stopie #1:** *„w kto bym wpisywał po prostu osoby, bo niestety rzadko się zdarza, że by to
pasowało”*, a w „Co robiliście” też *„z palca”*. Warunek z wyniku wyżej zwykle więc **nie** zachodzi. Przeliczone dla wpisywania:

| Krok | Stara | Makieta, wpisywanie |
|---|---|---|
| kto, 3 osoby | 4 · 3 | 4 · 3 — pole, potem 3× litery i podpowiedź; pole zostaje aktywne po wyborze, jak w starej |
| co, 2 aktywności | 4 · 2 (pole traci fokus) | 3 · 2 — pole zostaje aktywne po wyborze (w starej traci: wtedy 4 · 2) |
| reszta (wejście, nazwa, zapisz, notatka) | 7 · 2 | 4 · 2 |
| **razem** | **15 · 7** | **11 · 7** (12 · 7, gdy pole aktywności traci fokus) |

**Wynik po poprawce:** makieta dalej krótsza, ale tylko o 4 dotknięcia, a wpisywań tyle samo. Zysk daje notatka na tym samym ekranie
(−3), aktywne pole aktywności (−1) i zawsze widoczny „Zapisz”, a nie „Ostatnio widziani”. **Dla ISSUE-009:** pole wpisywania jest główną
drogą w „Kto” i „Co robiliście”, a nie dodatkiem pod listą; czy listy podpowiedzi zostają na ekranie i w jakiej wielkości — pytanie do
specyfikacji.

## Design decisions on the mockup (proposals for ISSUE-009, not decided here)
Układ ekranu „Nowe spotkanie” jest wspólny dla czterech kierunków, żeby porównywać wygląd. Rozstrzyga go specyfikacja ISSUE-009:
„Kiedy” jako trzy chipy (Dziś zaznaczone) · „Ostatnio widziani” i „Pary i grupy” jednym dotknięciem (wiersz ISSUE-009) · „Szukaj albo dodaj
osobę” · częste aktywności · nazwa · notatka na tym samym ekranie, „można później” ([[PROJECT_BRIEF]] §3a, krok 2) · waga i zdjęcie w „Więcej” ·
„Zapisz spotkanie” przyklejone do dołu · w D dodatkowo pasek postępu, nieaktywne „Zapisz” i panel „Zapisane!”.

## Figure variants — version 4
Po wyborze kierunku autor poprosił: *„spróbujmy jeszcze z alternatywnymi wersjami, jak mógłby wyglądać”*. Siedem wariantów, każdy w palecie
SNES, każdy w jednej palecie sprite'a (licznik na makiecie: 13–15 kolorów z 15), wszystkie trzymają się D-004:

| # | Wariant | Co inne niż klasyczny |
|---|---|---|
| 1 | Klasyczny | — (wersja 3: szeroka pianka, duże oczy z odbłyskiem, macha) |
| 2 | Wysoka pianka | głowa wyższa niż szersza, jak prawdziwa pianka; oczy-kropki; węższe ciało |
| 3 | Przypieczona | przypieczony wierzch (4 brązy zamiast bieli wierzchu; z daleka czyta się trochę jak fryzura); oczy zamknięte z radości, otwarta buzia |
| 4 | Z kiełkiem | krąglejsza głowa, kiełek z dwoma listkami na czubku; wielkie oczy z dwoma odbłyskami |
| 5 | W bluzie | ciało jako bluza z kapturem, kieszenią i sznurkami; białe trampki |
| 6 | Z notesem | trzyma niebieski notes z etykietą (dziennik); drugą ręką macha |
| 7 | Mini | duża okrągła głowa, malutkie ciało; oczy zamknięte z radości |

Wariant można łączyć (np. kiełek z 4 i twarz z 1). Wybrany wariant jest punktem wyjścia arkusza póz w ISSUE-024; do aplikacji ludek
trafia dopiero w ISSUE-024–026, więc wybór nie zmienia ISSUE-008.

## Figure views — version 5
Autor (2026-12-15): *„bardziej myślałem o jego pozycji, niekoniecznie aby był frontem do mnie, ale np. rzut izometryczny; zobacz, jakie są
popularne przedstawienia tego typu postaci, i pokaż w każdym kilka wariantów”*. Na makiecie ludek jest zbudowany jako bryła — głowa to walec
z zaokrąglonymi brzegami (pianka), ciało to zaokrąglony prostopadłościan, rączki i stopy to kapsuły i elipsoidy — i rzutowany na piksele
w palecie SNES. Dzięki temu w każdym ujęciu jest tą samą postacią. Sześć wariantów (1–4, 6, 7 z wersji 4) w sześciu ujęciach:

| Ujęcie | Kamera | Gdzie się go używa | Ile rysowania przy animacji |
|---|---|---|---|
| Przód | na wprost, 12° z góry | maskotka w aplikacji, portret w RPG | jeden zestaw póz |
| Trzy czwarte | obrót 35°, 12° z góry | ekran wyboru postaci, ilustracje | jeden zestaw; przy ruchu w obie strony — odbicie lustrzane |
| Profil | obrót 90°, prawie poziomo | platformówki (Super Mario World, Sonic) | 1–1,5 zestawu |
| Z góry, ¾ | na wprost, 42° z góry | RPG z widokiem z góry (Zelda: A Link to the Past, Chrono Trigger, Pokémon) | trzy zestawy: przód, tył, bok |
| Izometria 2:1 | obrót 45°, 30° z góry | Super Mario RPG, Habbo, gry taktyczne | dwa zestawy (skos przodem, skos tyłem), jeśli postać jest symetryczna |
| Tył ¾ | obrót 150° | postać gracza w walce (Pokémon) | jeden zestaw |

Źródła: [Unity — 2D game perspectives](https://docs.unity3d.com/Manual/Quickstart2DPerspective.html) ·
[How many sprites do different perspectives need](https://cxong.github.io/2022/03/how-many-sprites-do-different-perspectives-need) ·
[Pixelblog — Graphical Projection](https://slynyrd.com/blog/2018/4/12/pixelblog-4-graphical-projection-part-2) ·
[Fundamentals of Isometric Pixel Art](https://pixelparmesan.com/fundamentals-of-isometric-pixel-art/) (linie 2:1 ≈ 26,565°).

**Co widać na makiecie:** z góry i w izometrii najlepiej czyta się, że to pianka — dominuje jasny, okrągły wierzch, a twarz dalej jest widoczna;
z profilu twarz znika (zostaje jedno oko na krawędzi), więc to ujęcie słabe dla maskotki, która ma mówić; od przodu uniesione rączki chowają
się za szeroką głową — to wniosek dla póz w ISSUE-024 (machanie z boku głowy albo węższa głowa). Ujęcie decyduje o koszcie ISSUE-024–025
(ile zestawów póz) i o scenie na ekranie głównym (ISSUE-025), nie o ISSUE-008.

## Figure as an RPG sprite — version 6
Autor (2026-12-15), z obrazem referencyjnym (arkusz rycerza z 16-bitowego RPG: 4 kierunki × 4 klatki): *„może to nie kwestia ułożenia, ale
samego modelu — dalej coś jest z nim nie tak … spróbuj coś w tym stylu”*. **Diagnoza:** wersje 3–5 liczyły światło jak w grafice 3D na
klockach (pasy gradientu, brak kończyn), a referencja jest rysowana ręcznie. **Metoda wersji 6** (ta sama co w referencji, z własną postacią):
- ciemny kontur `#201018` wokół postaci i między częściami (głowa nad ciałem, ręka nad tułowiem, but nad nogą);
- płaskie plamy w trzech tonach na materiał (pianka, zieleń, brąz), cień po prawej i u dołu, odbłysk w lewym górnym rogu; bez gradientów;
- proporcje chibi: pianka ok. 40 % wysokości, czytelne ręce (kremowe „łapki” z pianki), nogi i buty;
- strój: zielona tunika, pasek ze złotą sprzączką, pasek torby przez pierś i torba kronikarza — dziennik w postaci; detale bez danych;
- oczy 3 × 5 z odbłyskiem 1 × 2, rumieńce, uśmiech; z boku jedno oko, buzia przy krawędzi;
- arkusz jak w referencji: przód, lewo, tył, prawo (lustro lewego) × stoi, krok, krok, akcja (macha; z boku trzyma notes); chód 4 klatki.

Sprite 40 × 48 pikseli, **15 kolorów w całym arkuszu** (jedna paleta SNES): kontur, pianka 4, zieleń 3, brąz 3, złoto, oko 2, rumieniec.
To szkic złożony z kształtów, nie ręczna praca pixel artysty: w ISSUE-024 dochodzi ręczny antyaliasing, ściśnięcie i rozciągnięcie pianki
w ruchu i dopracowanie twarzy. **Wniosek dla ISSUE-024:** arkusz póz powstaje tą metodą; ujęcie i warianty z wersji 4–5 są do niej wejściem.

## Figure in 16-bit styles — version 7
Autor (2026-12-15), z kolażem postaci z gier 16-bitowych: *„dalej źle wygląda … spróbuj jeszcze w tych różnych stylach”*. Ludek narysowany
**piksel po pikselu** (lewa połowa ręcznie, odbicie, 1 px cienia po prawej, detale po bokach dopisane), w rozmiarach jak w grach z kolażu.
Z gier brana jest tylko technika rysowania, postać zostaje własna:

| Styl | Technika jak w | Co charakterystyczne | Rozmiar · kolory |
|---|---|---|---|
| Prosty RPG | EarthBound | czarny gruby kontur, płaskie dwa tony, oczy-kropki | 16 × 23 · 14 |
| Platformówka | Super Mario World | czarny kontur, trzy tony, duże oczy z białkiem, szeroki uśmiech, białe łapki | 18 × 26 · 15 |
| Okrągły i miękki | Kirby | kontur w kolorze (śliwkowy), miękkie cienie, wysokie owalne oczy z odbłyskiem; zielone łapki i duże buty zamiast tułowia | 26 × 22 · 15 |
| Szczegółowy RPG | Chrono Trigger | ciemny kontur, cztery tony, czerwony szalik z powiewającym końcem, tunika z paskiem i sprzączką, pasek torby | 20 × 27 · 15 |
| Wyrenderowany | Donkey Kong Country | bryła 3D zamieniona na piksele (metoda wersji 5) — dla porównania | — |

Pominięte: style o realistycznych proporcjach (Contra, Castlevania, Metroid) — nie pasują do małej maskotki. „Okrągły i miękki” odchodzi od
D-004 (zielone ciało zredukowane do łapek i butów) — do decyzji autora. Wybrany styl jest techniką arkusza póz w ISSUE-024.

## Figure in six art styles — version 8
Autor (2026-12-15): *„spróbuj stworzyć tę maskotkę w następujących stylach: isometric pixel art, low poly, flat vector illustration,
16-bit / retro game art, paper cutout, isometric vector art”*. Izometria (piksele i wektor) i low poly powstają z jednego prostego modelu 3D
(walec pianki, prostopadłościan ciała, ręce, nogi, buty), więc to ta sama postać; flat vector i wycinanka są rysowane jako wektor;
16-bit to sprite „Szczegółowy RPG” z wersji 7 w scenie z gry.

| Styl | Co charakterystyczne | W aplikacji |
|---|---|---|
| Izometria w pikselach | rzut 2:1, ściany w jednym kolorze, ciemny kontur, kafelek pod stopami | PNG ze skalowaniem bez rozmycia; każda poza i kierunek to osobny rysunek |
| Low poly | bryła z trójkątów, fasetki zamiast gradientu, niskopoligonowa wysepka | wektor albo render z góry; ruch trudniejszy (klatka = nowy render) |
| Flat vector | płaskie kształty bez konturu, jeden cień na bryłę, miękkie zaokrąglenia | wektor ostry wszędzie; animacja kośćmi (np. Rive) — najtańszy ruch z listy |
| 16-bit / retro | ręczny sprite w scenie: pasy nieba, wzgórza, okno dialogowe | jak izometria w pikselach |
| Papierowa wycinanka | biały brzeg, postrzępiona krawędź, cień między warstwami, ziarno papieru | wektor z filtrami albo tekstury PNG; ruch jak flat, cięższy do policzenia |
| Izometria wektorowa | kąty 30°, ściany w trzech tonach, walec pianki z gradientem | wektor; dobry do sceny-świata (ISSUE-025) |

**Uwaga dla decyzji:** D-004 w [[SESSION_STATE]] i brief (*Should*: „ludek w pixel arcie”) mówią o pixel arcie. Wybór low poly, flat
vector, wycinanki albo izometrii wektorowej zmienia tę decyzję autora — `docs` zapisuje ją wtedy z datą i powodem.

## End goal of the figure — stated by the author (2026-12-15)
Po wersji 8 (*„niestety nic nie wygląda dobrze”*) autor opisał cel: *„chciałbym, aby to był model wyjściowy dla kolejnych awatarów dla moich
znajomych … taki „Steve” z Minecrafta, od którego ludzie tworzą własne awatary (tutaj ja będę robił za nich) … można to wykorzystywać przy
bardziej efektywnej wizualizacji statystyk”*; wzór wyglądu: osadnicy z gry Settlers II (mała postać, wiele animacji: chód, bieg, praca,
niesienie, interakcje; warianty kolorem koszulki). **To zmienia pytanie:** nie „jak wygląda maskotka”, tylko system awatarów — baza
i warianty dla osób — z wpływem na model danych (awatar przy osobie), etap 4 briefu i wizualizacje statystyk. Szukanie wyglądu ludka
w ISSUE-008 wstrzymane do decyzji autora. **Wynik (2026-12-16, D-013):** prototyp w trzech rundach → [[awatary]]; ludek-pianka
w tym samym stylu co awatary.

## Version 9 — D with pixel avatars (2026-12-16)
`pm` zapytał przed nową rundą makiet, czy UI idzie za awatarami (cały w pikselu, bliżej B), czy zostaje D z awatarami jako akcentem, czy jest
aplikacja-wzór. Autor: *„Duolingo, z pikselowymi awatarami jako akcentem”*. Ten sam ekran „Nowe spotkanie”, wartości D bez zmian od 15.12;
awatary to siatka i kolory z rundy 3 ([[awatary]]) bez zmian.

| | **D · popiersia** (rekomendacja `ui`) | **D · scena** | **B · Piksel** (dla porównania) |
|---|---|---|---|
| Osoba | popiersie 11 × 12 px w 2× na kółku w chipie; para i grupa — do trzech nakładających się kółek | „Ostatnio widziani” jako pięć całych postaci 11 × 20 px w 2× na kafelkach z wargą, imię pod spodem | jak popiersia, kółka kwadratowe |
| Ludek (szkic) | baza z rundy 3 z głową z pianki i zielonym ciałem, 3× na kafelku obok dymku „Kto dziś był?” | to samo | to samo |
| Po zapisie | ludek i wybrani (do czterech) podskakują na zielonym panelu „Zapisane!” | to samo | to samo |
| Koszt / ryzyko | najmniej miejsca na osobę; ten sam układ przed awatarami i po nich | długie imię się ucina, w rzędzie mieści się pięć osób, awatar przestaje być akcentem | krój pikselowy ma ozdobne Z, C i J — „ZAPISZ” i „Co robiliście?” czyta się gorzej |

**Przed etapem 4** (awatar przy osobie dopiero w ISSUE-033, ludek w aplikacji w ISSUE-024–026): inicjały na kolorowym kółku, tytuł „Kto dziś
był?” bez ludka, panel z ✓. Popiersie zajmuje miejsce inicjału, więc awatary wejdą bez zmiany układu. Tak wygląda D przez etapy 2 i 3.

**Reguły dla pikselowych postaci w D** (propozycja do `style.md` po „tak”):
1. **Postać nigdy na gołym tle** — na kółku albo kafelku w roli *tło awatara* (jasny błękit, w ciemnym granat). Postać nie ma konturu, więc
   potrzebuje własnego pola, jak osadnicy na trawie. W jasnym trybie kółko odcina jasne piksele **barwą, nie jasnością** (pomiar niżej).
2. **Tylko całkowite powiększenia**, bez wygładzania: 2× w chipie i na panelu, 3× w nagłówku.
3. **Imię zawsze obok:** awatar nie jest jedynym nośnikiem informacji (SC 1.4.1), więc nie podlega progowi 3:1 dla grafiki (SC 1.4.11). Wybór
   pokazuje ✓ i niebieski obrys.
4. **Ruch staje** przy wyłączonych animacjach.
5. **Kolory interfejsu D bez zmian** — *Contrast* z 15.12 obowiązuje; nowa jest tylko rola *tło awatara*.

**Pomiar tła awatara — 2026-12-16** (wzór WCAG, skrypt poza repo; wartości pokazane: jasny `#CFE8F7`, ciemny `#2B4A5C`):

| Para | na kółku | na tle ekranu |
|---|---|---|
| pianka H1, jasny | 1,12 | 1,13 |
| cień pianki H3, jasny | 1,90 | 2,42 |
| jasna skóra, jasny | 1,14 | 1,45 |
| siwe włosy, jasny | 1,04 | 1,32 |
| pianka H1, ciemny | 8,29 | — |
| czarne włosy, ciemny | 1,47 | 1,26 |
| kółko / tło ekranu | — | jasny 1,27 · ciemny 1,85 |

Wniosek: w jasnym trybie kółko nie podnosi jasności jasnych pikseli (skóra i siwe włosy mają jej nawet mniej niż na bieli); postać czyta się
dzięki barwie i cieniom rampy. W ciemnym trybie kółko pomaga też jasnością. To nie jest próg dostępności (reguła 3).

**Decyzje projektowe na makiecie** (propozycje do specyfikacji ISSUE-009): ✓ wybranego stoi po prawej stronie chipa, a awatar albo inicjał
zostaje (15.12 ✓ zastępował inicjał — przy awatarze znikałaby twarz) · para i grupa jako nakładające się kółka zamiast ikony.

**H2:** bez zmian — układ ten sam, a scena kosztuje jedno dotknięcie na osobę, jak chip (9 · 2 wobec 15 · 7).

## Choice
- ✅ **Kierunek UI: D — Pianka** (2026-12-16, autor do `pm`: *„Duolingo, z pikselowymi awatarami jako akcentem”*). Zamyka wcześniejsze
  „⚠️ OPEN — kierunek UI” (2026-12-15: najpierw ludek, potem UI — ludek rozstrzygnięty przez D-013).
- ✅ **Styl ludka: D-013** (2026-12-16) — głowa-pianka na bazie awatara, pixel art w stylu osadników ([[awatary]]). Wersje 3–8 to historia.
  Paleta ludka (zapis „paleta SNES” z 2026-12-15) — do sprawdzenia przy arkuszu póz, ISSUE-024.
- ✅ **Awatary jako akcent: D · popiersia** (2026-12-16, autor na stopie #1 [[ISSUE-008-style]]: *„tak, popiersia”*) — twarz na kółku
  w chipie osoby, para i grupa jako nakładające się kółka; scena odrzucona. Reguły postaci z *Version 9* idą do `style.md`.
