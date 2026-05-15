# Discovery — Tworzenie grup szkoleniowych

## 🎯 Cel discovery

1. Zrozumieć **strukturę grupy** w WTTS (pola, relacje, typy).
2. Zdefiniować, **co dokładnie ma się kopiować** przy „kopiuj grupę".
3. Wycenić scope.

## 📋 Pytania

### 🅰️ Must-have

1. Co to **„grupa szkoleniowa"** w Państwa systemie — jakie ma pola?
2. Ile **typów grup**? (Podstawowe, superwizja, kurs zaawansowany — inne?)
3. Ile uczestników średnio w grupie? Min / max?
4. Co konkretnie powinno się **skopiować** przy „kopiuj grupę"?
   - Sam skład uczestników?
   - Daty / harmonogram?
   - Trener / prowadzący?
   - Sala / lokalizacja?
   - Plan zajęć / program?
5. Czy po skopiowaniu operator chce **edytować** część pól (np. nowe daty), a uczestników zostawić?
6. **Superwizje** — ile macie aktywnych superwizji rocznie? Czy to ma być szybki use-case priorytetowy?

### 🅱️ Should-have

7. Czy uczestnicy mogą być w **wielu grupach** jednocześnie?
8. Czy są **limity miejsc** w grupie (max liczba uczestników)?
9. Czy grupa ma swój **status** (planowana, aktywna, zakończona, anulowana)?
10. Czy chcielibyście, żeby przy kopiowaniu można było **odznaczyć część uczestników** (gdy część osób z poprzedniej edycji nie wraca)?

### 🅲 Nice-to-have

11. Czy potrzebny jest mechanizm **„grupa-szablon"** (zdefiniowany szablon do tworzenia podobnych grup)?
12. Statystyki — średnia liczba uczestników, frekwencja, retencja w superwizjach.

## 📦 Materiały do zdobycia

- [ ] Zrzut ekranu **widoku „Grupy"** w systemie.
- [ ] Zrzut formularza **„Nowa grupa"** (jakie pola są dziś).
- [ ] Lista typów grup używanych w WTTS.
- [ ] Przykład **superwizji** — opis cyklu, częstotliwość.

## ⚠️ Ryzyka

- **R1**: Złożona struktura danych (uczestnik ↔ grupa ↔ harmonogram zajęć ↔ obecność) — kopiowanie może wymagać kopii kaskadowej.
- **R2**: Konflikty kalendarza (ta sama sala / trener w dwóch grupach o tym samym czasie).
- **R3**: Zmiany pól w przyszłości — model danych grupy może rozrosnąć się; trzeba zaprojektować elastycznie.

## 🎁 Quick wins

- Sam **przycisk „Kopiuj"** w widoku grupy → otwiera nowy formularz z prefillem (najprostsza wersja, szybka do wdrożenia).
