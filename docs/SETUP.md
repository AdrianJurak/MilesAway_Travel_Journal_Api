# Uruchomienie projektu MilesAway

Dokument opisuje przygotowanie środowiska deweloperskiego,
uruchomienie backendu, aplikacji mobilnej oraz wykonanie
podstawowych testów i kontroli jakości.

Instrukcja zakłada rozpoczęcie pracy od czystego checkoutu
obu repozytoriów.

## Spis treści

1. [Repozytoria](#1-repozytoria)
2. [Stan implementacji](#2-stan-implementacji)
3. [Wymagania środowiskowe](#3-wymagania-środowiskowe)
4. [Pobranie projektu](#4-pobranie-projektu)
5. [Uruchomienie backendu](#5-uruchomienie-backendu)
6. [Weryfikacja backendu](#6-weryfikacja-backendu)
7. [Uruchomienie aplikacji mobilnej](#7-uruchomienie-aplikacji-mobilnej)
8. [Konfiguracja API](#8-konfiguracja-api)
9. [Testy i kontrola jakości](#9-testy-i-kontrola-jakości)
10. [Zarządzanie środowiskiem](#10-zarządzanie-środowiskiem)
11. [Rozwiązywanie problemów](#11-rozwiązywanie-problemów)
12. [Bezpieczeństwo konfiguracji](#12-bezpieczeństwo-konfiguracji)
13. [Weryfikacja uruchomienia](#13-weryfikacja-uruchomienia)
14. [Sprawozdanie](#14-sprawozdanie)

## 1. Repozytoria

Projekt MilesAway składa się z dwóch repozytoriów.

| Repozytorium | Odpowiedzialność |
|---|---|
| [MilesAway](https://github.com/Amadeuszzyla/MilesAway) | Aplikacja mobilna Flutter |
| [MilesAway_Travel_Journal_Api](https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api) | REST API, baza danych, panel administracyjny i dokumentacja |

Zalecana lokalna struktura katalogów:

```text
MilesAway-Project/
├── MilesAway/
│   └── mobile/
└── MilesAway_Travel_Journal_Api/
```

Każde repozytorium posiada własną historię Git,
zależności oraz konfigurację CI.

## 2. Stan implementacji

Stan odpowiada etapowi realizacji PR-7.

### Zaimplementowane

- [x] Szkielet aplikacji Laravel.
- [x] Środowisko Docker wykorzystujące Laravel Sail.
- [x] Konfiguracja PostgreSQL.
- [x] Endpoint kontrolny GET /api/v1/health.
- [x] Dokumentacja OpenAPI.
- [x] Interfejs Swagger UI.
- [x] Podstawowa struktura aplikacji Flutter.
- [x] Motyw graficzny MilesAway.
- [x] Nawigacja pomiędzy ekranami aplikacji.
- [x] Automatyczne kontrole jakości backendu.
- [x] Automatyczne kontrole jakości aplikacji mobilnej.

### Planowane lub wymagające dalszej implementacji

- [ ] Integracja klienta HTTP Flutter z API.
- [ ] Rejestracja i uwierzytelnianie użytkowników.
- [ ] Zarządzanie profilami użytkowników.
- [ ] Zarządzanie podróżami.
- [ ] Integracja z usługami mapowymi.
- [ ] Obliczanie statystyk podróży.
- [ ] Obsługa publicznych profili.
- [ ] Kompletny panel administracyjny Filament.
- [ ] Dokumentacja wdrożenia na VPS.

Obecność ekranu aplikacji, zainstalowanego pakietu lub
operacji w specyfikacji OpenAPI nie oznacza ukończenia
powiązanej funkcjonalności.

## 3. Wymagania środowiskowe

### Backend

| Narzędzie | Wersja lub wymaganie |
|---|---|
| Git | Aktualna wersja |
| Docker Engine lub Docker Desktop | Z obsługą kontenerów Linux |
| Docker Compose | v2 |
| Laravel | ^13.17 |
| PHP | ^8.3, środowisko Sail 8.5 |
| PostgreSQL | 18 |
| Laravel Sail | ^1.69 |
| Laravel Sanctum | ^4.0 |
| Laravel Filament | ^5.11 |

PHP, Composer i PostgreSQL mogą działać w kontenerach.
Nie wymagają osobnej instalacji na komputerze.

Do lokalnej walidacji OpenAPI przyda się Node.js 22 z npm.

### Aplikacja mobilna

| Narzędzie | Wersja lub wymaganie |
|---|---|
| Flutter SDK | 3.47.9, zgodnie z CI |
| Dart SDK | ^3.13.7 |
| Android Studio | Z Android SDK |
| Android SDK Platform-Tools | Wymagane do obsługi ADB |
| Android Emulator | Opcjonalnie przy użyciu telefonu |
| Git | Aktualna wersja |

### Windows

W przypadku systemu Windows zalecane jest użycie:

- Docker Desktop z obsługą WSL 2,
- terminala WSL 2 do pracy z Laravel Sail,
- Flutter SDK i Android Studio zainstalowanych w Windows.

Polecenia backendu przedstawione w instrukcji wykorzystują Bash.

Polecenia Fluttera można wykonywać również w PowerShell.

### Sprawdzenie środowiska

Backend:

```bash
git --version
docker --version
docker compose version
docker info
```

Aplikacja mobilna:

```bash
flutter --version
dart --version
flutter doctor -v
```

Przed uruchomieniem aplikacji rozwiąż problemy zgłoszone
przez Flutter Doctor dotyczące Android toolchain.

## 4. Pobranie projektu

Utwórz katalog roboczy:

```bash
mkdir MilesAway-Project
cd MilesAway-Project
```

Pobierz oba repozytoria:

```bash
git clone https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api.git
```

```bash
git clone https://github.com/Amadeuszzyla/MilesAway.git
```

W przypadku korzystania z WSL i Fluttera zainstalowanego
w Windows repozytoria można przechowywać w osobnych
katalogach odpowiednich dla każdego środowiska.

## 5. Uruchomienie backendu

Wszystkie polecenia w tej sekcji wykonuj w katalogu
repozytorium backendu.

```bash
cd MilesAway_Travel_Journal_Api
```

### 5.1. Przygotowanie konfiguracji

Przy pierwszym uruchomieniu utwórz lokalny plik `.env`.

```bash
cp .env.example .env
```

Otwórz `.env` w edytorze tekstu.

Uzupełnij lub odkomentuj poniższe zmienne.
Nie pozostawiaj kilku aktywnych definicji tej samej zmiennej.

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
DB_PASSWORD=WPISZ_WLASNE_LOKALNE_HASLO

FORWARD_DB_PORT=5432
```

Zastąp `WPISZ_WLASNE_LOKALNE_HASLO` własnym hasłem
przeznaczonym wyłącznie do lokalnego środowiska.

Opcjonalnie wygeneruj losowe hasło:

```bash
openssl rand -hex 24
```

Wynik wklej do zmiennej `DB_PASSWORD`.

Pozostałe ustawienia pozostaw zgodne z `.env.example`.

| Zmienna | Znaczenie |
|---|---|
| APP_URL | Adres aplikacji Laravel |
| APP_PORT | Port HTTP udostępniony na komputerze |
| APP_KEY | Klucz generowany przez Laravel |
| DB_HOST | Nazwa usługi PostgreSQL w Docker Compose |
| DB_PORT | Wewnętrzny port PostgreSQL |
| DB_DATABASE | Nazwa lokalnej bazy danych |
| DB_USERNAME | Użytkownik PostgreSQL |
| DB_PASSWORD | Lokalne hasło do bazy |
| FORWARD_DB_PORT | Port PostgreSQL udostępniony na komputerze |

`APP_URL` nie zmienia automatycznie portu Docker Compose.
Za mapowanie portu odpowiada `APP_PORT`.

### 5.2. Instalacja zależności Composer

Laravel Sail wymaga zależności znajdujących się
w katalogu `vendor/`.

Przy pierwszym uruchomieniu zainstaluj je za pomocą
tymczasowego kontenera:

```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php84-composer:latest \
    composer install --ignore-platform-reqs --no-scripts
```

Pominięcie wymagań platformy dotyczy wyłącznie
wstępnej instalacji zależności potrzebnych do uruchomienia Sail.

Po uruchomieniu właściwego kontenera aplikacji zależności
zostaną ponownie sprawdzone.

### 5.3. Uruchomienie kontenerów

```bash
./vendor/bin/sail up -d --build
```

Pierwsze uruchomienie może potrwać kilka minut
ze względu na pobieranie i budowanie obrazów.

Sprawdź stan usług:

```bash
./vendor/bin/sail ps
```

Oczekiwane usługi:

| Usługa | Przeznaczenie |
|---|---|
| laravel.test | Aplikacja Laravel i środowisko PHP |
| pgsql | Baza danych PostgreSQL |

Poczekaj, aż PostgreSQL osiągnie stan `healthy`.

### 5.4. Sprawdzenie zależności

```bash
./vendor/bin/sail composer install
./vendor/bin/sail composer check-platform-reqs
```

### 5.5. Wygenerowanie klucza aplikacji

Jeżeli `APP_KEY` jest pusty:

```bash
./vendor/bin/sail artisan key:generate
```

Wyczyść pamięć podręczną konfiguracji:

```bash
./vendor/bin/sail artisan config:clear
```

Nie generuj ponownie istniejącego klucza przy każdym
uruchomieniu aplikacji.

### 5.6. Migracje bazy danych

```bash
./vendor/bin/sail artisan migrate
```

Sprawdź stan migracji:

```bash
./vendor/bin/sail artisan migrate:status
```

Wszystkie wymagane migracje powinny mieć status `Ran`.

## 6. Weryfikacja backendu

### Dostępne adresy

Przy konfiguracji `APP_PORT=8000`:

| Element | Adres |
|---|---|
| Laravel | http://localhost:8000 |
| Laravel Health | http://localhost:8000/up |
| API Health | http://localhost:8000/api/v1/health |
| Swagger UI | http://localhost:8000/docs |
| OpenAPI YAML | http://localhost:8000/docs/openapi.yaml |

### Sprawdzenie API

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

Wartość `timestamp` jest generowana dynamicznie.

Endpoint potwierdza dostępność aplikacji HTTP.
Stan połączenia z bazą danych należy sprawdzić osobno,
np. przez `artisan migrate:status`.

### Lista dostępnych endpointów

```bash
./vendor/bin/sail artisan route:list --path=api
```

### Dokumentacja API

Źródłem kontraktu API jest:

```text
docs/openapi.yaml
```

Interaktywną dokumentację można otworzyć pod adresem:

```text
http://localhost:8000/docs
```

Specyfikacja zawiera również operacje przewidziane
do implementacji w kolejnych etapach projektu.

## 7. Uruchomienie aplikacji mobilnej

Otwórz osobny terminal.

Przejdź do katalogu aplikacji Flutter.

Z katalogu `MilesAway-Project`:

```bash
cd MilesAway/mobile
```

Katalog roboczy powinien zawierać `pubspec.yaml`.

### 7.1. Przygotowanie Fluttera

```bash
flutter doctor -v
```

Jeżeli wymagane jest zaakceptowanie licencji Android SDK:

```bash
flutter doctor --android-licenses
```

Pobierz zależności:

```bash
flutter pub get
```

### 7.2. Uruchomienie na emulatorze Android

1. Uruchom Android Studio.
2. Otwórz Device Manager.
3. Wybierz Create Virtual Device.
4. Wybierz model urządzenia.
5. Pobierz zgodny obraz systemu Android.
6. Zakończ konfigurację emulatora.
7. Uruchom utworzone urządzenie.

Dostępne emulatory można wyświetlić poleceniem:

```bash
flutter emulators
```

Emulator można również uruchomić z terminala:

```bash
flutter emulators --launch ID_EMULATORA
```

Sprawdź dostępne urządzenia:

```bash
flutter devices
```

Uruchom aplikację:

```bash
flutter run
```

Jeżeli dostępnych jest kilka urządzeń:

```bash
flutter run -d ID_URZADZENIA
```

Przykład:

```bash
flutter run -d emulator-5554
```

### 7.3. Uruchomienie na fizycznym telefonie

1. Otwórz ustawienia telefonu.
2. Przejdź do informacji o urządzeniu.
3. Naciśnij siedem razy numer kompilacji,
   aby aktywować opcje programistyczne.
4. Włącz debugowanie USB.
5. Podłącz telefon przewodem obsługującym transmisję danych.
6. Zaakceptuj połączenie z zaufanym komputerem.
7. Sprawdź dostępność urządzenia.

```bash
adb devices
```

```bash
flutter devices
```

Uruchom aplikację:

```bash
flutter run -d ID_URZADZENIA
```

Po zakończeniu pracy można wyłączyć debugowanie USB.

### 7.4. Oczekiwany rezultat

Po uruchomieniu aplikacji powinien pojawić się
interfejs MilesAway z dolnym paskiem nawigacyjnym.

Dostępne sekcje:

- Podróże,
- Mapa,
- Statystyki,
- Profil,
- Konto.

Na obecnym etapie część ekranów przedstawia
interfejs przygotowany do dalszej implementacji.

## 8. Konfiguracja API

### 8.1. Adres backendu

Adres API zależy od środowiska, w którym działa aplikacja.

| Środowisko | Bazowy adres API |
|---|---|
| Komputer deweloperski | `http://localhost:8000/api/v1` |
| Emulator Android Studio | `http://10.0.2.2:8000/api/v1` |
| Telefon przez ADB Reverse | `http://127.0.0.1:8000/api/v1` |
| Telefon w sieci lokalnej | `http://IP_KOMPUTERA:8000/api/v1` |
| VPS | `https://DOMENA_API/api/v1` |

Adres `localhost` na telefonie lub emulatorze
odnosi się do tego urządzenia.

### 8.2. Emulator Android

Uruchom przeglądarkę na emulatorze i otwórz:

```text
http://10.0.2.2:8000/api/v1/health
```

Oczekiwany rezultat to odpowiedź JSON zawierająca
`"status": "ok"`.

### 8.3. Telefon przez USB

Przy włączonym debugowaniu USB wykonaj:

```bash
adb reverse tcp:8000 tcp:8000
```

Sprawdź aktywne przekierowania:

```bash
adb reverse --list
```

W przeglądarce telefonu otwórz:

```text
http://127.0.0.1:8000/api/v1/health
```

Po zakończeniu pracy usuń przekierowanie:

```bash
adb reverse --remove tcp:8000
```

### 8.4. Telefon przez Wi-Fi

Telefon i komputer muszą znajdować się
w tej samej zaufanej sieci lokalnej.

Sprawdź adres IPv4 komputera.

Windows:

```powershell
ipconfig
```

Linux:

```bash
ip addr
```

Przykładowy adres komputera:

```text
192.168.1.100
```

Otwórz w przeglądarce telefonu:

```text
http://192.168.1.100:8000/api/v1/health
```

Upewnij się, że zapora sieciowa umożliwia połączenie
z portem aplikacji z zaufanej sieci lokalnej.

Nie udostępniaj portu PostgreSQL na potrzeby aplikacji mobilnej.

### 8.5. Docelowa konfiguracja klienta Flutter

Status: planowana integracja.

Proponowany sposób przekazywania adresu API
wykorzystuje parametr `--dart-define`.

Emulator:

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
```

Telefon przez ADB Reverse:

```bash
flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8000/api/v1
```

Telefon przez Wi-Fi:

```bash
flutter run --dart-define=API_BASE_URL=http://192.168.1.100:8000/api/v1
```

Obsługa tej konfiguracji wymaga odczytania wartości
`API_BASE_URL` w kodzie aplikacji Flutter.

Samo przekazanie parametru nie powoduje nawiązania
połączenia z API.

Aktualnie dostępność backendu z urządzenia
weryfikujemy za pomocą przeglądarki.

Przy implementacji klienta HTTP należy uwzględnić
ograniczenia Androida dotyczące nieszyfrowanych połączeń.
Ewentualne wyjątki HTTP powinny dotyczyć wyłącznie
środowiska deweloperskiego.

## 9. Testy i kontrola jakości

### 9.1. Backend

Wykonuj z katalogu `MilesAway_Travel_Journal_Api`.

#### Kontrola formatowania

```bash
./vendor/bin/sail pint --test
```

#### Automatyczne formatowanie

```bash
./vendor/bin/sail pint
```

#### Testy PHPUnit

```bash
./vendor/bin/sail artisan test
```

Konfiguracja `phpunit.xml` wskazuje osobną bazę `testing`.

Przed wykonaniem testów bazodanowych upewnij się,
że baza testowa istnieje i jest odseparowana
od danych użytkowników.

#### Walidacja OpenAPI

Przy użyciu Node.js 22:

```bash
npx --yes @redocly/cli lint docs/openapi.yaml
```

#### Sprawdzenie budowania obrazu

```bash
docker build -t milesaway-api:ci .
```

### 9.2. Flutter

Wykonuj z katalogu `MilesAway/mobile`.

#### Pobranie zależności

```bash
flutter pub get
```

#### Kontrola formatowania

```bash
dart format --output=none --set-exit-if-changed lib test
```

#### Automatyczne formatowanie

```bash
dart format lib test
```

#### Analiza statyczna

```bash
flutter analyze
```

#### Testy

```bash
flutter test
```

#### Budowanie aplikacji Android

```bash
flutter build apk --debug
```

Wygenerowany plik APK:

```text
build/app/outputs/flutter-apk/app-debug.apk
```

### 9.3. GitHub Actions

Projekt wykorzystuje niezależne workflow CI.

| Repozytorium | Workflow | Zakres |
|---|---|---|
| Backend | ci.yml | Pint, PHPUnit, OpenAPI, Docker build |
| Flutter | flutter-ci.yml | Formatowanie, analiza, testy, APK |
| Backend | report.yml | Kompilacja sprawozdania LaTeX do PDF w ramach PR-7 |

Wyniki kontroli znajdują się w zakładce Actions
odpowiedniego repozytorium.

## 10. Zarządzanie środowiskiem

### Uruchomienie istniejącego środowiska

```bash
./vendor/bin/sail up -d
```

### Zatrzymanie środowiska

```bash
./vendor/bin/sail down
```

### Stan kontenerów

```bash
./vendor/bin/sail ps
```

### Logi aplikacji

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

### Aktualizacja zależności po pobraniu zmian

Backend:

```bash
./vendor/bin/sail composer install
./vendor/bin/sail artisan migrate
./vendor/bin/sail artisan optimize:clear
```

Flutter:

```bash
flutter pub get
```

Nie używaj `docker compose down -v`, jeżeli chcesz
zachować dane zapisane w wolumenach Docker.

## 11. Rozwiązywanie problemów

| Problem | Rozwiązanie |
|---|---|
| Brak `vendor/bin/sail` | Wykonaj instalację Composer z punktu 5.2 |
| Docker daemon unavailable | Uruchom Docker Desktop lub usługę Docker |
| Port 8000 jest zajęty | Zmień APP_PORT i APP_URL oraz adresy używane na urządzeniu |
| Port 5432 jest zajęty | Zmień FORWARD_DB_PORT, pozostaw DB_PORT=5432 |
| Connection refused do PostgreSQL | Sprawdź stan pgsql i wartość DB_HOST |
| Password authentication failed | Sprawdź dane DB_* i dane użyte przy inicjalizacji wolumenu |
| No application encryption key | Wygeneruj APP_KEY |
| Brak tabel w bazie | Uruchom migracje |
| Flutter nie wykrywa telefonu | Sprawdź debugowanie USB, sterowniki i adb devices |
| Emulator nie widzi localhost | Użyj 10.0.2.2 |
| Telefon nie widzi backendu | Sprawdź ADB Reverse lub adres IP i zaporę |
| Brak pubspec.yaml | Przejdź do katalogu mobile/ |
| Niezgodna wersja Dart | Sprawdź wersję Flutter SDK i wymagania pubspec.yaml |
| Endpoint zwraca 404 | Sprawdź artisan route:list i stan implementacji |

Zmiana hasła w `.env` nie aktualizuje automatycznie
hasła użytkownika istniejącej bazy PostgreSQL.

Nie usuwaj wolumenu z danymi bez wcześniejszego
zabezpieczenia jego zawartości.

## 12. Bezpieczeństwo konfiguracji

- Nie commituj plików `.env`.
- Nie umieszczaj rzeczywistych haseł w dokumentacji.
- Generuj APP_KEY lokalnie.
- Nie udostępniaj tokenów uwierzytelniających.
- Nie przechowuj prywatnych kluczy API w aplikacji mobilnej.
- Nie używaj danych produkcyjnych podczas testów.
- Nie udostępniaj środowiska deweloperskiego publicznie.
- W środowisku produkcyjnym korzystaj z HTTPS.
- Na środowisku produkcyjnym ustaw APP_DEBUG=false.

Parametry przekazywane przez `--dart-define`
mogą zostać odczytane z aplikacji i nie powinny
zawierać sekretów.

## 13. Weryfikacja uruchomienia

Weryfikację powinna przeprowadzić druga osoba z zespołu,
korzystając z czystego checkoutu i niniejszej instrukcji.

### Backend

- [ ] Sklonowano repozytorium.
- [ ] Utworzono lokalny plik `.env`.
- [ ] Zainstalowano zależności Composer.
- [ ] Uruchomiono kontenery.
- [ ] PostgreSQL osiągnął stan healthy.
- [ ] Wygenerowano APP_KEY.
- [ ] Wykonano migracje.
- [ ] Endpoint health zwraca HTTP 200.
- [ ] Swagger UI wyświetla dokumentację.
- [ ] Testy PHPUnit zakończyły się powodzeniem.
- [ ] Laravel Pint nie zgłasza błędów.
- [ ] Walidacja OpenAPI zakończyła się powodzeniem.

### Aplikacja mobilna

- [ ] Sklonowano repozytorium.
- [ ] Flutter Doctor potwierdził gotowość Android toolchain.
- [ ] Pobrano zależności.
- [ ] Uruchomiono emulator lub podłączono telefon.
- [ ] Uruchomiono aplikację.
- [ ] Sprawdzono nawigację pomiędzy ekranami.
- [ ] Sprawdzono dostępność API z przeglądarki urządzenia.
- [ ] Flutter Analyze zakończył się powodzeniem.
- [ ] Testy Flutter zakończyły się powodzeniem.
- [ ] Zbudowano debug APK.

### Wynik weryfikacji

| Pole | Wartość |
|---|---|
| Osoba weryfikująca | |
| Data | |
| System operacyjny | |
| Commit backendu | |
| Commit aplikacji mobilnej | |
| Wersja Flutter | |
| Emulator lub telefon | |
| Wynik | |
| Uwagi | |

Identyfikator aktualnego commita można odczytać poleceniem:

```bash
git rev-parse --short HEAD
```

## 14. Sprawozdanie

Źródła sprawozdania znajdują się w katalogu:

```text
docs/report/
```

Instrukcja kompilacji:

[Sprawozdanie LaTeX](report/README.md)
