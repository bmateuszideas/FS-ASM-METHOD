# Partia 1: Porównanie v2.1 → v3.0 → v4.0 (+ Addenda)

**Cel partii:** Zrozumieć ewolucję roli Planning Agenta oraz poziom sztywności mechanizmów w najwcześniejszych, najbardziej "twardych" wersjach specyfikacji.

---

## 1. Krótki opis każdej wersji

### v2.1 – Task Register Design Architecture
- Najwcześniejsza, bardzo techniczna wersja.
- Skupiona prawie wyłącznie na tym, **jak Planning Agent ma projektować `todo.md`**.
- Traktuje `todo.md` jako **Control Script / Instruction Tape** dla ślepego, stateless Coding Agenta.
- Silny nacisk na trzy właściwości instrukcji: **Deterministic, Verifiable, Atomic**.
- Planning Agent opisany jako "compiler" – tłumaczy wymagania biznesowe na precyzyjny język maszynowy dla Agenta Wykonawczego.
- Bardzo mało "opakowania" wokół całego procesu bootstrapu (brak pełnego Control Plane, Protocol Zero itd.).

### v3.0 – Unified Methodology Specification
- Znaczne rozszerzenie zakresu.
- Wprowadza wyraźne rozróżnienie ról: **Planning Agent** generuje pliki dla **innego AI** (Coding Agent).
- Pojawia się koncepcja **Bootstrap Imperative** – przed jakąkolwiek pracą kodową Planning Agent musi wygenerować pełny Control Plane.
- Wprowadza **Protocol Zero** (Handshake), **Conflict Resolution Hierarchy**, odrzucanie poleceń z czatu.
- Język staje się bardziej imperatywny i "zamknięty".

### v4.0 – Unified Methodology Specification (z addendami)
- Najbardziej "utwardzona" i kompletna wersja z tej grupy.
- Dodaje **Trap Task** jako mechanizm weryfikacji posłuszeństwa Coding Agenta względem `.ai/STANDARDS.md`.
- Rozbudowuje OODA Loop z wyraźnymi fazami i zasadami.
- Addendum wprowadza:
  - **HC-05** (Model/Data Fingerprinting)
  - **Task-Specific Memory (TSM)** – `admin/` z changelogami po zadaniach
  - Surowsze reguły dotyczące `.ai/ARCHITECTURE.md` i Usage Anchoring
  - Standaryzację nazewnictwa plików `todo_*.md`

---

## 2. Porównanie kluczowych wymiarów

| Wymiar                              | v2.1                                      | v3.0                                          | v4.0 (+ addenda)                                      | Komentarz / Ewolucja |
|-------------------------------------|-------------------------------------------|-----------------------------------------------|-------------------------------------------------------|----------------------|
| **Rola Planning Agenta**            | Głównie projektant `todo.md`             | Generator pełnego bootstrapu plików          | Generator + strażnik jakości i sztywności            | Rosnąca odpowiedzialność i formalizacja |
| **Poziom imperatywności**           | Wysoki (w kontekście tasków)             | Bardzo wysoki                                 | Ekstremalny ("HALT", "REJECT", "NEVER")              | Stopniowe "utwardzanie" języka |
| **Mechanizmy przeciw halucynacjom** | Silne w zakresie tasków (Atomic + Verifiable) | Dodane: Protocol Zero, Conflict Hierarchy    | Dodane: Trap Task, TSM, Fingerprinting (HC-05)       | Najsilniejsze w v4.0 |
| **Bootstrap Process**               | Prawie nieobecny                         | Wprowadzony jako obowiązkowy                 | Rozbudowany i sformalizowany                         | Kluczowa ewolucja |
| **Rozdzielenie ról (PA vs CA)**     | Słabe (dokument częściowo miesza)        | Wyraźne                                      | Wyraźne + Trap Task jako test                        | Problem v4.0 nadal częściowo miesza |
| **Task-Specific Memory**            | Brak                                     | Brak                                         | Wprowadzony (`admin/`)                               | Duże wzmocnienie w v4.0 |
| **Architecture.md**                 | Brak                                     | Pojawia się                                  | Silnie sformalizowany + Usage Anchors                | Coraz ważniejszy artefakt |
| **Język i ton**                     | Techniczny, projektowy                   | Imperatywny, "inżynierski"                   | Bardzo surowy, rozkazujący                           | Najbardziej "zamknięty" w v4.0 |

---

## 3. Najważniejsze wnioski z Partii 1

### Co było najmocniejsze i najbardziej wartościowe:

1. **Traktowanie `todo.md` jako kodu** (v2.1)
   - To jest złoty standard. Planning Agent ma działać jak **compiler**, a nie "asystent".
   - Wymagania: Deterministic + Verifiable + Atomic – to powinno wrócić w pełnej sile do nowego skilla.

2. **Bootstrap Imperative** (v3.0+)
   - Planning Agent **musi** najpierw wygenerować kompletny Control Plane. Bez tego nie ma dalszej pracy.

3. **Mechanizmy weryfikacji posłuszeństwa** (v4.0)
   - **Trap Task** – genialny pomysł na kalibrację.
   - **Conflict Resolution Hierarchy** – bardzo ważny.
   - **Task-Specific Memory (`admin/`)** – świetny sposób na zachowanie kontekstu między zadaniami.

4. **Język imperatywny**
   - Im bardziej rozkazujący i "suchy" język, tym mniejsza szansa na halucynacje i "kreatywne" upraszczanie przez model.

### Co było problematyczne:

- **Mieszanie ról** w v4.0 – dokument nadal częściowo adresowany jest do Coding Agenta, co jest sprzeczne z ideą czystego Planning Agenta.
- Brak wyraźnego, rozbudowanego **Input Documentation Quality Gate** (to pojawia się dopiero w v5.1).
- Wczesne wersje były bardzo mocne w zakresie `todo.md`, ale słabsze w zakresie całego procesu bootstrapu i generowania pozostałych plików Control Plane.

---

## 4. Wnioski dla projektowania nowego skilla

Na podstawie Partii 1, nowy skill dla Planning Agenta powinien:

- **Być maksymalnie imperatywny** i "suchy" w języku (styl v4.0).
- **Traktować Planning Agenta jako compiler** (v2.1).
- Zawierać **silny, obowiązkowy Bootstrap Process** z wyraźnymi artefaktami.
- Wprowadzać **Trap Task** jako obowiązkowy element.
- Rozwijać koncepcję **Task-Specific Memory** (`admin/`).
- **Całkowicie usunąć** wszelkie fragmenty adresowane do Coding Agenta.
- Być przygotowany na dodanie mocnego **Input Documentation Quality Gate** (z v5.1).

---

**Koniec Partii 1**

Plik wygenerowany jako podstawa do dalszej pracy.