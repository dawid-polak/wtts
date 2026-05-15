# Discovery — Rejestrowanie obecności

## 🎯 Cel discovery

1. Zrozumieć **jak dziś zapisywana jest obecność** w WTTS.
2. Zlokalizować dokładnie problem z **odrabiającymi**.
3. Zaprojektować model danych obecności (z uwzględnieniem cross-attendance).
4. Wycenić.

## 📋 Pytania

### 🅰️ Must-have

1. Jak DZIŚ rejestrujecie obecność? (System, Excel, papier?)
2. Kto rejestruje? (Trener, sekretariat, sami uczestnicy?)
3. Kiedy rejestrujecie (na żywo, po zajęciach)?
4. Co to znaczy w WTTS „**odrabiać zajęcia**"? Pełna definicja.
5. Co konkretnie ŹLE DZIAŁA przy odrabiających?
6. Jaki **format obecności** macie (TAK / NIE / spóźniony / nieobecność usprawiedliwiona / odrabiana)?
7. Czy obecność wpływa na **warunki ukończenia** szkolenia? (Min. frekwencja %?)

### 🅱️ Should-have

8. Czy uczestnik może odrabiać w **dowolnej grupie**, czy tylko w określonych?
9. Jak długo można odrabiać (po jakim czasie zajęcia „przepadają")?
10. Czy odrabianie wymaga **zgody** kogoś (trener, koordynator)?
11. Czy są raporty frekwencji — kto je generuje i komu?
12. Jak obecnie obecność trafia **do zaświadczenia** (godziny)?

### 🅲 Nice-to-have

13. Czy chcielibyście, żeby trener oznaczał obecność z poziomu **aplikacji mobilnej / tabletu**?
14. Czy kursant powinien widzieć swoją **frekwencję na panelu**?
15. Notyfikacja do kursanta o niskiej frekwencji?

## 📦 Materiały do zdobycia

- [ ] Zrzut widoku „Obecność" w systemie.
- [ ] Przykład raportu frekwencji (jeśli jest).
- [ ] Opis procesu odrabiania (jeśli mają regulamin / instrukcję).

## ⚠️ Ryzyka

- **R1**: Cross-attendance wymaga zmiany modelu danych (obecność musi mieć pole „dotyczy zajęć grupy X, ale uczestnika z grupy Y"). To może być **inwazyjna zmiana**.
- **R2**: Wpływ na raporty historyczne — jak migrować obecność wpisaną przed zmianą modelu.
- **R3**: Logika „przepadania" zajęć po terminie — wymaga reguł czasowych w systemie.
- **R4**: Powiązanie z zaświadczeniami — jeśli zaświadczenie liczy godziny z obecności, a obecność ma defekty, **zaświadczenia też są niepewne**. Trzeba poprawić obecność PRZED zaświadczeniami.

## 🎁 Quick wins

- Dodanie statusu „odrabia" do listy obecności (bez pełnego cross-grupowego mechanizmu) — szybka łatka.
