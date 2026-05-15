# Discovery Roadmap — wszystkie produkty WTTS

> Master checklist koordynujący discovery wszystkich produktów z maila Elizy z 2026-05-14.
> Każdy produkt prowadzony **osobno** — własny folder, własne pliki, własny kwestionariusz, własny kosztorys.

## Mapa produktów

| # | Produkt | Folder | Priorytet | Status |
|---|---|---|---|---|
| **0** | **Fundamenty (cross-cutting)** ⭐ | [`_fundamenty/`](_fundamenty/) | 🔴 **P0 — wysłać PIERWSZE** | 🟡 Discovery |
| 1 | Automatyzacja zaświadczeń (main scope) | [`automatyzacja-zaswiadczen/`](automatyzacja-zaswiadczen/) | 🔴 P0 — etap 1 | 🟡 Discovery |
| 2 | Rekrutacja i zgłoszenia | [`rekrutacja-i-zgloszenia/`](rekrutacja-i-zgloszenia/) | 🟠 P1 (bug = quick win) | 🟡 Discovery |
| 3 | Tworzenie grup szkoleniowych | [`tworzenie-grup-szkoleniowych/`](tworzenie-grup-szkoleniowych/) | 🟡 P2 | 🟡 Discovery |
| 4 | Rejestrowanie obecności | [`rejestrowanie-obecnosci/`](rejestrowanie-obecnosci/) | 🟡 P2 (powiązany z #1) | 🟡 Discovery |
| 5 | Wpłaty i faktury | [`wplaty-i-faktury/`](wplaty-i-faktury/) | 🟡 P2 | 🟡 Discovery |
| 6 | Panel klienta (rozbudowa) | [`panel-klienta/`](panel-klienta/) | 🟢 P3 — etap 2 | 🔵 Backlog |

**Strategia wysyłki**: kwestionariusz **fundamentów** wysłać samodzielnie jako pierwszy. Dopiero po otrzymaniu odpowiedzi — rozsyłać kwestionariusze produktowe (które będą wtedy krótsze, bo nie powtórzą fundamentów).

**Legenda statusu**: 🔵 Backlog · 🟡 Discovery · 🟠 Wymagania · 🟢 Kosztorys gotowy · ✅ Zaakceptowany · 🚧 W realizacji.

## Status discovery — szczegóły

| Produkt | Stan wiedzy | Discovery | Kwestionariusz wysłany | Odpowiedzi od WTTS | Wymagania | Kosztorys |
|---|---|---|---|---|---|---|
| Automatyzacja zaświadczeń | ✅ | ✅ | ⏳ do wysłania | ⏳ czekam | ⏳ po odpowiedziach | ⏳ widełki przed 2026-05-18 |
| Rekrutacja i zgłoszenia | ✅ | ✅ | ⏳ do wysłania | ⏳ czekam | ⏳ | ⏳ |
| Tworzenie grup | ✅ | ✅ | ⏳ do wysłania | ⏳ czekam | ⏳ | ⏳ |
| Rejestrowanie obecności | ✅ | ✅ | ⏳ do wysłania | ⏳ czekam | ⏳ | ⏳ |
| Wpłaty i faktury | ✅ | ✅ | ⏳ do wysłania | ⏳ czekam | ⏳ | ⏳ |
| Panel klienta | ✅ | ✅ | ⏳ później (etap 2) | — | — | — |

## Strategia rozmów / kwestionariuszy

- **Wszystkie kwestionariusze idą do tych samych 4 osób**: Eliza Lis, Tatiana, Martyna, Mateusz.
- Każda osoba dostaje **5 osobnych plików** (jeden na produkt) — wypełnia tylko sekcje, które jej dotyczą.
  - **Lub** wariant uproszczony: wysłać tylko 1–2 najpilniejsze kwestionariusze (zaświadczenia + bug rekrutacji), pozostałe po pierwszej fazie wyceny.
- **Rola → produkty, na które realnie odpowiada**:
  - **Eliza** — wszystkie 6, perspektywa biznesowa, formalna, budżetowa.
  - **Tatiana, Martyna** — głównie #1 (zaświadczenia), #2 (rekrutacja), #3 (grupy), #4 (obecność).
  - **Mateusz** — wszystkie 6, sekcje techniczne (system, integracje, stack).

## Wspólne deadliny

| Data | Co |
|---|---|
| **2026-05-15 (pt)** | Wysłanie kwestionariuszy do 4 osób; odpowiedź do Elizy z planem działania |
| **2026-05-17 (nd) wieczór** | Max termin powrotu odpowiedzi od WTTS |
| **2026-05-18 (pon)** | Wstępne widełki dla wszystkich 5 obszarów gotowe (na spotkanie zarządu z członkami) |
| TBD | Pełne spotkanie z sekretariatem (45–60 min) — szczegółowe wymagania |
| TBD | Finalne kosztorysy per etap |

## Strategia podziału na etapy (do propozycji Elizie)

| Etap | Co | Cel |
|---|---|---|
| **0** | Discovery (kwestionariusze + rozmowa + dostęp do systemu) | Konkretna wycena etapu 1 |
| **1a** | Quick win: **bug ze statusem „Zakwalifikowany"** | Szybkie zaufanie, drobny ticket |
| **1b** | **Automatyzacja zaświadczeń** (rdzeń: generator `.docx`) | Główne oszczędności czasu |
| **2** | Rekrutacja (zbiorcze oznaczanie + masowe odpowiedzi) | Skala obsługi zgłoszeń |
| **3** | Tworzenie grup (kopiowanie) + rejestracja obecności | Codzienna efektywność |
| **4** | Wpłaty per szkolenie | Klarowność finansowa |
| **5** | Rozbudowa panelu klienta | Doświadczenie kursanta |

## Co zrobić po otrzymaniu odpowiedzi od WTTS

1. Każdą odpowiedź zapisać w `korespondencja/maile/<data>_<imię>_discovery-<produkt>.md`.
2. Zaktualizować `stan-wiedzy.md` w odpowiednim produkcie.
3. Odhaczyć pytania w `discovery.md`.
4. Wypełnić `wymagania.md`.
5. Wypełnić `kosztorys.md`.
6. Załączniki (.docx, arkusze, zrzuty) → `produkty/<nazwa>/materialy/`.
7. Status w tej tabeli zaktualizować.
