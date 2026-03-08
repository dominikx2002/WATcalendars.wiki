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
### `url_for_employees.json`:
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

### `url_for_group.json`:
Plik konfiguracyjny odpowiedzialny za nawigację po planach zajęć studentów i posiadający niejednolitą strukturę planów zajęć poszczególnych wydziałów WAT.
<br>Jest to obiekt JSON, w którym kluczami są identyfikatory poszczególnych wydziałów (np. `ioe_groups`, `wcy_groups`). Wojskowa Akademia Techniczna nie ma jednego, centralnego (lub scentralizowanego w tym samym formacie) systemu udostępniania planów dla studentów (część używa eksportów XML programu aSc Plany Lekcji, część generuje pliki HTML, a jeszcze inni własnych podstron na CMS).
Dlatego ten plik służy jako drogowskaz dla scraperów, mówiąc każdemu dedykowanemu skryptowi z folderu `groups/`, gdzie dokładnie ma szukać danych dla "swojego" wydziału.
W pliku możemy zaobserwować trzy główne "formaty" lub strategie publikowania planów przez wydziały, z którymi kod musi sobie radzić:
1. Format index.xml z podziałem na semestr Letni/Zimowy
Wydziały IOE, WEL, WIM, WLO oraz w nieco innej formie WTC.
<br>Skrypt nie musi tu przeszukiwać stron HTML ("scrapować" wizualnej strony). Może po prostu pobrać plik XML (odzielnie dla semestru letniego i zimowego) i błyskawicznie wyciągnąć z niego id/linki do wszystkich grup i ich kalendarzy. Jest to najszybszy i najmniej podatny na błędy sposób. Wchodząc w `db/groups_url/wel_groups_url/` widzimy, że dla wydziału WEL generują się dwa osobne pliki `.json` (lato, zima).
2. Format pojedynczego adresu URL (Strony WWW do scrapowania)
Wydziały WCY, WML.
<br>Mamy tu podany tylko jeden bazowy adres. Dlaczego? Tutaj pojawia się problem z dystrybucją tych planów przez wydziały. Wydział Cybernetyki udostępnia plany dla innych semestrów, natomiast link do planu zajęć innego niż aktualny nie posiada tak zwanego "friendlyURL". Nie jestem w stanie zrozumieć dlaczego poprzedni semestr w linku posiada niezrozumiałe dla mnie cyfry. Z kolei wydział WML po prostu nie udostępnia planów z innych semestrów niż aktualny.
Skrypty groups_wcy.py i groups_wml.py muszą wejść na te adresy URL, pobrać kod HTML strony i przy pomocy parsera (np. BeautifulSoup) odnaleźć wszystkie interaktywne linki (tagi `<a>`) prowadzące do konkretnych podstron z planami grup.
3. Format oparty na subkategoriach i formatowaniu kluczy (Skomplikowany schemat WIG)
Wydział WIG.
<br>WIG trzyma plany głęboko ukryte w strukturze CMS. Co więcej, używa struktury opartej na kategoriach. Zwróć uwagę na ciąg `{kategoria}`.
<br>Skrypt groups_wig.py ma zdecydowanie najtrudniejsze zadanie. W pierwszej kolejności wchodzi na `url_podkategoria`, parsuje HTML, by znaleźć dostępne "kategorie" lub "subkategorie", a następnie dla każdej wyciągniętej nazwy dynamicznie formuje nowy adres `url_kategoria`, podmieniając `{kategoria}` na fragment docelowy przy użyciu `f-string` z Pythona (lub metody `.format()`).
`url_for_group.json` to klasyczny wzorzec "Rozdzielenia konfiguracji od kodu" (Separation of Concerns). Jeśli dziekanat WLO postanowi zmienić ścieżkę do planów np. z /planzajec/ na /harmonogram/, nie musisz przebijać się przez tysiące linii kodu w Pythonie. Wystarczy zamienić jednego stringa w tym pliku. Moduł ładujący (np. `utils/url_loader.py` lub `utils/groups_loader.py`) przekazuje te punkty startowe do poszczególnych modułów wydziałowych podczas budowania bazy linków do kalendarzy.




 
