# Polityka prywatności — FindDroneID

**Wersja:** 0.20.0  
**Data:** 22.12.2026

Dokument dotyczy aplikacji FindDroneID 0.20.0 (pakiet `pl.finddroneid.finddroneid`),
w tym wersji zainstalowanej z Google Play. Wersja angielska: [PRIVACY.md](PRIVACY.md).

W skrócie: aplikacja nie ma kont użytkowników, reklam ani analityki. Wykryte
drony, nagrane sesje i ustawienia zostają wyłącznie na telefonie. Do internetu
wysyłane są wyłącznie żądania mapy.

## Jakie dane aplikacja przetwarza

| Dane | Skąd | Po co |
|---|---|---|
| Lokalizacja telefonu | systemowe usługi lokalizacji Androida: GPS, sieć, dostawca łączony „fused” (uprawnienie lokalizacji) | odległość do drona, położenie na mapie, porównanie odległości z siłą sygnału w ocenie wiarygodności (na telefonie) |
| Sygnały Bluetooth i Wi-Fi z otoczenia | skanowanie radiowe (uruchamiane przez użytkownika) | wykrywanie dronów (OpenDroneID, DJI DroneID, French DRI) oraz opcjonalne filtrowanie telefonów i innych urządzeń w pamięci bieżącej |
| Dane Remote ID | transmisja drona | numer seryjny, producent/model, pozycja i wysokość drona, pozycja i ID operatora |
| Nazwy i kolory nadane dronom | wpisuje użytkownik | oznaczanie dronów w tabeli i na mapie |
| Kierunek telefonu | czujnik obrotu (kompas), tylko przy otwartym oknie drona | strzałki wskazujące kierunek do drona i pilota; nie są zapisywane |

Dane Remote ID są z założenia nadawane publicznie (rozporządzenie UE 2019/945,
ASTM F3411, French DRI). Mogą jednak zawierać pozycję operatora, czyli osoby
fizycznej.

## Gdzie dane są przechowywane

- Sygnały, pozycje i ślady widoczne na żywo (w tym wykryte telefony i inne
  urządzenia po włączeniu odpowiednich filtrów) znajdują się wyłącznie w pamięci
  telefonu w czasie działania aplikacji. Po jej zamknięciu (lub po przycisku
  CLEAR) znikają.
- Sesja z włączonym nagrywaniem (uruchamiana z menu „Nagraj sesję” lub przy
  włączonym autostarcie) jest zapisywana w lokalnej bazie danych aplikacji
  (`sessions.db`): wykryte drony (numer seryjny, ID operatora, typ, nadana nazwa
  i kolor), adresy MAC ich nadajników, ślady lotów, pozycje operatorów, pozycje
  telefonu oraz zdarzenia. Pozostałe urządzenia (telefony, Wi-Fi, inne) są
  jedynie zliczane — ich adresy i nazwy nie są zapisywane. Surowe ramki Remote
  ID zapisywane są tylko wtedy, gdy ta opcja jest włączona w ustawieniach.
- Zapisane sesje starsze niż ustawiony okres (domyślnie 30 dni) są usuwane
  automatycznie. Użytkownik może usunąć dowolną sesję w historii; odinstalowanie
  aplikacji usuwa wszystkie dane.
- Eksport sesji (GPX, KML, CSV, JSON, ZIP) odbywa się wyłącznie na żądanie:
  przez udostępnienie do wybranej aplikacji lub zapis w folderze
  `Pobrane/FindDroneID`. Plik do udostępnienia powstaje w pamięci podręcznej
  aplikacji.
- Ustawienia aplikacji (styl mapy, kierunek lotu, filtr, alerty, włączone
  źródła) oraz nazwy i kolory nadane dronom są zapisywane w prywatnej pamięci
  aplikacji. Nazwa i kolor są powiązane z numerem seryjnym drona albo stałym
  adresem MAC nadajnika; dla losowych adresów nic nie jest zapamiętywane.
  Przechowywanych jest maksymalnie 500 etykiet (najstarsze są usuwane).
- Pobrane mapy offline są przechowywane w prywatnej pamięci aplikacji do czasu
  ich usunięcia w „Mapy offline” lub odinstalowania aplikacji.
- Ślady lotów trafiają do pliku tylko wtedy, gdy użytkownik wybierze „Zapisz
  ślad”. Plik KML/GPX/GeoJSON jest zapisywany w folderze `Pobrane/FindDroneID`
  i dalej zarządza nim użytkownik.
- Plik stref (GeoJSON lub KML) wskazany przez użytkownika w „Wczytaj strefy” jest
  kopiowany do prywatnej pamięci aplikacji i służy tylko do rysowania stref na
  mapie i alertu o dronie w strefie. Można go usunąć w ustawieniach.
- Aplikacja nie tworzy kopii zapasowych w chmurze i nie przenosi danych na nowe
  urządzenie (reguły kopii wykluczają wszystkie pliki).

## Co jest wysyłane do internetu

- Wyłącznie żądania map: do serwerów OpenFreeMap (mapa jasna, terenu, ciemna
  oraz mapy offline) oraz Esri ArcGIS Online (zdjęcia satelitarne). Żądanie
  zawiera współrzędne oglądanego lub pobieranego obszaru mapy, adres IP telefonu
  i nagłówek `FindDroneID/<wersja>`. Pozycje dronów i telefonu nie są wysyłane.
  Połączenia odbywają się po HTTPS.
- Kod QR lokalizacji zawiera odnośnik do Google Maps; nic nie jest wysyłane,
  dopóki inna osoba nie zeskanuje kodu i nie otworzy odnośnika.
- Aplikacja nie zawiera analityki, reklam ani raportowania błędów.

## Uprawnienia

Aplikacja prosi o wymagane uprawnienia jednorazowo przy uruchomieniu; samo
skanowanie rusza dopiero po naciśnięciu „Start”, rozpoczęciu nagrywania sesji
w menu albo włączeniu autostartu w ustawieniach.

| Uprawnienie | Powód |
|---|---|
| Lokalizacja (dokładna) | pozycja telefonu; Android wymaga jej też do wyników skanowania Wi-Fi i BLE |
| Urządzenia w pobliżu (Bluetooth) | skanowanie BLE w poszukiwaniu Remote ID i sygnałów otoczenia |
| Wi-Fi (stan i skanowanie) | odczyt ramek Wi-Fi Beacon (OpenDroneID, DJI DroneID, French DRI) |
| Powiadomienia | stałe powiadomienie podczas skanowania w tle oraz alerty o nowych dronach |
| Wibracja | wibracja przy alercie o dronie (można wyłączyć w ustawieniach) |
| Usługa pierwszoplanowa | skanowanie przy wygaszonym ekranie, tylko w trakcie aktywnej sesji |
| USB | odczyt z zewnętrznego odbiornika ESP32 |
| Internet | mapy i pobieranie map offline |
| Stan sieci | informacja o braku internetu i ostrzeżenie przed pobieraniem przez sieć komórkową |

Aplikacja nie prosi o dostęp do lokalizacji w tle (`ACCESS_BACKGROUND_LOCATION`).

## Dzieci

Aplikacja nie jest skierowana do dzieci i świadomie nie przetwarza danych dzieci.

## Zmiany w polityce prywatności

Zmiany są publikowane w tym pliku oraz w repozytorium strony polityki
prywatności: <https://github.com/cezary2025/finddroneid-web>
(wersja online: <https://cezary2025.github.io/finddroneid-web/privacy.html>).

## Kontakt

Wydawca: autor projektu FindDroneID
(<https://github.com/cezary2025/MyDroneID>). Pytania dotyczące prywatności:
zgłoszenie w repozytorium (<https://github.com/cezary2025/MyDroneID/issues>
lub <https://github.com/cezary2025/finddroneid-web/issues>)
albo adres e-mail podany na stronie aplikacji w Google Play.
