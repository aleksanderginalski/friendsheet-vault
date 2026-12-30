---
title: "Awatary znajomych — prototypy (ISSUE-031) i baza (ISSUE-032)"
type: design-prototype
status: active
owner: ui
source: "SESSION_STATE D-012 · ISSUE-031 stop #1 (2026-12-16: D1 = gotowa baza LPC, D2 = „Z kim najczęściej w roku”) · Universal LPC Spritesheet Character Generator (sheet_definitions, palette_definitions, CREDITS) · WCAG 2.2"
created: 2026-12-16
updated: 2026-12-30
---

# Awatary znajomych — prototyp

> Zapis tego, co autor dostał na stopie #2 [[ISSUE-031-avatar-prototype]]. Cel z D-012: baza awatarów znajomych („jak Steve”),
> w stylu osadników z Settlers II, do statystyk. Prototyp (nietrwały, poza repo, bez internetu):
> `file:///C:/Users/user/AppData/Local/Temp/claude/s/571851057530/scratchpad/avatar-proto/index.html` — `#static` na końcu adresu
> pokazuje stan końcowy bez ruchu. Wyłącznie wymyśleni znajomi i wymyślone liczby.

## What the prototype shows
1. **„Z kim najczęściej” w 2026** — czterech znajomych w dwóch wersjach obok siebie, w trybie jasnym i ciemnym, w ramce ekranu
   360 × 800 (widać, ile ekranu zajmuje każda wersja):
   - **z awatarami:** każdy znajomy idzie drogą, której długość to liczba spotkań, staje na jej końcu i odwraca się przodem;
     przy wyłączonych animacjach od razu stoi na końcu. **Decyzja projektowa (po przeglądzie):** liczba stoi przy końcu drogi od
     początku, a znajomy do niej dochodzi — dane nie czekają na ruch (przy 70 px/s dojście do 23 trwa ok. 3,8 s);
   - **bez awatarów:** imię, pasek, liczba. Obie wersje mają te same kroje, grubości i rozmiar liczby — różni je tylko awatar.
2. **Jak powstaje awatar:** ta sama baza warstwa po warstwie — ciało i głowa → spodnie i buty → koszulka → włosy → kolory.
3. **Kreator:** siedem wyborów na znajomego (sylwetka, skóra, fryzura, kolor włosów, krój koszulki, jej kolor, kolor spodni);
   podgląd chodzi w czterech kierunkach; czterej znajomi do wczytania jednym dotknięciem.

## Base — what was checked
- **Baza:** Universal LPC Spritesheet Character Generator, pobrane 2026-12-16 tylko te arkusze, których prototyp używa (32 pliki:
  chód i spoczynek, warstwy z listy niżej). Klatka 64 × 64, cztery kierunki; chód 8 klatek i klatka stania, spoczynek 2. Wszyscy
  znajomi mają te same buty, bo kreator nie daje ich wyboru.
- **Falsyfikator (krok 0) przeszedł:** każda warstwa jest narysowana w jednej rampie sześciu odcieni swojego materiału (skóra „light”,
  tkanina „white”, włosy „orange”), więc podmiana koloru to dokładna zamiana sześciu barw na sześć innych. Składanie i podmiana
  działają w przeglądarce z pliku, bez internetu. Oczy w głowie mają własne barwy i zostają niezmienione.
- **Rozmiar:** postać zajmuje ok. 30 × 48 z 64 × 64 pikseli. W statystyce jeden piksel postaci = 1 px CSS (na telefonie 2–3 piksele ekranu).

## Measured on the prototype
- **Wysokość:** wiersz z awatarem ok. 86 px, wiersz bez awatara ok. 53 px (zmierzone na zrzucie) — wersja z awatarami jest ok. **1,6 raza wyższa**. Czterech
  znajomych mieści się na ekranie w obu wersjach; dziesięciu z awatarami zajęłoby ok. 860 px, czyli więcej niż jeden ekran telefonu.
- **Tryb ciemny:** ciemny kontur bazy (`#271920`) zlewa się z ciemnym tłem, ale na zrzucie postać czyta się dzięki skórze i koszulce,
  także przy czarnych włosach. Droga niesie liczbę, więc liczona jak element (próg 3:1, WCAG 2.2 SC 1.4.11) względem trawy:
  jasny — wypełnienie 3,39, obrys 6,00; ciemny — wypełnienie 5,18. Kolory drogi są robocze, nie styl aplikacji (ISSUE-008).
- **Dostępność:** każda droga z awatarem ma opis dla czytnika („imię: N spotkań”), bo liczba jest narysowana, nie napisana.

**Do specyfikacji w aplikacji (z przeglądu `ui`, 2026-12-16), jeśli pomysł przejdzie:**
- liczba jako tekst, nie rysunek — inaczej nie rośnie z czcionką systemu (WCAG 2.2 SC 1.4.4); czytnik nie powinien czytać imienia dwa razy;
- zapas nad głową: w prototypie 0 px (włosy od y = 12 w klatce), więc kapelusz, kok albo kucyk zostałyby ucięte;
- liczby obok postaci, a nie w kolumnie, trudniej porównać wzrokiem w pionie — cecha formy „postać stoi przy swojej liczbie”;
- na telefonie postać ma ok. 8 mm wysokości (na monitorze ok. 13 mm) — rozpoznawalność twarzy ocenić na telefonie.

## Licences of the layers used
Licencja jest **osobna dla każdej warstwy** i każda wymaga podania autorów (w aplikacji bez internetu: lista na ekranie „O aplikacji”).

| Warstwa | Licencje do wyboru |
|---|---|
| ciało (męska, kobieca) · głowa męska i kobieca · buty · spodnie · koszulka z długim rękawem · włosy gładkie | OGA-BY 3.0 · CC-BY-SA 3.0 · GPL 3.0 |
| koszulka z krótkim rękawem · włosy kręcone | OGA-BY 3.0 |
| włosy bob | CC0 |
| **włosy potargane** | **tylko CC-BY-SA 3.0 · GPL 3.0** — awatar z tą warstwą byłby na CC-BY-SA |

Wniosek: z tej bazy da się złożyć awatary wyłącznie z warstw OGA-BY i CC0 — wtedy obowiązuje tylko podanie autorów, bez „tej samej
licencji”. Autorów każdej warstwy wypisuje prototyp (sekcja na dole) i arkusz `licencje.csv` obok prototypu (z pól `credits`
w definicjach warstw bazy); pełna lista całej bazy to `CREDITS.csv` w repo LPC.

## Round 2 candidate — Settlers II proportions (2026-12-16)
Autor na stopie #2: postacie LPC „trochę zbyt bulky”, chce bliżej osadników z Settlers II. **Diagnoza:** LPC to proporcje chibi
(duża głowa, szeroki tułów, postać 28 × 47 px); osadnik jest smukły i mały, widziany po skosie.

**Prior art:** oryginalnych grafik Settlers II nie wolno użyć, a otwarty remake Return to the Roots wymaga plików oryginalnej gry.
Otwarta gra **Widelands** ma **własną** grafikę w tym stylu: tragarze i robotnicy czterech plemion, chód w sześciu kierunkach (siatka jak
w Settlers II), chód z ładunkiem, spoczynek, a dla każdej klatki maska koloru gracza (`*_pc.png`), czyli podmiana koloru stroju.
Licencja: „GPL v2+; część zasobów na licencjach Creative Commons — patrz foldery” (README repo `widelands/widelands`).

| | LPC (runda 1) | Widelands, tragarze |
|---|---|---|
| Postać (bez pustych pikseli) | 28 × 47 px | 11–19 × 21–32 px (cesarstwo 13 × 25, barbarzyńcy 11 × 21, Atlantydzi 14 × 27, Fryzowie 19 × 32) |
| Rysunek | ręczny pixel art, kontur | render z modelu 3D, miękkie brzegi |
| Kierunki · ruchy | 4 · chód, bieg, akcje | 6 · chód, chód z ładunkiem, praca (zależnie od zawodu) |
| Co da się zmienić | warstwy: sylwetka, skóra, włosy, strój + kolory | wybór postaci (plemię, zawód) + jeden kolor (strój) |

Porównanie w tej samej skali (×4, nietrwałe): `file:///C:/Users/user/AppData/Local/Temp/claude/s/571851057530/scratchpad/avatar-proto/shots/compare-scale.png`.
Otwartej bazy w stylu Settlers II **z warstwami** (fryzura, skóra) nie znaleziono (jedno wyszukiwanie 2026-12-16) — przy takim wyborze
bazę z warstwami rysuje autor albo grafik.

## Round 2 — Widelands figures (2026-12-16)
Autor: *„tak, zrób drugą rundę na Widelands”*. Prototyp (nietrwały, ten sam folder co runda 1):
`file:///C:/Users/user/AppData/Local/Temp/claude/s/571851057530/scratchpad/avatar-proto/runda2.html` — `#static` bez ruchu,
`#static-s1` / `-s3` inna wielkość postaci.

- **To samo co w rundzie 1:** czterech wymyślonych znajomych, te same liczby, ta sama statystyka z awatarami i bez, jasny i ciemny,
  ramka 360 × 800, liczba przy drodze od początku.
- **Postacie:** 8 z czterech plemion — tragarz i tkaczka (Cesarstwo, Atlantydzi), tragarz i tkaczka (Barbarzyńcy), tragarz
  i oberżystka (Fryzowie). Pominięte Amazonki: proporcje tak samo masywne jak LPC. Tkaczka Barbarzyńców ma wzorzysty strój, który
  po przekolorowaniu wygląda jak szachownica — w statystyce zastąpiona oberżystką.
- **Awatar = 2 wybory:** postać (8) i kolor stroju (8) — 64 zestawienia. Maska koloru działa jak w grze: zabarwia tylko strój.
- **Wielkość do wyboru:** 1× jak w grze, 2× (domyślnie), 3×. Przy 3× widać miękkie brzegi renderu.
- **Wysokość wiersza** (zmierzone na zrzucie): 1× ok. 74 px, 2× ok. 100 px, 3× ok. 126 px; bez awatara ok. 53 px. Postacie są
  smuklejsze niż w LPC, ale wiersz nie jest niższy, bo postać jest wysoka i wąska.
- **Ruch:** chód w prawo (10 klatek), na końcu drogi postać staje skosem do patrzącego. Widelands ma 6 kierunków; prototyp używa dwóch.

## Reference — The Settlers II measured (2026-12-16)
Autor po rundzie 2: *„dalej to nie to”*; udostępnił swoją kopię gry (GOG) jako wzór. **Gra służy wyłącznie do pomiaru** — wyciągnięte
obrazy leżą w katalogu tymczasowym sesji; tu są tylko liczby i słowa. Odczyt plików `.bob` według otwartego opisu formatu z libsiedler2
(Return to the Roots). Zmierzone na 72 klatkach (12 zawodów × 6 kierunków, krok 0):

| | Settlers II | runda 2: Widelands | runda 1: LPC |
|---|---|---|---|
| Postać (bez pustych pikseli) | **13 × 19 px** (szer. 9–20, wys. 13–25 z narzędziem) | 13–15 × 25–29 px | 28 × 47 px |
| Kolory w jednej klatce | **9–25, mediana 18**; ciało we wszystkich klatkach — 12 | 134–151 (render) | 22 |
| Kontur | **brak** (ciemne piksele ok. 3 %) | brak, miękkie brzegi | ciemny kontur wokół wszystkiego |
| Strój w kolorze gracza | **ok. 35–40 % pikseli** — mocna plama koloru | maska na stroju | — |
| Głowa do wysokości | **ok. 1/3** | ok. 1/4 | ok. 0,43 (chibi) |
| Ruch | **6 kierunków × 8 klatek chodu** | 6 kierunków, 10 klatek | 4 kierunki, 8 klatek |

**Budowa osadnika = warstwy.** Wszyscy robotnicy mają **jedno wspólne ciało** (nogi i tunika w kolorze gracza, 2 warianty: zwykły
i gruby), a zawód to **nakładka**: głowa z czapką albo fryzurą i narzędzie. To ten sam model co „Steve”: baza + głowa + kolor stroju.

**Czym jest „to” (wniosek):** postać mała (ok. 13 × 19), rysowana piksel po pikselu, płaskie kolory bez konturu, kilkanaście kolorów,
strój jako jedna duża plama koloru, głowa ok. 1/3 wysokości. LPC jest za duże, za szczegółowe i z konturem; Widelands — za realistyczne
i miękkie (render). **Żadna gotowa otwarta baza tego nie daje** — bazę trzeba narysować od zera w tej specyfikacji, własnym projektem
(bez odrysowywania postaci z gry).

## Round 3 — own figure drawn to the measured spec (2026-12-16)
Autor: *„tak, narysuj próbną postać”*. Prototyp (trwała kopia poza repo, sama nasza grafika — punkt startu ISSUE-032):
`file:///C:/Programowanie/Friendsheet/_prototypy/awatary-runda3/runda3.html`; siatki postaci w `draw_avatar.py`, klatki w `r3/avatar.json`.

- **Postać narysowana od zera**, piksel po pikselu (siatka zapisana znakami, jeden znak = rola koloru), bez kopiowania kształtów z gry:
  przód i 8 klatek chodu w prawo, trzy fryzury (krótkie, długie, kok). Ciało: głowa, koszulka z krótkim rękawem, spodnie, buty.
- **Zgodność ze specyfikacją z *Reference*:** 11 × 19 px (z kokiem 11 × 20) · 14–15 kolorów na postać · bez konturu · koszulka jedną
  rampą 4 odcieni · ciało wspólne, fryzura osobną warstwą. **Odstępstwo:** głowa ok. 0,37 wysokości (wzór ok. 0,32) — do skrócenia
  o jeden rząd, jeśli kierunek trafi.
- **Awatar = 5 wyborów:** fryzura (3), kolor włosów (5), skóra (3), koszulka (8), spodnie (3) — 1080 zestawień. Każda nowa fryzura,
  okulary czy czapka to jedna warstwa: ok. 20–40 pikseli na klatkę.
- **W statystyce:** postać idzie w prawo (8 klatek), na końcu drogi staje przodem; wielkość 1×, 2× (domyślnie), 3×.
- **Nie ma jeszcze:** 5 pozostałych kierunków, innych ruchów (niesienie, praca), drugiej sylwetki.

## Base — what the figure is made of (ISSUE-032, 2026-12-30)
> Obowiązująca specyfikacja postaci. Rysunek: jeden plik Dart bez zależności; prototyp i strona do obejrzenia leżą poza repo w
> `_prototypy/awatary-baza/` (`awatary.html` otwiera się z dysku, bez internetu). Od [[ISSUE-033-avatars-in-app]] prawdą jest
> `lib/avatar/figure.dart` w aplikacji; kopia w prototypie zostaje do oglądania.

- **Siatka 19 × 24 px**, stopy zawsze w ostatnim wierszu. Postać 16, 18 albo 20 px wysokości (niska, średnia, wysoka); z kokiem albo czapką
  do 23; szerokość z rękami 9–13. Głowa 6 wierszy: 0,30–0,38 wysokości, u średniej 0,33 (runda 3: 0,37, wzór ok. 0,32).
- **Osiem kierunków = 5 rysowanych + 3 lustrzane.** Lustro przenosi też światło na drugą stronę; na tak małej postaci tego nie widać.
- **Chód: 8 kroków** i osobne stanie. W każdym kroku co najmniej jedna stopa stoi na ziemi, a ciało opada o piksel, gdy ciężar przechodzi
  na nogę.
- **Znak = rola, nie kolor** („jasna strona koszulki”), więc jeden rysunek starcza na wszystkie kolory. 14–16 ról na zwykłą postać, najwyżej 24
  z czapką, okularami i brodą.
- **Tułów, ręce i nogi z reguł** (wzrost, sylwetka, strój, krok), **głowa, włosy i dodatki rysowane ręcznie**, po jednym rysunku na kierunek.

| Wybór | Opcje |
|---|---|
| wzrost | niski · średni · wysoki |
| sylwetka | drobna · zwykła · barczysta · krągła |
| skóra | 6 odcieni |
| fryzura | bez włosów · jeżyk · krótkie · do góry · zakola · loki · z grzywką · do ramion · długie · kucyk · kok |
| kolor włosów (także zarostu) | 10: od czarnego do białego, różowy, niebieski |
| zarost | bez · kilkudniowy · wąsy · broda |
| strój | krótki rękaw · długi rękaw · sukienka; 12 kolorów |
| spodnie | 6 kolorów (przy sukience ich nie ma) |
| okulary | bez · okulary · ciemne |
| nakrycie głowy | bez · z daszkiem · zimowa · kapelusz; 12 kolorów |

**Ile kosztuje nowa warstwa:** fryzura albo dodatek to 5 małych rysunków (po jednym na kierunek, 20–60 pikseli); chodu nie trzeba rysować, bo głowa
porusza się w całości. Nowy strój to reguła na rękawy albo spódnicę. Nowy kolor to trzy liczby.

**Popiersie:** 14 wierszy liczonych od głowy, więc kok i czapka wystają w górę, a twarz zostaje w tym samym miejscu. Kółko 28 dp = 2×, 40 dp = 3×,
56 dp = 4× (w [[style]] było 3× w nagłówku; przy 14 wierszach kółko 56 dp mieści równo cztery).

**Czapka chowa włosy,** które są nad jej brzegiem: loki i kok nie wychodzą przez czapkę.

**Próba na ślepo** (osobny agent opisywał losowe popiersia bez podpowiedzi, trzy rundy, po każdej poprawki): w ostatniej rozpoznane czapki zimowe 3 z 3,
kapelusze 2 z 2, okulary 4 z 4, ciemne okulary 2 z 2; wcześniej fryzury u 19 z 20 osób bez czapki. Poprawione po niej, a obejrzane już tylko przez agenta, który rysował:
czapka z daszkiem (wyglądała jak kask, teraz daszek w bok), wąsy (jak krótka broda), kok (jak stożek).

**Włosy w kolorze skóry** zlewały się z twarzą i brodą, więc rysunek sam je przyciemnia (jasne rozjaśnia), gdy oba kolory są prawie takie same.

## Not decided here
Kto rysuje bazę na stałe, czy pianka (D-004) zostaje, zmiana briefu — odpowiedzi autora na stopie #2, zapis w [[ISSUE-031-avatar-prototype]]
i w [[SESSION_STATE]] (D-013).
