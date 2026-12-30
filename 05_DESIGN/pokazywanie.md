---
screen: "Tryb pokazywania (cała aplikacja) i układ szeroki"
tasks: ["[[ISSUE-020-show-mode]]"]
journey-step: "PROJECT_BRIEF §3a, krok 6 — pokazuje tę historię innym, bez notatek"
mockup: "brak — przebieg z 2026-12-30 bez stopów: autor ocenia gotowy ekran w sesji oceny (ISSUE-036)"
updated: 2026-12-30
---

# Tryb pokazywania — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które dokłada ekran albo prywatną treść. Co znika na konkretnym ekranie, mówi wiersz
> „tryb pokazywania” w *States* jego specyfikacji; tu są reguły wspólne. Skąd reguła: [[PROJECT_BRIEF]] §3c.

## Purpose
Autor podaje telefon znajomemu albo wyświetla go na telewizorze i niczego nie pilnuje: prywatnych rzeczy nie ma, niczego nie da się zmienić.

## Navigation
- **Wejście:** [[wspolna-historia]] → „Pokaż innym” (ikona w pasku) — od razu ta sama historia, te same osoby, N i rok · start → ⋮ →
  „Pokaż innym” — start w tym trybie. Oba przez okno T1.
- **Wyjście:** „Zakończ” (T2) z każdego ekranu → **start, nie poprzedni ekran**: gdy telewizor jeszcze pokazuje telefon, poprzedni ekran
  odsłoniłby notatki. Przez okno T2a.
- „Wstecz” działa jak zwykle, tylko w obrębie trybu; na starcie wychodzi z aplikacji, a tryb trwa. Zamknięta aplikacja startuje zwyczajnie.

## Elements in order
| # | Element | Typ | Akcja |
|---|---|---|---|
| T1 | **Okno „Pokazać innym?”:** co znika i co zostaje; potem kolejność przy telewizorze: najpierw włączyć, potem połączyć telefon, obrócić, wyciszyć powiadomienia. „Zostaw” / „Pokaż” | okno | „Pokaż” włącza |
| T2 | **Pasek na każdym ekranie:** wąski, u góry, w roli „wybrane”: ikona, „Pokazujesz dziennik”, „Zakończ”. Nie mówi, że coś jest ukryte — czytają go znajomi. W układzie szerokim kolumna 56 dp po lewej: ikona u góry, ✕ ze słowem „Zakończ” **na dole**, z dala od ←. W podglądzie zdjęcia go nie ma | pasek | → T2a |
| T2a | **Okno „Zakończyć pokazywanie?”:** „Dziennik otworzy się do pisania. Jeśli pokazujesz go na telewizorze, najpierw odłącz telefon.” · „Pokazuj dalej” / „Zakończ”. Telefon trzyma znajomy, więc jedno przypadkowe dotknięcie nie może odsłonić notatek | okno | „Zakończ” → start |
| T3 | **Start:** nagłówek i liczba spotkań, „Osoby”, lista z szukaniem; w miejscu „Nowe spotkanie” przycisk „Wspólna historia”, w układzie szerokim w pasku obok „Osoby”. Bez ⋮, „Statystyk”, przypomnienia i ostrzeżenia o kopii | ekran | — |

## What disappears
| Co | Jak |
|---|---|
| notatki i ich liczba · tematy · ksywki, także w szukaniu | **nie docierają do ekranów:** tryb czyta dziennik osobnym połączeniem, w którym te tabele są puste. Nowy ekran jest bezpieczny, zanim ktokolwiek o tym pomyśli |
| każda zmiana | to samo połączenie odrzuca zapis; przyciski zmian znikają, żeby nic nie obiecywały |
| waga spotkania · „Statystyki” | to prywatna ocena, kto i co było ważne |
| liczba spotkań i „ostatnio…” w wierszach osób: „Osoby”, grupa, szukanie | wiersz pod wierszem to ten sam ranking co w statystykach. Na ekranie jednej osoby i we wspólnej historii liczba zostaje |
| ołówek „Zmień” we wspólnej historii | zamiast niego „Kto?”: ołówek znaczy poprawianie, a tu się tylko wybiera |
| puste sekcje („Bez pary.”, „W żadnej grupie.”, „nie wpisane”, puste „Zdjęcia”) | zapraszałyby do wpisania; tu nic nie znaczą |
| przypomnienie o starej aplikacji · bliźniaki bez ksywki · „Stan danych”, „Odtwórz z kopii”, „Aktywności” | sprawy autora |

**Zostaje:** nazwy spotkań, daty, osoby, pary, grupy, aktywności, urodziny, zdjęcia, spotkania zaplanowane i awatary
(od [[ISSUE-033-avatars-in-app]]; okno T1 mówi o nich, kreatora nie ma).

## Wide layout — telefon poziomo, telewizor
Od **720 dp** szerokości, w obu trybach. Telewizor pokazuje wtedy to, co telefon trzymany poziomo (ok. 914 × 411 dp), więc brakuje wysokości,
a nie szerokości.

| Ekran | Układ |
|---|---|
| [[wspolna-historia]] | po lewej (36 %, 300–560 dp) pasek, czyja historia, kafelki, liczby i rok na dole; po prawej wpisy przez całą wysokość. Zdjęcia do trzech w rzędzie, każde do 19 % szerokości; „+6” jako plakietka w rogu, żeby trzecie zdjęcie było czytelne |
| podgląd zdjęcia ([[zdjecia]]) | zdjęcie na całą wysokość; ←, „2 z 5”, podpis, „Pokaż spotkanie”, ‹ i › w kolumnie po lewej (20 %, przy dużym tekście 28 %) |
| pozostałe | bez zmian, na całą szerokość |

**Dwie kolumny tylko, gdy słowa się w nich mieszczą:** szerokość ÷ skala tekstu od 600 dp. Przy tekście 200 % na telefonie historia ma
jedną kolumnę, jak w pionie.

**Tylko w trybie pokazywania:**
- **Większy tekst:** co najmniej 1,2 raza zwykły; telefon ustawiony na więcej zostaje przy swoim. Przy 960 dp najmniejszy tekst (12 sp) ma
  14,4 sp, a wytyczne Android TV zaczynają od 14.
- **Ekran szerszy niż 960 dp** (telewizor w trybie komputerowym) dostaje układ 960 dp powiększony w całości, razem z ikonami i zdjęciami.
- **Poziomo znikają paski systemowe,** czyli zegar i ikony powiadomień; wracają po obróceniu i po zakończeniu. Samych powiadomień
  aplikacja nie wycisza — mówi o tym T1. Android przy pierwszym razie pokazuje własne okno o pełnym ekranie (raz na telefonie).

## States
| Stan | Co widać |
|---|---|
| nie udało się włączyć | „Nie udało się włączyć pokazywania.” na pasku u dołu; zwykły tryb zostaje |
| pusty dziennik | „Jeszcze nie ma spotkań.”; bez podpowiedzi o dodawaniu i bez „Wspólnej historii” |
| tekst 200 % | T2 rośnie; w kolumnie po lewej same ikony; „Kto?” to sama ikona osób; poziomo jedna kolumna |

## Czytnik ekranu
Opisy też nie zawierają niczego prywatnego (test przechodzi po ekranach i czyta drzewo dla czytnika).

## Taps
Historia → pokazywanie: 2 (ikona, „Pokaż”). Koniec: 2.

## Review — 2026-12-30 (`ui`, osobny agent bez historii, 46 zrzutów z emulatora)
Nic nie blokowało, niczego prywatnego nie znalazł. 12 uwag, poprawione wszystkie poza dwoma szczegółami. Najważniejsze: ✕ obok ← kończył tryb
jednym dotknięciem (→ T2a i dół kolumny) · okno T1 nie mówiło o kolejności przy telewizorze · ołówek obiecywał poprawianie (→ „Kto?”) · liczby
spotkań w listach osób zdradzały ranking · na 1920 dp rósł tylko tekst · paski systemowe na telewizorze · start poziomo pokazywał jeden
wiersz listy. Przy okazji, na wszystkich ekranach: okna do 560 dp szerokości · „·” i „za” nie zostają na końcu linii w spotkaniu, osobie
i historii · ostatni wiersz grupy nad paskiem gestów.
Zostawione: przy 200 % ikony przycisków w sekcjach osoby stoją o 8 dp bliżej krawędzi niż nagłówek (Material zwęża odstęp przycisku) · „·” na
końcu linii w pozostałych miejscach przy 200 %.

## Open — sesja oceny (ISSUE-036)
- Czy pary i spotkania zaplanowane mają być widoczne?
- Czy przy osobach w listach ma nie być liczby spotkań?
- Czy jest zdjęcie, którego nie wolno pokazać? Dziś widać wszystkie; ukrywanie pojedynczych wymagałoby zmiany bazy.
