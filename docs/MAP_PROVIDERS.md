# MilesAway — wybór usług mapowych i wyniki prób

[PR-5 · zadanie #6](https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api/issues/6) · [Reguły domeny #4](https://github.com/AdrianJurak/MilesAway_Travel_Journal_Api/issues/4) · [Wymagania aplikacji mobilnej](https://github.com/Amadeuszzyla/MilesAway/blob/main/README.md)

**Właściciel:** @Amadeuszzyla  
**Próby:** 10–13 grudnia 2026 r. · **Weryfikacja źródeł:** 13 grudnia 2026 r.

## 1. Decyzja dla projektu studenckiego

Do demonstracji wybieramy **OpenStreetMap Standard, publiczny Nominatim, OSRM Demo oraz Natural Earth**. Podczas prób koszt dostępu do tych usług i danych wyniósł **0 zł**. Żaden z czterech wybranych dostawców nie wymagał rejestracji, karty płatniczej ani klucza API. Zakładamy niewielki ruch, dostęp do internetu i użytek niekomercyjny. Koszt własnej infrastruktury i transmisji danych pozostaje poza tym zestawieniem.

| Funkcja | Wybór | Uzasadnienie |
|---|---|---|
| Podkład mapy | OpenStreetMap Standard | Gotowe kafelki rastrowe XYZ pozwalają wyświetlić mapę i nałożyć punkty oraz linie transportu. |
| Wyszukanie miejsca i rozpoznanie kraju | Nominatim | Operacje wyszukiwania po nazwie i odwrotnego geokodowania zwracają dane adresowe oraz kod kraju. |
| Trasa samochodowa | OSRM Demo, profil `driving` | Wynik zawiera przebieg po drogach, długość w metrach i przesunięcie każdej pinezki do drogi. |
| Granice państw | Natural Earth Admin 0 – Countries, skala 1:10 000 000, wersja 5.1.1 | Wieloczęściowe poligony obejmują wyspy. Zbiór można przetworzyć i dostarczyć lokalnie z aplikacją. |

## 2. Wynik działania programu

### Lubin–Legnica · 13.12.2026

![Zrzut ekranu z programu MilesAway z trasą samochodową z Lubina do Legnicy](./lubin-legnica.png)

*Rys. 1. Widok lokalnego demonstratora MilesAway. Podkład [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright), trasa OSRM, prezentacja [Leaflet 1.9.4](https://leafletjs.com/). [Popraw mapę](https://www.openstreetmap.org/fixthemap).*

W demonstratorze wybrano Lubin jako punkt początkowy i Legnicę jako punkt końcowy. Długość trasy samochodowej wyniosła **27,95 km**. Odległość od wybranej lokalizacji do punktu na drodze wyniosła **25 m** w Lubinie i **31 m** w Legnicy.

Lokalny serwer w Pythonie przekazywał zatwierdzone wyszukiwania do Nominatim, a współrzędne odcinka samochodowego do `router.project-osrm.org`. Przeglądarka pobierała kafelki z `tile.openstreetmap.org` i wyświetlała wynik w Leaflet. W tej próbie nie wykorzystywano openrouteservice ani konta HeiGIT.

### Palermo i wyspy włoskie · 10.12.2026, powtórzenie 12.12.2026

Odrębna próba objęła odwrotne geokodowanie, granice i renderowanie. Wyniki dotyczą wskazanych współrzędnych. Po aktualizacji danych drogowych przebieg może się zmienić.

| Sprawdzenie | Wynik |
|---|---|
| Wyszukanie Palermo | Palermo, Sycylia, Włochy. Współrzędne 38,1112268° N, 13,3524434° E. |
| Odwrotne geokodowanie pinezki 38,1157° N, 13,3614° E | Palermo, kraj `IT`. Położenie pinezki zachowujemy niezależnie od współrzędnych środka miasta. |
| Trasa do 37,9833° N, 13,5833° E | 28 813,9 m. Geometria GeoJSON typu `LineString` zawierała 660 współrzędnych. |
| Dopasowanie do drogi | Początek przesunięty o 4,1 m, koniec o 1 460,0 m. Przy tak dużym przesunięciu użytkownik powinien móc poprawić pinezkę przed zatwierdzeniem dystansu. |
| Granice Włoch | Punkty na Sycylii (37,5° N, 14° E) i Sardynii (40° N, 9° E) należały do geometrii Włoch. Punkt na morzu (38,5° N, 12° E) znajdował się poza nią. |
| Renderowanie | Na kafelek OSM nałożono linię drogową i obrys Sycylii. W widoku całego kraju zachowano obie wyspy. |

![Wynik próby granic Włoch, Sycylii i Sardynii oraz geometria trasy z Palermo](./palermo.png)

*Rys. 2. Wynik próby geometrii. Po lewej granice Natural Earth, po prawej powiększony przebieg OSRM. [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [Popraw mapę](https://www.openstreetmap.org/fixthemap).*

## 3. Porównanie usług i warunki korzystania

Dla każdej funkcji porównano dwa rozwiązania. Pierwszeństwo mają usługi dostępne bez kosztów, zakładania konta i utrzymywania dodatkowych serwerów. Pogrubienie wskazuje wybór do demonstracji.

| Funkcja | Rozwiązanie | Koszt, dostęp i limit | Powód wyboru lub odrzucenia |
|---|---|---|---|
| Kafelki | **[OSM Standard](https://operations.osmfoundation.org/policies/tiles/)** | Bez opłat i klucza. Brak gwarantowanej kwoty i SLA. | Gotowy raster wystarcza do wyświetlenia punktów i linii w demonstratorze. |
| Kafelki | [OpenFreeMap](https://openfreemap.org/) | Bez opłat, rejestracji, klucza i deklarowanych limitów wyświetleń lub zapytań. | Wektorowy podkład przyda się przy własnej stylizacji. Dostawca udostępnia też zbiory do hostowania. Wymaga atrybucji OpenFreeMap, OpenMapTiles i OpenStreetMap. |
| Wyszukiwanie i reverse | **[Nominatim publiczny](https://operations.osmfoundation.org/policies/nominatim/)** | Bez opłat i klucza. Maks. 1 żądanie/s łącznie dla całej aplikacji. | Obsługuje wyszukiwanie na żądanie i rozpoznawanie kraju. Publiczne API zabrania autocomplete. |
| Wyszukiwanie i reverse | [Photon](https://github.com/komoot/photon#demo-server) | Publiczne demo bez klucza, tylko bardzo sporadyczne zapytania. | Silnik obsługuje podpowiedzi. Do częstszych wyszukiwań autorzy zalecają własną instancję, co wymaga utrzymania indeksu OSM. |
| Routing | **[OSRM Demo](https://github.com/Project-OSRM/osrm-backend/wiki/Demo-server)** | Bez opłat i klucza, do 1 żądania/s. Umiarkowany ruch niekomercyjny, brak SLA. | Pozwala uzyskać drogę i dystans bez zakładania konta. |
| Routing | [openrouteservice Directions — dostęp do API HeiGIT](https://api.heigit.org/) | Bezpłatny klucz Standard wymaga konta. Aktualnej kwoty Directions nie potwierdzono. | Wymaga rejestracji, dlatego nie wybrano go do demonstracji. |
| Granice | **[Natural Earth](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/)** | Bez opłat i konta. Po pobraniu brak limitu odczytu lokalnego. | Jeden globalny zbiór, możliwość trwałego zapisu i dystrybucji. |
| Granice | [geoBoundaries gbOpen](https://www.geoboundaries.org/) | Otwarte pliki, odczyt lokalny bez limitu zapytań. | Wymaga oznaczenia geoBoundaries i sprawdzenia warunków konkretnego zbioru, m.in. CC BY 4.0 lub ODbL. |

### Zasady dla wybranych dostawców

**Kafelki OSM.** Na mapie zachowujemy widoczny podpis [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Aplikacja natywna identyfikuje się przez `User-Agent`, a przeglądarka przekazuje prawidłowy `Referer`. Klient uwzględnia nagłówki cache HTTP. Jeżeli nie potrafi ich odczytać, przechowuje kafelki co najmniej 7 dni. Pobieranie całych regionów z wyprzedzeniem do pracy offline jest zabronione. [Zasady serwera kafelków](https://operations.osmfoundation.org/policies/tiles/).

**Nominatim.** Zapytanie wysyłamy po zatwierdzeniu wyszukiwania lub pinezki. Podczas pisania można filtrować własną historię lokalnie. Zakaz podpowiedzi przez publiczny endpoint obowiązuje także przy opóźnianiu zapytań. Wspólny limit obejmuje wyszukiwanie i reverse. Identyfikujemy aplikację, zachowujemy atrybucję OSM, wykorzystujemy cache i umożliwiamy zmianę serwera bez aktualizacji klienta. Do usługi nie przekazujemy danych osobowych, poufnych adresów ani opisów podróży. Wybrane miejsce zapisujemy ze źródłem i kodem kraju. Przy udostępnianiu pochodnej bazy trzeba uwzględnić warunki ODbL. [Polityka Nominatim](https://operations.osmfoundation.org/policies/nominatim/) · [Licencja OSM](https://www.openstreetmap.org/copyright).

**OSRM.** Obowiązuje osobny limit ruchu. Podajemy identyfikator aplikacji, źródło OSM i link „Popraw mapę”. Operator rejestruje zapytania i zabrania masowego pobierania danych. W demonstratorze obliczony odcinek pozostaje w pamięci widoku. Dostępne zasady nie rozstrzygają systematycznego archiwizowania odpowiedzi w dzienniku. **Trwały zapis geometrii OSRM Demo pozostaje wyłączony do potwierdzenia warunków przez operatora.** Jeśli potwierdzenia zabraknie, przed wdrożeniem historii tras trzeba ponownie wybrać rozwiązanie dla routingu. [Zasady OSRM Demo](https://github.com/Project-OSRM/osrm-backend/wiki/Demo-server) · [Informacje operatora FOSSGIS](https://routing.openstreetmap.de/about.html).

**Natural Earth.** Dane należą do domeny publicznej. Można je zapisywać, upraszczać i rozpowszechniać. Podpis źródła jest dobrowolny. Zbiór przedstawia zgeneralizowane granice faktycznej kontroli terytorium. Import musi zachować wszystkie części poligonów i ich otwory. Przy podświetlaniu Włoch kod `IT` odpowiada rekordowi `ADM0_A3=ITA`. [Warunki wykorzystania](https://www.naturalearthdata.com/about/terms-of-use/) · [Opis zbioru](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/).

## 4. Transport i statystyki

Każdy odcinek ma własny środek transportu. Samochód korzysta z dystansu drogowego OSRM. Trzy pozostałe tryby demonstrator oblicza lokalnie w Pythonie, bez dodatkowych usług.

| Transport | Sposób prezentacji | Dystans |
|---|---|---|
| Samochód | Linia po drogach | Długość trasy zwrócona przez OSRM |
| Samolot | Łuk wielkiego koła | Przybliżona długość krótszego łuku |
| Pociąg | Linia prosta między punktami | Odległość geograficzna bez odwzorowania torów |
| Inny | Linia prosta między punktami | Przybliżona odległość geograficzna |

W próbie obliczeniowej Warszawa–Nowy Jork dla tych samych współrzędnych trzy tryby przybliżone zwróciły po 6 853,94 km. Łuk lotniczy zawierał 98 punktów, a linie proste po dwa. Próba sprawdzała sposób rysowania połączenia. Nie weryfikowała istnienia połączenia kolejowego między tymi miastami.

Do statystyk odwiedzonych krajów wliczamy potwierdzone wizyty. Przebieg linii przez kraj oraz punkty `transit` i `shaping` nie zwiększają licznika. Sycylia i Sardynia liczą się łącznie jako jedno odwiedzone państwo.

## 5. Zachowanie przy limitach i awariach

W docelowej aplikacji Laravel powinien współdzielić ograniczniki ruchu między procesami, osobno dla Nominatim i OSRM. Demonstrator stosuje ograniczenia w jednym procesie. Poniższe reguły są wymaganiami dla implementacji mobilnej.

| Sytuacja | Oczekiwane zachowanie |
|---|---|
| HTTP 429 | Wstrzymać zapytania do danego dostawcy. Uwzględnić `Retry-After`, jeśli otrzymano ten nagłówek. Pokazać dozwolony wynik z cache lub komunikat o czasowym ograniczeniu. |
| Timeout, 5xx lub utrata sieci | Zachować formularz i potwierdzone punkty. Umożliwić ponowienie bez automatycznej pętli zapytań. |
| Brak wyniku geokodowania | Zachować nazwę i dostępne współrzędne. Oznaczyć punkt do uzupełnienia. Pominąć nieustalony kraj w liczniku. |
| Nie udało się wyznaczyć trasy drogowej | Zachować punkty i transport. Pokazać sumę znanych kilometrów z oznaczeniem „dystans niepełny”. Nie zastępować brakującego odcinka zerem ani prostą. |
| Podkład lub granice niedostępne | Utrzymać dostęp do listy miejsc i statystyk. Wykorzystać dozwolony cache kafelków lub ostatni poprawny zbiór granic. |

Próby potwierdzają działanie usług dla przedstawionych przypadków. Testy integracji Flutter–Laravel, równoczesnego ruchu wielu użytkowników i obsługi awarii na urządzeniu pozostają częścią implementacji.
