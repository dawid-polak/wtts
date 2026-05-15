# Pytania fundamentalne — WTTS Discovery

> Pełna lista pytań, które chcę zadać zarządowi i osobie technicznej.
> **Każde pytanie ma:**
> - 🎯 **Adresata** (E = Eliza, M = Mateusz, T/M = Tatiana/Martyna, * = każdy)
> - ⭐ **Priorytet** (🔴 must-have, 🟠 should-have, 🟡 nice-to-have)
> - 💰 **Wpływ na wycenę** (jeśli istotne)

---

## SEKCJA A — O FIRMIE WTTS (biznes, branża, model)

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| A1 | Czym dokładnie zajmuje się WTTS? Jakie szkolenia prowadzicie (psychoterapia, coaching, IT, inne)? | E | 🔴 | Określa kontekst regulacyjny |
| A2 | Jak długo firma istnieje? | E | 🟡 | — |
| A3 | Ile osób pracuje w WTTS na stałe (zarząd, sekretariat, trenerzy, IT)? | E | 🔴 | Skala organizacji |
| A4 | Ile szkoleń prowadzicie rocznie? Ile uczestników rocznie? | E | 🔴 | Skala = wymagania techniczne |
| A5 | Czy WTTS jest organizacją komercyjną, fundacją, spółką, jednoosobową działalnością? Formal prawna? | E | 🔴 | KSeF, faktury, prawa |
| A6 | Czy WTTS realizuje szkolenia w ramach DOTACJI (np. EU, KFS, PFRON, kuratorium)? | E | 🔴 | Wymaga raportów, dokumentacji |
| A7 | Czy podlegacie nadzorowi kuratorium / Ministerstwa / branżowego organu? | E | 🔴 | Wymogi prawne |
| A8 | Jaki jest model przychodów — wyłącznie opłaty kursantów, czy też granty / pracodawcy? | E | 🟠 | Wpływa na produkt #5 (wpłaty) |
| A9 | Gdzie WTTS chce być za 2 lata? Skala, oferta, technologia? | E | 🟡 | Strategia wyceny pod skalowalność |
| A10 | Czy macie konkurentów, których system Państwo lubicie / inspirujecie się? | E | 🟡 | Benchmark UX |

---

## SEKCJA B — ZESPÓŁ WTTS i DECYZYJNOŚĆ

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| B1 | Kto zasiada w zarządzie WTTS? (Pełne imiona i role.) | E | 🔴 | Decyzyjność |
| B2 | Kto OSTATECZNIE zatwierdza budżet IT? | E | 🔴 | Wiedzieć z kim ostatecznie się dogadać |
| B3 | Kto zatwierdza wymagania merytoryczne (zakres funkcji)? | E | 🔴 | Decyzyjność |
| B4 | Czy macie wewnętrznego CTO / kierownika IT? | E | 🔴 | Po stronie partnera technicznego |
| B5 | Pan Mateusz — proszę o krótkie przedstawienie: rola, jak długo w WTTS, czym się zajmuje. | E/M | 🔴 | Punkt kontaktu techniczny |
| B6 | Czy są w WTTS inne osoby, z którymi będę regularnie współpracować, oprócz wymienionych (Eliza, Tatiana, Martyna, Mateusz)? | E | 🟠 | Mapa kontaktów |
| B7 | Kto jest tzw. „product owner" tego projektu po Państwa stronie — osoba, z którą rozmawiam o priorytetach? | E | 🔴 | Komunikacja produktowa |
| B8 | Jak najszybciej do Państwa dotrzeć w razie krytycznych pytań? (Mail, telefon, Slack, Teams?) | E | 🟠 | SLA komunikacji |

---

## SEKCJA C — ISTNIEJĄCY SYSTEM (architektura i stack)

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| C1 | Jak nazywa się obecny system wewnętrznie? | M | 🔴 | Identyfikacja |
| C2 | Pod jakim adresem działa (URL produkcyjny, panel administracyjny)? | M | 🔴 | — |
| C3 | Kiedy powstał? Ile lat ma kod? | M | 🟠 | Wiek = możliwy dług techniczny |
| C4 | Kto go zbudował? (Wewnątrz, freelancer, agencja, software house — proszę o nazwę dostawcy.) | M | 🔴 | Kontakt do byłego wykonawcy |
| C5 | KTO obecnie utrzymuje system? (Ten sam dostawca? Inny? Nikt?) | M | 🔴 | Czy musimy ich przejąć |
| C6 | Jaki jest STACK BACKENDOWY? (Język programowania, framework — np. PHP/Laravel, Node/Express, Python/Django, .NET.) | M | 🔴 | Najważniejsze dla wyceny |
| C7 | Jaki jest STACK FRONTENDOWY? (Czysty HTML, jQuery, React, Vue, Angular?) | M | 🔴 | jw. |
| C8 | Jaka BAZA DANYCH? (MySQL, PostgreSQL, MSSQL, MongoDB?) | M | 🔴 | jw. |
| C9 | Gdzie HOSTING? (OVH, Azure, AWS, własny serwer, inny?) | M | 🔴 | Migracja, backup, koszty |
| C10 | Czy system to jeden monolit, czy kilka modułów / serwisów? | M | 🟠 | Architektura |
| C11 | Czy są jakieś integracje z systemami zewnętrznymi? (Lista: poczta, SMS, płatności, faktury, kalendarze.) | M | 🔴 | Scope każdego produktu |
| C12 | Jakie są PRZECIĘTNE METRYKI ruchu? (Użytkownicy/dzień, requesty/s, rozmiar bazy.) | M | 🟠 | Wymagania performance |

---

## SEKCJA D — DOSTĘPY, ŚRODOWISKA, REPO

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| D1 | Czy istnieje REPOZYTORIUM KODU? Gdzie? (GitHub, GitLab, Bitbucket, własny git?) | M | 🔴 | Bez tego nie zaczniemy pracy |
| D2 | Czy dostaniemy do niego dostęp? Jakie warunki (NDA, umowa serwisowa)? | E/M | 🔴 | — |
| D3 | Czy istnieją osobne ŚRODOWISKA: dev, staging, production? | M | 🔴 | Bezpieczeństwo wdrożeń |
| D4 | Jeśli tak — czy dostaniemy do nich dostęp? (Konta, klucze SSH, panel hostingu.) | M | 🔴 | Praktyka |
| D5 | Czy istnieje CI/CD (automatyczne wdrożenia)? Jakie narzędzie? | M | 🟠 | Wpływa na efektywność |
| D6 | Jak są zarządzane SEKRETY (klucze API, hasła do bazy)? (.env, vault, sekrety platformy?) | M | 🟡 | Bezpieczeństwo |
| D7 | Czy są kopie zapasowe bazy? Jak często? Gdzie? | M | 🔴 | Bezpieczeństwo + obowiązek RODO |
| D8 | Czy w razie awarii produkcji jest osoba ON-CALL? Kto? | M | 🟡 | Ciągłość działania |

---

## SEKCJA E — BEZPIECZEŃSTWO, RODO, REGULACJE

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| E1 | Czy WTTS ma POLITYKĘ RODO i kto jest IOD (Inspektor Ochrony Danych)? | E | 🔴 | Wymaga ujęcia w umowie |
| E2 | Jakie dane osobowe przechowujecie? (Kursanci, kandydaci, trenerzy.) | E | 🔴 | Wpływa na wymagania bezpieczeństwa |
| E3 | Jak długo dane są retencjonowane? (RODO, prawo podatkowe.) | E | 🟠 | Wymagania na funkcje archiwizacji |
| E4 | Czy będziemy musieli podpisać UMOWĘ POWIERZENIA przetwarzania danych? | E | 🔴 | Formalne |
| E5 | Czy WTTS jest podatnikiem VAT? | E | 🔴 | Faktury, KSeF |
| E6 | Czy WTTS będzie objęty obowiązkiem KSeF od 2026 lub 2027? | E | 🔴 | Wpływa na produkt #5 |
| E7 | Czy są wymagania CERTYFIKACYJNE (ISO 27001, ISO 9001, akredytacje kuratorium)? | E | 🟠 | Wpływa na procesy i audyt |
| E8 | Czy macie regularne AUDYTY (wewnętrzne, zewnętrzne, dotacyjne)? | E | 🟠 | Wymóg logowania zdarzeń |
| E9 | Czy są wymagania DOSTĘPNOŚCI (WCAG 2.1) — np. dla dotacji EU? | E | 🟠 | Wpływa na wymagania panelu |
| E10 | Czy występują dane wrażliwe (np. dane zdrowotne — przy szkoleniach psychoterapeutycznych)? | E | 🔴 | Wymaga dodatkowych zabezpieczeń |

---

## SEKCJA F — FORMALNE, BUDŻET, WSPÓŁPRACA

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| F1 | Jaki jest ORIENTACYJNY budżet roczny na rozwój IT? | E | 🔴 | Najważniejsze dla wyceny |
| F2 | Czy budżet jest jednorazowy (etap 1), czy roczny (na rozwój systemu)? | E | 🔴 | — |
| F3 | Jaką preferują Państwo FORMĘ ROZLICZENIA: fix price, T&M (godziny), retainer (miesięczny ryczałt)? | E | 🔴 | Forma umowy |
| F4 | Jaki cykl FAKTUROWANIA: miesięczny, po etapach, inny? | E | 🟠 | Cashflow |
| F5 | Czy preferowana jest UMOWA B2B między firmami, czy umowa o dzieło? | E | 🔴 | Forma prawna |
| F6 | Czy macie SZABLON UMOWY, do której będziemy się odnosić, czy mam przygotować nasz? | E | 🟠 | Czas na negocjacje |
| F7 | Czy potrzebne jest NDA przed dostępem do systemu/kodu? | E/M | 🔴 | Bezpieczeństwo |
| F8 | Czy są oczekiwane KARY UMOWNE / SLA (czas odpowiedzi, dostępność)? | E | 🟠 | Wpływa na cenę |
| F9 | Czy chcielibyście stałą umowę SERWISOWĄ po wdrożeniu (utrzymanie, bugfixy)? | E | 🟠 | Długoterminowa współpraca |
| F10 | Jaki MAKSYMALNY HORYZONT czasowy macie na realizację całości (5 obszarów)? | E | 🔴 | Harmonogram |
| F11 | Czy mają Państwo INNYCH WYKONAWCÓW pracujących równolegle nad częścią obszarów? | E | 🟠 | Koordynacja |

---

## SEKCJA G — PROCESY PRACY, KOMUNIKACJA

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| G1 | Jaki kanał KOMUNIKACJI preferujecie? (Mail, Slack, Teams, Discord, telefon?) | E | 🟠 | — |
| G2 | Jaki kanał na PILNE sprawy (produkcja padła) — telefon, SMS, dedykowany czat? | E/M | 🟠 | SLA |
| G3 | Jak chcecie WIDZIEĆ POSTĘP prac? (Tablica Trello/Jira, cotygodniowy raport, demo?) | E | 🟠 | Workflow |
| G4 | Czy macie ZNAJOMOŚĆ z metodologiami agile (sprinty, scrum, kanban)? | E | 🟡 | Wpływa na sposób pracy |
| G5 | Czy oczekujecie REGULARNYCH SPOTKAŃ (np. tygodniowych statusów)? Jaka długość, format? | E | 🟠 | Rytm pracy |
| G6 | Czy oczekujecie DOKUMENTACJI postępu i dokumentacji końcowej? Jakiej? | E | 🟠 | Scope |
| G7 | Jaki TYP ROZWOJU OPROGRAMOWANIA preferujecie — szybkie iteracje (MVP, ASAP), czy gruntowne (wszystko musi być perfekcyjne)? | E | 🟡 | Filozofia pracy |

---

## SEKCJA H — JAKOŚĆ KODU I TECHNICAL DEBT

| # | Pytanie | 🎯 | ⭐ | 💰 |
|---|---|---|---|---|
| H1 | Czy istnieje DOKUMENTACJA techniczna systemu? (Kod, API, schemat bazy, deploy?) | M | 🔴 | Brak = duży koszt nauki |
| H2 | Czy są TESTY AUTOMATYCZNE (jednostkowe, integracyjne, e2e)? Jakie pokrycie? | M | 🔴 | Bez testów = ryzyko regresji |
| H3 | Jak często wdrażacie zmiany? (Co tydzień, co miesiąc, ad-hoc?) | M | 🟠 | Cadence |
| H4 | Jakie są największe BÓLE w obecnym systemie z perspektywy technicznej? | M | 🔴 | Lista pułapek |
| H5 | Czy są moduły, których „nie ruszamy", bo łatwo coś zepsuć? | M | 🔴 | Strefy ryzyka |
| H6 | Czy są jakieś KRYTYCZNE BUGI lub ostrzeżenia bezpieczeństwa, o których wiemy? | M | 🔴 | Bezpieczeństwo |
| H7 | Czy WTTS używa narzędzi MONITORINGU (Sentry, Datadog, NewRelic, custom)? | M | 🟠 | Widoczność produkcji |
| H8 | Czy systemu używa się głównie na DESKTOPIE czy też na mobile? | M/T | 🟠 | Wymagania UX |
| H9 | Jakie jest aktualne OBCIĄŻENIE serwera (CPU, RAM, miejsce)? Czy zbliżamy się do limitów? | M | 🟡 | Skalowanie |
| H10 | Czy są ZNANE BLOKERY produktowe, których wcześniej nie udało się zaadresować? | M | 🟠 | Lista „strachów" |

---

## Łącznie

| Sekcja | Pytań | Adresat |
|---|---|---|
| A — O firmie WTTS | 10 | Eliza |
| B — Zespół i decyzyjność | 8 | Eliza, Mateusz |
| C — Architektura i stack | 12 | Mateusz |
| D — Dostępy, środowiska | 8 | Mateusz |
| E — Bezpieczeństwo, RODO | 10 | Eliza |
| F — Formalne i biznesowe | 11 | Eliza |
| G — Procesy pracy | 7 | Eliza |
| H — Jakość kodu | 10 | Mateusz |
| **RAZEM** | **76** | — |

## Pytania, które ABSOLUTNIE muszę zadać przed jakąkolwiek wyceną (priorytet 🔴 ze wszystkich sekcji)

**Skrócona „minimum viable discovery" — 25 pytań:**

- A1, A3, A4, A5, A6, A7
- B1, B2, B3, B4, B5, B7
- C1, C2, C4, C5, C6, C7, C8, C9, C11
- D1, D2, D3, D4, D7
- E1, E2, E4, E5, E6, E10
- F1, F3, F5, F7, F10
- H1, H2, H4, H5, H6

(razem ~42 pytań na priorytecie 🔴; pełna lista wyżej)
