Bot discord analizujący dane ze strony battlemetrics.com, przedstawiający je w czytelnej formie.

Skład grupy: Antoni Zuchora, Wojciech Kobacki

Technologie:
- nodejs
- javascript
- discord.js
- ...

Główne funkcje:

1. Śledzenie gracza
- długość sesji
- aktualny serwer
- ilość sesji danego dnia
- poprzednie serwery
- historia zmiany pseudonimów
- zabezpieczenie przed niewspieraniem listy graczy
- analiza patternu snu

2. Śledzenie grup graczy (na konkretnym serwerze)
- możliwość dodania gracza do grupy poprzez steamid
- możliwość dodania gracza do grupy poprzez battlemetricsid
- powiadomienia gdy wszystkie osoby z grupy się wylogują
- powiadomienie gdy dowolna osoba z grupy się wyloguje
- włączanie / wyłączanie śledzenia
- dodawanie / usuwanie graczy
- zmiana serwera
- zabezpieczenie przed niewspieraniem listy graczy
- analiza patternu snu oraz wykrywanie dziur

3. Śledzenie serwera
- ostatnie logowania
- ilość osób na serwerze
- wykrywanie osób z prywatnymi kontami
- wykrywanie resetu / crash serwera

4. Funkcje użytkowe
- zliczanie czyjegoś czasu w grze (cały)
- analiza patternu snu
- informacje o graczu np. poprzednie pseudonimy (bez konieczności śledzenia/dodawania)

5. Ustawienia dla danego serwera (osobne dla każdej instacji)
- zmiana kolorów embedów / wiadomości
- ...


 