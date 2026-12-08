# VAG EDC Suite — Project Context

## Project Overview

**Product:** VAG EDC Suite — aplikacja desktopowa Windows do odczytu, wizualizacji, edycji i zapisu plików binarnych sterowników (ECU) Bosch EDC15/EDC16/EDC17 grupy Volkswagen Audi Group (VAG), używana głównie do tuningu silników TDI.

**Users:** tunerzy i entuzjaści motoryzacji pracujący lokalnie na własnym komputerze z plikami .bin pobranymi z ECU. Aplikacja nie ma backendu ani wielu użytkowników naraz — zakładane obciążenie to **jeden użytkownik, jeden otwarty plik ECU (do kilku MB)**.

**Business domain:** chiptuning / diagnostyka ECU — mapy wtrysku, doładowania, ograniczniki, checksumy, VIN, numery części.

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | .NET Framework (WinForms) | v4.0 (EOL — patrz CODE_REVIEW.md) |
| Language | C# | (styl pre-C# 7 w legacy, nowszy w Services/) |
| Build | MSBuild, `VAGSuite.sln` / `VAGSuite.csproj` | VS2008+ |
| UI library | ComponentFactory Krypton Toolkit (Ribbon, Docking, dark theme) | z `lib/Krypton/*.dll` |
| 2D charts | ZedGraph | 5.1.7 |
| 3D map rendering | OpenTK (+ GLControl) | 3.3.3 |
| Hex viewer | Be.Windows.Forms.HexBox | 1.6.1 |
| Grid | DG.AdvancedDataGridView | 1.2.30115.18 |
| CSV | CsvHelper | 2.16.3.0 |
| Excel import (OLE DB) | Microsoft.Jet.OLEDB.4.0 | tylko 32-bit |
| Tests | NUnit | 2.6.4 (tylko `Tests/`, ~1000 linii) |

Brak zmiennych środowiskowych — konfiguracja użytkownika leży w rejestrze Windows (`AppSettings.cs`, `SaveRegistrySetting`).

## Directory Structure

```
(root)/                 # ~88 tys. linii C#, 218 plików Compile w csproj
├── frmMain*.cs         # główny formularz (partial class: frmMain.cs + KryptonRibbon/Status/Docking/SymbolList/Designer*)
├── frm*.cs             # pozostałe formularze-narzędzia (patrz MODULE_MAP.md)
├── ctrl*.cs            # kontrolki użytkownika (CompressorMap, AxisEditor, AirmassResult, ReleaseNotes)
├── EDC15*/MSA*/EDC16/EDC17*FileParser.cs  # parsery per rodzina ECU (implementują IEDCFileParser)
├── *_checksum.cs       # weryfikacja/korekcja sum kontrolnych per ECU
├── Services/           # NOWA warstwa: ~8,3 tys. linii, interfejsy I*Service + implementacje (MapViewer*, TurboCompressor, FileOperationsManager...)
├── Models/             # modele danych (MapData, TurboAnalysisModels, EOI...)
├── Helpers/            # BilinearInterpolator, EOICalculator, SymbolQueryHelper...
├── Rendering/          # CompressorMapRenderer (mapy wektorowe GT12/GT15/GT20)
├── Components/         # komponenty wykresów 2D/3D i siatki map
├── Theming/            # VAGEDCThemeManager — dark theme Kryptona
├── MapViewerEx.cs      # edytor map (2970 linii, legacy god-class)
├── Tools.cs            # singleton Tools.Instance — globalny stan (m_currentfile, m_symbols, m_currentFileType)
├── SymbolCollection.cs / SymbolHelper.cs  # symbole (mapy) odczytane z pliku
├── MapDetectionEngine.cs + EDC15P_MapRules.xml  # deklaratywny silnik detekcji map oparty na XML
├── AppSettings.cs      # ustawienia w rejestrze HKCU
├── Program.cs          # entry point: logi do plików, theme, Application.Run(frmMain)
├── Tests/              # testy NUnit — tylko Services/Models
├── Docs/               # PDF-y dokumentacji EDC15P
├── lib/Krypton/        # binaria Kryptona
└── packages/           # committowane paczki NuGet (do usunięcia — patrz CODE_REVIEW.md)
```

## Główne mechanizmy (przepływy end-to-end)

### 1. Start aplikacji
`Program.cs Main()` → kasuje/redirectuje logi `debug_output.log` do katalogu roboczego → `VAGEDCThemeManager.Instance` → `new frmMain()` → `Application.Run(mainForm)`. Przy wyjątku: zapis do `debug_error.log` + MessageBox + rethrow.

### 2. Otwieranie pliku ECU (request layer tej aplikacji = lokalny plik)
Menu/toolbar `frmMain` (`btnOpenFile_ItemClick`, `frmMain.cs:235`) → `OpenFile(fileName)` (`frmMain.cs:250`) → `_fileOperationsManager.OpenFile(...)` (`Services/FileOperationsManager.cs:40`) → wybór parsera wg typu pliku → `IEDCFileParser.parseFile(filename, out codeBlocks, out axisHelpers)` zwraca `SymbolCollection` → `MapDetectionEngine` + `EDC15P_MapRules.xml` nazywają znane mapy → stan ląduje w `Tools.Instance.m_currentfile / m_symbols / m_currentFileType` → UI (symbol tree, MapViewerEx, status bar).

### 3. „Routing" = menu Krypton Ribbon
`frmMain.KryptonRibbon.cs` definiuje wstążki i przyciski; każdy przycisk otwiera formularz-narzędzie, np. analiza turbo: `frmMain.cs:2373` `new frmTurboCompressorAnalysis(parser, Tools.Instance.m_symbols)`. Nie ma routingu URL — „stroną" jest osobny `Form`/`KryptonForm`.

### 4. State management
Globalny singleton `Tools.Instance` (`Tools.cs:484`) trzyma aktualny plik, symbole, typ pliku. Ustawienia aplikacji w rejestrze (`AppSettings`). Nowszy kod (`Services/`) dostaje zależności przez konstruktor (np. `TurboCompressorService(IEDCFileParser, SymbolCollection)`).

### 5. Auth & uprawnienia
Brak. Aplikacja lokalna, pełny dostęp do plików użytkownika.

### 6. Warstwa sieciowa (jedyna)
`msiupdater.cs` — wątek `updatecheck` pobiera `version.xml`/`Notes.xml` (UWAGA: część przez plain HTTP, patrz CODE_REVIEW.md sekcja 4) i pokazuje `frmUpdateAvailable` / `ctrlReleaseNotes`.

### 7. Shared capabilities
- `Services/` — I*Service + implementacje (MapDataService, SmoothingService, UndoRedoService, ExportService, ChecksumService...)
- `Helpers/` — `SymbolQueryHelper` (odczyt osi map), `BilinearInterpolator`, `EOICalculator`
- `Tools.Instance.readdatafromfileasint(...)` — niski poziom odczytu bajtów z pliku
- `Models/` — `MapData`, `SymbolHelper` (osie X/Y, korekcje, adresy flash)
- `Theming/VAGEDCThemeManager` — dark theme dla wszystkich formularzy

## Uwagi jakościowe (zobacz też CODE_REVIEW.md)
- Legacy: god-classy (`partNumberConverter.cs` 16,8 tys. linii, `EDC15PFileParser.cs` 6,8 tys., `frmMain.cs` 3,2 tys.).
- Testy tylko dla `Services/`/`Models/`; parsery i checksumy bez testów.
- W repo śmieci: `EDC15P6FileParser (2).cs` (duplikat, niekompilowany), `debug_*.log`, `.vs/`, `packages/`.
