# Plan discovery — fundamenty WTTS

## 🎯 Cel

Zebrać podstawową, **niezbędną wiedzę** o firmie WTTS i jej istniejącym systemie, która jest **wspólna dla wszystkich 6 produktów** i bez której nie da się rzetelnie wycenić żadnego z nich.

## 📊 Co chcę wiedzieć po zakończeniu (rezultaty)

1. **Karta firmy WTTS** — branża, skala, model biznesowy, regulacje.
2. **Mapa zespołu** — kto, co robi, kto decyduje (budżet, technologia, biznes).
3. **Architektura istniejącego systemu** — stack, repo, środowiska, dokumentacja.
4. **Inwentarz dostępów** — co dostanę po podpisaniu NDA / umowy.
5. **Profil ryzyk prawnych** — RODO, KSeF, dotacje EU, kuratorium.
6. **Ramowe warunki współpracy** — budżet, harmonogram, forma rozliczeń, hosting.
7. **Stan kodu** — testy, dokumentacja, technical debt, gotowość do zmian.
8. **Sposób pracy** — komunikacja, sprinty, narzędzia.

## 👥 Kogo pytać

| Osoba | Sekcje, na które realnie odpowie | Priorytet |
|---|---|---|
| **Eliza Lis** (zarząd) | A (firma), B (zespół/decyzje), E (regulacje), F (formalne, budżet, umowa) | 🔴 Krytyczne |
| **Mateusz** (techniczny) | C (architektura), D (dostępy, środowiska), G (procesy), H (jakość kodu) | 🔴 Krytyczne |
| **Tatiana / Martyna** (sekretariat) | Marginalne — głównie A (firma) i B (zespół) | 🟡 Uzupełniająco |
| **Poprzedni wykonawca systemu** | C, D, G, H — najlepsze źródło | 🟢 Idealnie, jeśli dostępny |
| **Księgowość / dział kadr WTTS** | Marginalnie F (faktury), E (RODO) | 🟡 Tylko jeśli istnieje |

## 📅 Harmonogram

| Kiedy | Co | Format |
|---|---|---|
| **2026-05-14 (dzisiaj)** | Wysłanie kwestionariusza fundamentów do Elizy i Mateusza | Mail + załącznik |
| **2026-05-15 (pt) wieczorem** | Idealny termin powrotu odpowiedzi | — |
| **2026-05-17 (nd) wieczorem** | Twardy max termin | — |
| **2026-05-18 (pon)** | Spotkanie zarządu WTTS z członkami — wstępne widełki muszą być gotowe | — |
| **TBD (~1 tydzień po fundamentach)** | Spotkanie techniczne z Mateuszem (60 min, najlepiej online z screen sharing) | Live |
| **TBD** | Krótkie spotkanie z Elizą (30 min) — domknięcie formalnych | Live |

## 🔄 Kanały

| Kanał | Kiedy |
|---|---|
| **Kwestionariusz AI** (asynchronicznie) | Pierwsza fala — fundament |
| **Spotkanie live** (45–60 min, screen sharing) | Domknięcie kwestii technicznych z Mateuszem |
| **Telefon** (15 min) | Domknięcie kwestii formalnych z Elizą |
| **Mail** | Wymiana dokumentów (NDA, schemat bazy, dokumentacja) |

## 📁 Co zrobić z odpowiedziami

1. Każdą odpowiedź zapisać w `korespondencja/maile/<data>_<imię>_fundamenty.md` (skill `wtts-transkrypcja` typ `mail`).
2. Wynik zsyntetyzować w [stan-wiedzy.md](stan-wiedzy.md) — jednym miejscu na wszystkie fakty fundamentalne.
3. **Zaktualizować `stan-wiedzy.md` w każdym z 6 produktów** o odpowiednie sekcje techniczne / regulacyjne.
4. **Zaktualizować pulpit/kontakty.md** — pełne imiona, role, kanały kontaktu.
5. **Zaktualizować `discovery-roadmap.md`** — statusy fundamentów na ✅.
6. Pomysły / ryzyka → `pulpit/wazne-informacje.md`.

## ⚠️ Czego unikać

- **Nie odpytywać Tatiany / Martyny** o technologię — nie wiedzą, frustracja po obu stronach.
- **Nie pytać Elizy o stack** — to nie jej rola. Zarząd ma inne priorytety.
- **Nie pytać o budżet WTTS w obecności Mateusza** — może być niezręcznie. Budżet → osobny kanał z Elizą.
- **Nie wymuszać NDA** zanim będzie wartość obustronnie zaakceptowana — sygnał: „wstrzymuję pracę". OK po pierwszym mailu zwrotnym z Elizy.

## 🎁 Sukces discovery fundamentalnego

Gdy wszystkie 8 kategorii (A–H) mają odpowiedzi **przynajmniej na poziomie „good enough"**, mogę:
- Wyliczyć **rzetelne widełki** dla wszystkich 6 produktów (a nie zgadywać).
- Określić **realny harmonogram** (uwzględniając stan kodu, ryzyka, dostępy).
- Zaproponować **formę współpracy** dopasowaną do WTTS (T&M vs. fix price, etapy, hosting).
- Przygotować się na **pierwszy code review** istniejącego systemu (już z dostępem do repo).
