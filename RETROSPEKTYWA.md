# Kogni-żyćko — Retrospektywa projektu

**Projekt:** Kogni-żyćko (Neurogame v2)  
**Typ:** Edukacyjna gra narracyjna (BitLife-style) o neuroanatomii i psychologii  
**Cel edukacyjny:** Nauka funkcji struktur mózgu i modelu Wielkiej Piątki przez interaktywną narrację  
**Platforma:** Aplikacja webowa (React + Vite), dostępna na GitHub Pages  
**Skład zespołu:** Piotr (lider), Karolina, Mateusz, Kamil, Kornelia  
**Okres realizacji:** marzec – maj 2026  
**Dokument referencyjny:** _NEUROGAME — Project Context Document_, marzec 2026

---

## 1. Pierwotne założenia a stan realizacji

Pierwotny plan (dokument z marca 2026) definiował funkcje w czterech poziomach priorytetu (P0–P4). Poniższa tabela zestawia każdą z planowanych funkcji z faktycznym stanem implementacji.

| Funkcja (plan)                                            | Priorytet | Zrealizowano?                                                                                                                             | Uwagi                                                                                                                         |
| --------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Karty decyzji jako ludzkie wybory (nie karty struktur)    | P0        | ✅ Tak                                                                                                                                    | Zgodnie z planem — gracz wybiera decyzję, nie strukturę                                                                       |
| System statystyk Wielkiej Piątki (5 wymiarów)             | P0        | ✅ Tak                                                                                                                                    | W pełni działający, z animowanym paskiem zmian                                                                                |
| Nowy wzór śmierci (odchylenie od balansu)                 | P0        | ❌                                                                                                                                        | Pomysł porzucony                                                                                                              |
| Animacja flip ujawniająca strukturę mózgu po wyborze      | P0        | ❌ Nie                                                                                                                                    | Brak implementacji; struktura ujawniana statycznie                                                                            |
| Dominująca struktura z komentarzem per tura               | P1        | ⚠️ Częściowo                                                                                                                              | Struktura śledzona i wyświetlana; komentarz pojawia się tylko na ekranach podsumowania er                                     |
| Dojrzewanie Kory Przedczołowej (mnożnik wiekowy 0–25 lat) | P1        | ❌ Nie                                                                                                                                    | Brak implementacji                                                                                                            |
| Głosy struktur komentujące każde wydarzenie (2–3 głosy)   | P2        | ✅ Tak                                                                                                                                    | — Tutaj głosy zostały zaimplenetowane dobrze. Charaktery struktur i klimat w którym mają rozmawiać został dobrze spromptowany |
| Efekty cienia (statystyka > 80 → negatywne konsekwencje)  | P3        | ❌ Nie                                                                                                                                    | —                                                                                                                             |
| Ton narracji zależny od dominującej struktury             | P3        | ✅ Tak                                                                                                                                    | Zaimplementowane w `eraNarrative.ts` — 3-zdaniowa narracja oparta na Big5, dominancie i ścieżce flag                          |
| AI-generowane głosy (Claude / GPT)                        | P4        | ⚠️ Odrzucone i zastąpienie na generowanie podsumowań er i na koneic gry. Jednak ich jakość wymaga poprawy / lepszego spromtowania modelu. |
| **Poza pierwotnym planem**                                | —         | —                                                                                                                                         | —                                                                                                                             |
| Ekrany przejścia między erami (3 ery, tła graficzne)      | —         | ✅ Tak                                                                                                                                    | `EraScreen` z narracyjnym raportem mózgowym i listą wyborów gracza                                                            |
| Ekran końcowy w stylu dokumentu kostnicy                  | —         | ✅ Tak                                                                                                                                    | `SummaryScreen` jako "Protokół Sekcji Zwłok ZMS" — wyróżniający element estetyczny                                            |
| System flag śledzący decyzje gracza                       | —         | ✅ Tak                                                                                                                                    | Ponad 50 flag; wykorzystywane do personalizacji narracji końcowej                                                             |
| Archetypy startowe z prologiem                            | —         | ✅ Tak                                                                                                                                    | Trójkrokowy flow: Zasady → Losowanie archetypu → Prolog                                                                       |

---

## 2. Co się udało

### Mechanika i funkcjonalność

**Core game loop działa end-to-end.** Gracz przechodzi przez pełny cykl: wylosowanie wydarzenia → 3 karty decyzji → wybór → efekty na Wielkiej Piątce i strukturach → przejście do kolejnej ery lub ekran końcowy. Gra jest grywalna i deployowalna.

**System Wielkiej Piątki** funkcjonuje zgodnie z planem: 5 statystyk (N, E, O, A, C) zmienia się w odpowiedzi na decyzje, pasek statystyk wyświetla animowane podświetlenie przy zmianach (zielony wzrost / czerwony spadek), a dominująca struktura mózgu jest konsekwentnie śledzona.

**System flag** okazał się kluczową innowacją — ponad 50 flag śledzących decyzje gracza umożliwia generowanie spersonalizowanej narracji końcowej w kilku wariantach ścieżek życia (medycznej, agresywnej, neutralnej, rodzinnej itd.).

### Warstwa narracyjna i estetyczna

**Ekran końcowy** ("Zakład Medycyny Sądowej — Protokół Sekcji Zwłok") jest najbardziej wyróżniającym elementem projektu. Dokument z pieczęcią "Zgon potwierdzony", cynicznym epitafium i profilem psychologicznym pośmiertnym.

**Ekrany podsumowania er** (`EraScreen`) z narracyjnym raportem mózgowym budują spójność między mechaniką a nauką. Gracz widzi jak jego decyzje przekształcają się w charakterystykę psychologiczną. Jednak sama treść tekstów mogłaby być dopracowana.

**Śmieszne opisy narracyjne** — cyniczny ton tekstów (zarówno kart, jak i narracji erowych) był pozytywnie oceniany przez członków zespołu i testerów.

### Deployment i dostępność

Gra działa jako statyczna aplikacja na GitHub Pages — dostępna bez instalacji, bez backendu, bez kosztów serwera.

---

## 3. Co się nie udało

### Problemy techniczne

**Skok z wieku 38 do 100 lat.** Gra automatycznie skipuje do śmierci po 38. roku życia, ponieważ brakuje wydarzeń dla przedziału 40–70 lat. Istniejące wydarzenia w Erze III są zablokowane za flagami ścieżki psychopaty/chirurga — dla "normalnej" postaci gra po prostu się urywa w połowie życia. Mimo ta gra i tak się dłuży.

**`shouldTriggerCrisis()` — martwy kod.** Funkcja implementująca system kryzysów (niskie zasoby + toksyczne flagi → wymuszony event kryzysowy) istnieje w `death.ts`, ale nigdy nie jest wywoływana. System który miał być istotną mechaniką przeżycia w ogóle nie działa. Nie zostały przygotowane odpowiednie eventy.

### Problemy procesowe

**Brak sztywnego planu na początku.** PDF z marca 2026 był konceptem powstałym w trakcie pracy, nie zatwierdzonym przez wszystkich dokumentem specyfikacji. W efekcie każdy członek zespołu pracował z nieco innym wyobrażeniem gry.

**Brak wytycznych do tworzenia treści.** Eventy były pisane bez content bible — bez określonych granic tematycznych, tonu i systemu wartości. Doprowadziło to do skrajnych treści oraz nierównej jakości materiału.

**System wartości ustalony zbyt późno.** Flagi i zasoby jako mechanizm bramkowania wydarzeń i personalizacji narracji zostały zaprojektowane po napisaniu pierwszych eventów — część contentu wymagała przeróbki lub została odrzucona.

**Brak struktury testowania.** Playtest nie był regularnym elementem sprintu. W efekcie krytyczny błąd (skok do 100 lat) pozostawał w kodzie przez dłuższy czas.

---

## 4. Opinie członków zespołu

Poniżej zestawienie refleksji zebranych od każdego z członków zespołu. Opinie są przedstawione bez cenzury, ale też bez komentarza oceniającego.

**Karolina** wskazuje na śmieszne opisy narracyjne jako główną wartość projektu. Wyraziła frustrację związaną z faktem, że postaci nad którymi pracowała znaczny czas nie zostały wdrożone do finalnej gry. Pozytywnie ocenia uwzględnienie struktur mózgu jako mechaniki.

**Mateusz** identyfikuje brak spójnego planu i nieskończony etap burzy mózgów jako główny problem organizacyjny. Z perspektywy osobistej: niskie zaangażowanie poza zajęciami, sceptycyzm wobec narzędzi AI oraz tendencja do szybkiego zasypywania zespołu wieloma równoległymi pomysłami — zakładając, że wszyscy są na tym samym poziomie zaznajomienia z tematem.

**Kamil** ocenia brak sztywnego planu jako błąd krytyczny (wymagający "rozpoczęcia od zera"). Za błędy naprawialne uznaje: brak bibliografii contentowej, zbyt późne ustalenie systemu wartości oraz brak testów od początku. Podnosi też kwestię merytoryczną: Wielka Piątka nie jest optymalnym systemem do mechanicznego bramkowania decyzji postaci. Wskazuje na trudności wynikające z alternatywnego profilu teorii umysłu (autyzm) w kontekście komunikacji grupowej.

**Kornelia** zwraca uwagę na limity narzędzi AI oraz trudność z odnalezieniem się w podziale zadań i wizji projektu. Efektem był czas spędzony na zadaniach, które okazały się niepotrzebne lub wymagały całkowitego przepisania.

**Piotr** (lider) wskazuje, że zgodził się na projekt który nie angażował go w pełni, co utrudniało motywowanie zespołu i delegowanie. Główny wniosek: gra narracyjna tego typu wymaga bardzo wysokiej jakości tekstów powiązanych na wielu poziomach — AI przy dużym kontekście szybko traci spójność i generuje "AI slop". Projekt nauczył go zarządzania kontekstem przy pracy z LLM oraz znaczenia planowania przed implementacją.

---

## 5. Analiza przyczyn

Problemy projektu można ułożyć w trzy powiązane warstwy:

### Warstwa strategiczna — wizja

Nigdy nie powstał jeden dokument wizji zatwierdzony przez cały zespół. Dokument z marca 2026 był wynikiem ewoluującego procesu — wartościowym konceptem, ale nie formalną specyfikacją. Każdy z członków zespołu miał inny obraz finalnego produktu, co prowadziło do rozbieżnych priorytetów i trudności w ocenie co jest "skończone".

### Warstwa taktyczna — proces

Projekt nie miał definition of done, backlogu z priorytetami, harmonogramu sprintów ani regularnych playtestów. Content (wydarzenia) był pisany bez wytycznych — brakowało zarówno granic tematycznych (co jest w grze, co poza nią) jak i technicznej specyfikacji (jakie flagi event może ustawiać, jakie statystyki zmieniać). Efekt: część pracy okazała się niespójna z resztą systemu i wymagała odrzucenia.

### Warstwa operacyjna — narzędzia i zasoby

Projekt padł ofiarą "iluzji AI" — przekonania, że narzędzia generatywne pozwolą szybko wyprodukować wysokiej jakości, spójny content bez głębszego planowania. W praktyce: model LLM generujący narrację traci koherencję gdy zależności między zmiennymi (50+ flag, 5 statystyk, 5 er, różne ścieżki fabularne) wykraczają poza jego okno kontekstowe. Gra narracyjna wymaga wewnętrznie spójnego świata — AI może pomagać w generowaniu tekstu, ale nie zastąpi architektury danych i planowania contentu.

Dodatkowym czynnikiem było zróżnicowane zaangażowanie i znajomość narzędzi w zespole — przy braku wspólnego standardu pracy prowadziło to do nierównego rozłożenia nakładu.

---

## 6. Wnioski na przyszłość

1. **Dokument wizji jako warunek wstępny.** Przed jakimkolwiek kodem: jedna strona opisująca co robi gra, dla kogo i jak wygląda jedno pełne przejście. Zatwierdzona przez wszystkich.

2. **Content bible przed contentem.** Wytyczne tematyczne, lista dozwolonych mechanik i ton narracyjny muszą istnieć zanim ktokolwiek zacznie pisać pierwsze wydarzenie.

3. **Architektura danych jako dzień zerowy.** Flagi, zasoby i statystyki — ich definicje i zależności — muszą być zaprojektowane i zamrożone przed pisaniem jakiegokolwiek eventu.

4. **Playtest jako rytuał sprintu.** Każdy sprint kończy się przejściem przez grę od początku do końca — nawet jeśli kończy się losowo za 5 minut. Błędy systemowe (jak skok do 100 lat) powinny być wykrywane tydzień po wystąpieniu, nie na koniec projektu.

5. **AI jako warstwa, nie fundament.** Przy projektach narracyjnych z rozbudowaną logiką stanową: najpierw architektura danych i testy logiki, potem AI jako element generujący tekst na podstawie dobrze zdefiniowanych zmiennych. Nie odwrotnie.

6. **Scope jest wyborem.** Lepiej 15 wysokiej jakości wydarzeń obejmujących pełne 100 lat życia niż 80 zróżnicowanych jakościowo eventów kończących się w wieku 38 lat.

7. **Rola lidera wymaga zaangażowania w projekt.** Lider który nie jest przekonany do pomysłu ma trudności z motywowaniem zespołu i podejmowaniem decyzji scope'owych. Wybór projektu powinien uwzględniać zaangażowanie osoby która go prowadzi.

---

## Załącznik: Pliki kluczowe projektu

| Plik                                | Opis                                                                    |
| ----------------------------------- | ----------------------------------------------------------------------- |
| `app/src/game/reducer.ts`           | Główna logika gry — przejścia stanów, era transition, mechanika śmierci |
| `app/src/game/eraNarrative.ts`      | Generowanie narracji er i ekranu końcowego na podstawie flag i Big5     |
| `app/src/screens/EraScreen.tsx`     | Ekran podsumowania ery                                                  |
| `app/src/screens/SummaryScreen.tsx` | Ekran końcowy (dokument kostnicy)                                       |
| `app/src/data/events.ts`            | Baza wydarzeń życiowych (główny plik contentowy)                        |
| `app/src/data/flagLabels.ts`        | Mapowanie flag na czytelne etykiety do wyświetlenia                     |
| `app/src/game/death.ts`             | Logika śmierci — w tym nieużywana `shouldTriggerCrisis()`               |

---

_Dokument przygotowany przez zespół Kogni-żyćko, maj 2026._
