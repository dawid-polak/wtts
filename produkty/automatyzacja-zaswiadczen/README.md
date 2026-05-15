# Produkt: Automatyzacja wydawania zaświadczeń

> **Status**: 🟡 Discovery / przed pierwszą rozmową (2026-05-14)
> **Klient**: WTTS (zarząd: Eliza Lis; sekretariat: Tatiana, Martyna)
> **Etap w roadmapie WTTS**: 1/6 — pierwsze testowe zlecenie, otwierające dalszą współpracę.

## Co to jest

System / moduł, który **zastępuje ręczne wypisywanie zaświadczeń** w WTTS:

1. Operator klika „Wygeneruj zaświadczenia" dla grupy / szkolenia.
2. System **zaciąga dane** z arkusza (godziny, liczba godzin) i z istniejącego programu (tytuł szkolenia).
3. Generuje **gotowe zaświadczenia w formacie Word** — pojedynczo lub **grupowo**, na bazie listy obecności.
4. Operator **podpisuje elektronicznie**.
5. Doręczenie: **e-mail** lub (preferowane) **panel użytkownika**.

## Pliki w folderze

| Plik | Po co |
|---|---|
| [stan-wiedzy.md](stan-wiedzy.md) | Co już wiem o produkcie ze źródeł (głosówki, mail Elizy). |
| [discovery.md](discovery.md) | Otwarte pytania, lista materiałów do zdobycia, ryzyka. |
| [kwestionariusz-ai-dla-wtts.md](kwestionariusz-ai-dla-wtts.md) | **Plik do wysłania klientowi**: skrypt dla asystenta AI, który przeprowadzi wywiad discovery z osobą z WTTS i wygeneruje gotowy plik MD z odpowiedziami. |
| [wymagania.md](wymagania.md) | Docelowe wymagania funkcjonalne i niefunkcjonalne (uzupełniane po discovery). |
| [kosztorys.md](kosztorys.md) | Widełki + finalna wycena (placeholder, do uzupełnienia po discovery). |
| [rozmowy/](rozmowy/) | Checklisty przed konkretnymi rozmowami / spotkaniami discovery. |

## Powiązane źródła

- Mail Elizy Lis z 6 obszarami: [korespondencja/maile/2026-05-14_eliza-lis_lista-tematow-rozwoju-systemu.md](../../korespondencja/maile/2026-05-14_eliza-lis_lista-tematow-rozwoju-systemu.md)
- Głosówka 1 — propozycja zlecenia: [transkrypcje/glosowki/2026-05-14_zlecenie-automatyzacja-zaswiadczen.md](../../transkrypcje/glosowki/2026-05-14_zlecenie-automatyzacja-zaswiadczen.md)
- Głosówka 2 — pilny kontakt i kosztorys: [transkrypcje/glosowki/2026-05-14_pilny-kontakt-z-tatiana-i-kosztorys.md](../../transkrypcje/glosowki/2026-05-14_pilny-kontakt-z-tatiana-i-kosztorys.md)
- Workspace operacyjny: [pulpit/](../../pulpit/)

## Kluczowe niewiadome (blokery wyceny)

1. **Stack** istniejącego systemu WTTS i dostęp do kodu.
2. **Wzór(y) zaświadczeń** w formacie Word — fizyczny plik.
3. **Skala** — ile zaświadczeń miesięcznie.
4. **„Tytuł z programu"** — jaki program, jaki interfejs, czy ma API.
5. **Podpis elektroniczny** — jaki standard, kto podpisuje, jak teraz.
6. **Panel użytkownika** — czy istnieje, czy trzeba budować od zera.
