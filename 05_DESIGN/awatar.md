---
screen: "Awatar (kreator) i awatary w aplikacji"
tasks: ["[[ISSUE-033-avatars-in-app]]"]
journey-step: "PROJECT_BRIEF §3 — awatary znajomych (D-012, D-013); autor robi awatar znajomego w aplikacji"
mockup: "strona file:///C:/Programowanie/Friendsheet/_prototypy/awatary-baza/awatary.html (ISSUE-032) pokazuje postać i wybory; osobnej makiety ekranu brak — przebieg z 2026-12-30 bez stopów: autor ocenia gotowy ekran w sesji oceny (ISSUE-036)"
updated: 2026-12-30
---

# Awatar — specyfikacja

> Kreator awatara osoby i reguły pokazywania awatarów w całej aplikacji. Postać: [[awatary]] → *Base*; kółka i kolory: [[style]] → *Pixel figures*.

## Purpose
Autor składa z gotowych części postać podobną do znajomego. Od tej chwili widzi ją wszędzie tam, gdzie stał inicjał.

## Navigation
- **Wejście:** ekran osoby → kółko z twarzą (V1) albo ⋮ → „Zrób awatar” / „Zmień awatar”.
- **Wyjście:** „Zapisz awatar” → ekran osoby z paskiem „Zapisano awatar.” · ✕ i wstecz → bez zmian od razu, ze zmianami po pytaniu.

## Elements
| # | Co | Rodzaj | Dotknięcie |
|---|---|---|---|
| V1 | **Kółko 56 dp na ekranie osoby** ze znaczkiem w prawym dolnym rogu: plus, gdy awatara nie ma, ołówek, gdy jest | przycisk | → kreator |
| V2 | **Pasek:** ✕, „Awatar” | pasek | ✕ → wyjście |
| V3 | **Podgląd, stoi w miejscu:** po lewej popiersie na kółku, takie jak na listach; w środku cała postać; po prawej „Obróć” (ikona i słowo) | obraz i przycisk | „Obróć” → postać skręca o jeden z ośmiu kierunków i robi osiem kroków |
| V4 | **Wybory pod podglądem, przewijane:** fryzura · kolor włosów · skóra · zarost · okulary · nakrycie głowy i jego kolor · strój i jego kolor · spodnie · wzrost · sylwetka | kafelki z rysunkiem i nazwą; kolory jako kółka | zmienia podgląd od razu; wybrany ma niebieski obrys i ✓ |
| V5 | **„Zapisz awatar”** na dole, stoi w miejscu | przycisk główny | zapis i powrót |
| V6 | **„Usuń awatar”** na końcu wyborów, gdy awatar jest zapisany | przycisk tekstowy | pytanie, potem powrót do osoby z „Cofnij” |

**Kolejność wyborów:** najpierw to, co widać na małym kółku (głowa i kolor stroju), na końcu to, co widać tylko na całej postaci (spodnie, wzrost,
sylwetka).

**Kafelek fryzury, zarostu, okularów, stroju i nakrycia pokazuje tę samą osobę** z tą jedną zmianą, więc autor wybiera podobieństwo, a nie nazwę.
Cała postać na kafelku stoi na polu w kolorze *tło awatara*: czarne włosy giną na ciemnym licu, a biała koszula na białym.

**Znikają wybory bez skutku:** kolor nakrycia bez nakrycia, spodnie przy sukience, kolor włosów u kogoś bez włosów i zarostu. Wybrany kolor nie
przepada: wraca razem z czapką. U kogoś bez włosów „Kolor zarostu” stoi pod „Zarostem”.

## Interactions — cost of a typical avatar
Dotknięcia: kółko, około sześciu wyborów, „Zapisz awatar” — **osiem**, bez klawiatury.

## Where the avatar stands
Wszędzie tam, gdzie osoba miała inicjał: lista osób, ekran osoby, para, chipy w „Nowym spotkaniu” i w filtrze, uczestnicy spotkania, skład grupy,
statystyki, wspólna historia, pytanie o tematy. Osoba bez awatara zostaje z kolorowym inicjałem, więc lista może być mieszana.
- Kółko 28, 40 i 56 dp; piksel postaci to zawsze całkowita liczba pikseli ekranu, bez rozmycia.
- Imię stoi zawsze obok; czytnik ekranu awatara nie czyta.
- **W trybie pokazywania awatary widać** ([[pokazywanie]]); kreatora i znaczka przy kółku nie ma.
- **Widget urodzin zostaje z inicjałem** ([[widget-urodzin]] W2).

## States
| Stan | Co widać |
|---|---|
| osoba bez awatara | podgląd z domyślną postacią: krótkie brązowe włosy, kolor stroju zależny od osoby; „Zapisz awatar” od razu czynne |
| awatar zapisany, nic nie zmienione | „Zapisz awatar” nieczynne, nad nim „Bez zmian.”; po zmianie miejsce na ten wiersz zostaje, więc nic nie ucieka spod palca |
| wyjście ze zmianami | „Odrzucić zmiany?” · „Zmiany nie zostaną zapisane.” · „Poprawiaj dalej” / „Odrzuć” |
| usunięcie | „Usunąć awatar?” · „Wróci kółko z literą.” · „Zostaw” / „Usuń”, potem pasek „Usunięto awatar.” z „Cofnij” |
| błąd zapisu | „Nie zapisano. Spróbuj jeszcze raz.” nad przyciskiem, wybory zostają |
| animacje wyłączone | „Obróć” tylko obraca, bez kroków |
| szeroko (od 720 dp) | podgląd i przycisk po lewej, wybory po prawej |
| nisko (poniżej 520 dp, bez dwóch kolumn) | podgląd przewija się razem z wyborami |

## Style rules applied
- Nowa rola koloru **tło awatara** (`FriendsheetPalette.avatarBackground`): jasny `#CFE8F7`, ciemny `#2B4A5C`, wartości zmierzone w [[kierunki]].
- Kafelek wyboru z wzoru [[style]], obrazek nad nazwą; ✓ w rogu. Kółka kolorów 48 dp do dotknięcia, nazwa koloru dla czytnika; ✓ czarny albo biały, na każdym kolorze co najmniej 3:1.
- Ruch tylko po dotknięciu „Obróć”, krócej niż sekundę.

## Review
> `ui`, 2026-12-30, osobny agent bez historii, ze zrzutów: jasny, ciemny, 200 % przy 360 dp, poziomo, tryb pokazywania.

Poprawione, wszystkie sześć: całe postacie na gołym kafelku (biel do bieli 1,38:1) · pasek zapisu malał o 22 dp po pierwszej zmianie · „Kolor
zarostu” wchodził nad dotknięty kafelek (ok. 146 dp) · ✓ na skórze „śniada” 2,64:1 · ślad starego kółka wokół pierścienia w nakładających się
kółkach · „Obróć” było samą ikoną.

Zostawione jako kwestia gustu: szerokość kafelków zależy od napisu · kółka kolorów zaczynają się 9 dp na prawo od nagłówków · „zimowa”
i „z daszkiem” bez rzeczownika · ciemne włosy na granatowym kółku czyta się słabiej (1,3–1,6:1), imię stoi obok.

## Open
Pytania do autora są w [[ISSUE-036-review-session]] → *Stations*.
