---
title: "ADR-006 — Paczka z komputera: tar ze spisem, zdjęcia po starym identyfikatorze"
type: adr
status: accepted
supersedes: []
decided-by: "[[ISSUE-018-photos-from-folder]]"
source: "[[PROJECT_BRIEF]] → Architecture („Komputer → telefon: tylko paczki do zatwierdzenia w telefonie”) · [[ADR-001-record-identity]] · [[ADR-005-photo-access-copy-and-consistency]] · [[backup-format]] (ten sam zapis i odczyt tar)"
created: 2026-12-30
updated: 2026-12-30
---

# ADR-006 — Paczka z komputera

> Po akceptacji tylko dopisywanie: zmiana decyzji = nowy ADR.

## Status
accepted — 2026-12-30, w przebiegu bez stopów (autor zgodził się z góry na plan przebiegu; decyzja jest na liście sesji oceny, ISSUE-036).

## Context
Zdjęcia z folderu (ISSUE-018), a później opisy zdjęć (ISSUE-029) powstają na komputerze i mają trafić do telefonu, który jest jedynym
źródłem prawdy. Aplikacja nie ma dostępu do internetu, więc jedyną drogą jest plik wybrany w systemowym oknie.

## Decision
1. **Plik tar** (ten sam podzbiór ustar co w kopii, ten sam kod): pierwszy wpis `paczka.json`, potem `photos/<32 znaki hex>.jpg`.
2. **`paczka.json`:** `format` = `friendsheet-package`, `version` = 1, `kind` = `photos`, `createdAt` i lista `photos`: `file`, `sha256`,
   `meeting` (stary identyfikator spotkania). Żadnych nazw, osób ani dat.
3. **Nazwa pliku to początek jego SHA-256** — inaczej niż losowa nazwa z ADR-005 pkt 3, tylko dla zdjęć z paczki. Dzięki temu ta sama
   paczka drugi raz niczego nie dodaje, a przerwane wczytanie można powtórzyć. Nazwa dalej nic nie mówi o spotkaniu.
4. **Telefon sprawdza wszystko przed pokazaniem podsumowania:** format, wersję, SHA-256 każdego pliku, wymiary ≤ 2048 px i brak EXIF.
   Jedna niezgodność odrzuca całą paczkę.
5. **Bez szyfrowania.** Paczkę przenosi się kablem.

## Options considered
| Opcja | Za | Przeciw | Status |
|---|---|---|---|
| **tar + spis, bez hasła** | gotowy, przetestowany kod kopii; otwiera się zwykłym narzędziem; szybkie na telefonie | wysłana przez chmurę byłaby czytelna | **chosen** |
| tar szyfrowany hasłem (age) | bezpieczna także na Dysku | ok. 30 s liczenia klucza na telefonie i drugie hasło do zapamiętania; oryginały i tak leżą na komputerze bez szyfrowania | rejected — wraca, gdy paczka ma iść przez Dysk |
| oryginały w paczce, zmniejsza telefon | jeden kod przygotowania zdjęć | 591 MB zamiast 72 MB (zmierzone) i drugie tyle miejsca na telefonie w trakcie | rejected |
| JSON ze zdjęciami w środku (base64) | jeden plik tekstowy | o jedną trzecią większy i cały w pamięci telefonu | rejected |

## Consequences
- **Positive:** bez nowych uprawnień i bez zmiany schematu; ISSUE-029 dokłada drugi rodzaj (`kind`) do tego samego formatu.
- **Negative:** spotkanie bez starego identyfikatora (zapisane w nowej aplikacji) nie dostanie zdjęcia tą drogą — takie zdjęcia dodaje się
  w telefonie. Zdjęcie usunięte w telefonie wraca po ponownym wczytaniu tej samej paczki.
- **What would overturn it:** paczka większa niż kilkaset MB albo potrzeba wysyłania jej przez Dysk.
- **Measured** ([[ISSUE-018-photos-from-folder]], prawdziwe zdjęcia): 194 zdjęcia → paczka 71,8 MB, jedna kopia zapasowa 71 MB.
