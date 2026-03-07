# **Witaj w dokumentacji WATcalendars!**
Witaj w oficjalnym kompendium wiedzy projektu WATcalendars. Celem tego repozytorium jest zwiększenie dostępności planów zajęć dla studentów poprzez ich konwersję do formatów natywnych dla urządzeń mobilnych oraz kalendarzy webowych (np. Google Calendar, Apple Calendar).
### Geneza projektu dla ciekawskich:
Projekt WATcalendars powstał z realnej potrzeby przywrócenia funkcjonalności, która w 2024 roku przestała być dostępna dla studentów Wydziału Cybernetyki – łatwego dostępu do planów zajęć w formacie iCal.
Początkowo stworzyłem prosty skrypt dedykowany wyłącznie mojej grupie, który pobierał dane ze strony HTML i konwertował je na plik kalendarza.
Sukces prototypu pozwolił na szybkie rozszerzenie wsparcia na wszystkie grupy Wydziału Cybernetyki, udostępniając narzędzie szerszej społeczności.
Wzbogacenie danych (USOS): Kolejnym krokiem była integracja z publiczną stroną USOS WAT. Dzięki autorskiemu scraperowi system automatycznie pobiera stopnie naukowe oraz nazwiska prowadzących, przypisując je do konkretnych zajęć.
Automatyzacja: Aby zapewnić bezobsługowość i stałą aktualność danych, wdrożyłem GitHub Actions. Jest to silnik operujący w chmurze, który o wyznaczonych porach autonomicznie uruchamia cały proces scrapowania bez angażowania zasobów lokalnych.

