Aby poprawnie uruchomić skrypty projektu **WATcalendars**, należy przygotować środowisko Python oraz program Git i zainstalować silniki przeglądarek, które obsługują proces scrapowania.

> [!TIP]
> **Preferencja systemowa:** Chociaż projekt jest kompatybilny z systemem Windows, polecam pracować ze środowiskiem Linux (np. Ubuntu, Debian). Systemy oparte na Unixie charakteryzują się większą stabilnością podczas procesów automatyzacji i są natywnym środowiskiem dla **GitHub Actions**, na którym operuje ten projekt. W mojej opinii łatwiej jest później zarządzać gotowymi skryptami.
---

_Podczas pracy zalecam korzystanie z programu VisualStudioCode. Jest ono wygodne w pisaniu skryptów Pythonowych, oraz zawiera przydatne funkcje takie jak rozszerzenia pozwalające na debugowanie kodu, czy chociażby wykorzystanie zintegrowanego Copailota do tłumaczenia kodu._

## <img src="https://www.kernel.org/theme/images/logos/tux.png" height="50" align="center"> Linux:
_Instalacja na Linuxie jest zazwyczaj szybsza i mniej problematyczna w kontekście zmiennych środowiskowych._
### 1. Aktualizacja systemu i instalacja Pythona:
```bash
sudo apt update && sudo apt upgrade -y
```
```bash
sudo apt install python3 python3-pip python3-venv -y
```
### 2. Klonowanie repozytorium i izolacja środowiska:
```bash
git clone https://github.com/WATcalendars-Project/WATcalendars.git
cd WATcalendars
python3 -m venv venv
source venv/bin/activate
```
### 3. Instalacja projektu i Playwright:
```bash
pip install --upgrade pip
pip install -e .
playwright install chromium
# Instalacja zależności systemowych dla przeglądarki (wymagane na Linuxie):
playwright install-deps
```
<br>

## <img src="https://upload.wikimedia.org/wikipedia/commons/8/87/Windows_logo_-_2021.svg" width="40" align="center"> Windows:
_W przypadku systemu Windows kluczowe jest upewnienie się, że Python został dodany do zmiennej środowiskowej PATH._
### 1. Pobranie Pythona:
Pobierz instalator Python 3.11+ z [python.org](https://www.python.org/). Podczas instalacji koniecznie zaznacz opcję "Add Python to PATH".
### 2. Pobieranie Gita:
Pobierz instalator Gita z [git-smc.com](https://git-scm.com/install/windows) dla Windowsa. Przeklikaj wszystkie opcje, a git będzie gotowy do użycia.
### 3. Klonowanie repozytorium:
Za pomocą VSCode w zakładce "Source Control" możesz interaktywnie sklonować repozytorium podając tam link a następnie wybierając ścieżkę gdzie repozytorium ma się zapisać.
<br>
<br>
Alternatywnie musisz stworzyć własny folder i w nim za pomocą terminala wykonać komendę:
```PowerShell
# Upewnij się, że jesteś w nowo utworzonym folderze
git clone https://github.com/WATcalendars-Project/WATcalendars.git
```
### 4. Przygotowanie środowiska (PowerShell lub CMD):
Będąc dalej w folderze projektu wykonaj komendy:
> [!WARNING]
> System domyślnie blokuje uruchamianie skryptów PowerShell (tzw. Execution Policy) ze względów bezpieczeństwa. Musisz na chwilę poluzować te restrykcje dla obecnej sesji terminala.
```PowerShell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```
Następnie wykorzystanie wirtualnego środowiska:
```PowerShell
python -m venv venv
```
```PowerShell
.\venv\Scripts\activate
```
### 5. Instalacja zależności:
```PowerShell
python -m pip install --upgrade pip
```
```PowerShell
pip install -e .
```
```PowerShell
playwright install chromium
```
## Weryfikacja instalacji
Aby sprawdzić, czy wszystko działa poprawnie, spróbuj uruchomić skrypt testowy pobrany z repozytorium:
```bash
python src/watcalendars/test.py
```
Skrypt ten sprawdzi tylko wersję Pythona, obecność wymaganych folderów oraz czy biblioteki zewnętrzne są zainstalowane.