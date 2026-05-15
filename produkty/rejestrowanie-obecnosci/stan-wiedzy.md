# Stan wiedzy — Rejestrowanie obecności

> Co wiem z maila Elizy 2026-05-14. Aktualizuj po każdej rozmowie.

## Co WTTS sygnalizuje

- Obecny sposób zapisywania **obecności** w jakiś sposób działa.
- Problem dotyczy **osób ODRABIAJĄCYCH zajęcia** — czyli takich, które nie były na swojej grupie w pierwotnym terminie i nadrabiają z inną grupą / w innym terminie.
- Mail jest tu **lakoniczny** — temat wymaga drążenia w discovery.

## Czego nie wiem (BARDZO DUŻO)

- Jak DZIŚ zapisywana jest obecność w ogóle (papier, Excel, system, inne)?
- Kto zapisuje (trener, sekretariat)?
- Kiedy zapisywana — na żywo, po zajęciach?
- Jak działa „odrabianie" w WTTS — czy osoba dołącza do innej grupy, czy oddzielnie?
- Co konkretnie jest **źle** dziś przy odrabiających? Czy:
  - System nie pozwala zaznaczyć obecności osoby spoza grupy?
  - Trzeba ręcznie przepisywać między grupami?
  - Statystyki frekwencji są przekłamane?
  - Trener nie wie, kto powinien być / kto odrabia?
- Jaki **format** ma raport obecności (eksport, widok w systemie)?
- Czy obecność wpływa na **warunki ukończenia** szkolenia (np. minimum 80%)?

## Założenia (do potwierdzenia)

- [ ] Obecność jest już rejestrowana w obecnym systemie WTTS (skoro istnieje, tylko ma defekty).
- [ ] „Odrabianie" to swego rodzaju cross-attendance — uczestnik grupy A zaznacza obecność na zajęciach grupy B.
- [ ] Fix wymaga: refaktoringu modelu danych obecności + UI do oznaczania „obecność odrabiana w grupie X" + raportowania, które uwzględnia odrabiane zajęcia.

## Powiązania

- **Bezpośrednio zasila** zaświadczenia (produkt #1 mówi wprost: „dane o obecności na zajęciach").
- Definiuje **rzeczywistą frekwencję** kursanta — krytyczne dla zaliczenia.
