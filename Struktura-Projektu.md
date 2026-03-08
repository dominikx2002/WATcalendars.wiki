_Drzewo wygenerowane za pomocą komendy tree -a_ na Ubuntu, oraz uproszczone i krótko opisane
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