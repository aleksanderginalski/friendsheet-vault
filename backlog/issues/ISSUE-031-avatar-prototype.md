---
title: "ISSUE-031 — Prototyp awatarów znajomych"
type: issue
stage: 2
priority: MUST
created: 2026-12-16
updated: 2026-12-16
---

# ISSUE-031 — Prototyp awatarów znajomych

## Scope
Najtańszy falsyfikator decyzji autora D-012 ([[SESSION_STATE]]): postać przewodnia ma być **bazą awatarów znajomych** („jak Steve
z Minecrafta”, awatary robi autor), w stylu osadników z Settlers II, do wizualizacji statystyk. Zanim cokolwiek trafi do modelu danych,
briefu albo stylu aplikacji, autor widzi **czterech wymyślonych znajomych jako awatary w jednej statystyce** i mówi „tak” albo „nie”
pomysłowi. Baza ma warstwy (ciało, włosy, koszulka) i podmianę kolorów, więc każdy znajomy to ta sama baza w innym zestawieniu.

Prototyp ma sprawdzić **pomysł, nie rysunek**. Osiem rund szkiców w [[ISSUE-008-style]] pokazało, że rysowany przez agenta pixel art nie
dochodzi do jakości, której autor oczekuje ([[kierunki]] → *History*). Prototyp na takim rysunku dałby „nie”, które mogłoby znaczyć
„brzydkie”, a nie „zły pomysł”. Dlatego pierwsza decyzja zadania dotyczy tego, z czego powstaje baza.

## Acceptance Criteria
- [x] **Pomysł oceniony:** czterech wymyślonych znajomych jako awatary w jednej statystyce, obok ta sama statystyka bez awatarów. Autor
      mówi „tak” albo „nie” pomysłowi; odpowiedź zapisana z datą. — **tak** po rundzie 3 (2026-12-16, *Verification*)
- [x] **Warstwy i kolory widać:** prototyp pokazuje, jak powstaje awatar jednego znajomego — baza, włosy, koszulka, zmiana koloru — i ile
      wyborów kosztuje jeden awatar. — we wszystkich trzech rundach; runda 3: 5 wyborów
- [x] **Zapisane, kto rysuje bazę na stałe:** autor, grafik albo gotowa baza z licencją. Przy gotowej bazie licencja sprawdzona pod
      publiczne repo i aplikację w sklepie (*Technical Notes* → *Licences*). — **agent, własna postać według zmierzonej specyfikacji**
      (D-013); gotowe bazy (LPC, Widelands) odrzucone przez autora z powodu wyglądu, nie licencji
- [x] **Zapisane, czy głowa z pianki zostaje** (D-004) i co dzieje się z ludkiem obok awatarów. — zostaje jako postać przewodnia
      w tym samym stylu, głowa-pianka jako wariant głowy bazy (D-013)
- [x] **Zmiana zakresu w briefie zapisana** ([[PROJECT_BRIEF]] §3, *Should*: „ludek w pixel arcie”) albo zapisany brak zmiany. Wiersze
      [[ISSUE-008-style]] i ISSUE-024–026 w `BACKLOG.md` zgodne z odpowiedzią. — brief §3 i wiersze zmienione 2026-12-16; nowe ISSUE-032
- [x] **Bez danych i poza repo:** prototyp leży poza repozytoriami, ma wyłącznie wymyślone osoby, a w repozytoriach przybywa tylko zapis
      w vaulcie. — `git status` przed commitem: zmiany tylko w vaulcie

## Out of Scope
- **Awatar w aplikacji:** pole awatara przy osobie w modelu danych, edytor awatara, animacje we Flutterze. Po „tak” — nowe zadania,
  które `docs` dopisuje do `BACKLOG.md`; schemat zmienia się dopiero wtedy, z bramką „Dotyka danych”.
- **Styl aplikacji** (kierunki A–D) → [[ISSUE-008-style]], po tym zadaniu.
- **Prawdziwa statystyka** (podsumowanie roku) → ISSUE-016. Tu liczby są wymyślone.
- **Awatary prawdziwych znajomych:** autor zrobi je w aplikacji; nigdy w repo ani w prototypie.
- **Zamówienie u grafika** i zakup bazy: tu tylko decyzja, kto rysuje.
- Kod w `friendsheet-code` — zadanie **nie dotyka kodu ani danych**.

## Technical Notes
- **Prior art — systemy awatarów w grach:** baza z warstwami nakładanymi na siebie (ciało, włosy, strój, narzędzie) i podmiana kolorów
  przez zamianę jednej rampy cieni na drugą. Tak działają gotowe bazy niżej; tak też zbudowano warianty osadników kolorem koszulki.
- **Gotowe bazy z warstwami** (stan z 2026-12-16):

  | Baza | Co daje | Licencja | Źródło |
  |---|---|---|---|
  | Universal LPC Spritesheet Character Generator | ręcznie rysowany pixel art, klatka 64 × 64, cztery kierunki; chód, bieg i kilka akcji; warstwy ciała, włosów, ubrań; generator w przeglądarce sam jest edytorem awatara | per warstwa: CC-BY-SA 3.0, GPL 3.0, część OGA-BY i CC-BY; **zawsze z podaniem autorów**, dostępnym w aplikacji; przy CC-BY-SA i GPL pochodne na tej samej licencji. Generator eksportuje arkusz licencji | [GitHub](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator) |
  | Kenney — Roguelike Characters | 16 × 16, wymienne części (ciało, włosy, ubrania), **bez animacji** | CC0, bez warunków | [kenney.nl](https://kenney.nl/assets/roguelike-characters) |
  | Mana Seed Character Base | płatna, warstwy na 13 arkuszach, dużo animacji | ⚠️ według komentarzy kupujących licencja **zabrania redystrybucji** — pliki w publicznym repo byłyby redystrybucją. Tekstu licencji nie czytano | [itch.io](https://seliel-the-shaper.itch.io/character-base) |

- **Licences — co znaczy dla Friendsheeta:** repo jest publiczne, a aplikacja trafi do sklepu. CC0 nie wymaga niczego.
  LPC wymaga podania autorów w aplikacji (ekran „O aplikacji”; bez internetu, więc lista w aplikacji) i przy warstwach CC-BY-SA — tej samej
  licencji dla awatarów zrobionych z bazy. Baza z zakazem redystrybucji nie może leżeć w publicznym repo. Własny rysunek autora albo
  grafika z przeniesieniem praw — bez ograniczeń. **Na prototyp poza repo licencja nie ma wpływu.**
- **Settlers II:** bierzemy pomysł (mała postać, dużo animacji, wariant kolorem koszulki), **nie grafikę** — oryginalne sprite'y są
  cudze, a repo publiczne.
- **Statystyki:** [[SESSION_STATE]] → *Open questions*: „z których statystyk autor naprawdę korzysta — najpóźniej przy ISSUE-016”. Wybór
  statystyki na prototyp częściowo na to odpowiada.
- **Dane osobowe:** czterech znajomych z jawnie zmyślonych rdzeni (`Wymyśl-`, `Zmyśl-`, `Testow-`, `Przykład-`), liczby wymyślone. Pobrana
  baza leży w osobnym, pustym folderze w scratchpadzie sesji, prototyp obok; nic z tego nie trafia do repo.

## Implementation plan
> `planning`, 2026-12-16, auto-flow. **Nie dotyka danych ani kodu.** Zadanie bez kodu: prototyp robi `ui` (zamiast `dev`), `qa` sprawdza
> brak danych i prowadzi stop #2, `docs` zapisuje decyzje autora. **Stop #1 stoi przed prototypem**, bo od D1 zależy, z czego on powstanie.

### Decisions for stop #1
| # | Decyzja | Opcje — co zobaczysz | Rekomendacja |
|---|---|---|---|
| D1 | **Z czego baza w prototypie** (kto rysuje na stałe — po prototypie, warunek 3) | **A — gotowa baza z animacjami (LPC):** znajomi chodzą, ręcznie rysowany pixel art, warstwy ciała, włosów i stroju; postać ok. 48 px wysokości, widok z góry pod kątem jak w RPG — nie skos izometrii Settlers · **B — gotowa baza bez animacji (Kenney):** malutkie ludki 16 × 16 z wymiennymi częściami; stoją w miejscu · **C — rysuje agent:** dziewiąta runda rysunku, który osiem razy „nie wyglądał dobrze” · **D — rysujesz Ty, przed prototypem:** Twój styl i pełne prawa; prototyp czeka na rysunek | **A.** Pomysł sprawdzisz na rysunku jakości gry i z ruchem, który jest sednem osadników. Koszt: jedna sesja `ui`. Tracimy skos izometrii Settlers i piankę: baza jest człowiekiem, nie ludkiem. To, czy pianka wraca, jest warunkiem 4 |
| D2 | **Która statystyka** | **Z kim najczęściej w roku** (podsumowanie roku, ISSUE-016, Must): czterech znajomych, liczba wspólnych spotkań · **Wspólna historia grupy** (ISSUE-019): kto był na ilu spotkaniach jednej grupy · **Kogo dawno nie widziałem** (zaparkowany „własny rytm”) | **Z kim najczęściej w roku.** Jest w Must, porównuje czterech znajomych jedną liczbą i od razu pokazuje, czy awatar mówi więcej niż imię |

**Stop #1 — autor, 2026-12-16: „ok”** na rekomendację: **D1 = A** (gotowa baza z animacjami, LPC), **D2 = z kim najczęściej w roku**.

### Steps (ui, po „tak”)
0. **Falsyfikator:** jeden wymyślony znajomy z wybranej bazy złożony z warstw i przekolorowany w przeglądarce. Baza nie daje się rozłożyć
   albo przekolorować → stop, zanim reszta.
1. Baza pobrana do pustego folderu w scratchpadzie; obok arkusz licencji (przy LPC — eksport z generatora).
2. Czterech wymyślonych znajomych: każdy z innym zestawem warstw i kolorów.
3. Statystyka z D2 w ramce telefonu (360 × 800), jasna i ciemna; **obok ta sama statystyka bez awatarów** — porównanie jest sednem
   oceny pomysłu.
4. Pasek „jak powstaje awatar” dla jednego znajomego: baza → włosy → koszulka → kolory, z liczbą wyborów.
5. Ruch (przy A): znajomi chodzą albo podchodzą do swojej liczby; przy wyłączonych animacjach stoją.
6. Zapis w `05_DESIGN/brand/` (plik `awatary.md` albo sekcja w [[kierunki]] — wybiera `ui`, `docs` dopisuje go do `DOC_MAP.md`): co pokazano,
   źródło bazy, licencja, adres prototypu.

### AC → evidence
| Warunek | Dowód |
|---|---|
| 1 pomysł oceniony | odpowiedź autora na stopie #2, w [[SESSION_STATE]] jako D-013 z datą |
| 2 warstwy i kolory | pasek „jak powstaje awatar” w prototypie i na zrzucie |
| 3 kto rysuje bazę | odpowiedź na stopie #2; przy gotowej bazie licencja z tabeli wyżej, przy Mana Seed — przeczytany tekst licencji |
| 4 głowa z pianki | odpowiedź na stopie #2, w D-013; D-004 zmienione albo potwierdzone |
| 5 brief i backlog | [[PROJECT_BRIEF]] §3 zmieniony przez `docs` z datą i powodem albo bez zmian · wiersze ISSUE-008, 024–026 w `BACKLOG.md` |
| 6 bez danych, poza repo | `git status` w trzech repo: zmiany tylko w vaulcie · blokada danych przechodzi przy commicie |

### When the task touches data
Nie dotyka: żadnego kodu, bazy, kopii ani odtworzenia. Bramka „Dotyka danych” nie obowiązuje; przerwanie w połowie zostawia najwyżej
niedokończony prototyp poza repo.

### Verification steps
**Agent** (bez emulatora — prototyp w przeglądarce): prototyp otwiera się z pliku bez internetu (żadnych żądań do sieci) · czterech
znajomych w obu trybach · warstwy i kolory przełączają się · zrzuty statystyki z awatarami i bez · arkusz licencji obok prototypu ·
`git status` trzech repo · przegląd `ui` wobec D2 i warunku 2.

**Autor: odczucie** (stop #2, jeden krok): **wygląd i sens** — otwórz prototyp i porównaj statystykę z awatarami i bez: „tak” albo „nie”
pomysłowi, a do tego trzy krótkie odpowiedzi do zapisu: kto rysuje bazę, czy pianka zostaje, czy zmieniamy brief.

### Closing (docs)
- **Vault:** ten plik · `BACKLOG.md` (ISSUE-031 `done`; wiersze ISSUE-008, 024–026; po „tak” nowe zadania awatara w aplikacji) ·
  `CURRENT_STATE.md` · `kickoff/SESSION_STATE.md` (D-013) · `kickoff/PROJECT_BRIEF.md` (jeśli zmiana) · `05_DESIGN/brand/` (zapis `ui`) ·
  `DOC_MAP.md` (wiersz `05_DESIGN/`).
- **`friendsheet-code`, `friendsheet-agents`:** nic.

### What this plan does not give
Awatarów w aplikacji ani w modelu danych · stylu aplikacji (ISSUE-008) · prawdziwej statystyki (ISSUE-016) · gotowej bazy na stałe, jeśli
wygra rysunek autora albo grafika · oceny na telefonie — prototyp jest w przeglądarce.

## Verification
> `qa`, 2026-12-16. Zadanie bez kodu i bez danych: `flutter test`, testy dotyku i bramka „Dotyka danych” **nie dotyczą** (nic w
> `friendsheet-code`, żadnej bazy ani kopii). Prototyp i zapis: [[awatary]]. Sprawdzenie samoczynne: kopia prototypu z dopisanym skryptem
> testu, uruchomiona w Edge bez okna, z zablokowanym internetem (pośrednik na martwym porcie); skrypty i zrzuty poza repo.

| Warunek | Dowód |
|---|---|
| 1 pomysł oceniony | prototyp: 4 telefony (2 jasne, 2 ciemne), 8 wierszy z awatarami i 8 bez, ta sama statystyka; zrzuty `full-static.png`, `walking.png` · **odpowiedź autora — stop #2** |
| 2 warstwy i kolory | 5 kroków paska „jak powstaje awatar” · każda z 7 opcji kreatora zmienia podgląd (7/7) · podmiana dokładna: zmiana koloru wprowadza tyle nowych barw, ile ma rampa (skóra 6, koszulka 5, spodnie 5, włosy 8), zmiana kroju koszulki — 0 · gotowy znajomy wczytuje się z powrotem identycznie |
| 3 kto rysuje bazę | **odpowiedź autora — stop #2**; licencje warstw w [[awatary]] → *Licences*; tabela autorów w prototypie (11 warstw) |
| 4 głowa z pianki | **odpowiedź autora — stop #2** |
| 5 brief i backlog | po odpowiedzi — `docs` |
| 6 bez danych, poza repo | prototyp: wszystkie 32 arkusze jako `data:`, zero zasobów spoza strony przy zablokowanej sieci, w kodzie strony brak adresów `http` w `src`/`href`/`url()` i brak `fetch` · czterech znajomych z rdzeni `Wymyśl-`/`Zmyśl-`/`Testow-`/`Przykład-`, w vaulcie żadnego imienia · `git status`: zmiany tylko w vaulcie (`BACKLOG.md`, ten plik, `05_DESIGN/brand/awatary.md`); `friendsheet-code` i `friendsheet-agents` czyste · blokada danych sprawdza pliki przy commicie `docs` |

**Znalezione i poprawione przed stopem** (test powtórzony po poprawkach, wynik w tabeli wyżej):
- `qa`: podgląd ×2 w kreatorze i pasku był wygładzany przez przeglądarkę (ok. 700 barw pośrednich zamiast kilku — rozmyty pixel art).
  Wyłączone wygładzanie.
- przegląd `ui` (subagent, 2026-12-16), siedem usterek: postać przecięta brzegiem na starcie chodu · inna grubość imion i rozmiar liczby
  w obu wersjach (porównanie miało różnić się tylko awatarem) · różne buty u znajomych przy kreatorze bez wyboru butów (8 wyborów zamiast 7) ·
  znikająca kropka ciemnego koloru na wybranym chipie · 36 pobranych arkuszy przy 32 używanych · brak arkusza licencji obok prototypu ·
  ramka telefonu bez wysokości ekranu. Wszystkie poprawione; dodatkowo liczba stoi przy drodze od początku, żeby tempo chodu nie
  wpływało na ocenę (decyzja projektowa w [[awatary]]). Uwagi na później (liczba jako tekst, zapas nad głową) — [[awatary]] → *Measured*.
- Sprawdzone i zgodne w przeglądzie: D2 w obu wersjach i trybach · warunek 2 · tylko wymyślone osoby · liczby w [[awatary]] zgodne
  ze zrzutami · kontrast tekstu ≥ 5,20:1 i elementów z liczbą ≥ 3,39:1 · opisy dla czytnika · nic nie jest ucięte w stanie końcowym.

**Dostępność:** każdy wiersz z awatarem ma opis dla czytnika („imię: N spotkań”, polska odmiana sprawdzona dla 23, 17, 11, 6).

**Stop #2, runda 1 — autor, 2026-12-16:** *„nie wygląda to źle, ale jak dla mnie trochę zbyt »bulky« są te postacie — zastanawiałem
się, czy możemy spróbować mieć coś, co wygląda bardziej jak postacie osadników z gry The Settlers 2”*. Ani „tak”, ani „nie” pomysłowi;
uwaga dotyczy proporcji i rozmiaru bazy. Porównanie skali z otwartą bazą w stylu Settlers II → [[awatary]] → *Round 2 candidate*.

**Runda 2 (Widelands) — sprawdzenie, 2026-12-16** ([[awatary]] → *Round 2*): ten sam sposób co w rundzie 1, Edge bez okna, internet
zablokowany · 32 arkusze jako `data:`, zero zasobów spoza strony, w kodzie strony brak adresów `http` i `fetch` · 8/8 postaci daje inny
podgląd, 8/8 kolorów też; dotknięcie postaci i koloru zmienia wybór · każda postać ma maski koloru · postać przy końcu drogi nie zasłania
liczby przy 1×, 2× i 3× (zapas 15–17 px; wcześniej przy 3× zasłaniała — poprawione) · 4 telefony, opisy dla czytnika jak w rundzie 1 ·
te same wymyślone osoby.

**Stop #2, runda 2 — autor, 2026-12-16:** *„dalej to nie to”*; autor pobrał grę The Settlers 2, żeby z jej plików wyprowadzić
pożądany wygląd. Ani „tak”, ani „nie” pomysłowi. **Zasada (agent, 2026-12-16):** pliki gry służą wyłącznie jako **wzór do pomiaru**
(rozmiar, proporcje, liczba kolorów, klatki ruchu) — wyciągnięte obrazy zostają w katalogu tymczasowym sesji; do aplikacji, repo
i vaulta nie trafia żaden piksel gry ani jego przeróbka, tylko liczby i słowa. Powód: cudza grafika, publiczne repo, aplikacja w sklepie.

**Runda 3 (własna postać) — sprawdzenie, 2026-12-16** ([[awatary]] → *Round 3*): Edge bez okna, internet zablokowany · zero zasobów
spoza strony, brak adresów `http` i `fetch` · każda opcja kreatora daje inny podgląd (fryzura 3/3, kolor włosów 5/5, skóra 3/3,
koszulka 8/8, spodnie 3/3) · 14–15 kolorów na postać · postać nie zasłania liczby przy 1×–3× (zapas 11–13 px) · w stronie nie ma
żadnego piksela z gry (tylko własna siatka postaci); porównanie ze wzorem zostało lokalnie, poza stroną i repo.

**Stop #2, runda 3 — autor, 2026-12-16:** *„no i to jest super”* — kierunek trafiony. Prośby: animacje w 8 kierunkach (lewo, prawo,
góra, dół, skosy) i więcej personalizacji (fryzury, dodatki jak okulary, wzrost, sylwetka) oraz propozycja, by agent obejrzał zdjęcia
i dopasował osoby do awatarów. **Agent (2026-12-16):** 8 kierunków i nowe warstwy to rozszerzenie zakresu → nowe zadanie (stop);
zdjęć znajomych agent **nie ogląda** — awatary prawdziwych osób robi autor w kreatorze w aplikacji (*Out of Scope* tego zadania,
`personal-data.md`).

**Nie sprawdzono na żywo** (przeniesione do wiersza ISSUE-033 w `BACKLOG.md`):
- wyglądu na telefonie — prototypy są w przeglądarce;
- płynności chodu przy prawdziwym odświeżaniu (Edge bez okna liczy czas wirtualnie; ruch sprawdzony jedną klatką w trakcie chodu);
- tekstu licencji Mana Seed — po D-013 nie dotyczy (baza własna).

## Closing
> `docs`, 2026-12-16. Autor: *„tak, zamknij ISSUE-031 i załóż ISSUE-032”*.

- **Decyzja autora D-013** ([[SESSION_STATE]]): awatary znajomych — tak; baza — własna postać z rundy 3 ([[awatary]] → *Round 3*),
  rysowana dalej przez agenta według zmierzonej specyfikacji (*Reference*); pianka zostaje jako postać przewodnia w tym samym stylu;
  brief *Should* zmieniony.
- **Nowe zadania (etap 4):** ISSUE-032 — baza awatara: 8 kierunków, wzrost, sylwetka, fryzury i dodatki (prototyp poza repo; zgoda
  autora) · ISSUE-033 — awatar w aplikacji (pole przy osobie, kreator, statystyka) — zapowiedziany w *Out of Scope* tego planu.
- **Odpowiedzi na prośby z rundy 3:** 8 kierunków = 5 rysowanych + 3 lustrzane; fryzura i dodatek to po jednym rysunku na kierunek;
  wzrost i sylwetka z części ciała ([[awatary]]). Dopasowania do zdjęć znajomych agent nie robi (`personal-data.md`).
- **Paczka:** tylko `friendsheet-vault`. `friendsheet-code` i `friendsheet-agents` — bez zmian.
