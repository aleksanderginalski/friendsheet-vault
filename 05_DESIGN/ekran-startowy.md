---
screen: "Ekran startowy"
tasks: ["[[ISSUE-005-data-state-screen]] (menu ⋮)", "[[ISSUE-007-restore]] (menu ⋮)", "[[ISSUE-009-quick-add]]"]
journey-step: "PROJECT_BRIEF §3a, krok 1 — stąd autor zaczyna dodawanie spotkania"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/nowe-spotkanie/makieta-nowe-spotkanie.html (sekcja „Ekran startowy”), 2026-12-16 — trwała kopia poza repo, w _prototypy/"
updated: 2026-12-16
---

# Ekran startowy — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia. Do [[ISSUE-009-quick-add]] ekran był nazwą i menu ⋮ bez
> własnej specyfikacji (menu: D1 w [[stan-danych]], D17 i O2 w [[odtworzenie]]). **Lista spotkań to ISSUE-010** — ta specyfikacja jej nie
> zaczyna i nie zostawia na nią miejsca na zapas.

## Purpose
Pierwszy ekran aplikacji: stąd autor dodaje spotkanie i widzi, że dziennik jest na miejscu (liczba spotkań) i ma kopię (uwaga, gdy nie ma).

## Navigation
- Start aplikacji → ten ekran. Powrót z „Nowego spotkania” (zapis albo odrzucenie), ze „Stanu danych” i z „Odtwórz z kopii” → ten ekran,
  czytany od nowa.
- Menu ⋮ bez zmian: „Stan danych”, „Odtwórz z kopii”.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| S1 | Górny pasek z menu ⋮ („Stan danych”, „Odtwórz z kopii”) | pasek · menu | bez zmian | — | — | D1 [[stan-danych]] · D17 |
| S2 | „Friendsheet” — tytuł ekranu (waga 800) | nagłówek | — | — | — | jak dziś |
| S3 | **Liczba spotkań:** „1029 spotkań w dzienniku” (polska odmiana: 1 spotkanie, 2–4 spotkania, 5+ spotkań; twarda spacja między tysiącami od pięciu cyfr — S-c). Pusta baza: „Jeszcze nie ma spotkań.” Tekst pomocniczy | tekst | — | z bazy | — | warunek 5 [[ISSUE-009-quick-add]] (po zapisie o jeden więcej) · decyzja projektowa S-a |
| S4 | **Uwaga o kopii** (D16 = tak): ten sam kontener i te same zdania co #8 [[stan-danych]] (nieudana próba; brak kopii; kopia starsza niż 7 dni), pod nim przycisk tekstowy „Stan danych” | uwaga · przycisk | „Stan danych” → [[stan-danych]] | widoczna, gdy jest zdanie | — | D16 [[stan-danych]] → *Open* niżej |
| S5 | **Przypomnienie do przejścia:** ikona informacji i „Do przejścia wpisuj spotkania w starej aplikacji. Spotkanie dodane tutaj zatrzyma następne wczytanie kopii.” Tekst pomocniczy. Widoczne, dopóki istnieje „Wczytaj kopię” (D9 [[stan-danych]] — do ISSUE-023) | tekst | — | widoczne | — | wariant „odmowa” decyzji o ponownym imporcie ([[ISSUE-009-quick-add]], plan) · CURRENT_STATE → *Until the switch* |
| S6 | **„Nowe spotkanie”** — wypełniony przycisk z wargą na całą szerokość, przy dolnej krawędzi (strefa kciuka), z ikoną dodawania | przycisk | → [[nowe-spotkanie]] | — | — | warunek 1 (H2: wejście = 1 dotknięcie) |

## States
| Stan | Co widać |
|---|---|
| pusty (nowa instalacja) | S2, „Jeszcze nie ma spotkań.”, uwaga „kopii jeszcze nie było…” (przy D16 = na starcie), S5, S6 |
| typowy | S2, „1029 spotkań w dzienniku”, S5, S6; uwaga tylko przy problemie z kopią |
| skrajny | 9999 spotkań — liczba w całości („9999”), od 10 000 z twardą spacją („10 000”, S-c); tekst 200 % — uwaga i przypomnienie łamią się, przycisk zostaje przy dole, ekran się przewija |
| błąd | Błąd odczytu bazy: zamiast S3 „Nie udało się odczytać dziennika. Szczegóły: ⋮ → Stan danych.” w kolorze błędu; S6 działa dalej (zapis pokaże własny błąd) |
| tryb ciemny | Role z [[style]] w wartościach ciemnych |
| tryb pokazywania | n/a — bez notatek na ekranie |

## Sketch
```
┌──────────────────────────────────┐
│                               ⋮  │
│ Friendsheet                      │
│ 1029 spotkań w dzienniku         │
│ ┌──────────────────────────────┐ │
│ │ ⚠ Uwaga: ostatnia kopia ma   │ │  tylko przy D16 = na starcie
│ │ 9 dni. Zmiany z tego czasu…  │ │  i tylko przy problemie
│ └──────────────────────────────┘ │
│ STAN DANYCH                      │
│                                  │
│ ⓘ Do przejścia wpisuj spotkania  │
│   w starej aplikacji. …          │
│ [  +  NOWE SPOTKANIE          ]  │
└──────────────────────────────────┘
```

## Taps
Wejście do dodawania: 1 dotknięcie (S6). Reszta: n/a — ekran do oglądania.

## Style rules applied
Tło, tekst, tekst pomocniczy (S3, S5), uwaga (S4 — `WarningBox` jak na [[stan-danych]]), błąd (stan błędu), przycisk z wargą (S6),
przycisk tekstowy („Stan danych” pod uwagą), menu ⋮ jako wyjątek od płaskości. Margines 16 dp. Bez nowych ról; pomiar par jak w [[style]] →
*Measurement*.

## Criteria → element
| Warunek [[ISSUE-009-quick-add]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 H2 — wejście | S6 | 1 dotknięcie |
| 5 po zapisie | S3 | liczba o jeden większa po powrocie z panelu „Zapisane!” |
| 7 ponowny import | S5 | przypomnienie przy wariancie „odmowa” |
| 8 uwaga o kopii (D16) | S4 | ten sam kontener co na „Stanie danych” |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| S-a | Sama liczba spotkań, bez „ostatniego spotkania” | Lista spotkań to ISSUE-010; zdanie o ostatnim spotkaniu poszłoby do kosza razem z nią. Liczba potwierdza zapis i import bez nowego elementu | autor po zapisie nie jest pewien, że spotkanie jest w dzienniku |
| S-b | „Nowe spotkanie” jako przycisk z wargą na całą szerokość, a nie okrągły „+” w rogu | Styl D: główne działanie jest zieloną wargą z napisem; napis mówi, co się stanie, a cel jest duży | — |
| S-c | Twarda spacja między tysiącami dopiero od pięciu cyfr („1029”, „10 000”) | Odstępstwo `dev`, przyjęte w przeglądzie `ui` 2026-12-16: polska norma zostawia liczby czterocyfrowe w całości; wcześniejsze „9 999” przeczyło przykładowi „1029” w S3 | — |

## Open
Brak. **D16 = tak** (stop #1 [[ISSUE-009-quick-add]], 2026-12-16); S4 jest na ekranie. Rozważane:
- **D16 (z [[stan-danych]]): uwaga o kopii także na starcie?** **Tak (rekomendacja):** start staje się ekranem codziennym
  (dodawanie), a „Stan danych” otwiera się rzadko — nieudaną kopię w tle autor zobaczyłby dopiero tam. Ten sam kontener i te same zdania,
  więc to jeden element, nie nowy projekt. **Nie:** uwaga tylko na „Stanie danych”, jak dziś; start zostaje czystszy.
