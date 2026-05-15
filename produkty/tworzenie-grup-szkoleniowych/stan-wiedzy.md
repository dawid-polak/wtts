# Stan wiedzy — Tworzenie grup szkoleniowych

> Co wiem z maila Elizy 2026-05-14. Aktualizuj po każdej rozmowie.

## Co WTTS sygnalizuje

- Tworzenie grupy szkoleniowej jest **w pełni ręczne**: operator wpisuje uczestników po jednym.
- Często **skład grup się powtarza** — szczególnie w **superwizjach**, gdzie ta sama grupa wraca cyklicznie.
- Brakuje funkcji **„skopiuj grupę"** (skład + ewentualnie inne atrybuty).

## Czego nie wiem

- Czym dokładnie jest **grupa szkoleniowa** w modelu danych WTTS (uczestnicy, daty, sala, trener, harmonogram).
- Ile **typów grup** istnieje (szkolenie podstawowe, superwizja, kurs zaawansowany — inne?).
- Czy są **różne struktury** grup w zależności od typu.
- Ile uczestników średnio w grupie.
- Czy uczestnicy są wybierani **z bazy istniejących kursantów**, czy dopisywani od zera.
- Co dokładnie ma się **skopiować przy „kopiuj grupę"** — sam skład? Daty? Trener? Sala? Plan?
- Czy są **limity miejsc** w grupie.

## Założenia (do potwierdzenia)

- [ ] Grupa to encja z relacją wiele-do-wielu z uczestnikami.
- [ ] Funkcja „kopiuj grupę" = formularz „Nowa grupa" z preselected uczestnikami + edytowalne pola (daty, trener).
- [ ] Superwizje to specjalny typ szkolenia powtarzanego w cyklach (np. miesięcznie, kwartalnie).
- [ ] Większość pracy = UI (modal/widok kopiowania) + endpoint kopiujący rekord z relacjami.

## Powiązania

- Uczestnicy grupy **muszą istnieć** w systemie (z procesu rekrutacji — produkt #2).
- Grupa generuje **listę obecności** (produkt #4).
- Z obecności idą dane do **zaświadczeń** (produkt #1).
