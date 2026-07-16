# Partia 3: Porównanie v5.1 vs v7 + skill v7.1/v7.2

**Cel partii:** Zrozumieć, co się stało między v5.1 a wersjami v7 – co zostało usunięte/uproszczone i dlaczego modele zaczęły mocno halucynować w roli Planning Agenta.

---

## 1. Główne zmiany między v5.1 a v7

### 1.1. Cel i filozofia wersji v7

Wersja v7 powstała przede wszystkim z jednego powodu:

> Chęć **całkowitego rozdzielenia ról** – stworzenia dokumentu/skilla, który jest **tylko i wyłącznie** dla Planning Agenta, bez żadnego mieszania z Coding Agentem.

To była słuszna intencja. Problemem okazało się jednak **jak** to rozdzielenie zostało wykonane.

### 1.2. Co zostało "odchudzone" lub usunięte w v7

| Element / Mechanizm                  | Obecny w v5.1? | Obecny w v7?     | Komentarz |
|--------------------------------------|----------------|------------------|---------|
| **Input Documentation Quality Gate (IQ-01..IQ-06)** | Tak (bardzo mocno) | Znacznie osłabiony / uproszczony | Jedna z największych strat |
| **Obowiązkowy `INPUT_QUALITY_REPORT.md`** | Tak | Osłabiony | Często pomijany przez modele |
| **Rozbudowane tagi z polami dodatkowymi** (`[DATA-GAP]`, `[PHYSICS-CRITICAL]`, `[ASSUMPTION]`) | Tak | Częściowo zachowane, ale słabiej egzekwowane | Modele często zapominają o wymaganych polach |
| **Surowy, imperatywny język**        | Wysoki         | Znacznie łagodniejszy | "Suchy" styl v4.0/v5.1 został zmiękczony |
| **Trap Task**                        | Tak            | Zachowany, ale mniej podkreślony | Nadal obecny, ale nie tak mocno egzekwowany |
| **Task-Specific Memory (`admin/`)**  | Częściowo      | Zachowany        | Jedna z lepiej utrzymanych rzeczy |
| **Self-Verification Checklist**      | Rozbudowana    | Uproszczona      | Mniejsza siła kontrolna |
| **Mieszanie ról (PA / CA)**          | Częściowo      | Prawie usunięte  | Największy sukces v7 |
| **Ilość "opakowania" i wyjaśnień**   | Średnia        | Znacznie większa | v7 stała się bardziej "tutorialowa" niż "sterująca" |

### 1.3. Największe problemy wersji v7 i skilli v7.1/v7.2

Na podstawie analizy skilli v7.1 i v7.2 widać kilka powtarzających się problemów:

1. **Zbyt duża swoboda dla modelu**
   - v7 próbowała być "przyjazna" i zrozumiała → model dostał za dużo miejsca na interpretację i upraszczanie.
   - Skutkuje to pomijaniem kluczowych kroków (szczególnie Quality Gate i wymaganych pól w tagach).

2. **Osłabienie mechanizmów kontrolnych**
   - Input Documentation Quality Gate przestała być twardym, obowiązkowym pierwszym krokiem.
   - Self-Verification Checklist stała się krótsza i mniej rygorystyczna.

3. **Zbyt lekki język**
   - Zniknęło dużo surowego, rozkazującego języka ("HALT", "REJECT", "NEVER", "MUST").
   - Model łatwiej "wyślizguje" się od ścisłego wykonywania instrukcji.

4. **Brak wystarczająco silnego "zamknięcia"**
   - v7.1 i v7.2 były próbami stworzenia skilla, ale wyszły zbyt ogólne i "otwarte".
   - Model ma za dużo swobody w decydowaniu, co jest ważne, a co można pominąć.

---

## 2. Porównanie tabelaryczne

| Wymiar                              | v5.1 (i wcześniejsze)                  | v7 / skill v7.1/v7.2                          | Wniosek |
|-------------------------------------|----------------------------------------|-----------------------------------------------|--------|
| **Sztywność / imperatywność**       | Wysoka                                 | Średnia / niska                               | Duża strata |
| **Mechanizmy kontroli jakości**     | Mocne (Quality Gate + tagi + checklist) | Osłabione                                     | Główna przyczyna halucynacji |
| **Rozdzielenie ról**                | Częściowe mieszanie                    | Prawie czyste                                 | Sukces |
| **Ilość "twardych reguł"**          | Wysoka                                 | Znacznie niższa                               | Model ma za dużo swobody |
| **Skuteczność w zapobieganiu halucynacjom** | Dobra                               | Słaba                                         | v7 nie spełniła oczekiwań |

---

## 3. Dlaczego modele halucynują w v7?

Główne przyczyny:

- **Za mało sztywności** – model dostaje za dużo swobody interpretacyjnej.
- **Osłabione mechanizmy kontrolne** (szczególnie Quality Gate i wymagane pola w zadaniach).
- **Zbyt "miękki" język** – brakuje twardych, rozkazujących sformułowań.
- **Brak wystarczająco silnego Self-Verification** – model nie jest wystarczająco mocno zmuszany do sprawdzenia, czy wszystko wykonał poprawnie.

Paradoksalnie: próba uczynienia dokumentu/skilla "przyjaźniejszym" i bardziej zrozumiałym spowodowała **większą** liczbę halucynacji, bo model zaczął "kreatywnie" upraszczać proces.

---

## 4. Wnioski dla nowego skilla

Na podstawie Partii 3 wynika jasno, że nowy skill powinien:

- **Być znacznie sztywniejszy** niż v7.1/v7.2 (bliżej poziomu v4.0/v5.1).
- **Mocno podkreślać i egzekwować** Input Documentation Quality Gate jako jeden z pierwszych i najbardziej rygorystycznych kroków.
- Używać **surowego, imperatywnego języka** (styl v4.0).
- Zachować **wszystkie ważne mechanizmy kontrolne** (Quality Gate, rozbudowane tagi z polami, Trap Task, Self-Verification Checklist).
- **Całkowicie usunąć** jakiekolwiek odniesienia do Coding Agenta.
- Być "zamknięty" – nie zostawiać modelowi zbyt dużej swobody decyzyjnej.

Innymi słowy: **v7 poszło w dobrą stronę pod względem rozdzielenia ról, ale w złą stronę pod względem sztywności i mechanizmów kontroli**. Nowy skill powinien połączyć czystość ról z v7 z twardością mechanizmów z v4.0/v5.1.

---

**Koniec Partii 3**