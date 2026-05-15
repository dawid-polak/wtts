# Stan wiedzy — Wpłaty i faktury

> Co wiem z maila Elizy 2026-05-14. Aktualizuj po każdej rozmowie.

## Co WTTS sygnalizuje

- Obecnie ewidencja wpłat pokazuje **ogólne saldo kursanta**.
- WTTS chce widzieć saldo per **konkretne szkolenie**.
- Cel: jasna odpowiedź na pytanie „czy ten kursant zapłacił za to szkolenie?".

## Czego nie wiem

- Jak DZIŚ wpłaty są księgowane (manualnie, przez import z banku, integracja)?
- Czy WTTS wystawia faktury z systemu, czy przez inne narzędzie (Comarch, iFirma, biuro)?
- Czy obecność wpłaty jest **powiązana** z konkretnym uczestnictwem (uczestnik × szkolenie), czy tylko z kursantem ogólnie?
- Czy są **raty** / harmonogramy wpłat per szkolenie?
- Czy są **zaliczki** / **przedpłaty**?
- Czy istnieje integracja z bankiem (np. Sandbox, mBank, ING) lub biurem księgowym?
- Czy WTTS prowadzi **KPiR** czy pełną księgowość? (Wpływa na wymagania.)
- Czy system musi obsługiwać **KSeF** (Krajowy System e-Faktur — obowiązkowy od 2026)?
- Kto ma widzieć saldo per szkolenie (sekretariat, kursant w panelu, księgowość)?
- Co się dzieje, gdy kursant **rezygnuje** — zwroty, korekty?

## Założenia (do potwierdzenia)

- [ ] Tabela wpłat istnieje w obecnym systemie.
- [ ] Wpłaty są ZNANE per kursant, brakuje POŁĄCZENIA z konkretnym szkoleniem (lub ich grupą uczestnictwa).
- [ ] Faktury mogą być w osobnym narzędziu — wtedy scope = tylko ewidencja wpłat, faktury poza zakresem.
- [ ] **KSeF od 2026** — jeśli WTTS jest podatnikiem VAT, to z czasem stanie się obowiązkowy → warto zapytać.

## Powiązania

- Wpłaty per szkolenie → status uczestnictwa (zapłacone / niezapłacone).
- Może być widoczne na **panelu klienta** (produkt #6).
- Powiązane z **rekrutacją** (potwierdzenie zapłaty = potwierdzenie miejsca).
