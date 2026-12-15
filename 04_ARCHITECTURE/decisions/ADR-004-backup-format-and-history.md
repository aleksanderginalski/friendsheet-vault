---
title: "ADR-004 — Kopia: format, szyfrowanie w telefonie i stany z 30 dni"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-006-backup]]"
source: "PROJECT_BRIEF Security (kopia szyfrowana w telefonie; plik klucza i hasło trzyma autor; bez internetu) · Architecture (jeden plik jak w Grobingu plus stany z 30 dni) · Grobing ADR-004, backup-format.md, ISSUE-008 i ISSUE-010"
created: 2026-12-15
updated: 2026-12-15
---

# ADR-004 — Kopia: format, szyfrowanie w telefonie i stany z 30 dni

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR. Szczegóły formatu: [[backup-format]].

## Status
accepted — 2026-12-15. Autor przyjął na stopie #1 [[ISSUE-006-backup]] (D1 = A). Format zamraża pierwsza prawdziwa kopia ([[backup-format]]).

## Context
- **Wzór z Grobinga, sprawdzony odtworzeniem** (Grobing ADR-004, SPIKE-003, ISSUE-008/009/010): jeden plik `age` w Dysku autora, zapisany przez
  systemowe okno „Zapisz jako” z trwałym uprawnieniem. Klucz publiczny jest w telefonie, a plik klucza chroni hasło. Do tego tar z migawką bazy,
  zdjęciami i manifestem. Kopię w tle robi `androidx.work`. Aplikacja nie potrzebuje internetu, bo plik wysyła aplikacja Dysku.
- **Co Grobing zmierzył i czego nie trzeba mierzyć drugi raz:** Dysku nie ma w oknie wyboru *folderu*, jest tylko w oknach pliku · obie
  biblioteki `age` w Darcie odpadły (własny moduł przeszedł 92 wektory C2SP i zgodność z oficjalnym CLI) · scrypt w czystym Darcie trwa ok. 15 s ·
  termin kopii w tle wyznacza Android (od ok. 1 min do ponad 44 min) · samo `allowBackup="false"` nie wyłącza przenoszenia na nowy telefon (D2D)
  na Androidzie 12+.
- **Znana dziura Grobinga** (jego `backup-format.md` → *Known limits*): plik się nadpisuje, więc kopia zepsutych danych zastępuje dobrą. Brief
  każe ją zamknąć: stany bazy z ostatnich 30 dni w tym samym pliku.
- **Rozmiar:** kopia tekstowa ze starej aplikacji ma 1,3 MB, a baza po imporcie podobnie. 30 stanów bez kompresji to rząd 30–45 MB przy każdej
  kopii w tle. Tekst SQLite kompresuje się kilkukrotnie. Pomiar robi krok 0 planu.
- **ISSUE-027** (komputer czyta kopię bez wpisywania hasła za każdym razem): `age` pozwala zaszyfrować plik do wielu odbiorców, a komputer może
  też raz odszyfrować plik klucza i trzymać klucz u siebie. Żadna z dróg nie wymaga zmiany formatu.

## Decision
1. **Mechanizm z Grobinga bez zmian:** okno „Zapisz jako” → plik klucza (`friendsheet-klucz.age`, `age` do hasła, scrypt 18) i plik kopii
   (`friendsheet-kopia.age`, `age` do jednego odbiorcy X25519) · kopia przy przycisku, po konfiguracji i w tle (10 min ciszy, najwyżej 60 min od
   pierwszej zmiany) · jedna blokada danych dla kopii, konfiguracji i **wczytania kopii pierwszej wersji** · `allowBackup="false"` i
   `dataExtractionRules` wykluczające wszystko.
2. **Stany z 30 dni trzyma telefon** w prywatnym folderze `history/`: przy każdej kopii migawka bazy zastępuje plik dzisiejszego dnia
   (`history/RRRR-MM-DD.db`, dzień według kalendarza telefonu). Zostaje **30 najnowszych dni, w których była kopia**, a starsze są usuwane. Każda
   kopia zabiera wszystkie stany. Stan dnia to ostatnia skopiowana wersja bazy z tego dnia.
3. **Wnętrze kopii: `tar` skompresowany gzipem** (`age(gzip(tar))`). Na komputerze otwiera go oficjalne `age` i zwykły `tar -xzf`, wbudowany
   także w Windows. Manifest opisuje bazę, każdy stan dnia (dzień, wersja schematu, odcisk) i każdy plik (rozmiar, SHA-256).
4. **Odtworzenie z wybranego dnia** w aplikacji należy do [[ISSUE-007-restore]]. W tym zadaniu stan dnia otwiera się na komputerze (warunki 3–4).

## Options considered

| Opcja | Za | Przeciw | Dlaczego (nie) |
|---|---|---|---|
| **Stany dzienne w telefonie, wszystkie w jednym pliku kopii, całość w gzipie** | jeden plik i jedno okno „Zapisz jako” jak w Grobingu; stan sprzed wskazanego dnia jest w każdej kopii; telefon zna liczbę stanów bez czytania Dysku; `tar -xzf` jest w każdym systemie | każda kopia wysyła 30 stanów; uszkodzony zapis pliku w Dysku zabiera też historię (do następnej kopii, bo telefon ma stany u siebie) | **wybrane** |
| 30 kalendarzowych dni zamiast 30 dni ze zmianą | dosłownie „z ostatnich 30 dni” | przestawiony zegar telefonu (np. rok naprzód) skasowałby całą historię; przy rzadkich zmianach zostaje mniej stanów | odrzucone; 30 najnowszych dni ze zmianą zawiera zawsze każdy stan z ostatnich 30 dni kalendarza |
| Osobny plik w Dysku na każdy stan (rotacja) | uszkodzenie jednego pliku nie rusza reszty | każdy nowy plik w Dysku wymaga okna „Zapisz jako” od autora; Dysku nie ma w oknie wyboru folderu (Grobing M1) | niewykonalne bez wielu okien |
| Historia wersji pliku w Dysku | nic do zbudowania | niesprawdzona (Grobing: „niesprawdzone”), poza kontrolą aplikacji, wymaga obsługi Dysku przy odtworzeniu | odrzucone |
| Historia tylko w telefonie, poza kopią | mała kopia | ginie razem z telefonem; zepsute dane + utracony telefon = brak dobrej wersji | odrzucone |
| Bez kompresji (tar jak w Grobingu) | format jak Grobing, prostszy odczyt w ISSUE-007 | rząd 30–45 MB tekstu przy każdej kopii w tle | odrzucone, chyba że krok 0 pokaże, że różnica jest mała |
| Stany jako osobne `.db.gz` w zwykłym tarze | baza bieżąca otwiera się bez rozpakowania gzipa | na Windows brak `gzip` w systemie, więc stan dnia nie otworzy się „standardowo” (warunek 4) | odrzucone |

## Consequences
- **Positive:** dziura Grobinga zamknięta bez nowego okna dla autora · stan sprzed wskazanego dnia leży w każdej kopii i otwiera się na komputerze
  oficjalnymi narzędziami · kod Grobinga przechodzi prawie bez zmian, razem z jego testami i bramką zgodności.
- **Negative:** w telefonie leży do 30 kopii bazy (rząd 30–45 MB, prywatny folder aplikacji) · zapis przerwany w połowie może zostawić w Dysku
  niepełny plik do następnej udanej kopii (jak w Grobingu) · jeden stan na dzień: zmiana i jej cofnięcie w tym samym dniu zostawiają tylko
  późniejszą wersję · dwa pojedyncze punkty awarii, hasło i plik klucza.
- **Co to obali:** krok 0 pokaże kopię 30 stanów powyżej 50 MB po kompresji → stany co tydzień albo różnice zamiast całych baz (nowy ADR) ·
  [[ISSUE-007-restore]] nie umie odtworzyć stanu dnia ze starszym schematem → format v2.

## Follow-ups
- **2026-12-15 — zmierzone w [[ISSUE-006-backup]]** (krok 0 i *Verification*): baza w rozmiarze prawdziwej 0,56 MB; kopia z 31 stanami po gzipie
  **5,31 MB** (próg obalenia 50 MB daleko); 30 stanów w telefonie ok. **17 MB**, a nie 30–45 MB z *Consequences*. Decyzja bez zmian.
- **2026-12-15 — pkt 4 zrobiony w [[ISSUE-007-restore]]:** odtworzenie stanu z wybranego dnia działa w aplikacji, w dwóch krokach. Najpierw
  „Otwórz kopię” sprawdza plik i pokazuje dni z liczbami, potem „Odtwórz stan z …” zastępuje dane.
  - Stan ze starszego schematu przechodzi migracje w katalogu tymczasowym. Sprawdzone na syntetycznej v2, więc obalenie z *Consequences*
    („odtworzenie nie umie stanu dnia ze starszym schematem → v2”) nie zaszło.
  - Stany dni z kopii trafiają po odtworzeniu do telefonu ([[backup-format]] → *Known limits*). Decyzja bez zmian.
