# Discovery — Rekrutacja i zgłoszenia

## 🎯 Cel discovery

1. Zrozumieć **pełny proces** rekrutacji w WTTS.
2. Zlokalizować **bug „Zakwalifikowany"** w kodzie (jako quick win).
3. Wycenić **masowe oznaczanie + masową wysyłkę**.

## 📋 Pytania

### 🅰️ Must-have

1. Skąd trafiają zgłoszenia (formularz na stronie, mail, telefon)?
2. Ile zgłoszeń **na turę / miesięcznie**?
3. Jaki jest **dzisiejszy proces** od zgłoszenia do decyzji?
4. Jakie **statusy** ma zgłoszenie?
5. Bug „Zakwalifikowany" — który **ekran**, gdzie kliknąć, żeby zobaczyć błąd na żywo?
6. Jak teraz wysyłane są **odpowiedzi do kandydatów** (kanał, szablon, kto)?
7. Czy panie z sekretariatu **chciałyby** móc zaznaczyć wiele zgłoszeń checkboxami w tabeli i wykonać akcję zbiorczą?

### 🅱️ Should-have

8. Czy są **różne typy szkoleń** wymagające różnych kryteriów kwalifikacji?
9. Co dokładnie ma być w **mailu zbiorczym** (szablon)? Jeden szablon czy kilka?
10. Czy wysyłka maili powinna iść **przez system** (logowanie wysłanych), czy przez prywatną skrzynkę?
11. Jak długo zgłoszenia są **archiwizowane**?

### 🅲 Nice-to-have

12. Czy chcecie **auto-odpowiedź** po wysłaniu formularza („Otrzymaliśmy zgłoszenie")?
13. Statystyki/analityka — konwersja zgłoszeń → zakwalifikowani?

## 📦 Materiały do zdobycia

- [ ] **Zrzut ekranu** widoku „Zgłoszenia" w systemie WTTS.
- [ ] **Zrzut buga** „Zakwalifikowany" (przed i po kliknięciu).
- [ ] Przykład wiadomości wysyłanej dziś do niezakwalifikowanych.
- [ ] Przykład wiadomości wysyłanej dziś do zakwalifikowanych.
- [ ] Lista pól w formularzu zgłoszeniowym.

## ⚠️ Ryzyka

- **R1**: Bug „Zakwalifikowany" może być w zewnętrznej bibliotece UI — trudniejszy do poprawy.
- **R2**: Wysyłka masowa wymaga rate-limit / antyspamowych nagłówków, żeby nie trafić na blacklisty.
- **R3**: Brak audytu obecnie = trzeba dorobić warstwę logowania → większy scope.
- **R4**: Różne kryteria kwalifikacji per szkolenie → konfiguracja, nie hardcode.

## 🎁 Quick wins do propozycji

- **Bug „Zakwalifikowany"** — 1–4 h pracy, pierwsza wygrana.
- Dodanie szablonów wiadomości w panelu admina — bez wysyłki, ale operatorka kopiuje gotowy tekst zamiast pisać od zera.
