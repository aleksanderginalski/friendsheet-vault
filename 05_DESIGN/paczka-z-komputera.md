---
screen: "Paczka zdjęć z komputera"
tasks: ["[[ISSUE-018-photos-from-folder]]"]
journey-step: "PROJECT_BRIEF §1 („jak to wyglądało”) · Architecture („tylko paczki do zatwierdzenia w telefonie”)"
mockup: "brak — przebieg z 2026-12-30 bez stopów: autor ocenia gotowy ekran w sesji oceny (ISSUE-036)"
updated: 2026-12-30
---

# Paczka zdjęć z komputera — specyfikacja

> Ekran, na którym autor widzi, co przyszło z komputera, zanim cokolwiek trafi do dziennika. ISSUE-029 (opisy zdjęć) dołoży drugi rodzaj
> paczki.

## Purpose
Zgoda na paczkę: ile zdjęć, do których spotkań, co zostanie pominięte. Jedno dotknięcie dodaje, „Cofnij” zabiera.

## Navigation
Start → ⋮ → [[stan-danych]] → sekcja **„Zdjęcia z komputera”** (po „Kopia z pierwszej wersji”) → „Wczytaj paczkę zdjęć” → systemowe okno →
„Sprawdzam paczkę…” → ten ekran. „Dodaj…” albo „wstecz” wraca na „Stan danych”.

## Elements in order
| # | Element | Typ | Akcja |
|---|---|---|---|
| K1 | Na „Stanie danych”: nagłówek „Zdjęcia z komputera”, zdanie „Paczkę ze zdjęciami przygotowuje narzędzie na komputerze. Zanim cokolwiek się doda, zobaczysz, co w niej jest.”, przycisk obrysowany „Wczytaj paczkę zdjęć”; w trakcie wskaźnik i „Sprawdzam paczkę…”; odmowa w kolorze błędu pod przyciskiem | sekcja | → okno systemu |
| K2 | Pasek: ← · „Paczka zdjęć” | pasek | wstecz: nic się nie dodaje |
| K3 | Nagłówek „142 zdjęcia do 48 spotkań” (24 sp); pod nim, gdy są: „3 zdjęcia już są w dzienniku”, „2 zdjęcia bez spotkania w dzienniku — zostaną pominięte” | nagłówek, tekst pomocniczy | — |
| K4 | Ostrzeżenie, dopóki aplikacja pamięta wczytanie kopii ze starej: „Uwaga: jeśli będziesz jeszcze wczytywać kopię ze starej aplikacji, zrób to najpierw. Po dodaniu zdjęć aplikacja odmówi jej wczytania.” | uwaga | — |
| K5 | Spotkania od najnowszego: nazwa (700), data, „3 zdjęcia” i rząd miniatur 72 dp (zawija się) | lista | — |
| K6 | Na dole, pod linią, zawsze widoczny: przycisk z wargą „Dodaj 142 zdjęcia”; w trakcie wskaźnik i „Dodaję zdjęcia…”, a „wstecz” nie działa. Nad przyciskiem miejsce na zdanie, gdy dodanie się nie udało albo trwa kopia w tle | przycisk | zapis, powrót na „Stan danych” |
| K7 | Pod przyciskiem K1: „Dodano 142 zdjęcia.”, „Cofnąć możesz, dopóki nie wyjdziesz z tego ekranu.” i przycisk obrysowany „Cofnij dodanie zdjęć”; ekran sam się do nich przewija. Liczba „Zdjęcia” i odcisk odświeżone. Po cofnięciu: „Cofnięto. Zdjęć z tej paczki nie ma w dzienniku.” | panel | zabiera całą paczkę |

## States
| Stan | Co widać |
|---|---|
| wszystko już jest | K3: „Wszystkie zdjęcia z tej paczki są już w dzienniku.”, bez listy, przycisk „Wróć” |
| część już jest, reszta bez spotkania | K3: „Nie ma nowych zdjęć do dodania.”, pod nim „10 zdjęć już jest w dzienniku.” i „2 zdjęcia pominięte: ich spotkań nie ma w dzienniku.”, przycisk „Wróć” |
| nic nie pasuje | K3: „Żadne spotkanie z tej paczki nie jest w dzienniku.”, przycisk „Wróć” |
| nie paczka · nowsza wersja · uszkodzona · zdjęcie z EXIF albo za duże · brak miejsca | zdanie pod przyciskiem K1, co się stało i co zrobić; nic nie zapisane |
| kopia w tle trwa | nad K6: „Trwa kopia w tle — spróbuj za chwilę.” |
| dodanie się nie udało | nad K6: „Nie udało się dodać zdjęć, dziennik jest taki, jaki był. Spróbuj jeszcze raz.”; „Dodaj” działa dalej |
| ciemny, 200 % | role stylu D; miniatury zawijają się, przycisk na dole rośnie |

## Sketch
```
│ ←  Paczka zdjęć                  │
│ 142 zdjęcia do 48 spotkań        │
│ 3 zdjęcia już są w dzienniku     │
│ [!] Uwaga: wczytaj zdjęcia …     │
│ Planszówki u Testyny             │
│ 2024-06-12 · 3 zdjęcia           │
│ [▒▒] [▒▒] [▒▒]                   │
│ …                                │
├──────────────────────────────────┤
│       DODAJ 142 ZDJĘCIA          │
```

## Page on the computer
Lokalna strona narzędzia (`tool/photo_folder.dart`), jasna i ciemna według systemu, kolory i krój ze stylu D.
- **Zakładki** z liczbami: „Do zatwierdzenia · Pewne · Bez spotkania · Gotowe”; wybrana niebieska z ✓ (rola „wybrane” ze [[style]]).
- **Jedno duże zdjęcie**, obok nazwa pliku i dzień. „Czy to to spotkanie?” i zielona karta „To spotkanie (Enter)”; „Pomiń zdjęcie (P)”.
  Niżej pole szukania po wszystkich spotkaniach, pod nim ostatnio wybrane i spotkania z tych dni (± 3).
- **Pewne**: karta bez akcji, „wejdzie samo, nic nie musisz robić”; spotkanie można zmienić, a zdjęcie pominąć.
- **Klawisze:** Enter, P, Z „Cofnij” ostatniej decyzji, strzałki. Klawisz przytrzymany przewija, ale nigdy nie decyduje.
- **Na dole:** „Zbuduj paczkę (N zdjęć)” i „Zapisano: … · Cofnij (Z)”. Po zbudowaniu: ile zdjęć, gdzie leży plik, co z nim zrobić i co
  zostało poza paczką.
- **Plik, którego nie da się otworzyć:** „Nie wejdzie do paczki.”, bez karty i poza liczbą na przycisku.

## Decisions
W [[ISSUE-018-photos-from-folder]] → *Decisions taken for the author*.
