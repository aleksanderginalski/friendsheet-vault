---
title: "ISSUE-006 — Kopia zapasowa ze stanami z 30 dni"
type: issue
stage: 1
priority: MUST
created: 2026-12-14
updated: 2026-12-15
---

# ISSUE-006 — Kopia zapasowa ze stanami z 30 dni

## Scope
Automatyczna, szyfrowana w telefonie kopia na Dysk autora. Moduł z Grobinga (`lib/backup`, zależny tylko od trzech plików warstwy danych)
plus jedna nowa rzecz: historia.

## Acceptance Criteria
- [ ] Kopia powstaje w tle po zmianie danych, bez otwierania aplikacji i bez dostępu Friendsheeta do internetu.
- [ ] W pliku są: bieżąca baza, zdjęcia i **osobne stany bazy z ostatnich 30 dni**, po jednym na dzień, w którym coś się zmieniło.
- [ ] Da się odzyskać stan sprzed wskazanego dnia, gdy dzisiejsza baza jest zepsuta (test: skasowane spotkanie wraca).
- [ ] Plik otwiera się na komputerze bez aplikacji: standardowe odszyfrowanie, archiwum, SQLite.
- [ ] Nieudana kopia jest widoczna na ekranie „Stan danych", nie tylko w logu.

## Out of Scope
- Odtworzenie w aplikacji → [[ISSUE-007-restore]].
- Kopiowanie zdjęć plik po pliku — zaparkowane do progu 500 MB (H3).

## Technical Notes
- **Dlaczego historia:** kopia Grobinga nadpisuje jeden plik, więc kopia zepsutych danych zastępuje dobrą. Sama baza to szacunkowo 1–2 MB (kopia tekstowa ma 1,3 MB), więc 30 stanów po kompresji
  nie zmienia rozmiaru w odczuwalny sposób.
- Format ma pozwolić komputerowi czytać kopię bez wpisywania hasła za każdym razem (ISSUE-027): `planning` sprawdza drugiego odbiorcę klucza.
- **Wyłączyć kopię systemową Androida** (z [[ISSUE-002-code-repo]], 2026-12-15). Android sam wysyła dane aplikacji na Dysk Google, także bez
  uprawnienia internetu, czyli poza naszą szyfrowaną kopią. Wzór z Grobinga: `android:allowBackup="false"` oraz reguły `dataExtractionRules`
  wykluczające każdą domenę w `cloud-backup` i `device-transfer`, z testem. Musi być gotowe, zanim prawdziwe dane trafią do aplikacji na telefonie.
- **Z [[ISSUE-005-data-state-screen]] (2026-12-15):** ekran „Stan danych” ma już sekcję „Kopia zapasowa” — wiersz „Ostatnia udana kopia”
  i regułę `backupWarning` (brak kopii albo więcej niż 7 × 24 h → uwaga; `lib/app/data_state_screen.dart`). Parametr `lastBackupAt` jest dziś
  `null`. To zadanie podaje datę ostatniej udanej kopii i, przez `ui` ([[stan-danych]]), dokłada widok nieudanej kopii (warunek 5).
