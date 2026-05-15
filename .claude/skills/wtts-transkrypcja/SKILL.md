---
name: wtts-transkrypcja
description: Zapis transkrypcji rozmów, głosówek, spotkań ORAZ maili/wiadomości tekstowych z firmą WTTS w spójnym, czytelnym formacie Markdown. Użyj, gdy użytkownik prosi o zapisanie/sformatowanie transkrypcji, maila lub wiadomości WTTS; dorzuca surowy zapis głosówki/spotkania/rozmowy/maila/SMS-a z WTTS; albo mówi "zapisz transkrypcję", "dodaj głosówkę z WTTS", "sformatuj spotkanie WTTS", "to jest z WTTS", "zapisz tego maila", "dodaj wiadomość z WTTS". Generuje plik MD w `/Users/davidpl/Desktop/wtts/transkrypcje/<kategoria>/` (audio) lub `/Users/davidpl/Desktop/wtts/korespondencja/<kategoria>/` (tekst) wg ujednoliconego schematu, a następnie aktualizuje workspace w `/Users/davidpl/Desktop/wtts/pulpit/`.
---

# WTTS — Transkrypcje & Korespondencja

Skill formatuje materiały od firmy **WTTS** — transkrypcje audio (głosówki, spotkania, rozmowy) oraz korespondencję tekstową (maile, SMS-y, wiadomości z komunikatorów) — do spójnych plików Markdown. Cel: szybko skanowalny zapis, jeden szablon na typ, łatwe wyszukiwanie po dacie/temacie/uczestnikach.

## Lokalizacja i kategoryzacja

### Audio — `/Users/davidpl/Desktop/wtts/transkrypcje/`

| Typ | Folder | Kiedy |
|---|---|---|
| Spotkanie | `spotkania/` | Formalne, planowane (calls, statusy, ustalenia, prezentacje) |
| Głosówka | `glosowki/` | Krótka wiadomość głosowa, najczęściej monolog |
| Rozmowa | `rozmowy/` | Telefoniczne, nieformalne, ad-hoc |
| Inne | `inne/` | Nie pasuje do powyższych |

### Tekst — `/Users/davidpl/Desktop/wtts/korespondencja/`

| Typ | Folder | Kiedy |
|---|---|---|
| Mail | `maile/` | E-mail (Outlook, Gmail, klient pocztowy) |
| SMS | `sms/` | Wiadomości SMS |
| Komunikator | `komunikatory/` | Tekst z WhatsAppa, Messengera, Slacka, Teams itp. (głosówki z komunikatorów → `transkrypcje/glosowki/`) |

Jeśli niejasne — zapytaj użytkownika **przed** zapisem.

## Nazewnictwo pliku

Format: `YYYY-MM-DD_temat-kebab-case.md`

- Data = data wydarzenia (rozmowy, nagrania, wysłania maila), nie data zapisu. Jeśli nieznana — użyj dzisiejszej i dopisz `(szacowana)` w polu `data`.
- Temat = 3–6 słów po polsku, kebab-case, bez polskich znaków diakrytycznych w nazwie pliku (w treści MD — pełne diakrytyki).
- Dla maili dopuszczalny prefiks z imieniem nadawcy: `YYYY-MM-DD_<imie-nadawcy>_<temat>.md` (gdy chcesz szybciej rozpoznać autora).

Przykłady:
- `2026-05-14_status-projektu-erp.md`
- `2026-05-14_glosowka-od-marka-deadline.md`
- `2026-05-13_eliza-lis_lista-tematow-rozwoju.md`

## Wspólny schemat (frontmatter)

Każdy plik zaczyna się YAML frontmatter. Pola zależą od typu:

```yaml
---
typ: spotkanie | glosowka | rozmowa | inne | mail | sms | komunikator
data: YYYY-MM-DD
godzina: HH:MM             # opcjonalnie
czas_trwania: ~Xmin        # tylko audio
uczestnicy:                # spotkanie/rozmowa
  - Imię Nazwisko (rola)
nadawca: Imię Nazwisko     # głosówka
od: Imię <email>           # mail/sms/komunikator
do:                        # mail/sms/komunikator
  - Imię <email>
firma: WTTS
temat: jednolinijkowe streszczenie
zrodlo: spotkanie online | telefon | nagranie | whatsapp | gmail | outlook | inne
tagi: [tag1, tag2]
status: do-zrobienia | w-toku | odpowiedziano | zamkniete   # opcjonalnie
zalaczniki: []             # opcjonalnie (mail)
powiazane: []              # opcjonalnie — linki do innych plików w katalogu wtts
---
```

## Szablony per typ

Wczytaj odpowiedni szablon i wypełnij na podstawie surowych danych od użytkownika:

- **Spotkanie** → [szablony/spotkanie.md](szablony/spotkanie.md)
- **Głosówka** → [szablony/glosowka.md](szablony/glosowka.md)
- **Rozmowa** → [szablony/rozmowa.md](szablony/rozmowa.md)
- **Mail** → [szablony/mail.md](szablony/mail.md)
- **SMS / Komunikator (tekst)** → użyj szablonu mail.md, dostosuj nagłówki (brak DW, brak załączników)
- **Inne** → użyj szablonu rozmowy z dopiskiem w `## Kontekst` co to za materiał.

## Zasady wypełniania

1. **TL;DR (1–3 zdania)** — najważniejsza esencja. Pisz tak, żeby czytając tylko to wiedzieć, czy trzeba czytać dalej.
2. **Action items** — tabela `kto | co | deadline | status`. Jeśli brak terminu → `—`. Status domyślnie `do zrobienia`.
3. **Decyzje / ustalenia** — tylko realne ustalenia, nie luźne pomysły (te idą do „Otwarte pytania" lub „Notatki").
4. **Cytaty istotne** — jeśli ktoś powiedział/napisał coś kluczowego dosłownie, użyj `> cytat — Imię`.
5. **Pełna treść** — zachowaj oryginał w sekcji `## Transkrypcja` / `## Treść maila` na końcu (zwiń w `<details>` jeśli dłuższy niż ~50 linii). Nie poprawiaj treści merytorycznie, tylko ortografię/interpunkcję.
6. **Nie dodawaj treści, której nie ma** — jeśli źródło nie zawiera czegoś (np. action items), wpisz `_brak_`. Nie zmyślaj uczestników, dat, ustaleń.
7. **Język** — polski, pełne diakrytyki w treści MD.
8. **Tagi** — 2–5 słów kluczowych (np. `[budżet, q3, erp]`), małe litery, myślniki zamiast spacji.

## Workflow

1. Przeczytaj surowe dane od użytkownika (transkrypcję / treść maila / SMS-a).
2. Określ typ. Jeśli niejasne — zapytaj.
3. Wyciągnij metadane (data, uczestnicy/nadawca, temat, czas trwania / źródło).
4. Wczytaj odpowiedni szablon ze `szablony/`.
5. Wypełnij szablon. Sekcje bez treści → `_brak_`.
6. Zapisz w odpowiednim folderze (audio → `transkrypcje/...`, tekst → `korespondencja/...`).
7. **Zaktualizuj workspace** w `/Users/davidpl/Desktop/wtts/pulpit/`:
   - `checklist.md` — dopisz nowe action items, deadliny.
   - `harmonogram.md` — dopisz nowe daty / kamienie milowe.
   - `kontakty.md` — dopisz nowe osoby (imię, rola, kanał).
   - `wazne-informacje.md` — dopisz nowy zakres, ograniczenia, ustalenia, pytania do zadania.
8. Potwierdź użytkownikowi ścieżkę pliku + krótko (1–3 zdania) co zostało zapisane i co zaktualizowano w pulpicie. Jeśli wykryto action items z deadline'ami — wymień je.

## Zasady dodatkowe

- **Nie nadpisuj** istniejących plików bez pytania. Jeśli plik o tej nazwie istnieje, zaproponuj sufiks `_v2` lub doprecyzowanie tematu w nazwie.
- **Wrażliwe dane** (hasła, klucze, dane osobowe spoza uczestników) — oznacz `[REDACTED]` i ostrzeż użytkownika.
- **Aktualizacja** — jeśli użytkownik chce dopisać coś do istniejącej transkrypcji/maila, edytuj plik, dodaj sekcję `## Aktualizacja YYYY-MM-DD` na dole, nie nadpisuj oryginału.
- **Linki w `powiazane`** — gdy materiał nawiązuje do wcześniejszej rozmowy/maila/głosówki, dodaj link relatywny w polu `powiazane:` frontmatter i wspomnij w sekcji `## Kontekst`.
