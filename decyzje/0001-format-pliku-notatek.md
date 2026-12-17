# 0001 — Format pliku z notatkami

## Kontekst

Notatnik z Budowy 2 (repozytorium `3.4`, `notatnik.mjs`) musiał przechowywać nie tylko samą treść notatki, ale również metadane: identyfikator `id`, datę i godzinę utworzenia (`utworzono`), opcjonalny tytuł (`tytul`) oraz listę tagów (`tagi`), z pełnym wsparciem polskich znaków w UTF-8 i brakiem limitu liczby wpisów. Jednocześnie zapis musiał być odporny na przerwanie operacji w trakcie zapisu i na uszkodzenie pliku.

## Decyzja

Notatki są zapisywane w jednym jawnym pliku tekstowym `notatki.json` (kodowanie UTF-8) jako tablica obiektów JSON posortowana od najnowszej notatki na górze. Każdy zapis odbywa się atomowo (zapis do pliku tymczasowego z `flush: true` i podmiana przez `rename`), przy uszkodzonym JSON-ie program tworzy kopię zapasową `.bak`, a do wygodnego czytania przez człowieka służy osobny eksport do pliku `notatki.md` w formacie blokowym (`[#ID] YYYY-MM-DD HH:MM | Tytuł`).

## Odrzucone

- **Wyłącznie jeden plik `notatki.md` bez warstwy JSON:** przy wielokryterialnym filtrowaniu po tagach, dacie i ID parsowanie bloków Markdown robi się kruche przy dowolnej ręcznej edycji nagłówka lub separatora `---` przez użytkownika.
- **Osobny plik na każdą notatkę:** przy kilkudziesięciu wpisach katalog szybko zamienia się w trudny do ogarnięcia zbiór plików i utrudnia atomowe sortowanie całości.
- **Binarna baza danych (np. SQLite):** zamyka notatki przed otwarciem w zwykłym edytorze tekstu i łamie zasadę jawnego pliku tekstowego z konstytucji.

## Skutki

- **Co decyzja ułatwia:** jednoznaczne parsowanie pól (`id`, `utworzono`, `tytul`, `tagi`, `tresc`), filtrowanie po tagach bez ryzyka pomyłki z treścią notatki oraz zachowanie pełnej listy wpisów bez cichego ucinania po piątym zapisie.
- **Co decyzja utrudnia:** ręczna edycja pliku `notatki.json` w zwykłym edytorze tekstu jest niewygodna i podatna na błąd składni (jeden zgubiony przecinek lub cudzysłów psuje odczyt całego pliku i wymusza obsługę kopii `.bak`), utrzymanie kolejności „najnowsza na górze” zmusza do wczytania i atomowego przepisania całego pliku przy każdym zapisie, a czytelny widok Markdown (`notatki.md`) wymaga osobnego wywołania eksportu i nie aktualizuje się sam po dodaniu notatki.
