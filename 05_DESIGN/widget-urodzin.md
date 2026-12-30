---
screen: "Widget urodzin na pulpicie telefonu"
tasks: ["[[ISSUE-021-birthday-widget]]"]
journey-step: "PROJECT_BRIEF §3a, krok 4 — widget przypomina o urodzinach; dotknięcie otwiera osobę i wspólną historię"
mockup: "brak — przebieg z 2026-12-30 bez stopów: autor ocenia gotowy ekran w sesji oceny (ISSUE-036)"
updated: 2026-12-30
---

# Widget urodzin — specyfikacja

> Żywy plik. Zakres: [[PROJECT_BRIEF]] §3b (dziś · do 7 dni naprzód · do 2 dni wstecz · „Złożone” · gdy nikt nie ma urodzin, ludek i data
> najbliższych · bez powiadomień).

## Purpose
Autor zerka na pulpit i wie, komu dziś złożyć życzenia, komu się spóźnił i kto ma urodziny w tym tygodniu. Nie otwiera aplikacji.

## Navigation
- **Wejście:** pulpit telefonu → przytrzymanie → Widżety → Friendsheet. Widgetów może być kilka, pokazują to samo.
- **Wyjście:** dotknięcie osoby → [[osoba]] (stamtąd wspólna historia); „Wstecz” wraca tam, gdzie aplikacja była, a po zimnym starcie na start.
  Otwarty formularz zostaje pod spodem, nic z niego nie ginie. Dotknięcie nagłówka albo zdania → aplikacja, tak jak ją zostawiono.
- **W trybie pokazywania** ([[pokazywanie]]) osoba otwiera się w tym trybie: bez notatek, tematów i ksywek.

## Elements in order
| # | Element | Typ | Akcja |
|---|---|---|---|
| W1 | Nagłówek **„Urodziny”** | napis | otwiera aplikację |
| W2 | **Wiersz osoby:** kółko z inicjałem 40 dp (także u osoby z awatarem — [[ISSUE-033-avatars-in-app]]), imię i nazwisko, pod nim kiedy: „dziś, 30 grudnia” · „jutro, 31 grudnia” · „za 3 dni, 2 stycznia” · „wczoraj, 29 grudnia” · „2 dni temu, 28 grudnia”. „Dziś” w kolorze działania; grubo tylko dzisiejsze: imię i data. Osoba o tym samym imieniu i nazwisku co ktoś inny ma w nawiasie ksywkę | wiersz | → osoba |
| W3 | **„Złożone”** przy dziś i przy minionych | przycisk obrysowany z wargą | chowa wpis do następnego roku. Drugie dotknięcie w ciągu 1,5 s się nie liczy: telefon pokazuje zmianę po ok. sekundzie, a pod palcem stoi już następna osoba |
| W4 | **„Złożone: 2”** i **„Cofnij”** w nagłówku, po prawej, gdy coś z tych dni jest schowane; wąsko samo „Cofnij” | napis i przycisk | przywraca ostatnio schowany wpis |
| W5 | **Zdanie, gdy nie ma nikogo** (→ *States*), pod nim wiersze W2 osób z najbliższą datą, bez „Złożone” | zdanie | otwiera aplikację |

**Kolejność w liście:** dziś → wczoraj → 2 dni temu → jutro i dalej. Na górze stoi to, co da się zrobić teraz.

## States
| Stan | Co widać |
|---|---|
| ktoś ma urodziny w tych dniach | W2, W3, W4 |
| nikt | ikona tortu na kółku (ludek wejdzie tu w ISSUE-024), „Nikt nie ma teraz urodzin. Następne:”, wiersze osób |
| wszystkie schowane | „Życzenia złożone. Następne urodziny:”, wiersze osób, W4 |
| w dzienniku nie ma ani jednej daty | „Nie ma jeszcze dat urodzin. Dopiszesz je przy osobie.” |
| widget dodany przed pierwszym otwarciem aplikacji, albo aplikacja nieotwierana ponad 3 lata | „Dotknij, a urodziny się tu pokażą.” |
| urodziny 29 lutego w zwykłym roku | wypadają 1 marca: „dziś, 1 marca (z 29 lutego)” — ta sama reguła co na ekranie osoby |
| więcej osób niż miejsca | lista się przewija; pasek przewijania stoi przy krawędzi cały czas, bo wiersze kończą się równo z widgetem i nic innego by tego nie zdradziło |
| wąsko albo duży tekst (szerokość ÷ skala tekstu poniżej 300 dp) | bez kółka i bez ikony tortu, „Złożone” pod datą; imię do trzech linii |
| nowy dzień | zmienia się po północy, najdalej 10 minut później, a gdy telefon śpi — przy wybudzeniu. Bez otwierania aplikacji |

## Size
Domyślnie 4 × 2 pola, da się rozciągnąć w obie strony; najmniej 180 × 110 dp (na pulpicie emulatora 3 pola szerokości).
Nagłówek 48 dp, wiersz osoby 56 dp; dwie osoby mieszczą się bez przewijania.

## Style
- Role z [[style]]: tło, tekst, tekst pomocniczy, działanie, krawędź i warga kafelka, kolory osób. Wartości są lustrem palety w `colors.xml`;
  test pilnuje, żeby się zgadzały. Jasny albo ciemny za telefonem.
- **Czcionka telefonu, nie Nunito:** Android nie wczytuje własnych czcionek w widgetach. Napis jako obrazek miałby Nunito, ale czytnik by go nie
  przeczytał i nie rósłby z tekstem.
- Rogi takie, jakie daje telefon (Android 12+), na starszych 16 dp. Przycisk „Złożone” ma promień 16 dp i wargę jak w aplikacji, ale **zwykłe litery
  14 sp zamiast wersalików**: wersaliki zabrałyby miejsce nazwisku.

## Czytnik ekranu
Wiersz: „Imię Nazwisko, dziś, 30 grudnia”. Przyciski: „Złożone, Imię Nazwisko” i „Cofnij, Imię Nazwisko”. Kółko i ikona pominięte.

## Privacy
- Imię i data są na pulpicie, bo po to jest widget. **Na ekranie blokady widgetu nie ma** (Android 16 pozwala tam widgety; ten się wypisuje),
  więc obcy z zablokowanym telefonem nikogo nie zobaczy.
- Bez roku i wieku, bez notatek, tematów i liczby spotkań. Ksywka tylko przy dwóch osobach o tym samym imieniu i nazwisku.
- Podgląd na liście widgetów ma wymyślone osoby.

## Taps
Widget → osoba: 1. „Złożone”: 1. Pomyłka: 1 („Cofnij”).

## Open — sesja oceny (ISSUE-036)
- Czy minione mają stać przed nadchodzącymi?
- Czy na widgecie wystarczy samo imię, bez nazwiska?
- Czy „Złożone” czyta się jak przycisk („zrobione, schowaj”), czy jak stan?
- Ksywka przy dwóch osobach o tym samym imieniu i nazwisku stoi na pulpicie, gdzie widzi ją każdy obok. Zostawić?

## Review
> `ui`, 2026-12-30, osobny agent bez historii, 14 zrzutów (jasny, ciemny, 200 %, wąsko, puste stany). Nic nie blokowało.

| Uwaga | Co zrobiono |
|---|---|
| „Cofnij” na końcu listy trzeba przewinąć, żeby je zobaczyć | przeniesione do nagłówka (W4) |
| po „Złożone” następna osoba wchodzi pod palec | drugie dotknięcie w ciągu 1,5 s się nie liczy (W3) |
| wszystkie imiona grubo, więc dziś się nie wyróżnia | grubo tylko dzisiejsze (W2) |
| wąsko tort zabiera miejsce zdaniu | bez tortu |
| „Najbliżej” myli się z odległością | „Następne” |
| podgląd na liście widgetów bez „Złożone” | ma przycisk i grube „dziś” |
| zmiana wielkości tekstu nie przełącza układu | nie potwierdzone: przełącza się sama |
| „Złożone” jako stan · ksywka na pulpicie | → *Open* |
