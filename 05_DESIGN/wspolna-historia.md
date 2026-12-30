---
screen: "Wspólna historia"
tasks: ["[[ISSUE-019-shared-story]]", "[[ISSUE-020-show-mode]] (#W1a, układ szeroki)"]
journey-step: "PROJECT_BRIEF §3a, krok 5 — przed świętami autor wybiera osobę, parę albo grupę i widzi wspólny rok; §3c — czego nauczył prototyp"
mockup: "brak — przebieg z 2026-12-30 bez stopów: autor ocenia gotowy ekran w sesji oceny (ISSUE-036)"
updated: 2026-12-30
---

# Wspólna historia — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-020 tryb pokazywania i telewizor, ISSUE-033 awatary).
> Reguły liczenia: [[ISSUE-019-shared-story]] → *Acceptance Criteria* i *Technical Notes*.

## Purpose
Autor siada do życzeń i w minutę przypomina sobie rok z jedną osobą, parą albo grupą: co robili, co wtedy zapisał, jak to wyglądało. Ekran do
czytania, nie do wpisu.

## Navigation
- **Wejście:** [[osoba]] → wiersz „Wspólna historia” pod „Spotkania razem” · [[osoba]] → sekcja „Para” → „Wspólna historia” (od razu oboje) ·
  [[grupa]] → wiersz pod nagłówkiem · start → ⋮ → „Wspólna historia” → najpierw arkusz W10.
- Wpis → [[spotkanie]]; wpis zwinięty rozwija się do dni, dzień → [[spotkanie]]. Miniatura → podgląd ([[zdjecia]]) z „Pokaż spotkanie”.
- „Wstecz” → ekran, z którego przyszedłeś. Wybór, rok i N trzymają się, dopóki ekran jest na stosie; nic się nie zapisuje.

## Elements in order
| # | Element | Typ | Akcja |
|---|---|---|---|
| W1 | Pasek: ← · „Wspólna historia” · „Zmień” z ołówkiem; przy dużym tekście sam ołówek (opis dla czytnika „Zmień osoby”), żeby tytuł nie malał | pasek | wstecz · „Zmień” → W10 |
| W1a | **„Pokaż innym”** ([[ISSUE-020-show-mode]]): ikona w pasku, w akcencie → okno [[pokazywanie]] #T1; włącza tryb z tą samą historią | ikona | → T1 |
| W2 | **Czyja:** kółka (jedno 56 dp albo do trzech po 40 dp) i nazwa (22–24 sp, 800): „Testowa Wymyślińska” · „Testowa i Zmyślony” · nazwa grupy, gdy wybrani to dokładnie jej skład · inaczej „Testowa, Zmyślony, Wymyślona +2”. Pod spodem tekstem pomocniczym przy grupie „5 osób” | nagłówek | — |
| W3 | **Kafelki:** od trzech osób „Wszyscy” albo „Co najmniej 3 z 5”, przy dwóch „Razem” — ze strzałką w dół → W9 · „Wszystkie lata” z pustym kółkiem, po włączeniu z ✓ (jak „Łącznie” na [[statystyki]]) | kafelki wyboru | — |
| W4 | „34 wspólne spotkania od 2009” (jedna osoba: „34 spotkania od 2009”) — cała historia przy tym wyborze, nie sam rok. Przy „co najmniej 1 z …” bez słowa „wspólne”, bo liczą się też spotkania z jedną osobą | tekst pomocniczy | — |
| W5 | **„Najczęściej w 2026”** (przy wszystkich latach „Najczęściej”) i do czterech aktywności z liczbą spotkań: kółko 28 dp, „Planszówki 5”. Dopiero od trzech spotkań w tym, co widać, i tylko aktywności, które były co najmniej dwa razy | rząd | — |
| W6 | **„Tematy do rozmowy · 5”** z ⌄ — liczba to otwarte; gdy są same omówione: „Omówione tematy · 2”. Rozwija w miejscu: otwarte (od najnowszego), potem „Omówione w 2026”. Od dwóch osób pod tematem, czyj jest. Bez tematów — nie ma wiersza | wiersz | rozwija |
| W7 | **Wpisy** od najnowszego: kółko aktywności 40 dp, nazwa (700), dzień i „także: Zmyślony, Przykładowa +3”; przy N < M „nieobecni: Wymyślona”; notatki na powierzchni, po jednej w linii, do pięciu, dalej „Pokaż wszystkie notatki · 12”; zdjęcia w jednym rzędzie do czterech, na czwartym „+8”. Zaplanowane: „· zaplanowane” | lista | → spotkanie |
| W7a | **Wpis zwinięty:** „Planszówki · 5 razy”, „od 2026-01-10 do 2026-11-03”, notatki i zdjęcia wszystkich (dzień raz, nad jego notatkami), ⌄. Rozwinięty: każdy dzień osobno — nazwa, „także: …”, pod nim jego notatki w całości i jego zdjęcia; wspólnego bloku notatek wtedy nie ma | wiersz | rozwija |
| W7b | Przy „Wszystkie lata” nagłówki lat: „2026 · 12” | nagłówek | — |
| W8 | **Rok** na dole pod kciukiem — ten sam pasek co na [[statystyki]] (#ST2): strzałki, przeciąganie, dotknięcie otwiera listę lat; podpis „12 spotkań”. Przy „Wszystkie lata” go nie ma | pasek | — |
| W9 | **Arkusz „Ilu z nich razem?”**, pod tytułem „W 2026” albo „Wszystkie lata”: „Wszyscy (5) · 3 spotkania”, „Co najmniej 4 z 5 · 9 spotkań”… Liczby z tego, co widać (rok albo wszystkie lata). Pomija N, które dają to samo co większe N, i te bez spotkań; „Wszyscy” stoi zawsze | arkusz wyboru | dotknięcie wybiera i zamyka |
| W10 | **Arkusz „Czyja historia?”:** pole „Osoba, para albo grupa”; bez wpisanego tekstu „Wybrane” (kafelki z ✓, dotknięcie zdejmuje) z „Wyczyść”, „Pary i grupy”, „Ostatnio widziani”; przy pisaniu podpowiedzi osób i grup. Na dole przycisk z wargą „Pokaż historię · 5 osób” | arkusz | przycisk zamyka i pokazuje |

## States
| Stan | Co widać |
|---|---|
| czytanie | wskaźnik i „Czytam historię…” |
| rok bez kompletu | „W 2026 ani razu w komplecie.” i przycisk obrysowany „Co najmniej 3 z 5 · 4 spotkania” |
| rok bez spotkań | „W 2026 nie było wspólnych spotkań.” (jedna osoba: „W 2026 nie było spotkań.”) |
| nigdy w komplecie | grupa: „Jeszcze nigdy w komplecie.”, para: „Jeszcze bez wspólnych spotkań.”; bez paska roku; przycisk „Co najmniej 11 z 14 · 1 spotkanie w 2026”, a gdy w tym roku nic nie daje — największe N z całej historii, które włącza „Wszystkie lata” |
| osoba bez spotkań | „Jeszcze bez spotkań.”; bez paska roku i kafelków |
| nikogo nie wybrano | przycisk W10 nieaktywny |
| wybrana osoba zniknęła | znika z wyboru; gdy nie ma już nikogo — powrót |
| błąd | „Nie udało się odczytać historii.” w kolorze błędu |
| skrajny | grupa 47 osób: W9 pomija powtórzenia · 34 notatki: pięć i „Pokaż wszystkie notatki · 34” · 565 spotkań przy „Wszystkie lata”: lista buduje się przy przewijaniu |
| tryb pokazywania ([[ISSUE-020-show-mode]]) | bez notatek, tematów i W1a; „Kto?” z ikoną osób zamiast „Zmień” ([[pokazywanie]]) |
| poziomo, od 720 dp | dwie kolumny: po lewej wybór i rok, po prawej wpisy; do trzech większych zdjęć ([[pokazywanie]] → *Wide layout*) |

## Czytnik ekranu
Wpis to jeden przycisk: „Planszówki u Testowej, 2026-11-07, także: Zmyślony” — notatki i zdjęcia są osobnymi elementami pod nim. Zwinięty mówi
„5 razy” i „zwinięte / rozwinięte”. Zmiana roku i N ogłasza liczbę spotkań.

## Taps
Osoba → historia: 1 z jej ekranu. Grupa z menu startu: ⋮, „Wspólna historia”, kafelek grupy, „Pokaż historię” = 4. Poprzedni rok: 1.

## Review — 2026-12-30 (`ui`, osobny agent bez historii, zrzuty z emulatora)
Nic nie blokowało. 14 uwag, poprawionych 12: zdanie o komplecie przy grupie, która nigdy w nim nie była · „wspólnych” przy „co najmniej 1” ·
rok przy „Najczęściej” i w arkuszu W9 · notatki pod swoim dniem po rozwinięciu serii · strzałki w kolorze akcentu ([[style]] → *Icons*) ·
liczba przy tematach to otwarte · wyrównanie „Pokaż wszystkie notatki” i zdjęć do panelu notatek · większe kółka pary · ołówek w akcencie ·
„·” nie zostaje na końcu linii · pole szukania wraca do jednej linii.
Zostawione wtedy, bo dotyczą wspólnych elementów na wielu ekranach; oba zrobione w [[ISSUE-033-avatars-in-app]]: wysokość pustego pola z dwuliniową podpowiedzią
w siedmiu innych polach (nr 10) i ✕ w arkuszach o 12 dp bliżej środka w jednej z dwóch ramek (nr 14).

## Open — sesja oceny (ISSUE-036)
- „Zmień” dokłada osoby do już wybranych, więc następna osoba do życzeń to: „Zmień”, „Wyczyść”, osoba, „Pokaż historię”. Czy „Zmień” ma
  zaczynać od pustego wyboru?
