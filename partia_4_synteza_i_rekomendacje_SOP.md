# SOP: Kanoniczny dokument specyfikacji FS-ASM — synteza ewolucji roli Planning Agenta i rekomendacje

| Field | Value |
|-------|-------|
| **Version** | 1.0 |
| **Last Updated** | 2026-12-09 |
| **Owner** | bmateuszideas (Human Supervisor) |
| **Frequency** | Jednorazowo przy każdej nowej wersji kanonicznej specyfikacji (v-next) |
| **Estimated Time** | 90–120 minut (analiza + redakcja) |

---

## Purpose

Zamknięcie serii analiz (partie 1–4) jednym kanonicznym dokumentem: udokumentować ewolucję roli **Planning Agenta** w specyfikacjach FS-ASM (v2.1 → v3.0 → v4.0 → v5.1 → v7.0), wyjaśnić przyczyny halucynacji modelu w roli Planning Agenta oraz zdefiniować, jak powinien wyglądać nowy, kanoniczny dokument specyfikacji napisany jako pełnoprawna dokumentacja SOP.

## Scope
- **Applies to**: autor/redaktor kanonicznego dokumentu FS-ASM, Human Supervisor zatwierdzający kolejne wersje.
- **When**: przy każdej iteracji wersji specyfikacji (v4.0, v5.1, v7.0, v-next).
- **Not covered**: szczegóły wykonawcze roli Coding Agenta (OODA, Protocol Zero) — to nie jest rola Planning Agenta.

## Prerequisites
- [ ] Dostęp do repozytorium z historią wszystkich wersji specyfikacji (`FS-ASM v2.1 … v7`).
- [ ] Przeczytane wszystkie wersje: v2.1, v3.0, v4.0 (+ addendum), v5.1, v7.0.
- [ ] Zrozumienie trzech płaszczyzn: Control Plane (`.ai/`), State Register (`todo.md`), Execution Plane (`src/`).

---

## Procedure

### Step 1: Ewolucja roli Planning Agenta w najwcześniejszych, „twardych” wersjach
**Who**: Redaktor specyfikacji
**How**:
1. **v2.1** — Planning Agent zdefiniowany jako **kompilator** („Programming in Prose”): tłumaczy wymagania biznesowe na deterministyczny „zestaw instrukcji” dla ślepego, bezstanowego Coding Agenta. Trzy niezmienne własności zadań: **Deterministic (Hallucination-Proof)**, **Verifiable**, **Atomic**. Rygorystyczny model wykonawcy: FETCH → PLAN → EXECUTE → VERIFY → COMMIT.
2. **v3.0** — Planning Agent działa w czacie **razem z Human Supervisorem**; jego zadaniem jest bootstrap repozytorium (pełny Control Plane + README/ROADMAP/todo) **przed** napisaniem pierwszej linii kodu, z jawną pętlą aprobaty Human.
3. **v4.0** — wersja „Hardened with Cognitive Hard-Stopping”: jeden monolityczny dokument z rozgałęzieniem `IF YOU ARE THE PLANNING AGENT / IF YOU ARE THE CODING AGENT`. Dla Planning Agenta aktywne dwa mechanizmy: **Hierarchical Lock** (Parent-Child) i **External Memory Protocol**; dodatkowo Trap Task, HC-01…HC-06, hierarchia konfliktów, odrzucanie komend z czatu.

> ⚠️ **Caution**: już w v4.0 pojawia się zalążek problemu — jeden dokument adresowany do obu ról.

**Wniosek**: poziom sztywności był najwyższy w v2.1–v4.0: imperatywny język, twarde mechanizmy (lock, pamięć zewnętrzna, trap task, HC), jawne założenie, że model „gubi się” bez zewnętrznego stanu.

### Step 2: Co nowego wniosła v5.1 względem v4.0 (perspektywa Planning Agenta)
**Who**: Redaktor specyfikacji
**How**:
1. **Input Documentation Quality Gate (IQ-01…IQ-06)** — obowiązkowa bramka jakości dokumentacji wejściowej w Fazie 1, przed projektowaniem architektury.
2. Nowy obowiązkowy artefakt: **`docs/INPUT_QUALITY_REPORT.md`**.
3. Nowe tagi zadań: `[DATA-GAP]`, `[PHYSICS-CRITICAL]`, `[ASSUMPTION]` z wymaganymi polami (`Assumption:`, `Source of assumption:`, `Physical Validation Criteria:`).
4. Nowa sekcja w `.ai/MEMORY.md`: **INPUT DOCUMENTATION GAPS & ASSUMPTIONS**.
5. Rozszerzona Self-Verification Checklist (+4 punkty jakości inputu).
6. Jawny **Handoff Protocol** (web Planning Agent → lokalny Coding Agent) i 4-fazowy bootstrap: Domain Analysis → Architecture Design → Task Decomposition → Materialization.

**Wniosek**: v5.1 przesunęła ciężar z „twardego egzekwowania wykonania” na **jakość i jawność założeń wejściowych** — mechanizm przeciw halucynacjom na poziomie *inputu*, nie tylko *outputu*.

### Step 3: Co stało się między v5.1 a v7 — przyczyny halucynacji Planning Agenta
**Who**: Redaktor specyfikacji
**How**:
1. **v5.1 (monolit)** zawierał w jednym dokumencie instrukcje dla obu ról. Planning Agent widział fragmenty dla Coding Agenta (OODA Loop, Protocol Zero) i **nie wiedział, że to nie dla niego** — zaczynał generować pliki „dla siebie” (np. `todo.md` z własnymi rozważaniami zamiast instrukcji dla wykonawcy). To zjawisko zostało wprost opisane w osadzonym transkrypcie czatu wewnątrz pliku v5.1.
2. W odpowiedzi powstała wbudowana wariant „Planning Agent Only v5.1” — ale monolit nadal mieszał role.
3. **v6.0** (modularna) nadal zawierała gałąź `IF YOU ARE THE CODING AGENT` — uznana za błąd projektowy.
4. **v7.0** usuwa tę gałąź całkowicie i wprowadza czysty podział ról: Planning Agent (web, kompilator, nigdy nie wykonuje kodu) → bundle plików → amnezjatyczny lokalny Coding Agent, który **nigdy nie widzi** dokumentu FS-ASM. Dodaje też: model 3-warstwowy plików, jawne zakodowanie pełnej pętli wykonawczej w `.ai/INSTRUCTIONS.md`, regułę stopu między Parent Taskami (`PROCEED`), Controlled Dynamics (ograniczone retry), dokładnie jeden Trap Task, i regułę „zero odniesień do FS-ASM/Planning Agenta w plikach dla Coding Agenta”.

**Decyzja (root cause)**: halucynacje w roli Planning Agenta nie wynikały z braku reguł, lecz z **niejednoznaczności adresata dokumentu** — monolit wymuszał na modelu rozróżnianie „które instrukcje są moje”, co przy dużej objętości v5.1 (~2500 linii, w tym transkrypcje czatów) było zawodne.

### Step 4: Wnioski i rekomendacje — jak powinien wyglądać nowy dokument kanoniczny (jako SOP)
**Who**: Redaktor specyfikacji + Human Supervisor (aprobata)
**How**:
1. **Jeden dokument = jedna rola.** Kanoniczny dokument specyfikacji Planning Agenta NIE zawiera żadnych instrukcji wykonawczych dla Coding Agenta (bez OODA, bez Protocol Zero). Wszystko, co Coding Agent ma wiedzieć, ląduje w generowanych plikach `.ai/INSTRUCTIONS.md`.
2. **Struktura dokumentu kanonicznego (SOP)**: nagłówek z metadanymi (wersja, data, owner, status), Purpose, Scope, Prerequisites, procedura fazowa (każdy krok: Who / How / artefakt wyjściowy), wnioski z ewolucji jako sekcja „Uzasadnienie” (evidence), checklist weryfikacyjna, troubleshooting, historia rewizji.
3. **Zachować z v5.1**: Quality Gate IQ-01…IQ-06, `INPUT_QUALITY_REPORT.md`, tagi `[DATA-GAP]`/`[PHYSICS-CRITICAL]`/`[ASSUMPTION]`, sekcję GAPS & ASSUMPTIONS w MEMORY.md.
4. **Zachować z v7**: rozdział ról, regułę stopu między Parent Taskami, Controlled Dynamics (max 3 retry), jeden Trap Task, zakaz odniesień do „FS-ASM/Planning Agent” w plikach dla Coding Agenta, jednoliniowy „bridge” dla Human („Read README.md and follow it completely… Begin.”).
5. **Bezwzględnie usunąć**: gałąź `IF YOU ARE THE CODING AGENT`, transkrypcje czatów i „thinking” wewnątrz dokumentu kanonicznego (to źródło szumu i halucynacji), duplikaty treści między sekcjami.
6. **Język**: pozostać przy imperatywnym („MUST/NEVER/HALT”), ale tylko w zakresie zadań własnych roli; każda sekcja zaczyna się od deklaracji adresata (`YOU ARE THE PLANNING AGENT`).
7. **Weryfikowalność dokumentu**: dokument kanoniczny sam musi przejść checklistę: kompletność artefaktów, brak mieszania ról, jawność założeń, spójność terminologii.

---

## Checklist Summary
- [ ] Przeczytane wszystkie wersje v2.1–v7.0 i wyciągnięte wnioski z każdej.
- [ ] Udokumentowane, co nowego wniosła v5.1 vs v4.0 (Quality Gate, tagi, artefakty).
- [ ] Wyjaśniona przyczyna halucynacji między v5.1 a v7 (mieszanie ról w monolicie).
- [ ] Nowy dokument kanoniczny: jedna rola na dokument, bez instrukcji wykonawczych, bez transkrypcji czatu.
- [ ] Zachowane mechanizmy v5.1 + v7 zgodnie z rekomendacją Step 4.
- [ ] Dokument kanoniczny sam przeszedł własną checklistę weryfikacyjną.

## Troubleshooting

| Problem | Likely Cause | Solution |
|---------|--------------|----------|
| Planning Agent generuje pliki „dla siebie” (np. todo.md z własnymi notatkami) | Dokument miesza instrukcje obu ról | Wydzielić osobny dokument tylko dla Planning Agenta; usunąć wszystko o OODA/Protocol Zero |
| Model „wymyśla” wymagania projektu | Brak bramki jakości dokumentacji wejściowej | Wymusić IQ-01…IQ-06 + `INPUT_QUALITY_REPORT.md` przed Fazą 2 |
| Niezweryfikowane założenia w zadaniach | Brak tagów i pól jawności | Oznaczać `[DATA-GAP]`/`[ASSUMPTION]` z polami `Assumption:` + `Source of assumption:` |
| Dokument kanoniczny puchnie i robi się nieczytelny | Osadzone transkrypcje czatów i duplikaty | Trzymać dokument kanoniczny „czysty”; rozmowy i szkice przenieść poza kanon |

## Escalation
- **Level 1**: Human Supervisor (bmateuszideas) — decyzja o strukturze nowej wersji kanonicznej.
- **Level 2**: Human Supervisor — zatwierdzenie finalnego dokumentu przed publikacją jako v-next.

## Revision History
| Date | Version | Change | Author |
|------|---------|--------|--------|
| 2026-12-09 | 1.0 | Synteza ewolucji roli Planning Agenta (v2.1–v7) + rekomendacje dla kanonicznego dokumentu SOP | Vibe Code |
