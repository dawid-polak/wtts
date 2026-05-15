# Discovery — Wpłaty i faktury

## 🎯 Cel discovery

1. Zrozumieć **obecny model finansowy** — wpłaty, faktury, integracje.
2. Zaprojektować widoczność salda **per szkolenie**.
3. Ocenić **ryzyko prawne** (KSeF, JPK, RODO).
4. Wycenić.

## 📋 Pytania

### 🅰️ Must-have

1. Jak DZIŚ wpłata trafia do systemu? (Manualnie, import CSV z banku, integracja, inne?)
2. Czy wpłata jest powiązana z konkretnym **szkoleniem**, czy tylko z kursantem ogólnie?
3. Skąd bierze się **ogólne saldo** dziś (suma wpłat minus suma należności)?
4. Jakie szkolenia są **płatne**? Wszystkie? Czy są bezpłatne / dotowane?
5. Kto wystawia **faktury** dziś? Z jakiego narzędzia?
6. Czy chcielibyście widzieć w widoku kursanta listę: szkolenie → należność → wpłaty → saldo per szkolenie?

### 🅱️ Should-have

7. Czy są **raty** / harmonogramy wpłat?
8. Czy są **zaliczki**?
9. Co się dzieje przy **rezygnacji** kursanta? Korekta? Zwrot? Częściowy?
10. Czy WTTS jest podatnikiem VAT? (Wpływa na KSeF.)
11. Czy WTTS prowadzi KPiR czy pełną księgowość?
12. Jak długo trzymacie historię wpłat (RODO, prawo podatkowe = 5 lat)?

### 🅲 Nice-to-have

13. Czy chcielibyście **automatyczne powiadomienia** o zaległościach?
14. Czy chcielibyście **powiązanie z bankiem** (np. tytuł przelewu → automatyczne dopasowanie do szkolenia)?
15. Generowanie **wezwań do zapłaty** / raportów windykacyjnych?

## 📦 Materiały do zdobycia

- [ ] Zrzut widoku „Saldo kursanta" w systemie.
- [ ] Przykład wpisu wpłaty (zanonimizowany).
- [ ] Nazwa systemu fakturowego (jeśli osobny — Comarch, iFirma, inne).
- [ ] Polityka rezygnacji / regulamin płatności.

## ⚠️ Ryzyka

- **R1: KSeF (obowiązkowy 2026)** — jeśli WTTS to obejmuje, system musi to wspierać (lub integrować z zewnętrznym).
- **R2: RODO + dane finansowe** — większa kontrola dostępu, audyt.
- **R3: Integracja z bankiem** = czasochłonna, każdy bank inny.
- **R4: Korekty i rezygnacje** — wymagają reguł biznesowych, nie tylko CRUD-a.
- **R5**: Jeśli WTTS już używa zewnętrznego systemu fakturowego (Comarch / iFirma), trzeba zdecydować: integrujemy czy nie.

## 🎁 Quick wins

- **Saldo per szkolenie** widoczne w widoku kursanta — może być proste, jeśli wpłaty już mają tag „szkolenie".
- **Filtr po szkoleniu** w widoku wpłat — szybka łatka.
