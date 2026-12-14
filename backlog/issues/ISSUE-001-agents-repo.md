---
title: "ISSUE-001 — Repo agentów, blokada danych i publikacja"
type: issue
stage: 0
priority: MUST
created: 2026-12-14
updated: 2026-12-14
---

# ISSUE-001 — Repo agentów, blokada danych i publikacja

## Scope
`friendsheet-agents/` na wzór `grobing-agents`: sześciu agentów (`pm`, `ui`, `planning`, `dev`, `qa`, `docs`), reguły, blokada danych osobowych i plik
`Friendsheet.code-workspace`, który otwiera agentów, vault i kod razem.

## Acceptance Criteria
- [x] Reguły przeniesione i przepisane na Friendsheet: autonomiczny łańcuch z dwoma stopami, granica gita, vault jako źródło prawdy,
      rozbudowa dokumentacji, dane osobowe nigdy w repo.
- [x] Skille nie wspominają grobów, cmentarzy ani rodziny — każdy przeczytany, nie tylko podmieniony słownikiem.
- [x] Skille znają hierarchię etap → zadanie (Grobing ma jeszcze warstwę historyjek, tu jej nie ma).
- [x] Ścieżki tej maszyny, w tym folder kopii danych, tylko w lokalnej, ignorowanej konfiguracji.
- [x] `/pm` w nowej sesji czyta `CURRENT_STATE.md` i proponuje ISSUE-002.
- [x] **Blokada danych osobowych działa przed pierwszym commitem** i obejmuje wszystkie trzy repozytoria. Odrzuca próbny commit z: plikiem kopii,
      bazą, zdjęciem spoza zasobów aplikacji, prawdziwym imieniem i nazwiskiem z listy rdzeni.
- [x] Lista rdzeni powstaje skryptem z kopii danych i leży poza repozytoriami.
- [x] **Przegląd przed publikacją:** agent czyta każdy plik, który ma trafić na GitHub, i pokazuje autorowi listę oraz wątpliwości.
- [x] Publiczne repozytoria i pierwszy push dopiero po przeglądzie i „go" autora. Później zwykły push idzie sam, jak w Grobingu.

## Publication — decision of the author, 2026-12-14
„jeżeli chodzi o samą aplikacje to chętnie dalej bym ją trzymał na github żeby się chwalić nią - tylko te dane faktycznie nie chce trzymać na gihubie"
- **Publicznie:** kod, agenci i vault, jak w Grobingu. **Nigdy:** dane, kopie, spis zdjęć, lokalna strona z zestawieniem, klucze.
- Push do publicznego repozytorium jest nieodwracalny, dlatego blokada i przegląd są **przed** nim, nie po.
- Do sprawdzenia w przeglądzie: `GOAL.md` (prywatne słowa autora) i `RECON.md` (liczby o jego życiu towarzyskim, wzmianka o kluczach).

## Out of Scope
- Krytyk i bramka świeżości dokumentacji — wracają na sygnał, jak w Grobingu.
- Kod aplikacji → [[ISSUE-002-code-repo]].

## Technical Notes
- Popularne imię jako rdzeń da fałszywe trafienia w zwykłym tekście; sprawdź pary imię + nazwisko oraz ksywki.
- Stop „zawsze" dla tego produktu: wszystko, co może zgubić dane (import, zmiana bazy, kopia, przejście).
- Lekcje z retro Grobinga wchodzą od razu: najwyżej trzy kroki odczucia na stopie, jedno pytanie naraz, jedna pozycja na sesję.

## Dev report — 2026-12-14
- **Agenci:** sześć skilli napisanych od nowa na wzór Grobinga, sześć reguł, `command-guard` przeniesiony, `Friendsheet.code-workspace`.
- **Blokada danych różni się od Grobinga w czterech miejscach**, bo tu dane wyglądają inaczej:
  - działa także jako **hook gita** (`pre-commit`, `commit-msg`), więc zatrzymuje też commity z VS Code. W Grobingu chroni je tylko `.gitignore`;
  - zna typy plików tej kopii: JSON z eksportu, tabele, archiwa, klucze;
  - łapie imię i nazwisko w JSON-ie, w dwóch liniach i w odmianie;
  - plik binarny, którego nie umie przeczytać, odrzuca zamiast przepuszczać.
- **Lista rdzeni** powstaje skryptem `build-stems.ps1` z kopii danych i leży obok niej, poza repozytoriami. Skrypt wypisuje same liczby. Siedem
  zwykłych słów, które są też czyimś nazwiskiem albo ksywką, jest w wyjątkach; pary z tymi nazwiskami zostały na liście.
- `friendsheet-code/` założony jako folder z samym `.gitignore`, bez gita — workspace otwiera się bez błędu, a blok danych jest od pierwszej chwili.

## Verification — 2026-12-14

| Warunek | Dowód |
|---|---|
| Blokada odrzuca próbny commit | testy strażnika z prawdziwym `git commit` w trzech jednorazowych repozytoriach (agenci, vault, kod), wymyślone osoby: wszystkie zielone |
| To samo na prawdziwych danych | 14 prób w prawdziwych lokalnych repozytoriach: kopia, kopia pod inną nazwą, baza, zdjęcie, imię i nazwisko w tekście, w kodzie i w opisie commita — 14 odrzuconych, żadne słowo nie wyciekło do komunikatu. Pliki i osierocone obiekty gita usunięte |
| Pokrycie listy | imię + nazwisko: 100% osób, także w JSON-ie; samo nazwisko: 96%; sama ksywka: 77%; notatki: 56%; nazwy spotkań: 39% |
| Fałszywe trafienia | zero w tych repozytoriach |
| Strażnik komend | 369 testów zielonych |
| Skille bez śladów Grobinga, odwołania żywe | przeszukane skryptem i przeczytane |

**Czego blokada nie złapie:** samego imienia, krótkiej notatki (jedno–dwa słowa), osoby spoza kopii, commita z `--no-verify`.
**Nie sprawdzone na żywo:** repo kodu — powstanie w [[ISSUE-002-code-repo]] i tam blokada przechodzi próbę drugi raz.

## Publication review — 2026-12-14
Każdy plik obu repozytoriów przeczytany. Prawdziwych osób, spotkań, notatek, ścieżek do danych ani kluczy nie ma w żadnym.

**Cztery pliki z wątpliwościami** były poza pierwszym commitem, żeby ich pierwotna wersja nie weszła do historii. Autor przyjął propozycje
2026-12-14:

| Plik | Wątpliwość | Decyzja |
|---|---|---|
| `kickoff/GOAL.md` | dosłowna prywatna wypowiedź | zostaje tylko na komputerze (`.gitignore`) |
| `kickoff/RECON.md` | nawyki autora i miejsce klucza podpisu | opublikowany bez tych fragmentów; liczby kontrolne zostają |
| `kickoff/PROJECT_BRIEF.md` | jedno zdanie o tym, gdzie leżą klucze administratora | opublikowany bez wskazania miejsca |
| `issues/ISSUE-004-import.md` | cytat z `GOAL.md` | zastąpiony zwykłym zdaniem |
