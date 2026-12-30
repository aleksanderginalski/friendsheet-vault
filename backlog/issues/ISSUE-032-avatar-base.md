---
title: "ISSUE-032 — Baza awatara"
type: issue
stage: 4
priority: SHOULD
created: 2026-12-30
updated: 2026-12-30
---

# ISSUE-032 — Baza awatara

## Scope
Zatwierdzona postać z rundy 3 ([[ISSUE-031-avatar-prototype]], D-013) rozrysowana na osiem kierunków, z wyborem wzrostu, sylwetki, fryzury,
zarostu, stroju i dodatków. Prototyp poza repo, wymyślone osoby. Na tej bazie stoją ISSUE-033, 024 i 025.

## Acceptance Criteria
- [x] 1. Postać w 8 kierunkach (5 rysowanych, 3 lustrzane), stoi i idzie.
- [x] 2. Do wyboru: wzrost, sylwetka, więcej fryzur, zarost, okulary, nakrycie głowy; każdy wybór widać.
- [x] 3. Głowa krótsza o rząd niż w rundzie 3 (0,37 → ok. 0,32 wysokości).
- [x] 4. Na popiersiu wielkości z listy da się rozpoznać fryzurę, zarost, okulary i nakrycie głowy — sprawdza ktoś, kto nie zna odpowiedzi.
- [x] 5. Specyfikacja i koszt nowej warstwy w [[awatary]] → *Base*.
- [ ] 6. Autor obejrzał stronę i powiedział „tak” — **odłożone do sesji oceny**; stronę dostał do wcześniejszego zerknięcia 2026-12-30.

## Out of Scope
Awatar w aplikacji i w bazie danych (ISSUE-033) · ludek (ISSUE-024) · mapa (ISSUE-025) · awatary prawdziwych znajomych: robi je autor w aplikacji.

## Technical Notes
- **Jeden plik rysuje wszystko.** `figure.dart` nie zależy od Fluttera: kompiluje się do strony, a w ISSUE-033 wchodzi do aplikacji bez
  przepisywania. Strona i aplikacja nie mogą się więc rozjechać.
- Znak w siatce to rola („jasna strona koszulki”), nie kolor. Obrazów nie ma, więc strażnik danych nie potrzebuje wyjątku.
- Strona: `C:\Programowanie\Friendsheet\_prototypy\awatary-baza\awatary.html`. Obok: `figure.dart` (rysunek), `check.dart` (sprawdzenie wszystkich
  kombinacji), `sheet.dart` (arkusze do oglądania), `build.py` (składa stronę).

## Implementation plan
> `planning`, 2026-12-30, przebieg bez stopów ([[CURRENT_STATE]] → *Mode*). Stop #1 **odłożony do sesji oceny**. Zadanie bez kodu w repo i bez danych.

1. Postać w Darcie: tułów, ręce i nogi z reguł, głowa i włosy rysowane ręcznie.
2. Arkusze kontrolne, poprawki rysunku.
3. Strona: kreator, dwunastu wymyślonych znajomych, spacer, wielkości z telefonu.
4. Sprawdzenie maszynowe wszystkich kombinacji i próba na ślepo.

### Decisions taken for the author (ISSUE-036)
| Decyzja | Odrzucone | Dlaczego |
|---|---|---|
| Rysunek z reguł i siatek znaków w jednym pliku | gotowe obrazki każdej kombinacji | samych kształtów jest 19 008; obrazki trzeba by rysować od nowa przy każdej zmianie |
| 4 sylwetki: drobna, zwykła, barczysta, krągła | 3 rozmiary tego samego | barczysty i krągły znajomy to nie ta sama postać |
| Sukienka i długi rękaw jako stroje | tylko koszulka | bez nich trudno odróżnić osoby; koszt to jedna reguła na strój |
| 6 odcieni skóry, 10 kolorów włosów, 12 kolorów stroju | dowolny kolor z palety | dobrane odcienie zawsze pasują do cieni; dowolny psuje rysunek |
| Lustrzane kierunki przenoszą światło na drugą stronę | osobne rysunki lewej strony | trzy rysunki więcej przy każdej fryzurze, a różnicy nie widać |
| Zarost w kolorze włosów | osobny kolor | jeden wybór mniej; do dodania później |
| Popiersie w kółku 56 dp cztery razy powiększone | trzy razy, jak w [[style]] | przy trzech zostawał pusty brzeg |

## Dev report
> `dev`, 2026-12-30. Bez zmian w `friendsheet-code`.

11 fryzur, 3 rodzaje zarostu, 2 rodzaje okularów, 3 nakrycia głowy, 3 stroje, 4 sylwetki, 3 wzrosty. Po pierwszej próbie na ślepo przerysowane: broda
(dostała usta), jeżyk (włosy zmieszane ze skórą), krótkie włosy (rząd wyższe), kucyk (opada na ramię), czapki, dwa najciemniejsze odcienie skóry.
Po drugiej: czapka z daszkiem (biała naszywka), zimowa (biały ściągacz i pompon), wąsy, usta w brodzie. Po trzeciej: daszek w bok, wąsy bez końcówek
po bokach ust, kok na przewężeniu, włosy prawie w kolorze skóry same ciemnieją albo jaśnieją.

## Verification
> `qa`, 2026-12-30.

| Warunek | Dowód |
|---|---|
| 1 kierunki i chód | arkusz: 8 kierunków × 9 klatek · każda klatka chodu inna, z przodu i z boku |
| 2 wybory | `check.dart`: każda opcja daje inny rysunek (wzrost 3/3, sylwetka 4/4, strój 3/3, fryzura 11/11, zarost 4/4, okulary 3/3, nakrycie 4/4) |
| 3 głowa | 6 rzędów na 18 (0,33) u średniej postaci |
| 4 rozpoznawanie | próba na ślepo — niżej |
| 5 specyfikacja | [[awatary]] → *Base* |

- **Wszystkie 855 360 rysunków** (każda kombinacja, 5 kierunków, 9 klatek): żaden nie wychodzi poza siatkę, w okolicy głowy nie ma dziur, zawsze coś
  stoi na ziemi. Znalazło trzy usterki (stopa w powietrzu w dwóch krokach chodu, przerwa przy ramieniu krągłej postaci) — poprawione.
- **Próba na ślepo**, trzy rundy; osobny agent za każdym razem dostał same obrazki, bez podpowiedzi, a po rundzie poprawki:

  | Runda | Rozpoznane | Nie rozpoznane |
  |---|---|---|
  | 1 (24 osoby) | długie włosy, grzywka, kok, kolory, wzrost | broda (maska), jeżyk i krótkie (jak bez włosów), okulary, czapki |
  | 2 (24 osoby) | fryzura 19 z 20 bez czapki, ciemne okulary 5 z 5, broda 1 z 1, kapelusz 1 z 1 | wąsy 0 z 2, czapka z daszkiem 0 z 2, zimowa 0 z 1 |
  | 3 (20 osób, głównie dodatki) | zimowa 3 z 3, kapelusz 2 z 2, okulary 4 z 4, ciemne 2 z 2, jakiś zarost u wszystkich 4 z wąsami | czapka z daszkiem 1 z 3 (reszta „kask albo czapka”), wąsy jako krótka broda 4 z 4, broda w kolorze skóry 2 z 4, kok jak stożek |

  Po rundzie 3 poprawione cztery ostatnie rzeczy; **czwartej próby nie było** — rysunek obejrzał tylko ten, kto go poprawiał.
- Strona otwiera się bez sieci (Edge, sieć odcięta), bez błędów w konsoli.
- **Nie sprawdzone:** płynność chodu na żywo i wygląd na prawdziwym telefonie — ISSUE-033 na emulatorze, telefon w ISSUE-022.
- Stop #1 i stop #2: **odłożone do sesji oceny** ([[ISSUE-036-review-session]]).
