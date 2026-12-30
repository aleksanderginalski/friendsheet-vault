---
screen: "Lista grup"
tasks: ["[[ISSUE-013-pairs-groups]]", "[[ISSUE-014-activities]] (ikony aktywności i grup)"]
journey-step: "PROJECT_BRIEF §3a, krok 5 — przed świętami autor wybiera grupę (wspólny rok: ISSUE-019); §3 Must „grupy”"
mockup: "file:///C:/Programowanie/Friendsheet/_prototypy/pary-grupy/makieta-pary-grupy.html, 2026-12-17 — trwała kopia poza repo, w _prototypy/ (stan ze stopu #1 z wariantami O1–O6; prawdą jest ten plik)"
updated: 2026-12-30
---

# Lista grup — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia (ISSUE-014 ikona grupy, ISSUE-019 wspólna historia, ISSUE-020
> tryb pokazywania). Prawdą o ekranie jest ten plik; makieta to podgląd. Szczegóły grupy: [[grupa]]. Wzór: [[lista-osob]].

## Purpose
Wszystkie grupy w jednym miejscu: autor otwiera grupę albo zakłada nową. Grup jest kilkanaście (w kopii 10), więc to krótki spis bez szukania.

## Navigation
- **Wejście:** wiersz **„Grupy”** na [[lista-osob]] (#LO2a) — O2 = GR-a (rekomendacja).
- **Wiersz grupy (#GL3)** → [[grupa]]. Powrót → lista czytana od nowa (zmiana nazwy przesuwa wiersz).
- **„Nowa grupa” (#GL1)** → arkusz [[grupa]] #G8 („Nowa grupa”); po „Załóż grupę” → [[grupa]] nowej grupy; wstecz z niej → lista z nową grupą
  na jej miejscu.
- Po usunięciu grupy [[grupa]] wraca tutaj z paskiem „Usunięto grupę „…”.” i „Cofnij” ([[grupa]] #G11).

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| GL1 | **Pasek:** ← „Wróć” · tytuł „Grupy” (waga 800) · z prawej przycisk tekstowy **„Nowa grupa”** z ikoną `group_add_rounded` | pasek · przycisk | „Nowa grupa” → [[grupa]] #G8 | — | — | warunek 3 · stara: „+” → „Dodaj grupę” · wzór [[lista-osob]] #LO1 (LO-a) |
| GL2 | **Liczba:** „10 grup” (1 grupa, 2–4 grupy, 5+ grup; twarda spacja) — tekst pomocniczy | tekst | — | z bazy | — | jak [[lista-osob]] #LO2 |
| GL3 | **Wiersz grupy**, min. 64 dp: kółko 40 dp z białą ikoną grupy w kolorze grupy ([[nowe-spotkanie]] N12; od [[ISSUE-014-activities]] ikona klucza z mapy [[aktywnosci]] → *Icons*, bez klucza `groups_rounded`); **nazwa** (waga 700, do dwóch linii, potem wielokropek); pod nią tekstem pomocniczym „12 osób” (pusta: „jeszcze nikogo”); z prawej ›. **Alfabetycznie, polski porządek** (jak osoby). Cały wiersz to jeden cel; czytnik: „Planszówkowicze, 12 osób, przycisk” | wiersz | dotknięcie → [[grupa]] | — | — | warunek 6 · stara: sekcje grup od najstarszej · decyzja GL-a |

## States
| Stan | Co widać |
|---|---|
| pusty | #GL1, „Jeszcze nie ma grup.” (#GL2), pod spodem „Grupę założysz przyciskiem „Nowa grupa”.” (tekst pomocniczy) |
| typowy | „10 grup”, wiersze alfabetycznie |
| skrajny | **40 grup:** zwykłe przewijanie, bez suwaka i liter (decyzja GL-a) · **długa nazwa:** dwie linie, potem wielokropek · **dwie grupy o tej samej nazwie z importu:** obie, różnią się liczbą osób; kolejność między nimi — po `id` · **tekst 200 %:** wiersze rosną; „Nowa grupa” z ikoną, dopóki się mieści — słowa zostają zawsze |
| błąd | błąd odczytu: zamiast #GL2 „Nie udało się odczytać grup. Szczegóły: ⋮ → Stan danych.” w kolorze błędu (jak [[lista-osob]]) |
| tryb ciemny | role z [[style]] w wartościach ciemnych |
| tryb pokazywania ([[ISSUE-020-show-mode]]) | bez „Nowa grupa” — lista prowadzi do grup, nic nie zmienia |

## Sketch
```
┌──────────────────────────────────┐
│ ←  Grupy          👥+ Nowa grupa │
│ 10 grup                          │
│ (♟) Działkowicze               › │
│     6 osób                       │
│ (♟) Planszówkowicze            › │
│     12 osób                      │
│ (♟) Wymyślona drużyna          › │
│     jeszcze nikogo               │
│ …                                │
└──────────────────────────────────┘
```

## Taps
n/a — ekran do oglądania; liczby dotknięć zakładania grupy i wejścia w grupę w [[grupa]] → *Taps*.

## Style rules applied
- **Bez nowych ról.** Tło, tekst (nazwa), tekst pomocniczy (#GL2, dopisek), akcent („Nowa grupa”, ›), kolory osób i grup (kółko z białą
  ikoną). Pomiar tych par: [[lista-osob]] → *Style rules applied* (wiersz, dopisek, przycisk w pasku) i [[osoba]] (biała ikona na kolorze
  4,64–6,05).
- Cele: wiersz ≥ 64 dp, „Nowa grupa” ≥ 48 dp.

## Criteria → element
| Warunek [[ISSUE-013-pairs-groups]] | Element | Jak widać spełnienie |
|---|---|---|
| 3 zakładanie grupy | #GL1 → [[grupa]] #G8 | „Nowa grupa” w pasku |
| 6 gdzie to widać | #GL3 | każda grupa z liczbą osób, jedno dotknięcie do jej ekranu |
| 9 wygląd i dostępność | *Style rules applied*, *States*, #GL3 (czytnik) | — |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| GL-a | Alfabetycznie, bez szukania, liter i suwaka | Kilkanaście grup to jeden–dwa ekrany; stara układała od najstarszej, ale to była kolejność zapisu, nie wybór. Skróty „Nowego spotkania” i tak układają grupy według ostatniego spotkania | grup będzie kilkadziesiąt |
| GL-b | W wierszu tylko liczba osób, bez „ostatnio razem” | Spotkanie grupy („co najmniej N z M”) definiuje ISSUE-019 ([[grupa]] G-e) | — |

## Open
**O2 — gdzie żyją grupy — rozstrzygnięte na stopie #1 [[ISSUE-013-pairs-groups]] (2026-12-17): GR-a.** Warianty zostają jako zapis (pełna lista O1–O6 w [[osoba]] → *Open*):
- **GR-a (rekomendacja): wiersz „Grupy” na liście osób → ten ekran → grupa.** Lista osób zyskuje jeden wiersz pod liczbą osób, odjeżdża przy
  przewijaniu i znika przy szukaniu. Start → grupa: 3 dotknięcia.
- **GR-b: przełącznik „Osoby | Grupy”** na górze listy osób — ta sama lista grup w miejscu osób. Też 3 dotknięcia, ale przełącznik stoi na
  ekranie zawsze i zabiera wysokość liście, do której autor wraca częściej.
- **GR-c: bez listy grup** — grupa otwiera się tylko z ekranu osoby (#R8), a „Nowa grupa” jest w arkuszu „Grupy” osoby. Najmniej kodu, ale
  grupę znajdziesz tylko przez kogoś, kto w niej jest, a pustej grupy — wcale.
