---
screen: "Konfiguracja kopii"
tasks: ["[[ISSUE-006-backup]]"]
journey-step: "n/a — ekran techniczny spoza ścieżki z PROJECT_BRIEF §3a; jednorazowe włączenie kopii, bez której dane żyją tylko w telefonie (§1, How we build: kopia szyfrowana w telefonie, plik klucza i hasło trzyma autor)"
mockup: "makieta-kopia.html w katalogu tymczasowym sesji `ui`, 2026-12-15 (poza repo, nietrwała)"
updated: 2026-12-16
---

# Konfiguracja kopii — specyfikacja

> Żywy plik: `ui` aktualizuje go przy każdym zadaniu, które ten ekran zmienia. [[ISSUE-007-restore]] go nie zmienia: [[odtworzenie]] pożycza
> stąd tylko tekst kroku ze scryptem i komunikat „Trwa kopia w tle”. Prawdą o ekranie jest ten plik; makieta to podgląd. Wzór: `grobing-code/lib/app/backup_setup_screen.dart` (Grobing
> ISSUE-008) — teksty i kolejność kroków przeniesione. Wygląd: styl D ([[style]]) jak [[stan-danych]].
> **2026-12-16 ([[ISSUE-008-style]]):** styl D zamiast domyślnego Material — *Style rules applied*.
> **Stałe teksty ekranu (`lib/app/`): twarde spacje po jednoliterowych słowach** („a”, „i”, „o”, „u”, „w”, „z”) — nie zostają na końcu linii
> (2026-12-15, [[ISSUE-030-review-fixes]]). Komunikaty z `lib/backup/` (np. powód nieudanej kopii) jeszcze nie — sprawa w `BACKLOG.md` → *Parked*.

## Purpose
Tu autor raz włącza kopię zapasową: wpisuje hasło i wskazuje w Dysku Google miejsce na plik klucza i plik kopii. Ekran zaraz robi pierwszą
kopię i wraca na „Stan danych”, gdzie widać jej datę.

## Navigation
- **Wejście:** „Stan danych” → „Skonfiguruj kopię” (kopia nie jest skonfigurowana) albo „Skonfiguruj kopię od nowa” (jest) — [[stan-danych]] #8a, #8c.
- **Powrót:** strzałka albo systemowe „wstecz” → „Stan danych” bez zmian, dopóki nie dotknięto „Utwórz klucz i pierwszą kopię”. **W trakcie kroków
  „wstecz” nie działa**, a strzałka jest wygaszona (Grobing: `PopScope(canPop: !busy)`).
- **Po sukcesie** ekran sam wraca na „Stan danych”, a ten czyta sekcję kopii od nowa.
- **Okna „Zapisz jako”** to systemowe okna Androida. Zamknięcie któregoś bez zapisu przerywa konfigurację: nic nie jest skonfigurowane, a pola
  zostają wypełnione, więc ponowna próba to jedno dotknięcie.
- **Niezapisany wpis:** hasło nie jest nigdzie zapisywane. Wyjście z ekranu je porzuca, bez pytania.

## Elements in order
| # | Element | Typ | Klawiatura / akcja | Domyślnie | Walidacja | Źródło |
|---|---|---|---|---|---|---|
| 1 | Pasek: „Konfiguracja kopii” i strzałka wstecz | pasek | wstecz | — | — | Grobing |
| 2 | Zdanie: „Kopia to jeden zaszyfrowany plik w Twoim Dysku Google. Każda kopia go nadpisuje, a w środku są też stany bazy z ostatnich 30 dni. Szyfruje go telefon, więc Dysk dostaje tylko zaszyfrowany plik.” | tekst | — | — | — | Grobing · warunki 1–2 · brief *How we build* |
| 3 | Zdanie: „Do otwarcia kopii potrzebne są trzy rzeczy: plik kopii, plik klucza i hasło. Bez hasła albo pliku klucza kopii nie otworzysz — hasła nie da się odzyskać. Hasło zapisz poza telefonem i poza Dyskiem.” | tekst | — | — | — | Grobing · brief: „Plik klucza i hasło trzyma autor” · miejsce na hasło = decyzja K3 |
| 4 | Zdanie: „System dwa razy zapyta, gdzie zapisać plik: najpierw plik klucza, potem plik kopii. Wybierz Dysk Google, ten sam folder.” | tekst | — | — | — | Grobing |
| 5 | **Uwaga** (tylko „od nowa”): kontener uwagi jak [[stan-danych]] #8: „Uwaga: nowa konfiguracja tworzy nowy klucz. Poprzedni plik klucza nie otworzy nowych kopii. Poprzednia kopia zostaje w Dysku i otwiera ją tylko poprzedni klucz.” | tekst | — | ukryta przy pierwszej konfiguracji | — | Grobing (`replacesExisting`) · ostatnie zdanie = decyzja K4 |
| 6 | Pole „Hasło”: ukryte znaki | pole | `visiblePassword`, bez podpowiedzi i autokorekty; „Dalej” → pole 7 | puste | puste → pod polem „Wpisz hasło.” | Grobing |
| 7 | Pole „Powtórz hasło”: ukryte znaki | pole | jak 6; „Gotowe” chowa klawiaturę | puste | różne od 6 → pod polem „Hasła się różnią.” | Grobing · błąd przy polu, którego dotyczy = decyzja K5 |
| 8 | W trakcie: wskaźnik i zdanie bieżącego kroku (lista niżej) | stan | — | ukryte | — | Grobing |
| 9 | **Problem**: kontener uwagi z ikoną i zdaniem (lista niżej) | tekst | — | ukryty | — | Grobing |
| 10 | Przycisk „Utwórz klucz i pierwszą kopię”, wypełniony, na całą szerokość | przycisk | sprawdza pola, potem rusza z krokami | aktywny; nieaktywny w trakcie | — | Grobing |

**Kroki (#8), w tej kolejności:**
1. „Zabezpieczam klucz hasłem — to potrwa do minuty…” **2026-12-15 (przegląd ISSUE-006):** było „(ok. 15 s)” z Grobinga (M4: 14,2 s);
   zmierzone tu 30,9 s na wydaniu i 35,3 s na debugu (emulator). Bez liczby, bo pomiary różnią się dwukrotnie, a telefonu nie zmierzono. Górna
   granica, której czekanie nie przekracza, czyta się jako szybkie działanie, a przekroczona obietnica — jako zawieszenie. ISSUE-022 może tekst
   zawęzić po pomiarze na telefonie.
2. „Wybierz miejsce na plik klucza: Dysk Google, folder na kopię.” — nad nim otwiera się okno „Zapisz jako” z nazwą `friendsheet-klucz.age`.
3. „Wybierz miejsce na plik kopii: ten sam folder w Dysku Google.” — okno z nazwą `friendsheet-kopia.age`.
4. „Robię pierwszą kopię…”

**Problemy (#9):**
- Zamknięte okno „Zapisz jako”: „Przerwano — konfiguracja kopii nie powstała.”
- Błąd zapisu i kopii: komunikaty z listy [[stan-danych]] → *Komunikaty nieudanej kopii*, po polsku, bez ścieżek, treści i hasła.
- Blokada danych zajęta (kopia w tle trwa): „Trwa kopia w tle — spróbuj za chwilę.” **2026-12-15 (przegląd ISSUE-006):** konfiguracja
  bierze tę samą blokadę co kopia, więc ten komunikat też może tu przyjść.
- Inny błąd: „Konfiguracja nie powiodła się (<typ błędu>).” — także przy błędzie typu `Error`, nie tylko wyjątku (przegląd ISSUE-006: bez tego
  wskaźnik znikał bez słowa).

## States
| Stan | Co widać |
|---|---|
| pusty (pierwsza konfiguracja) | zdania 2–4, dwa puste pola, aktywny przycisk; bez uwagi #5 |
| od nowa | jak pusty, plus uwaga #5 nad polami |
| błąd pól | komunikat pod polem, którego dotyczy; kursor w tym polu; kroki nie ruszają |
| w trakcie | pola i przycisk nieaktywne, wskaźnik z bieżącym krokiem, „wstecz” nie działa. Między krokami 2 i 3 ekran przykrywa systemowe okno |
| przerwany (zamknięte okno) | problem „Przerwano — konfiguracja kopii nie powstała.”, pola nadal wypełnione, przycisk aktywny |
| błąd | problem z listy, pola wypełnione, przycisk aktywny. **Pierwsza kopia nieudana po zapisaniu obu plików** = kopia jest skonfigurowana, a próba nieudana: ekran wraca na „Stan danych”, gdzie uwaga #8 pokazuje próbę i powód (warunek 5) |
| sukces | ekran znika; „Stan danych” pokazuje „Ostatnia udana kopia … dziś” |
| skrajny | **tekst 200 %**: zdania i etykiety się łamią, ekran się przewija, przycisk rośnie w pionie; **długi powód błędu** łamie się w kontenerze bez skracania |
| tryb ciemny | te same role z ciemnej palety stylu D; kontrast w [[style]] → *Measurement*. Tryb wybiera telefon (`ThemeMode.system`) |
| tryb pokazywania | n/a — ekran nie pokazuje notatek ani osób |

## Sketch
```
┌────────────────────────────────────┐
│ ←  Konfiguracja kopii              │
│                                    │
│ Kopia to jeden zaszyfrowany plik   │
│ w Twoim Dysku Google. Każda kopia  │
│ go nadpisuje, a w środku są też    │
│ stany bazy z ostatnich 30 dni. …   │
│                                    │
│ Do otwarcia kopii potrzebne są     │
│ trzy rzeczy: plik kopii, plik      │
│ klucza i hasło. …                  │
│                                    │
│ System dwa razy zapyta, gdzie …    │
│ ┌ Hasło ─────────────────────────┐ │
│ │ ••••••••••                     │ │
│ └────────────────────────────────┘ │
│ ┌ Powtórz hasło ─────────────────┐ │
│ │ ••••••••••                     │ │
│ └────────────────────────────────┘ │
│  ◌  Zabezpieczam klucz hasłem      │
│     (ok. 15 s)…                    │
│ (  Utwórz klucz i pierwszą kopię  )│
└────────────────────────────────────┘
```

## Taps
n/a dla H2 — ekran jednorazowy. Dla porządku: ⋮ → „Stan danych” → „Skonfiguruj kopię” → hasło dwa razy → „Utwórz klucz i pierwszą kopię” →
„Zapisz” w dwóch oknach systemu. To 6 dotknięć plus pisanie i wybór folderu w Dysku. Tyle samo co w Grobingu.

## Style rules applied
**Styl D od [[ISSUE-008-style]] (2026-12-16)**, jak [[stan-danych]] — role, krój, kształty i progi: [[style]]. Do ISSUE-008 ekran stał na
domyślnym Material 3 Fluttera. Role tego ekranu (nazwa z [[style]] → *Token roles*, w nawiasie rola `ColorScheme`):

| Rola | Gdzie |
|---|---|
| tekst na tle (`onSurface` na `surface`) | zdania 2–4 |
| tekst na powierzchni (`onSurface` na `surfaceContainer`) | wpisywany tekst (kropki hasła) |
| tekst pomocniczy (`onSurfaceVariant`) | etykieta pola bez fokusu, zdanie kroku |
| powierzchnia (`surfaceContainer`) | wypełnienie pól, promień 14 dp |
| obrys (`outline`), 2 dp | ramka pól — jedyna granica pola i tła |
| akcent (`primary`) | ramka i etykieta pola z fokusem, wskaźnik kroku |
| błąd (`error`) | komunikat pod polem, ramka i etykieta pola z błędem. Kolor nie jest jedynym nośnikiem: komunikat mówi słowami, co jest źle |
| uwaga (`errorContainer` / `onErrorContainer`) | uwaga #5 i problem #9, z ikoną i słowem „Uwaga:” albo zdaniem problemu |

**Przycisk:** „Utwórz klucz i pierwszą kopię” to przycisk z wargą, **wypełniony** (napis wersalikami, czytnik dostaje zwykłą pisownię);
w trakcie kroków wyłączony — szary, bez wargi. Przycisków obrysowanych i tekstowych ten ekran nie ma.

**Kontrast:** każda para tego ekranu jest w [[style]] → *Measurement* (2026-12-16, oba tryby). Dwie pary z pierwszego pomiaru poniżej progu
w trybie jasnym — **etykieta pola z fokusem** (akcent na wypełnieniu pola) i ramka pola wobec własnego wypełnienia — poprawione tego samego
dnia: akcent i obrys jasny są o krok ciemniejsze niż na makiecie ([[style]] → *History*). Wszystkie pary przechodzą w obu trybach.
Elementy nieaktywne w trakcie kroków są zwolnione z progu (WCAG 1.4.3). **Cele dotyku** ≥ 48 dp
([Android](https://developer.android.com/guide/topics/ui/accessibility/apps)): pola mają 56 dp, a przycisk `minimumSize` 48 dp i 4 dp miejsca
na wargę pod spodem.

## Criteria → element
| Warunek [[ISSUE-006-backup]] | Element | Jak widać spełnienie |
|---|---|---|
| 1 Kopia w tle, bez internetu | #2, #4, kroki 2–3 | plik ląduje w Dysku przez systemowe okno, bez uprawnienia internetu; pierwsza kopia od razu, dalsze w tle ([[stan-danych]] #7 „(w tle)”) |
| 2 Stany z 30 dni w pliku | #2 | zdanie mówi, co jest w pliku; liczbę stanów pokazuje [[stan-danych]] #7a |
| 4 Plik otwiera się na komputerze | #3, kroki 2–3 | autor wie, że potrzebuje trzech rzeczy, i sam wybrał, gdzie leżą; pliki `.age` otwiera standardowe `age` |
| 5 Nieudana kopia widoczna | #9 · stan „błąd” | błąd konfiguracji na tym ekranie; nieudana pierwsza kopia po zapisaniu plików na „Stanie danych” #8 |

## Decisions
| # | Decyzja projektowa | Dlaczego | Co ją obali |
|---|---|---|---|
| K1 | **Osobny ekran konfiguracji**, wzór Grobinga | Bez niego nie ma kopii (warunek 1): telefon potrzebuje klucza i miejsca w Dysku. Brief każe autorowi trzymać plik klucza i hasło, więc konfiguracja musi je od niego dostać | `planning` znajdzie sposób zgodny z briefem bez hasła — wtedy ekran się skraca |
| K2 | Hasło dwa razy, bez pokazywania znaków i bez wymogu długości (jak Grobing) | Literówki łapie drugie pole. Klucz chroni `scrypt` (sekundy na każdą próbę hasła; na emulatorze ok. 30 s), więc próg długości nie jest konieczny na start | autor chce wymogu długości przy stopie #1 |
| K3 | „Hasło zapisz poza telefonem i poza Dyskiem” zamiast Grobingowego „w notce przekazania, na papierze” | Friendsheet nie ma notki przekazania. Hasło w Dysku obok klucza i kopii zrobiłoby z trzech rzeczy dwie | autor wskaże swoje miejsce na hasło |
| K4 | Uwaga „od nowa” mówi, że poprzednia kopia zostaje | Okno „Zapisz jako” nie nadpisuje pliku, więc stara kopia zostaje w Dysku i otwiera się starym kluczem. Bez tego zdania „nowy klucz” brzmi jak utrata kopii. Czy **stany z 30 dni przechodzą do nowej kopii**, rozstrzyga `planning`; gdy nie przechodzą, uwaga musi to powiedzieć | `planning`: nowa kopia nadpisuje starą albo stany nie przechodzą |
| K5 | Błąd pola stoi pod polem, którego dotyczy (Grobing ma jeden tekst pod oboma) | Domyślny Material (`InputDecoration.errorText`) i jasne, które pole poprawić | — |

## Open
Brak.
