# Partia 2: Porównanie v4.0 vs v5.1

**Cel partii:** Zidentyfikować, co nowego i istotnego wprowadziła wersja v5.1 w stosunku do v4.0, szczególnie z perspektywy roli Planning Agenta.

---

## 1. Główne nowości w v5.1

Na podstawie analizy dokumentu v5.1, kluczowe zmiany w stosunku do v4.0 to:

### 1.1. Input Documentation Quality Gate (IQ-01 do IQ-06)
- **Najważniejsza nowa funkcjonalność v5.1.**
- Planning Agent **musi** wykonać tę bramkę jakości **przed** rozpoczęciem generowania jakichkolwiek plików.
- Składa się z 6 punktów kontrolnych:
  - IQ-01: Goal clarity
  - IQ-02: Domain completeness
  - IQ-03: Data availability
  - IQ-04: Non-negotiables
  - IQ-05: Ambiguity scan
  - IQ-06: Gap inventory

- W v4.0 nie było takiego sformalizowanego, obowiązkowego procesu sprawdzania jakości dokumentacji wejściowej.

### 1.2. Nowy artefakt: `docs/INPUT_QUALITY_REPORT.md`
- Planning Agent ma obowiązek wygenerować ten raport jako wynik przejścia przez Quality Gate.
- W v4.0 nie istniał taki dedykowany artefakt.

### 1.3. Nowe tagi zadań z wymaganymi polami dodatkowymi
v5.1 wprowadza trzy nowe tagi, których **nie było** w v4.0:

| Tag                    | Znaczenie                              | Wymagane pola dodatkowe                              |
|------------------------|----------------------------------------|-------------------------------------------------------|
| `[DATA-GAP]`           | Zadanie wynika z braków w dokumentacji | `Assumption:`, `Source of assumption:`               |
| `[PHYSICS-CRITICAL]`   | Mechanizm fizyczny/numeryczny wysokiego ryzyka | `Physical Validation Criteria:` (metryka + próg + dokument referencyjny) |
| `[ASSUMPTION]`         | Zadanie zawiera istotne założenie     | `Assumption:`, `Source of assumption:`               |

W v4.0 tagi były znacznie uboższe (głównie `[ML]` / `[OPT]`).

### 1.4. Nowa sekcja w `.ai/MEMORY.md`
- W v5.1 pojawia się dedykowana sekcja **"INPUT DOCUMENTATION GAPS & ASSUMPTIONS"**.
- Planning Agent ma tam dokumentować wszystkie zidentyfikowane luki i przyjęte założenia.
- W v4.0 MEMORY.md było głównie rejestrem ADR-ów.

### 1.5. Zaktualizowana Self-Verification Checklist
v5.1 dodaje 4 nowe punkty kontrolne związane z Quality Gate i nowymi tagami. Planning Agent musi je przejść **przed** ogłoszeniem gotowości do eksportu projektu.

### 1.6. Bardziej ustrukturyzowany proces Planning Agenta
v5.1 wprowadza wyraźniejsze fazy pracy Planning Agenta:
1. Domain Analysis
2. Architecture Design
3. Task Decomposition
4. Materialization

W v4.0 proces był opisany, ale mniej sformalizowany w formie kolejnych faz.

---

## 2. Porównanie tabelaryczne kluczowych aspektów

| Aspekt                                      | v4.0                                      | v5.1                                              | Wpływ na jakość Planning Agenta |
|---------------------------------------------|-------------------------------------------|---------------------------------------------------|---------------------------------|
| **Sprawdzanie jakości dokumentacji wejściowej** | Brak sformalizowanego procesu            | Obowiązkowa Bramka IQ-01..IQ-06                  | Bardzo duży (zapobiega halucynacjom założeń) |
| **Dokumentowanie luk i założeń**            | Częściowe (w MEMORY.md jako ADR)         | Dedykowana sekcja + `INPUT_QUALITY_REPORT.md`    | Znacznie lepsze |
| **Tagowanie zadań specjalnych**             | Podstawowe tagi                          | Rozbudowane tagi z wymaganymi polami             | Znacznie lepsze (mniej "ukrytych założeń") |
| **Self-Verification**                       | Podstawowa lista                         | Rozszerzona o Quality Gate i nowe tagi           | Lepsza ochrona przed pominięciem kroków |
| **Struktura procesu Planning Agenta**       | Mniej sformalizowana                     | Podzielona na wyraźne fazy                       | Łatwiejsze egzekwowanie kompletności |
| **Mieszanie ról (PA / CA)**                 | Częściowo obecne                         | Nadal obecne (choć mniejsze)                     | Problem nadal nierozwiązany     |

---

## 3. Wnioski z Partii 2

### Co v5.1 wniosła dobrego (warto zachować i wzmocnić):

1. **Input Documentation Quality Gate** – to jest jedna z najważniejszych i najbardziej wartościowych innowacji. Powinna być centralnym elementem nowego skilla.
2. **Obowiązek jawnego dokumentowania założeń i luk** – znacząco zmniejsza ryzyko, że Planning Agent "wymyśli" coś po cichu.
3. **Rozbudowane tagi z polami dodatkowymi** – `[DATA-GAP]`, `[PHYSICS-CRITICAL]`, `[ASSUMPTION]` z wymaganymi polami to dobry mechanizm kontroli jakości zadań.
4. **Lepsza struktura procesu** (fazy) – ułatwia Planning Agentowi zachowanie kompletności.

### Co nadal jest problemem:

- v5.1 nadal częściowo miesza role Planning Agenta i Coding Agenta (podobnie jak v4.0).
- Język jest nieco "łagodniejszy" niż w v4.0 (mniej surowego imperatywu).
- Niektóre mechanizmy z v4.0 (np. Trap Task, TSM) zostały w v5.1 nieco w tle.

---

## 4. Wnioski dla nowego skilla

Nowy skill dla Planning Agenta powinien:

- **Uczościć Input Documentation Quality Gate** jako jeden z pierwszych i najbardziej rygorystycznych kroków.
- Wymagać wygenerowania `docs/INPUT_QUALITY_REPORT.md`.
- Wprowadzić **obowiązkowe tagowanie** zadań specjalnych (`[DATA-GAP]`, `[PHYSICS-CRITICAL]`, `[ASSUMPTION]`) z pełnymi polami dodatkowymi.
- Zachować (lub przywrócić) twardy, imperatywny styl z v4.0.
- **Całkowicie usunąć** wszelkie odniesienia do Coding Agenta.
- Połączyć mocne strony v4.0 (Trap Task, TSM, surowy język) z nowymi mechanizmami jakości z v5.1.

---

**Koniec Partii 2**