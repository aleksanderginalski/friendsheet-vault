---
title: "ISSUE-002 — Repo kodu"
type: issue
stage: 0
priority: MUST
created: 2026-12-14
updated: 2026-12-14
---

# ISSUE-002 — Repo kodu

## Scope
Świeży projekt Fluttera w `friendsheet-code/`, uruchomiony na emulatorze, w **publicznym** repozytorium.

## Decisions for the author (stop #1)
1. **Identyfikator aplikacji** — nieodwracalny: inny identyfikator to dla Androida inna aplikacja. Musi być różny od `com.friendsheet.app`.
   Propozycja: `com.friendsheet.journal`.
2. **Nazwa pod ikoną**, dopóki obie aplikacje są na telefonie.

## Acceptance Criteria
- [ ] Flutter przypięty na 3.41.1, jak w Grobingu; globalny Flutter nietknięty.
- [ ] Aplikacja startuje na emulatorze i przechodzi pierwszy test.
- [ ] Blokada z [[ISSUE-001-agents-repo]] sprawdzona także tutaj, przed pierwszym commitem kodu.
- [ ] README, którym autor może się pochwalić: co to jest, zrzuty na **wymyślonych** osobach, odnośnik do pierwszej wersji.
- [ ] Aplikacja nie deklaruje dostępu do internetu (test).

## Out of Scope
- Baza danych → [[ISSUE-003-data-model]]. Wygląd → ISSUE-008.

## Technical Notes
- `friendsheet-code/` już istnieje i ma `.gitignore` z blokiem danych osobowych. `flutter create` ma go uzupełnić, nie zastąpić.
- Zaraz po `git init`: `install-git-hooks.ps1` z repo agentów. Bez hooków strażnik odmawia agentom każdego commita.
- **Zrzuty do README to obrazy, a obrazy są zablokowane** poza ikonami aplikacji. Wyjątek (np. `docs/screenshots/`) to decyzja autora na stopie #1;
  dopisuje się go w strażniku, w `.gitignore` i w testach.
- Po decyzji o identyfikatorze uzupełnić `android_package` w `project-config.example.md`.
- Z Grobinga: `analysis_options` i kształt testów.
- Klucz podpisu poza drzewem projektu, jak w Grobingu.
