_Drzewo uproszczone i wygenerowane za pomocą komendy tree -a na Ubuntu:_
```
WATcalendars/
├── .github/workflows/                 # Automatyzacja (GitHub Actions - Daily Full Scrape)
├── db/                                # LOKALNA BAZA DANYCH (JSON)
│   ├── calendars/                     # Wygenerowane pliki kalendarzy (.ics) dla wydziałów
│   ├── groups_url/                    # Linki do planów zajęć poszczególnych grup
│   ├── employees.json                 # Baza pracowników WAT
│   ├── url_for_schedules.json         # Baza linków do grup wydziałów
│   ├── url_for_groups.json            # Baza linków do stron z grupami wydziałów
│   └── url_for_employees.json         # Baza linków do stron z pracownikami WAT
├── logs/                              # Logi z przebiegu scrapowania
├── src/watcalendars/                  # KOD ŹRÓDŁOWY
│   ├── groups/                        # Skrypty generujące nazwy grup i linki do nich
│   ├── utils/                         # Narzędzia pomocnicze (Silnik projektu)
│   │   ├── parsers/                   # Logika wyciągania danych z HTML/DOCX
│   │   │   ├── groups_parsers/        # Parsery list grup
│   │   │   ├── schedule_parsers/      # Parsery planów zajęć
│   │   │   └── employee_parser.py     # Skrypt do parsowania pracowników WAT
│   │   ├── async_scraper.py           # Globalny skrypt scrapujący asynchronicznie
│   │   ├── config.py                  # Skrypt zawierający definicje pomocnicze do parsera i writera
│   │   ├── connection.py              # Skrypt do testowania połączenia internetowego z daną stroną
│   │   ├── downloader.py              # Skrypt do pobierania plików DOCX wydziału WIG
│   │   ├── employees_loader.py        # Skrypt do załadowywania pracowników do zajęć
│   │   ├── groups_loader.py           # Skrypt do załadowywania linków grup wydziałowych
│   │   ├── log.py                     # Skrypt definiujący wygląd logów
│   │   ├── scraper.py                 # Globalny skrypt do scrapowania
│   │   ├── url_loader.py              # Globalny skrypt do załadowywania linków
│   │   ├── writers/                   # Zapisywanie danych do JSON i ICS
│   │   │   ├── employees_writer.py    # Skrypt do zapisywania pracowników WAT
│   │   │   ├── groups_url_writer.py   # Skrypt do zapisywania linków grup wydziałowych
│   │   │   ├── ics_writer.py          # Skrypt do zapisywania plików kalendarzowych
│   │   │   └── subcategory_writer.py  # Skrypt do zapisywania podkategorii grup wydziału WIG
│   │   └── async_scraper.py           # Szybki scraper asynchroniczny
│   ├── calendar_*.py                  # Skrypty główne dla konkretnych wydziałów (np. WCY, WEL)
│   └── __init__.py                    # Skrypt pomocniczy definiujący foldery
├── pyproject.toml                     # Konfiguracja projektu i zależności
└── test.py                            # Skrypt testowy
```
<br>

Poniżej zostaną opisane wszystkie skrypty i pliki, których zrozumienie może być przydatne w modyfikacji kodu w kolejności od wywoływania skryptów:
### 1. Plik z linkami pracowników `url_for_employees.json`:
Wszystkie dane w pliku są ustrukturyzowane jako słownik (obiekt JSON), a głównym kluczem jest "`usos`". Grupuje on informacje i adresy URL powiązane bezspośrednio z systemem USOS WAT, co pozwala potencjalnie w przyszłości łatwo rozszerzyć plik o inne źródła danych (np. pod kluczami "moodle", "bip" u in.). Przechowuje on listę (tablicę) adresów.
<br>Główny wpis (obiekt z URL_em):
Wewnątrz listy znajduje się dokładnie jeden obiekt (słownik), który definiuje punkt startowy, z którego algorytmy wyciągające dane rozpoczną swoje działanie. 
<br>Posiada on dwie wartości:
<br>`"url": "https://usos.wat.edu.pl/kontroler.php?_action=katalog2/osoby/pracownicyJednostki&jed_org_kod=A000000"`
<br>Jest to najważniejsza informacja z całego pliku. Link ten wskazuje bezpośrednio do otwartego kontrolera USOS, odpowiadającego za wyświetlanie tzw. katalogu głównego osób i pracowników wszystkich jednostek strukturalnych WAT.
Zwróć uwagę na parametr `jed_org_kod=A000000` — to wewnętrzny identyfikator pierwszej strony wyświetlającej pracowników. Skrypt scrapujący pracowników nie scrapuje z pojedynczej strony, a rozpoczyna globalne przechodzenie przez wszystkie strony z jednego centralnego miejsca dodając odpowiednią końcówkę do linku co jest wyjaśnione w skrypcie `watemployees.py`.
<br>`"description": "USOS server - employees"`
<br>To proste pole pomocnicze, pełniące funkcję notatki dla dewelopera, tłumaczące przeznaczenie tego specyficznego linku.
<br>
<br>Jest to elastyczne rozwiązanie – jeśli URL całego usosa lub format API z pracowników zmieni się w przyszłości, wystarczy zaktualizować ten jeden plik bez modyfikowania logiki kodu w Pythonie.


 
