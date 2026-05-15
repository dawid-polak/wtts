# Stan wiedzy o produkcie — automatyzacja zaświadczeń

> Co już wiem na pewno (z głosówek + maila Elizy z 2026-05-14). Aktualizuj po każdej rozmowie discovery.

## Co WTTS robi dziś (proces ręczny)

- Każde zaświadczenie dla każdej osoby jest **wypisywane ręcznie**, **osobno**, na komputerze.
- Pracochłonne, podatne na błędy.
- Wypisują (prawdopodobnie) **panie z sekretariatu**: Tatiana i Martyna.

## Czego WTTS chce (docelowo)

Z głosówek (uproszczony flow):
1. Operator klika „generuj".
2. System **zaciąga z arkusza**: godziny, liczba godzin.
3. System zaciąga **tytuł** — „z programu" (jakiego — niewiadoma).
4. Powstaje gotowe „zaświadczonko".
5. **Podpis elektroniczny** (sposób — niewiadoma).
6. Doręczenie: **mail** lub (preferowane) **panel użytkownika**.

Z maila Elizy (dokładniejsze):
- **Format**: Word (`.docx`).
- **Grupowo**: generowanie wielu zaświadczeń jednocześnie.
- **Źródło danych**: dane o **obecności na zajęciach**.
- **Korzyść**: redukcja błędów + przyspieszenie procesu.

## Co wiemy o kontekście biznesowym

- To **etap 1** szerszej współpracy. Po dostarczeniu zaświadczeń + 4 innych obszarów (rekrutacja, grupy, obecność, wpłaty) — rozmowa o **panelu klienta**.
- To **modyfikacja istniejącego systemu** WTTS, nie nowy produkt od zera.
- **Skala niewiadoma** (zgłoszenia, kursanci, szkolenia, grupy, zaświadczenia/mies.).
- Szerokie widełki kosztowe są **akceptowane** przez WTTS na tym etapie.
- WTTS sami przyznają, że muszą sprawdzić, czy mają **realistyczne oczekiwania** i czy są **finansowo gotowi**.

## Charakterystyka komunikacji z WTTS

- **Eliza Lis** (zarząd) — kontakt mailowy, oficjalny, decyzyjna.
- Możliwe, że to ona jest też nadawcą głosówek (do potwierdzenia).
- **Tatiana** — sekretariat. **Najpierw SMS „że to ja"**, dopiero potem telefon. Nie pracuje w weekend.
- **Martyna** — sekretariat (drugi rozmówca na spotkaniu).
- Nadawca głosówek pisze i mówi po imieniu, relacja jest już raczej nieformalna.

## Założenia (do potwierdzenia w discovery)

- [ ] Lista uczestników szkolenia i ich obecności istnieje w bazie obecnego systemu (zakładam, że tak — bo „dane o obecności na zajęciach" są wprost wymienione).
- [ ] Stack istniejącego systemu nie jest egzotyczny (do potwierdzenia).
- [ ] Liczba szablonów zaświadczeń jest skończona i niezbyt duża (≤ 10).
- [ ] Podpis elektroniczny może być oddzielnym krokiem (operator klika „podpisz" w narzędziu zewnętrznym) — niekoniecznie pełna automatyzacja od pierwszego dnia.
