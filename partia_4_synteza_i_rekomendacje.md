# Partia 4: Synteza i Rekomendacje dla Nowego Skilla

**Cel partii:** Na podstawie wszystkich poprzednich analiz sformułować konkretne wnioski i rekomendacje dotyczące tego, jak powinien wyglądać nowy, sztywny skill dla Planning Agenta w Grok.

---

## 1. Podsumowanie ewolucji (krótka synteza)

| Wersja     | Największa siła                              | Największa słabość                          | Poziom sztywności | Komentarz |
|------------|----------------------------------------------|---------------------------------------------|-------------------|---------|
| **v2.1**   | Traktowanie `todo.md` jako precyzyjnego kodu (compiler mindset) | Bardzo wąski zakres (prawie tylko todo.md) | Wysoki            | Złoty standard dla tasków |
| **v3.0**   | Wprowadzenie Bootstrap Imperative i rozdzielenia ról | Nadal częściowe mieszanie ról             | Wysoki            | Dobry krok w stronę struktury |
| **v4.0**   | Najwyższy poziom sztywności + Trap Task + TSM | Mieszanie ról (adresuje też CA)           | **Najwyższy**     | Najlepsza baza pod sztywność |
| **v5.1**   | Input Documentation Quality Gate + rozbudowane tagi | Lekko złagodzony język                      | Wysoki            | Najlepsze mechanizmy jakości |
| **v7.x**   | Prawie czyste rozdzielenie ról               | Znaczne osłabienie sztywności i mechanizmów kontroli | Niski             | Największa liczba halucynacji |

**Wniosek ogólny:**
- v4.0 + v5.1 razem dają **najlepszy materiał** pod sztywny skill.
- v7.x pokazało, że samo rozdzielenie ról nie wystarczy — bez twardych mechanizmów kontrolnych model zaczyna halucynować.

---

## 2. Co musi znaleźć się w nowym skillu (must-have)

Na podstawie wszystkich partii, nowy skill **musi** zawierać:

### 2.1. Twardy, imperatywny styl języka
- Styl v4.0 ("HALT", "REJECT", "NEVER", "MUST", rozkazujący ton).
- Unikać "przyjaznego", wyjaśniającego stylu v7.

### 2.2. Input Documentation Quality Gate jako obowiązkowy pierwszy krok
- IQ-01 do IQ-06 musi być **twardo egzekwowane**.
- Obowiązkowe wygenerowanie `docs/INPUT_QUALITY_REPORT.md`.

### 2.3. Rozbudowane tagowanie zadań
- `[DATA-GAP]`, `[PHYSICS-CRITICAL]`, `[ASSUMPTION]` z **wszystkimi** wymaganymi polami dodatkowymi.
- Egzekwowanie tych pól musi być bardzo surowe.

### 2.4. Mechanizmy weryfikacji i kontroli
- **Trap Task** (obowiązkowy, dokładnie jeden).
- **Self-Verification Checklist** (rozbudowana, z dowodami, nie tylko checkboxy).
- **Task-Specific Memory** (`admin/` z changelogami).

### 2.5. Czyste rozdzielenie ról
- Skill **tylko i wyłącznie** dla Planning Agenta.
- Zero odniesień do Coding Agenta w plikach generowanych dla niego.

### 2.6. Traktowanie Planning Agenta jako "compilera"
- Silny nacisk na to, że jego zadaniem jest **generowanie precyzyjnych, deterministycznych, weryfikowalnych i atomowych instrukcji**.
- Szczególnie w zakresie `todo.md`.

### 2.7. Silny Bootstrap Process
- Planning Agent musi najpierw wygenerować kompletny, spójny Control Plane.
- Nie może przechodzić do dalszych zadań, dopóki bootstrap nie jest ukończony i zweryfikowany.

---

## 3. Co unikać (anti-patterns z v7)

Na podstawie Partii 3, nowy skill **nie powinien**:

- Być zbyt "przyjazny" i wyjaśniający (to prowadzi do halucynacji).
- Dawać modelowi dużej swobody interpretacyjnej.
- Osłabiać mechanizmów kontrolnych (Quality Gate, wymagane pola w tagach, Self-Verification).
- Używać miękkiego języka.
- Pozostawiać "luk" decyzyjnych, w których model może "kreatywnie" coś pominąć.

---

## 4. Rekomendowana filozofia nowego skilla

Nowy skill powinien być:

> **Maksymalnie sztywny, zamknięty i imperatywny "compiler" dla Planning Agenta, z bardzo silnymi mechanizmami kontroli jakości i zerową tolerancją na pomijanie kroków.**

Innymi słowy:
- **Filozofia v4.0** (sztywność + Trap Task + TSM) +
- **Mechanizmy jakości v5.1** (Quality Gate + rozbudowane tagi) +
- **Czystość ról v7** (bez mieszania z Coding Agentem)

To jest optymalna kombinacja.

---

## 5. Propozycja struktury skilla

Skill `fs-asm-planning-agent` powinien zawierać:

### Core (w SKILL.md)
- Bardzo precyzyjny opis roli Planning Agenta.
- Obowiązkowy proces pracy (kolejność kroków).
- Twarde reguły (co jest zabronione).
- Input Documentation Quality Gate (szczegółowo).
- Zasady generowania poszczególnych artefaktów.

### References (opcjonalnie, ale zalecane)
- `references/quality_gate.md` – szczegółowy opis IQ-01..IQ-06
- `references/task_tagging.md` – reguły tagowania i wymagane pola
- `references/self_verification.md` – rozbudowana lista kontrolna z przykładami
- `references/trap_task.md` – jak prawidłowo zaprojektować Trap Task

### Assets (jeśli potrzeba)
- Szablony plików (`.ai/INSTRUCTIONS.md`, `todo.md` itd.) – do kopiowania/modyfikacji.

---

## 6. Ostateczne rekomendacje przed rozpoczęciem tworzenia skilla

1. **Bazuj przede wszystkim na v4.0 + v5.1** — to jest najmocniejszy materiał.
2. **Nie powtarzaj błędów v7** — nie idź w stronę "przyjazności" kosztem sztywności.
3. **Maksymalizuj egzekwowalność** — każdy ważny krok powinien mieć jasne, obiektywne kryterium weryfikacji.
4. **Bądź przygotowany na to, że skill będzie dość długi** — to cena za zmniejszenie ryzyka halucynacji.
5. **Testuj skill iteracyjnie** na małych projektach i obserwuj, gdzie model nadal próbuje halucynować/upraszczać.

---

**Koniec Partii 4 – Synteza**

To jest ostatnia partia. Na podstawie tych czterech plików możesz teraz podjąć decyzję, czy przechodzimy do projektowania i tworzenia nowego skilla `fs-asm-planning-agent`.