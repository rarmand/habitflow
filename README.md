# Habit Flow

Habit Flow to aplikacja śledząca nawyki użytkownika.

Aplikacja:

- analizuje realizację nawyków,
- wspiera użytkownika w pozytywnym nastawieniu do zmiany,
- wspiera przy powrocie do nawyku po przerwie,
- prowadzi statystyki pracy przez długie okresy czasu,
- bada rytm dobowy użytkownika,
- bada kiedy nawyk jest wykonywany (np. nauka czy ćwiczenia) w ciągu dnia,
- bada ile zmian nawyków można zmieścić w typowym rytmie dobowym użytkownika,
- odpowiednio doradza (future feature).

Cel - nawyki jako system.

🧠 Nawyki

- dodawanie nawyku:
  - nazwa
  - typ: „buduję” / „unikam”
  - preferowana pora dnia:
    - rano (6–10)
    - dzień (10–16)
    - wieczór (16–22)
  - rekomendowana pora dnia
- edycja i usuwanie nawyków
- limit / ostrzeżenie przy zbyt dużej liczbie aktywnych nawyków

⏱️ Dziennik realizacji

- oznaczanie wykonania nawyku:
  - dzień
  - godzina
- możliwość „pominąłem / przerwa”
- brak resetowania postępu po jednym dniu przerwy
- wyświetlenie procentu realizacji nawyku w okresie tygodnia

📊 Statystyki

- wizualizacja postępu:

  - dzień
  - tydzień
  - miesiąc
  - rok
  - procent realizacji (nie streak)

- wizualizacja typu:
  - progress bar
  - lub słupek
  - „kółka” jak w Apple Health

porównanie:

- preferowana pora dnia vs rzeczywista
- porównanie wszystkich nawyków obok siebie
- porównanie danego nawyku w różnych miesiącach i rocznikach

🧠 Logika „zdrowych nawyków”

- komunikaty ostrzegające gdy:

  - zbyt wiele nawyków naraz
  - niska skuteczność przez dłuższy czas

- informacja, że:

  - duża liczba zmian = wolniejsze efekty

- przerwa ≠ porażka

💬 Motywujące komunikaty (systemowe)

- komunikaty zależne od stanu użytkownika:

  - start
  - przeciążenie
  - przerwa
  - powrót po przerwie

- logika po stronie aplikacji

- frontend tylko wyświetla komunikat

🎨 UI / UX

- prosty, czytelny layout, brak fokusowania się na CSS-mastery
- brak rozbudowanych animacji

- nacisk na:
  - formularze
  - komunikaty błędów
  - czytelność danych
