# Notatnik-v2 (Zadanie 4.2)

Repozytorium rozpoczęte przed napisaniem pierwszej linijki kodu od [konstytucja.md](./konstytucja.md) oraz pierwszej decyzji projektowej [decyzje/0001-format-pliku-notatek.md](./decyzje/0001-format-pliku-notatek.md) (pierwszy commit: `konstytucja i pierwsza decyzja`).

---

## Rozsortowanie 12 zdań do czterech miejsc

### 1. Plik reguł (`AGENTS.md`)

- *„Metoda nie może być dłuższa niż dwadzieścia linii.”* — mówi wprost, jak ma być napisany kod.
- *„Nie zmieniaj plików, o które nie było prośby.”* — określa sposób pracy agenta przy edycji repozytorium.
- **[Dwuznaczne]** *„Wszystkie pliki w UTF-8.”* — trafia do **pliku reguł**, jeśli dotyczy sposobu zapisu plików źródłowych i konfiguracyjnych w repozytorium podczas pisania kodu; zależy to od tego, czy zdanie mówi o kodzie w projekcie (wtedy plik reguł), czy o plikach danych użytkownika (wtedy konstytucja, aby polskie znaki nigdy nie zginęły niezależnie od funkcji).

### 2. Specyfikacja

- *„Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.”* — opisuje konkretne, sprawdzalne uruchomieniem zachowanie formularza danej funkcji.
- *„Notatki sortujemy od najnowszej.”* — opisuje zachowanie funkcji wyświetlania/zapisu listy notatek.
- *„Program uruchamia się w mniej niż dwie sekundy.”* — mierzalne wymaganie odbioru dla konkretnego wdrożenia.

### 3. Konstytucja (`konstytucja.md`)

- *„Program nie wymaga połączenia z internetem.”* — pozostaje prawdą dla całego programu niezależnie od dopisywanych funkcji.
- *„Program jest dla jednej osoby na jednym komputerze.”* — wyznacza stały charakter produktu, którego żadna funkcja nie może złamać.
- *„Dane nigdy nie opuszczają komputera użytkownika.”* — nienaruszalna zasada prywatności dla całego życia projektu.
- **[Dwuznaczne]** *„Komunikaty o błędach są po polsku.”* — trafia do **konstytucji**, jeśli traktujemy je jako stałą obietnicę językową produktu dla użytkownika niezależnie od funkcji; zależy to od intencji — jeśli ma jedynie instruować agenta, w jakim języku pisać stringi w kodzie (obok angielskich nazw zmiennych), wtedy jego miejscem jest **plik reguł**.

### 4. Zapis decyzji (`decyzje/*.md`)

- *„Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.”* — zawiera wybór, odrzuconą alternatywę i uzasadnienie.
- *„Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.”* — utrwala decyzję o zakresie wraz z jej powodem, żeby nie wrócić do niej w ciemno.

---

## Zasada z szablonu konstytucji Spec Kit

- **Wybrana zasada:** `I. Library-First` (*„Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries”*)
- **Link do szablonu:** https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md
- **Data odczytania:** `2026-12-17`
- **Dlaczego dla notatnika byłaby bez sensu:** Wydzielanie każdej drobnej funkcji prostego, lokalnego notatnika jako osobnej, samodzielnej i niezależnie dokumentowanej biblioteki wprowadziłoby zbędną architektoniczną biurokrację zamiast jednego prostego programu.
