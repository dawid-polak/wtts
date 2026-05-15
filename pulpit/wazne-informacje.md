# Ważne informacje — czytać przed każdą rozmową z WTTS

> To, o czym MUSZĘ pamiętać podczas każdej rozmowy. Aktualizuj po każdym ustaleniu.

## 🎯 Główny zakres zlecenia — pełna lista 6 obszarów (z maila Elizy Lis 2026-05-14)

Źródło: [mail 2026-05-14](../korespondencja/maile/2026-05-14_eliza-lis_lista-tematow-rozwoju-systemu.md). To **modyfikacje istniejącego systemu WTTS** (nie green-field).

### 1. Rekrutacja i zgłoszenia
- Zbiorcze oznaczanie osób **niezakwalifikowanych** + masowe wysyłanie **odpowiedzi grupowych**.
- **Bug**: przy zmianie statusu zgłoszenia na „Zakwalifikowany" system niepotrzebnie wymaga ponownie wskazać szkolenie (formularz dotyczy już konkretnego szkolenia). → **Quick win**.

### 2. Tworzenie grup szkoleniowych
- Możliwość **kopiowania istniejących grup** wraz z uczestnikami (np. superwizje — skład się powtarza).

### 3. Rejestrowanie obecności
- Poprawa sposobu zapisywania obecności **osób odrabiających** zajęcia.

### 4. Wpłaty i faktury
- Ewidencja wpłat **per szkolenie** (obecnie tylko ogólne saldo kursanta) — widoczność „czy zapłacono za to konkretne szkolenie".

### 5. Automatyzacja dokumentów ⭐ (kluczowe, scope na teraz)
- **Grupowe generowanie zaświadczeń w formacie Word** z danych o obecności na zajęciach.
- W głosówkach doprecyzowano flow: klik → zaciąga z arkusza (godziny, tytuł z programu) → zaświadczonko → podpis elektroniczny → mail / panel użytkownika.
- Cel: redukcja błędów + przyspieszenie.

### 6. Po realizacji 1–5: rozbudowa panelu klienta
- Osobna rozmowa po dostarczeniu pierwszego pakietu.

## 🌐 Szerszy kontekst

- Apka zaświadczeń to **etap 1** — po nim WTTS chce rozmawiać o dalszych krokach.
- Wszystko to **modyfikacja istniejącego systemu**, nie nowa platforma.
- WTTS chce, żebym oszacował koszty etapów — **szerokie widełki są OK**.
- WTTS otwarcie przyznaje, że muszą sprawdzić, czy ich oczekiwania są **realistyczne** i czy są **finansowo gotowi** na takie zmiany.

## 🤝 Charakter współpracy

- To **pierwsze, testowe zlecenie** — obustronny test możliwości współpracy:
  - WTTS testuje, czy mam realistyczne oczekiwania i czy projekt jest dla nich finansowo wykonalny.
  - Ja (z kolegą) testuję, czy potrafimy to zrealizować i czy chcemy z nimi pracować dalej.
- Po spotkaniu z sekretariatem (Tatiana + Maryna) mam dostarczyć: **ocena wykonalności + kosztorys + harmonogram**.

## ⏰ Twarde deadliny w głowie

- **2026-05-15 (pt)** — kontakt z Tatianą (SMS → telefon).
- **2026-05-18 (pon)** — spotkanie **zarządu WTTS z członkami**. Chcą **mieć już ode mnie jakieś info** (wstępne widełki). To naturalny deadline na pierwszą wycenę.

## 📞 Zasady kontaktu

- **Tatiana** — najpierw SMS „że to ja", dopiero potem telefon (trudno się dodzwonić bez SMS-a).
- **Tatiana** prawdopodobnie **nie pracuje w weekend** — okno kontaktu: **najpóźniej piątek 2026-05-15**.
- Nadawca głosówek zaprasza do dzwonienia („w razie czego dzwoń") — luźna relacja, ale traktuje sprawę poważnie i czasowo.

## ❓ Pytania do zadania (Tatianie / Marynie / Elizie)

**Techniczne — istniejący system (PRIORYTET, bez tego nie wycenię):**
- [ ] Jaki **stack** ma obecny system (framework backendowy, frontend, baza, hosting)?
- [ ] Czy dostaniemy **dostęp do repozytorium kodu** + dokumentację?
- [ ] **Kto teraz utrzymuje** system? Czy mamy z nim współpracować, czy go zastępujemy?
- [ ] Czy jest **środowisko testowe / stage**?
- [ ] Czy są **testy automatyczne / CI/CD**?

**Obszar 1 — Rekrutacja i zgłoszenia:**
- [ ] Bug ze statusem „Zakwalifikowany" — gdzie w UI/kodzie to siedzi? (quick win, dobrze zacząć od tego)
- [ ] Jakie obecnie są szablony **odpowiedzi grupowych** do niezakwalifikowanych?
- [ ] **Kanał** wysyłki grupowej — e-mail z systemu, integracja z czymś?

**Obszar 2 — Grupy szkoleniowe:**
- [ ] Czy „kopiowanie grupy" = wszyscy uczestnicy + harmonogram, czy tylko skład?
- [ ] Czy są **typy grup** (zwykła, superwizja, itp.) różniące się polami?

**Obszar 3 — Obecność:**
- [ ] Co konkretnie nie działa przy „odrabiających"? (potrzebny przykład / screenshot)
- [ ] Jak teraz wygląda **model danych** obecności?

**Obszar 4 — Wpłaty:**
- [ ] Czy obecnie wpłaty są **przypisywane do szkolenia** w bazie, tylko nie są wyświetlane? Czy w ogóle nie ma takiego powiązania?
- [ ] Integracja z **bankiem / księgowością**? Faktury — JPK, KSeF?

**Obszar 5 — Zaświadczenia (main scope):**
- [ ] **Format wejściowy** — arkusz: Excel / Google Sheets / dane z systemu WTTS?
- [ ] „Tytuł z programu" — **jaki program**, jaki interfejs, czy jest API?
- [ ] **Wzory zaświadczeń Word** — jeden szablon czy wiele? Czy dostaniemy obecne wzory `.docx`?
- [ ] **Podpis elektroniczny** — kwalifikowany / zaufany profil / inny? Czy to manualny krok, czy automat?
- [ ] **Wysyłka** — preferencja: panel użytkownika czy mail? Czy oba?
- [ ] **Skala**: ile zaświadczeń miesięcznie? Ile osób je wystawia?

**Obszar 6 — Panel klienta (do przyszłej rozmowy):**
- [ ] Czy panel klienta już istnieje? Co ma robić docelowo?

**Formalne / biznesowe:**
- [ ] Forma umowy — B2B, etap-po-etapie, fixed price, T&M?
- [ ] Budżet **orientacyjnie** na etap 1 (zaświadczenia)? Na całość?
- [ ] Deadline'y kalendarzowe (rok obrotowy, sezonowość rekrutacji)?
- [ ] **Osoby decyzyjne** — kto klepie budżet, kto klepie merytorykę?

## 🚦 Ustalenia (potwierdzone)

- _brak twardych ustaleń — wszystko na etapie wstępnym._
- Ustalono jedynie: chęć spotkania z Tatianą i Maryną, oczekiwanie kosztorysu po spotkaniu.

## ⚠️ Czego się wystrzegać

- **Nie obiecywać konkretnych kwot** zanim nie zrozumiem zakresu (głosówka mówi wprost: szerokie widełki są OK).
- **Nie zaczynać prac** zanim nie będzie kosztorysu i akceptacji.
- **Nie pomijać kolegi** — głosówki adresują „ty z kolegą"; decyzje wykonawcze podejmujemy wspólnie.
- **Nie zwlekać z odpowiedzią** — zarząd ma spotkanie z członkami w pon 2026-05-18; brak info ode mnie = blokada ich procesu decyzyjnego.
