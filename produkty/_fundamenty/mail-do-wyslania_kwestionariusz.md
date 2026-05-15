# Mail do wysłania — Discovery Fundamentalne

> **Status**: draft. To **najważniejszy** mail — wyślij go **PRZED** kwestionariuszami produktowymi.
> Załącznik: [`kwestionariusz-ai-dla-wtts.md`](kwestionariusz-ai-dla-wtts.md).

## Metadane

- **Do**: Eliza Lis · **DW**: Mateusz · **DW opcjonalnie**: Tatiana, Martyna (do wiedzy)
- **Temat**: **WTTS — Discovery Fundamentalne (kluczowy kwestionariusz przed wyceną)**

## Treść — wersja pełna

```
Dzień dobry Pani Elizo,

w nawiązaniu do naszej dotychczasowej korespondencji i Pani listy
6 obszarów do rozwoju systemu — przesyłam dokument, który jest dla
mnie KLUCZOWY przed jakąkolwiek wyceną. To kwestionariusz fundamentów,
który zbiera podstawowe informacje o firmie WTTS oraz Państwa
istniejącym systemie IT.

Dlaczego osobny dokument?

Każdy z 6 obszarów (zaświadczenia, rekrutacja, grupy, obecność,
wpłaty, panel klienta) wymaga znajomości tych samych podstaw:
jaki stack ma obecny system, kto go utrzymuje, jak wygląda umowa,
jakie są ramy prawne i budżetowe. Zamiast pytać o to sześć razy
przy każdym obszarze, pytam raz w jednym miejscu.

== Jak to wypełnić ==

Załączony plik to gotowy „skrypt" dla dowolnego asystenta AI —
ChatGPT, Claude, Gemini lub Copilot, co Państwo wolą. Asystent zadaje
pytania pojedynczo i sam tworzy finalny dokument z odpowiedziami,
który wystarczy mi odesłać mailem.

Wypełnienie zajmuje 40–60 minut. Można rozłożyć na kilka podejść.

== Kto odpowiada na co ==

Kwestionariusz ma 8 sekcji (A–H). Każda jest skierowana do
konkretnej roli:

  • Pani Eliza — sekcje A, B, E, F, G:
    biznes WTTS, zespół, regulacje (RODO, KSeF, kuratorium),
    formalne (budżet, umowa), procesy pracy.

  • Pan Mateusz — sekcje B, C, D, G, H:
    architektura i stack systemu, dostępy, środowiska, jakość kodu,
    technical debt.

Można wypełnić rozdzielnie (każdy swoją część w osobnej sesji
z asystentem AI) lub razem.

== Termin ==

Ze względu na to, że Państwa spotkanie zarządu z członkami jest
w poniedziałek 2026-05-18 — prosiłbym o odesłanie odpowiedzi:

  • idealnie — do piątku 15.05 wieczorem,
  • najpóźniej — do niedzieli 17.05 wieczorem.

Jeśli wypełnienie przez AI byłoby dla Państwa niewygodne — chętnie
zorganizuję dwa krótkie spotkania (30 + 30 min): jedno z Panią,
drugie z Panem Mateuszem. Można też mix: część przez AI, część
telefonicznie.

== Co dalej ==

Po otrzymaniu odpowiedzi:
  1) Przygotuję wstępne widełki kosztowo-czasowe dla wszystkich
     6 obszarów — gotowe na Państwa poniedziałkowe spotkanie.
  2) Zaproponuję podział na etapy i model współpracy.
  3) Umówię się na pełne spotkania szczegółowe per obszar.

Pozostałe (produktowe) kwestionariusze prześlę Państwu zaraz po
otrzymaniu odpowiedzi na ten dokument — wówczas będą one znacznie
krótsze, bo nie będę powtarzał pytań fundamentalnych.

Pozostaję do dyspozycji — gdyby cokolwiek było niejasne, wystarczy
krótka wiadomość zwrotna.

Z pozdrowieniami,
Dawid Polak
dawid.polak@3cerp.cloud
```

## Wersja skrócona

```
Dzień dobry Pani Elizo,

przed wyceną 6 obszarów z Pani listy potrzebuję podstaw — załączam
KLUCZOWY kwestionariusz fundamentalny (firma, zespół, stack, dostępy,
RODO, KSeF, budżet, umowa, jakość kodu).

To gotowy skrypt dla dowolnego asystenta AI (ChatGPT/Claude/Gemini).
Wypełnienie zajmuje 40–60 min. Można rozłożyć na kilka podejść.

  • Pani — sekcje A, B, E, F, G (biznes, regulacje, formalne)
  • Pan Mateusz — sekcje C, D, H (techniczne)
  • Razem — sekcja G (procesy pracy)

Termin: idealnie pt 15.05, max nd 17.05 — żeby wstępne widełki były
gotowe na Państwa poniedziałkowe spotkanie. Alternatywa: dwa telefony
po 30 minut.

Kwestionariusze produktowe (6 sztuk) prześlę zaraz po tym
fundamentalnym — będą krótsze, bo nie powtórzę tych samych pytań.

Pozdrawiam,
Dawid Polak
```

## Notatki nt. wysyłki

- **Strategia**: wysłać TEN MAIL pierwszy, samodzielnie. Kwestionariusze produktowe można zacząć wysyłać równolegle, ale jeśli WTTS ma ograniczoną przepustowość, lepiej najpierw FUNDAMENTY → potem PRODUKTY.
- **NDA**: jeśli Eliza wspomni o NDA w odpowiedzi — zaakceptować, podpisać, dopiero potem żądać dostępu do repo/produkcji.
- **Spotkanie z Mateuszem**: po otrzymaniu jego sekcji C, D, H — proponować 60-min spotkanie z screen sharing, gdzie on pokaże system na żywo.

## Co zrobić po otrzymaniu odpowiedzi

1. Zapisać każdy plik MD → `korespondencja/maile/<data>_<imię>_fundamenty.md`.
2. **Zsyntetyzować** wszystkie odpowiedzi w `_fundamenty/stan-wiedzy.md`.
3. **Propagować techniczne ustalenia** do `stan-wiedzy.md` każdego z 6 produktów.
4. Zaktualizować `pulpit/kontakty.md` (pełne imiona, role, kanały).
5. Zaktualizować `pulpit/wazne-informacje.md` (regulacje, NDA, RODO, KSeF).
6. Zaktualizować `discovery-roadmap.md` — status fundamentów na ✅.
7. Dopiero teraz wysłać kwestionariusze produktowe (mogą się skrócić, bo część pytań już ma odpowiedzi).
