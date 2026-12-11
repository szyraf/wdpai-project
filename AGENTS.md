# AGENTS.md

## Cel projektu
Zguba PK: tablica rzeczy zgubionych i znalezionych na kampusach Politechniki Krakowskiej. PHP 8.3 bez frameworka (MVC), nginx, PostgreSQL 17, Docker Compose.

## Struktura
- `public/index.php`: punkt wejścia, sesja i lista tras.
- `src/Routing.php`: dopasowanie tras i uruchamianie kontrolerów.
- `src/controllers/`: kontrolery w namespace `App\Controller`; `AppController` renderuje widoki, przekierowuje i pilnuje tokenu CSRF.
- `src/models/`, `src/repositories/`: modele i zapytania SQL przez PDO.
- `public/views/`: widoki HTML z fragmentami PHP, wspólny `layout.html.php`, menu w `nav.html.php`.
- `public/css/style.css`: jedyny arkusz stylów, zmienne w `:root`.
- `database/`: SQL uruchamiany przy pierwszym starcie pustej bazy.

## Zasady pracy
- Zachowuj `declare(strict_types=1)` i typy w plikach PHP.
- Nie dodawaj frameworków ani zależności bez zgody.
- Kontroler przygotowuje dane, widok je wyświetla, SQL jest tylko w repozytoriach.
- Dane w HTML zabezpieczaj przez `htmlspecialchars()`, formularze POST tokenem CSRF.
- Adresy po polsku, nazwy w kodzie i commity po angielsku, komentarze tylko "dlaczego".
- Wprowadzaj małe zmiany i nie modyfikuj plików niezwiązanych z zadaniem.

## Uruchamianie i weryfikacja
- Start: `cp .env.example .env`, potem `docker compose up --build -d`.
- Po zmianie `composer.json`: `docker compose exec php composer dump-autoload`.
- Składnia: `docker compose exec -T php php -l ścieżka/do/pliku.php`.
- Po zmianie trasy sprawdź poprawny adres i odpowiedź 404.
- Przed zakończeniem pokaż `git diff` i podsumuj zmienione pliki.

## Bezpieczeństwo
- Nie odczytuj ani nie commituj sekretów z `.env`.
- Nie rób commitów, pushy ani Pull Requestów bez wyraźnej prośby.
- Nie wykonuj destrukcyjnych poleceń (np. `docker compose down -v`) bez potwierdzenia.
- Nie zmieniaj wygenerowanych plików w `vendor/`.
