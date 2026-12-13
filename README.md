# MilesAway — Backend & REST API

Backend aplikacji mobilnej MilesAway, będącej osobistym dziennikiem podróży.

Projekt obejmuje REST API dla aplikacji mobilnej Flutter, obsługę relacyjnej bazy danych PostgreSQL oraz rozwijany webowy panel administracyjny oparty na Laravel Filament.

Backend odpowiada docelowo za przechowywanie danych użytkowników, zarządzanie podróżami, obsługę uwierzytelniania i autoryzacji, obliczanie statystyk oraz integrację z zewnętrznymi usługami mapowymi.

Projekt realizowany jest w ramach przedmiotu **Projekt zespołowy** i jest powiązany z aplikacją mobilną realizowaną w ramach przedmiotu **Programowanie urządzeń mobilnych**.

## Powiązane repozytoria

| Repozytorium | Odpowiedzialność |
|---|---|
| [MilesAway](https://github.com/Amadeuszzyla/MilesAway) | Aplikacja mobilna Flutter |
| [MilesAway_Travel_Journal_Api](https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api) | Backend, REST API, baza danych i panel administracyjny |

## Stack technologiczny

| Obszar | Technologia |
|---|---|
| Język | PHP ^8.3 |
| Framework | Laravel ^13.17 |
| Baza danych | PostgreSQL 18 |
| Panel administracyjny | Laravel Filament ^5.11 |
| Uwierzytelnianie API | Laravel Sanctum ^4.0 |
| Środowisko lokalne | Laravel Sail ^1.69 |
| Runtime Docker | PHP 8.5 |
| Konteneryzacja | Docker, Docker Compose v2 |
| Testy | PHPUnit ^12.5 |
| Formatowanie kodu | Laravel Pint |
| Dokumentacja API | OpenAPI 3.0.3, Swagger UI |
| Walidacja OpenAPI | Redocly CLI |
| Continuous Integration | GitHub Actions |
| Sprawozdanie | LaTeX |

Wersje zależności określają pliki `composer.json` i `composer.lock`.
Konfigurację lokalnego środowiska kontenerowego określa `compose.yaml`.

### Integracje GIS

Planowane integracje obejmują:

- wyznaczanie tras samochodowych,
- geokodowanie i odwrotne geokodowanie,
- rozpoznawanie odwiedzonych państw,
- przetwarzanie danych przestrzennych,
- pobieranie i prezentowanie danych geograficznych.

Rozpatrywane rozwiązania obejmują między innymi:

- OpenRouteService lub OSRM — wyznaczanie tras,
- Nominatim lub Photon — geokodowanie,
- GeoJSON — reprezentacja danych geograficznych.

Ostateczna konfiguracja zależy od wybranych dostawców,
ich limitów, warunków licencyjnych oraz możliwości przechowywania wyników zapytań.

## Stan implementacji

### Zaimplementowane

- [x] Inicjalizacja projektu Laravel.
- [x] Konfiguracja środowiska Docker i Laravel Sail.
- [x] Konfiguracja PostgreSQL.
- [x] Podstawowe migracje bazy danych.
- [x] Endpoint kontrolny `GET /api/v1/health`.
- [x] Specyfikacja REST API w formacie OpenAPI.
- [x] Interaktywna dokumentacja Swagger UI.
- [x] Obsługa odpowiedzi JSON dla nieistniejących tras API.
- [x] Automatyczne testy PHPUnit.
- [x] Kontrola formatowania Laravel Pint.
- [x] Walidacja dokumentacji OpenAPI w CI.
- [x] Budowanie obrazu Docker w CI.

### Planowane lub rozwijane

- [ ] Rejestracja i uwierzytelnianie użytkowników.
- [ ] Weryfikacja adresu e-mail.
- [ ] Resetowanie hasła.
- [ ] Zarządzanie profilem użytkownika.
- [ ] Zarządzanie prywatnością profilu.
- [ ] Zarządzanie podróżami.
- [ ] Obsługa punktów i odcinków podróży.
- [ ] Integracja z usługami mapowymi.
- [ ] Obliczanie statystyk podróżniczych.
- [ ] Przeglądanie publicznych profili.
- [ ] Panel administracyjny Filament.
- [ ] Zarządzanie blokadami kont użytkowników.

> [!NOTE]
> Specyfikacja OpenAPI zawiera również operacje przewidziane do
> implementacji w kolejnych etapach projektu.
> Dostępność konkretnego endpointu można sprawdzić za pomocą
> polecenia `php artisan route:list`.

## Architektura systemu

Docelowa architektura systemu:

```mermaid
flowchart TD
    Mobile["Aplikacja Flutter"]
    Browser["Przeglądarka administratora"]

    subgraph Backend["Backend Laravel"]
        API["REST API"]
        Auth["Laravel Sanctum"]
        Admin["Filament"]
        Domain["Logika biznesowa"]
    end

    Database[("PostgreSQL 18")]
    GIS["Zewnętrzne usługi GIS"]

    Mobile -->|HTTPS / JSON| API
    API --> Auth
    API --> Domain
    Browser -->|HTTPS| Admin
    Admin --> Domain
    Domain --> Database
    Domain --> GIS
```

Aplikacja mobilna komunikuje się z backendem przez REST API.

Panel administracyjny działa w ramach aplikacji Laravel
i korzysta ze wspólnej warstwy logiki biznesowej oraz bazy danych.

## Wymagania środowiskowe

Do uruchomienia projektu lokalnie wymagane są:

- Git,
- Docker Engine lub Docker Desktop,
- Docker Compose v2,
- terminal obsługujący polecenia Bash.

### Windows

Zalecane środowisko:

- Docker Desktop,
- WSL 2,
- dystrybucja Linux, np. Ubuntu,
- włączona integracja Docker Desktop z WSL.

Polecenia Laravel Sail należy wykonywać w terminalu WSL.

### Linux

Wymagane są:

- Docker Engine,
- Docker Compose Plugin,
- dostęp użytkownika do działającej usługi Docker.

### macOS

Zalecane jest użycie Docker Desktop.

### Weryfikacja środowiska

```bash
git --version
docker --version
docker compose version
docker info
```

PHP, Composer i PostgreSQL mogą działać w kontenerach.
Nie jest wymagana ich osobna instalacja na komputerze.

Do lokalnej walidacji dokumentacji OpenAPI można wykorzystać
Node.js 22 oraz npm.

## Środowisko Docker

Projekt wykorzystuje Laravel Sail do zarządzania
lokalnym środowiskiem deweloperskim.

Konfiguracja znajduje się w pliku [compose.yaml](compose.yaml).

### Kontenery

| Usługa | Obraz | Przeznaczenie |
|---|---|---|
| `laravel.test` | `sail-8.5/app` | Aplikacja Laravel i środowisko PHP |
| `pgsql` | `postgres:18-alpine` | Baza danych PostgreSQL |

### Porty

| Usługa | Port kontenera | Domyślny port hosta | Zmienna |
|---|---:|---:|---|
| Laravel | 80 | 80 | `APP_PORT` |
| PostgreSQL | 5432 | 5432 | `FORWARD_DB_PORT` |

W poniższej instrukcji przyjęto port `8000` dla aplikacji Laravel.

### Wolumeny

| Wolumen lub montowanie | Przeznaczenie |
|---|---|
| `sail-pgsql` | Trwałe przechowywanie danych PostgreSQL |
| `.:/var/www/html` | Udostępnienie kodu źródłowego aplikacji |
| `create-testing-database.sql` | Inicjalizacja testowej bazy danych |

Dane PostgreSQL przechowywane są w nazwanym wolumenie Docker,
dzięki czemu pozostają dostępne po ponownym utworzeniu kontenerów.

### Sieć Docker

Kontenery korzystają ze wspólnej sieci `sail`.

Aplikacja Laravel łączy się z PostgreSQL za pomocą nazwy usługi:

```dotenv
DB_HOST=pgsql
DB_PORT=5432
```

Adres `localhost` wewnątrz kontenera aplikacji odnosi się
do tego samego kontenera.

## Inicjalizacja projektu lokalnie

### 1. Sklonuj repozytorium

```bash
git clone https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api.git
cd MilesAway_Travel_Journal_Api
```

### 2. Skonfiguruj zmienne środowiskowe

Utwórz lokalny plik konfiguracyjny:

```bash
cp .env.example .env
```

Otwórz `.env` w edytorze tekstu.

Uzupełnij lub odkomentuj poniższe zmienne.

```dotenv
APP_NAME=MilesAway
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000
APP_PORT=8000

DB_CONNECTION=pgsql
DB_HOST=pgsql
DB_PORT=5432
DB_DATABASE=milesaway
DB_USERNAME=sail
DB_PASSWORD=WPISZ_WLASNE_HASLO

FORWARD_DB_PORT=5432
```

Pozostałe ustawienia pozostaw zgodne z `.env.example`,
jeżeli nie wymagają zmiany w lokalnym środowisku.

Zastąp `WPISZ_WLASNE_HASLO` własnym hasłem przeznaczonym
wyłącznie do lokalnego środowiska deweloperskiego.

Losowe hasło można wygenerować poleceniem:

```bash
openssl rand -hex 24
```

> [!IMPORTANT]
> W aktualnym `.env.example` część ustawień PostgreSQL jest
> zakomentowana. Przed pierwszym uruchomieniem należy je
> odkomentować i uzupełnić.
>
> Pliku `.env` nie należy umieszczać w repozytorium.

### 3. Zainstaluj zależności Composer

Jeżeli lokalnie nie masz zainstalowanego PHP i Composer,
wykorzystaj tymczasowy kontener Docker.

```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php83-composer:latest \
    composer install --ignore-platform-reqs --no-scripts
```

Polecenie:

- uruchamia tymczasowy kontener z PHP i Composer,
- montuje bieżący katalog projektu,
- instaluje zależności w katalogu `vendor/`,
- udostępnia skrypty Laravel Sail,
- usuwa tymczasowy kontener po zakończeniu pracy.

Opcja `--ignore-platform-reqs` stosowana jest wyłącznie
podczas wstępnej instalacji zależności.

Po uruchomieniu właściwego środowiska Sail należy ponownie
wykonać instalację i sprawdzić wymagania platformy.

### 4. Uruchom kontenery

```bash
./vendor/bin/sail up -d --build
```

Pierwsze uruchomienie może potrwać kilka minut
ze względu na pobieranie i budowanie obrazów Docker.

Sprawdź stan usług:

```bash
./vendor/bin/sail ps
```

Oczekiwane usługi:

- `laravel.test` — uruchomiona aplikacja Laravel,
- `pgsql` — działająca baza danych ze statusem `healthy`.

### 5. Sprawdź zależności

Po uruchomieniu kontenerów wykonaj:

```bash
./vendor/bin/sail composer install
```

Sprawdź zgodność z wymaganiami platformy:

```bash
./vendor/bin/sail composer check-platform-reqs
```

### 6. Wygeneruj klucz aplikacji

Przy pierwszym uruchomieniu, jeżeli `APP_KEY` jest pusty:

```bash
./vendor/bin/sail artisan key:generate
```

Wyczyść pamięć podręczną konfiguracji:

```bash
./vendor/bin/sail artisan config:clear
```

Nie generuj ponownie istniejącego klucza przy każdym
uruchomieniu aplikacji.

### 7. Uruchom migracje

```bash
./vendor/bin/sail artisan migrate
```

Sprawdź stan migracji:

```bash
./vendor/bin/sail artisan migrate:status
```

Wszystkie wymagane migracje powinny mieć status `Ran`.

Jeżeli dostępne są seedery z danymi demonstracyjnymi,
można je uruchomić po sprawdzeniu ich zawartości:

```bash
./vendor/bin/sail artisan db:seed
```

### 8. Sprawdź działanie aplikacji

```bash
curl -i http://localhost:8000/api/v1/health
```

Oczekiwany kod odpowiedzi:

```text
HTTP 200
```

Przykładowa odpowiedź:

```json
{
    "status": "ok",
    "timestamp": "2026-12-13T10:00:00Z"
}
```

Wartość `timestamp` generowana jest dynamicznie.

Endpoint kontrolny potwierdza dostępność aplikacji HTTP.
Połączenie z PostgreSQL można dodatkowo sprawdzić
za pomocą `artisan migrate:status`.

## Dostęp po uruchomieniu

Przy konfiguracji `APP_PORT=8000`:

| Element | Adres |
|---|---|
| Aplikacja Laravel | http://localhost:8000 |
| Laravel Health | http://localhost:8000/up |
| REST API Health | http://localhost:8000/api/v1/health |
| Swagger UI | http://localhost:8000/docs |
| OpenAPI YAML | http://localhost:8000/docs/openapi.yaml |
| PostgreSQL z hosta | `localhost:5432` |
| PostgreSQL z kontenera Laravel | `pgsql:5432` |

### Panel administracyjny

Planowany adres panelu po zakończeniu konfiguracji Filament:

```text
http://localhost:8000/admin
```

Pakiet Filament znajduje się w zależnościach projektu.
Dostępność panelu zależy od konfiguracji jego providera,
tras i uprawnień administratora.

Po skonfigurowaniu panelu konto administratora będzie można
utworzyć za pomocą polecenia:

```bash
./vendor/bin/sail artisan make:filament-user
```

Dane administratora nie mogą znajdować się w repozytorium.

## Dokumentacja REST API

Kontrakt API znajduje się w pliku:

[docs/openapi.yaml](docs/openapi.yaml)

Interaktywna dokumentacja Swagger UI dostępna jest lokalnie:

```text
http://localhost:8000/docs
```

### Konwencje API

| Element | Format |
|---|---|
| Prefiks API | `/api/v1` |
| Format danych | JSON |
| Specyfikacja | OpenAPI 3.0.3 |
| Data i czas | ISO 8601 UTC |
| Dystans | Metry |
| Czas trwania | Sekundy |
| Współrzędne | WGS84 |
| Uwierzytelnianie docelowe | Bearer Token, Laravel Sanctum |

### Lista zarejestrowanych endpointów

```bash
./vendor/bin/sail artisan route:list --path=api
```

### Aktualizacja dokumentacji

Zmiany kontraktu API powinny być uwzględniane w pliku
`docs/openapi.yaml` w tym samym pull requeście co implementacja.

Dotyczy to w szczególności:

- nowych endpointów,
- zmian parametrów,
- struktur żądań i odpowiedzi,
- reguł walidacji,
- kodów odpowiedzi HTTP,
- uwierzytelniania i autoryzacji.

## Przydatne polecenia Docker i Laravel Sail

Wszystkie polecenia wykonuj w katalogu głównym repozytorium.

### Uruchomienie istniejącego środowiska

```bash
./vendor/bin/sail up -d
```

### Ponowne zbudowanie obrazów

```bash
./vendor/bin/sail build
```

### Zatrzymanie usług

```bash
./vendor/bin/sail down
```

### Stan kontenerów

```bash
./vendor/bin/sail ps
```

### Logi wszystkich usług

```bash
./vendor/bin/sail logs -f
```

### Logi aplikacji Laravel

```bash
./vendor/bin/sail logs -f laravel.test
```

### Logi PostgreSQL

```bash
./vendor/bin/sail logs -f pgsql
```

### Terminal kontenera aplikacji

```bash
./vendor/bin/sail shell
```

### Lista poleceń Artisan

```bash
./vendor/bin/sail artisan list
```

### Czyszczenie pamięci podręcznej

```bash
./vendor/bin/sail artisan optimize:clear
```

### Instalacja zależności po pobraniu zmian

```bash
./vendor/bin/sail composer install
./vendor/bin/sail artisan migrate
./vendor/bin/sail artisan optimize:clear
```

> [!WARNING]
> Polecenie `docker compose down -v` usuwa również nazwane
> wolumeny projektu, co może prowadzić do utraty danych PostgreSQL.
> Do standardowego zatrzymywania środowiska używaj
> `./vendor/bin/sail down`.

## Testy i kontrola jakości

### Laravel Pint

Sprawdzenie formatowania:

```bash
./vendor/bin/sail pint --test
```

Automatyczne formatowanie:

```bash
./vendor/bin/sail pint
```

### PHPUnit

Uruchomienie wszystkich testów:

```bash
./vendor/bin/sail artisan test
```

Uruchomienie wybranego testu:

```bash
./vendor/bin/sail artisan test --filter=HealthTest
```

Konfiguracja `phpunit.xml` wykorzystuje bazę PostgreSQL
o nazwie `testing`.

Przed wykonaniem testów bazodanowych upewnij się,
że baza testowa jest odseparowana od danych użytkowników.

### Walidacja OpenAPI

Przy użyciu Node.js 22 i npm:

```bash
npx --yes @redocly/cli lint docs/openapi.yaml
```

### Budowanie obrazu Docker

```bash
docker build -t milesaway-api:ci .
```

Polecenie sprawdza możliwość zbudowania obrazu
na podstawie głównego pliku `Dockerfile`.

Lokalne środowisko deweloperskie wykorzystuje
osobną konfigurację Laravel Sail.

## GitHub Actions

Konfiguracja Continuous Integration znajduje się w:

[.github/workflows/ci.yml](.github/workflows/ci.yml)

Workflow backendu wykonuje:

- przygotowanie środowiska PHP 8.4,
- uruchomienie PostgreSQL 18,
- instalację zależności Composer,
- generowanie klucza aplikacji,
- kontrolę formatowania Laravel Pint,
- migracje testowej bazy danych,
- testy PHPUnit,
- walidację OpenAPI,
- budowanie obrazu Docker.

Kontrole uruchamiane są dla pull requestów do `main`
oraz po wypchnięciu zmian na `main`.

Wyniki dostępne są w zakładce
[Actions](https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api/actions).

## Rozwiązywanie problemów

| Problem | Rozwiązanie |
|---|---|
| Brak `vendor/bin/sail` | Wykonaj instalację Composer z użyciem kontenera tymczasowego |
| Docker daemon unavailable | Uruchom Docker Desktop lub usługę Docker |
| Port 8000 jest zajęty | Zmień `APP_PORT` i `APP_URL` |
| Port 5432 jest zajęty | Zmień `FORWARD_DB_PORT` |
| Connection refused | Sprawdź stan `pgsql` i wartość `DB_HOST` |
| Password authentication failed | Zweryfikuj dane PostgreSQL oraz konfigurację istniejącego wolumenu |
| No application encryption key | Wygeneruj `APP_KEY` |
| Brak tabel w bazie | Uruchom migracje |
| Nieaktualna konfiguracja | Wykonaj `artisan optimize:clear` |
| Endpoint zwraca 404 | Sprawdź `artisan route:list` |

Zmiana hasła w `.env` nie aktualizuje automatycznie
hasła użytkownika istniejącej bazy PostgreSQL.

## Bezpieczeństwo

- Nie umieszczaj plików `.env` w repozytorium.
- Generuj `APP_KEY` osobno dla każdego środowiska.
- Nie udostępniaj rzeczywistych haseł i tokenów.
- Nie przechowuj prywatnych kluczy usług GIS w aplikacji mobilnej.
- Nie wykorzystuj danych produkcyjnych podczas testów.
- Nie udostępniaj publicznie środowiska deweloperskiego.
- Ogranicz dostęp sieciowy do PostgreSQL.
- W środowisku produkcyjnym wykorzystuj HTTPS.
- W środowisku produkcyjnym ustaw `APP_DEBUG=false`.

## Dokumentacja projektu

| Dokument | Przeznaczenie |
|---|---|
| [OpenAPI](docs/openapi.yaml) | Kontrakt REST API |
| [Instrukcja uruchomienia](docs/SETUP.md) | Uruchomienie backendu i aplikacji mobilnej |
| [Sprawozdanie](docs/report/README.md) | Dokumentacja i kompilacja LaTeX |
| [GitHub Issues](https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api/issues) | Zadania projektowe |

## Sprawozdanie

Źródła sprawozdania projektu przechowywane są w katalogu:

```text
docs/report/
```

Główny plik dokumentu:

```text
docs/report/main.tex
```

Kompilacja lokalna:

```bash
cd docs/report
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Automatyczna kompilacja PDF realizowana jest przez workflow
[LaTeX Report](.github/workflows/report.yml).

Planowane rozdziały obejmują między innymi:

- architekturę systemu,
- implementację REST API,
- projekt bazy danych,
- aplikację mobilną,
- wdrożenie na VPS,
- panel administracyjny Filament,
- bezpieczeństwo,
- testowanie i Continuous Integration.
