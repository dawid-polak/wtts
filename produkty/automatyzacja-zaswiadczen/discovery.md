# Discovery — automatyzacja zaświadczeń

> Centralna lista pytań, hipotez, ryzyk i materiałów do zdobycia. Aktualizuj po każdej rozmowie / mailu.

## 🎯 Cel discovery

Zebrać minimum informacji potrzebne do:
1. **Wstępnych widełek** kosztowo-czasowych (przed 2026-05-18).
2. **Szczegółowej propozycji** po pełnej rozmowie z sekretariatem.

## 📋 Pytania — pełna lista (priorytetyzowana)

### 🅰️ Must-have (bez tego nie wycenię)

1. Czy istnieje **wzór `.docx`** zaświadczenia? → poprosić o przesłanie / pokazanie.
2. **Ile szablonów** zaświadczeń wykorzystujecie?
3. Skąd dane wejściowe — **jaki arkusz / jaki system** dziś?
4. „Tytuł z programu" — **jaki to program**? Czy mamy do niego dostęp?
5. Czy obecność jest już w jakimś systemie / bazie?
6. **Skala**: ile zaświadczeń miesięcznie? Ile szkoleń?
7. **Podpis elektroniczny** — jaki standard? Kto podpisuje? Czy jest to teraz osobne narzędzie?

### 🅱️ Should-have (potrzebne wkrótce)

8. Stack technologiczny istniejącego systemu WTTS.
9. Czy mamy dostać **dostęp do repozytorium**?
10. **Kto teraz utrzymuje** istniejący system?
11. **Panel użytkownika** — istnieje czy do zbudowania?
12. Czy obecny system ma już **zarządzanie uczestnikami / grupami / obecnością**?
13. **Środowisko testowe** — jest?

### 🅲 Nice-to-have (na dalsze rozmowy)

14. Integracja z księgowością / fakturami.
15. Hosting, domeny, certyfikaty.
16. Forma umowy, model rozliczeń.
17. Osoba decyzyjna budżetowo / technicznie.

## 📦 Materiały do zdobycia

- [ ] **Wzory zaświadczeń** w `.docx` — fizyczne pliki (najważniejsze).
- [ ] **Screenshot / zrzut** aktualnego procesu wypisywania zaświadczenia.
- [ ] **Przykładowy arkusz** z danymi wejściowymi (zanonimizowany).
- [ ] **Lista pól** wymaganych na zaświadczeniu (imię, nazwisko, PESEL?, tytuł, godziny, data, miejsce, numer, podpis...).
- [ ] Nazwa „programu", z którego ma być zaciągany tytuł szkolenia.
- [ ] Specyfikacja / dokumentacja istniejącego systemu WTTS (jeśli jest).
- [ ] Dostęp do **stage / dev** istniejącego systemu (po podpisaniu NDA jeśli wymagane).

## ⚠️ Ryzyka

- **R1: Brak dokumentacji** istniejącego systemu → koszt nauki kodu drastycznie podnosi wycenę.
- **R2: „Tytuł z programu"** — jeśli program jest zamknięty / bez API → trudna integracja, ręczne workaroundy.
- **R3: Wymóg pełnej automatyzacji podpisu kwalifikowanego** → integracja z dostawcą podpisu (np. mObywatel, Szafir) = duży scope.
- **R4: Panel klienta nie istnieje** → trzeba zbudować od zera tylko po to, żeby dostarczyć zaświadczenie → duży scope.
- **R5: Wzory Word z dynamicznym formatowaniem** (logo, tabele, footer) → szablonowanie jest pracochłonne (lepiej PDF, ale klient chce Word).
- **R6: Skala >> 10 000 zaświadczeń/miesiąc** → wymaga kolejki, asynchroniczności.

## 🎁 Quick wins do zaproponowania

- **Bug ze statusem „Zakwalifikowany"** (z maila Elizy, obszar 1) — drobny fix, idealny pierwszy ticket, buduje zaufanie.

## 🧭 Strategia etapów (propozycja na rozmowę z Elizą)

| Etap | Zakres | Typowy efekt |
|---|---|---|
| 0 | Discovery (rozmowy, dostęp do systemu, wzorów) | Konkretna wycena etapu 1 |
| 1 | Generator zaświadczeń `.docx` z istniejących danych (bez podpisu) | Główna oszczędność czasu |
| 2 | Podpis elektroniczny (manualny krok zewnętrzny, integracja w drugiej fazie) | Domknięcie procesu |
| 3 | Doręczenie (mail → później panel) | Pełny flow |
| 4 | Pozostałe obszary z listy Elizy (rekrutacja, grupy, obecność, wpłaty) | — |
| 5 | Rozbudowa panelu klienta | — |
