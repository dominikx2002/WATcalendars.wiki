# **Witaj w dokumentacji WATcalendars!**
Witaj w oficjalnym kompendium wiedzy projektu WATcalendars. Celem tego repozytorium jest zwiększenie dostępności planów zajęć dla studentów poprzez ich konwersję do formatów natywnych dla urządzeń mobilnych oraz kalendarzy webowych (np. Google Calendar, Apple Calendar).
### Geneza projektu dla ciekawskich:
Projekt WATcalendars powstał z realnej potrzeby przywrócenia funkcjonalności, która w 2024 roku przestała być dostępna dla studentów Wydziału Cybernetyki – łatwego dostępu do planów zajęć w formacie iCal.
<br>Początkowo stworzyłem prosty skrypt dedykowany wyłącznie mojej grupie, który pobierał dane ze strony HTML i konwertował je na plik kalendarza.
<br>Kolejnym krokiem była integracja z publiczną stroną USOS WAT. Dzięki autorskiemu scraperowi system automatycznie pobiera stopnie naukowe oraz nazwiska prowadzących, przypisując je do konkretnych zajęć.
<br>Sukces pozwolił na szybkie rozszerzenie wsparcia na wszystkie grupy Wydziału Cybernetyki, udostępniając narzędzie szerszej społeczności.
<br>Aby zapewnić bezobsługowość i stałą aktualność danych, wdrożyłem GitHub Actions. Jest to silnik operujący w chmurze, który o wyznaczonych porach autonomicznie uruchamia cały proces scrapowania bez angażowania zasobów lokalnych.
<br>Wdrażanie nowych funkcjonalności skryptów przerodziło się w projekt na skalę wszystkich wydziałów Wojskowej Akademii technicznej.
### Co dokładnie robi projekt?
* Scraping - Automatyczne nawigowanie po stronach wydziałowych WAT oraz systemie USOS przy użyciu biblioteki Playwright. Skrypt symuluje zachowanie użytkownika, aby uzyskać dostęp do dynamicznie ładowanych treści i odnaleźć linki do najnowszych planów zajęć.
* Fetching - Pobieranie surowych zasobów zidentyfikowanych w poprzednim kroku. Obejmuje to pobieranie plików binarnych (np. arkuszy .docx z planami) oraz surowego kodu HTML, które stanowią materiał wejściowy do dalszej obróbki.
* Parsing - Najbardziej złożony etap projektu. Polega na analizie struktury pobranych dokumentów i wyodrębnieniu z nich istotnych informacji: dat, godzin, nazw przedmiotów, sal oraz prowadzących. Na tym etapie dane są czyszczone ze zbędnych znaków i mapowane na ujednolicony model danych.
* Writing - Zapisywanie przetworzonych informacji do plików wyjściowych. System generuje pliki JSON (baza danych o pracownikach i grupach) oraz pliki ICS (standard iCal), a następnie automatycznie wypycha (push) te zmiany do repozytorium GitHub, udostępniając je użytkownikom.
### Cel projektu:
_**Moim priorytetem jest, aby WATcalendars nie przestało działać po moim ukończeniu studiów. Strony uczelniane zmieniają się rzadko, ale każda zmiana struktury HTML, funkcjonalności stron typu javaScript, aktualizacja ochrony przed atakami DDoS, czy zwykła zmiana struktury url planów zajęć może "wywalić" scraper.**_

**W niniejszym Wiki:**
1. Wytłumaczę na podstawie diagramu strukturę projektu oraz do czego odnoszą się dane skrypty.
2. Wyjaśnię każdy skrypt po kolei w niewielkim uproszczeniu.
3. Pokażę, które fragmenty kodu odpowiadają za konkretne elementy na stronie wydziałów.
4. Wytłumaczę w niewielkim stopniu definicje zastosowanych rozwiązań.

Zapraszam do sekcji [[Instalacja i Konfiguracja]], aby przygotować środowisko do pracy.

