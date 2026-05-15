# Stan wiedzy — Rekrutacja i zgłoszenia

> Co wiem z maila Elizy z 2026-05-14. Aktualizuj po każdej rozmowie.

## Co WTTS sygnalizuje

### Problem 1 — masowe odrzucanie i komunikacja
- Przy dużej liczbie zgłoszeń **oznaczanie osób niezakwalifikowanych** odbywa się **pojedynczo** — czasochłonne.
- **Odpowiedzi do niezakwalifikowanych** też idą pojedynczo — brak masowej wysyłki.
- Cel: zaznaczyć wiele zgłoszeń → masowo zmienić status → masowo wysłać wiadomość zwrotną.

### Problem 2 — bug ze statusem „Zakwalifikowany"
- Gdy operator zmienia status zgłoszenia na „Zakwalifikowany", **system pyta ponownie** o szkolenie, na które osoba ma być zakwalifikowana.
- Logika: niepotrzebne, bo formularz zgłoszeniowy **już dotyczy konkretnego szkolenia**.
- To **prosty fix** w UI/walidacji — quick win.

## Czego nie wiem

- Jak wygląda obecny **proces rekrutacji od A do Z**.
- Skala: **ile zgłoszeń** miesięcznie / na turę.
- Jakie są **kryteria kwalifikacji** (manualne, algorytmiczne).
- Jakie **statusy** ma zgłoszenie (oprócz „Zakwalifikowany"/„Niezakwalifikowany").
- Jakim kanałem dziś wysyłane są **odpowiedzi do kandydatów** (e-mail z systemu? z prywatnej skrzynki? SMS?).
- Czy są **szablony wiadomości** wbudowane, czy każdy mail jest pisany od zera.
- Czy zgłoszenia trafiają z **jednego formularza** czy z wielu kanałów.
- Czy system WTTS ma **walidację duplikatów** zgłoszeń.

## Założenia (do potwierdzenia)

- [ ] Bug „Zakwalifikowany" da się naprawić w 1–4 godzinach (przy znanym stacku).
- [ ] Masowe oznaczanie wymaga: checkbox per wiersz + akcja zbiorcza w tabeli zgłoszeń.
- [ ] Masowa wysyłka maili: szablon + zmienne (imię, szkolenie, link), wysyłka przez istniejący transport (SMTP/SendGrid).
- [ ] Wymaga audytu, żeby było widać kto kogo kiedy odrzucił / zakwalifikował.

## Powiązania z innymi produktami

- **Kwalifikacja** → trafia do **grup szkoleniowych** (produkt #3).
- **Akceptacja** → wpływa na **wpłaty** (produkt #5).
- Strona kandydata → kawałek **panelu klienta** (produkt #6).
