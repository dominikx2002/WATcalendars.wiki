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