---
title: "Format kopii — v1"
type: architecture
status: active
source: "[[ADR-004-backup-format-and-history]] · [[ISSUE-006-backup]] · wzór: Grobing `04_ARCHITECTURE/backup-format.md` (format v1 Grobinga)"
created: 2026-12-15
updated: 2026-12-19
---

# Format kopii — v1

> **Kontrakt na lata.** Pierwsza prawdziwa kopia zamraża v1. Odtworzenie ([[ISSUE-007-restore]]) i komputer (ISSUE-027) muszą czytać każdą
> wersję formatu, która kiedykolwiek powstała, więc zmiana czegokolwiek niżej oznacza nowy `format_version`, nigdy edycję v1.
> Decyzja: [[ADR-004-backup-format-and-history]]. Zbudowany w [[ISSUE-006-backup]]; zamraża go pierwsza kopia z telefonu autora (ISSUE-022).

## Three things open a backup
| Rzecz | Domyślna nazwa | Gdzie |
|---|---|---|
| plik kopii | `friendsheet-kopia.age` | Dysk autora, nadpisywany przy każdej kopii |
| plik klucza | `friendsheet-klucz.age` | wybrany przez autora przy konfiguracji, zapisany raz |
| hasło | — | poza telefonem i poza Dyskiem ([[konfiguracja-kopii]], K3) |

**Utrata hasła albo pliku klucza = utrata kopii.** Hasła nie da się odzyskać.

## Layers
1. **Plik kopii: [`age` v1](https://c2sp.org/age)**, binarny, do jednego odbiorcy X25519. W telefonie jest tylko klucz publiczny (`age1…`), więc
   kopia nie potrzebuje hasła.
2. **Plik klucza: `age` v1 do hasła** (scrypt, work factor 18 — domyślny w oficjalnym `age`). W środku plik tożsamości w formacie `age-keygen`:
   `# created:`, `# public key:` i jedna linia `AGE-SECRET-KEY-1…`. Oficjalne `age -d -i` rozpoznaje taki plik i pyta o hasło.
3. **gzip** (RFC 1952) całego archiwum.
4. **Archiwum `tar` ustar:** tylko zwykłe pliki, tryb 0644, czas modyfikacji = `created_at`; ścieżki ASCII z segmentów `[A-Za-z0-9._-]+`
   rozdzielonych `/`, nigdy `.` ani `..`; na końcu dwa bloki zer.

## Files inside, in this order
| Ścieżka | Co to jest |
|---|---|
| `friendsheet.db` | migawka bieżącej bazy SQLite (`VACUUM INTO`); schemat w [[data-model]], wersja w `PRAGMA user_version` |
| `history/RRRR-MM-DD.db` | stan bazy z końca dnia (ostatnia kopia tego dnia, kalendarz telefonu), po jednym na dzień z kopią; 30 najnowszych dni, od najstarszego. Dzisiejszy stan jest też tutaj |
| `media/<ścieżka>` | każdy plik zdjęcia z prywatnego folderu aplikacji, po ścieżce. Od [[ISSUE-017-photos]]: `media/zdjecia/<32 znaki hex>.jpg` — JPEG ≤ 2048 px bez EXIF ([[ADR-005-photo-access-copy-and-consistency]]); plik bez wiersza starszy niż godzina znika przed kopią (sprzątanie), więc kopia ma każdy plik, który nazywa jej migawka |
| `manifest.json` | opis kopii (niżej), na końcu, bo sumy liczone są w tym samym przebiegu, w którym plik trafia do archiwum |

## manifest.json
| Pole | Typ | Znaczenie |
|---|---|---|
| `format_version` | liczba | `1` |
| `created_at` | tekst, ISO 8601 UTC | kiedy powstała migawka |
| `schema_version` | liczba | `PRAGMA user_version` migawki bieżącej |
| `record_counts` | obiekt: tabela → liczba | liczba wierszy każdej tabeli migawki bieżącej (bez `sqlite_*`) |
| `data_fingerprint` | tekst, 64 znaki hex | odcisk danych z ekranu „Stan danych” (`lib/data/data_state.dart`; na ekranie pierwsze 16 znaków) |
| `history[]` | lista `{day, path, schema_version, data_fingerprint}` | każdy stan dnia: dzień `RRRR-MM-DD`, ścieżka w archiwum, wersja schematu i odcisk tego stanu. Odcisk stanu liczy się **z plikami zdjęć tej kopii** — stanów zdjęć z dawnych dni kopia nie ma, więc tyle da odtworzenie tego dnia — od [[ISSUE-017-photos]] skróty zdjęć liczone raz na kopię dla wszystkich stanów (ta sama wartość). Stan w innej wersji schematu czyta się bez migracji |
| `files[]` | lista `{path, size, sha256}` | każdy plik archiwum poza samym manifestem |

## Opening a backup without Friendsheet (PC)
Oficjalne [`age`](https://github.com/FiloSottile/age) v1.3.2, zwykły `tar` (w Windows wbudowany), dowolny SQLite (np. `sqlite3` w Pythonie).
**Tylko poza repozytoriami**, w folderze danych osobowych; po obejrzeniu usuń.

```sh
age -d -i friendsheet-klucz.age -o kopia.tar.gz friendsheet-kopia.age   # age pyta o hasło do pliku klucza
mkdir kopia && tar -xzf kopia.tar.gz -C kopia                            # friendsheet.db, history/, manifest.json
sqlite3 kopia/history/2026-12-03.db "PRAGMA integrity_check"             # stan z wybranego dnia
```

W PowerShellu 5.1 wynik `age` zapisuj przez `-o`, nie przez `>`: przekierowanie zmienia plik binarny w tekst (lekcja z Grobinga).

## Known limits of v1
- Każda kopia to całość, razem ze stanami. Rozmiar mierzy [[ISSUE-006-backup]] → krok 0.
- „Ostatnia udana kopia” znaczy: Dysk w telefonie przyjął plik, a nie: plik jest już w chmurze.
- Zapis przerwany w połowie może zostawić w Dysku niepełny plik do następnej udanej kopii; stany zostają w telefonie.
- Jeden stan na dzień: wcześniejsza wersja z tego samego dnia przepada przy następnej kopii tego dnia.
- Dwa telefony piszące do jednego pliku: wygrywa ostatni zapis (jak w Grobingu). **Od [[ISSUE-007-restore]]** świeży telefon po odtworzeniu
  pisze dalej tym samym kluczem do pliku, z którego odtworzono (Grobing D3), więc stary telefon, jeśli jeszcze żyje i robi kopie, nadpisuje
  ten sam plik.
- **Odtworzenie** ([[ISSUE-007-restore]]) czyta v1; kopia nowszego formatu albo schematu jest odrzucana z prośbą o aktualizację. Zastępuje
  dane w całości. Stan z dnia wraca razem ze zdjęciami **tej** kopii, bo stanów zdjęć z dawnych dni kopia nie ma.
- **Stany dni po odtworzeniu** = suma stanów telefonu i kopii (w tym samym dniu wygrywa kopia), 30 najnowszych. Świeży telefon dostaje więc
  historię kopii, a następna kopia jej nie zetrze.
- Po odtworzeniu plik w Dysku trzyma stan sprzed odtworzenia do pierwszej kopii w tle (ok. 10 min ciszy). Zastąpionych danych telefon nie
  zachowuje (decyzja D3 = A w [[ISSUE-007-restore]]).

## Evidence
Z [[ISSUE-006-backup]] → *Verification* (2026-12-15):
- moduł `age` (z Grobinga): 92 oficjalne wektory C2SP i zgodność z oficjalnym `age` v1.3.2 w obie strony (skrypt poza repo; wektory nie są
  w `flutter test` — *Parked* w BACKLOG);
- pliki kopii z emulatora otwarte oficjalnym `age` i `tar -xzf` w Windows, manifest zgodny (sumy, `integrity_check`, liczby, odciski);
- kopia z prawdziwych danych (testowy klucz, tylko na komputerze): odcisk `a27902c2d1f15ef1…` = ISSUE-004, liczby = RECON, niezależny SQLite
  w Pythonie `integrity_check` ok;
- rozmiar: wymyślona kopia w rozmiarze prawdziwej, 31 stanów → tar 17,33 MB, **tar.gz 5,31 MB**; prawdziwa z jednym stanem 0,46 MB.

Z [[ISSUE-017-photos]] → *Dev report*, *Verification* (2026-12-19), **zdjęcia**:
- rozmiar: 243 wymyślone zdjęcia 2048 px po 0,77 MB (186,5 MB) → plik kopii 187,0 MB, kopia 45 s na emulatorze w buildzie profile;
  przed poprawką (zdjęcia haszowane osobno dla każdego z 31 stanów) 173 s przy połowie danych;
- prawdziwa kopia z wymyślonymi zdjęciami (1186), zapisana kodem aplikacji i otwarta: odcisk = odcisk danych, te same SHA-256 plików;
- kopia z 7 zdjęciami z jednego emulatora odtworzona przez ekran na drugim: ten sam odcisk, plik kopii przed i po ten sam.

Z [[ISSUE-007-restore]] → *Verification* (2026-12-15), **odtworzenie w aplikacji**:
- kopia zapisana na jednym emulatorze, odtworzona przez ekran na drugim: odcisk = źródło; plik kopii przed i po odtworzeniu ten sam
  (SHA-256);
- kopia z prawdziwych danych (testowy klucz), odtworzona przez ekran na jednorazowym emulatorze: odcisk **`a27902c2d1f15ef1`** = ISSUE-004,
  osiem liczb = [[RECON]];
- stan z wybranego dnia: odcisk po odtworzeniu = `history[].data_fingerprint` tego dnia (testy i emulator).
