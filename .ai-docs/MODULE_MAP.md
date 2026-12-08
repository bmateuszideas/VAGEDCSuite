# VAG EDC Suite — Module Map

„Modułem" w tej aplikacji desktopowej jest formularz-narzędzie (`frm*`) lub kontrolka (`ctrl*`). Poniżej indeks z zależnościami każdego modułu. Wszystkie formularze otwierane są z menu w `frmMain.KryptonRibbon.cs`; stan współdzielony siedzi w `Tools.Instance`.

## Moduł: Główna aplikacja (shell)

### frmMain (`frmMain.cs` + 8 plików partial)
- **Rola:** główne okno (Krypton Ribbon + Docking), otwieranie plików, drzewo symboli, status bar.
- **Zależności:** `Services/FileOperationsManager` (OpenFile), `MapDetectionEngine`, `Tools.Instance`, wszystkie `frm*` otwierane z menu.
- **Pattern:** shell — nie dziedziczy po patternie, sam definiuje menu.

## Moduł: Pliki ECU (otwieranie/zapis/porównanie/łączenie)

### frmBinCompare — porównanie dwóch plików binarnych (`CompareResults.cs`)
### frmBinmerger — łączenie/split plików (chip1/chip2)
### frmBrowseFiles — przeglądanie biblioteki plików
### frmRebuildFileParameters — parametry przebudowy pliku (`Services/ProjectRebuildService`)
- **Pattern:** B (narzędzie jednorazowe)
- **Zależności wspólne:** `Tools.Instance.m_currentfile`, `Services/FileOperationsManager`, `*_checksum.cs` przy zapisie.

## Moduł: Mapy i symbole (edycja)

### MapViewerEx (`MapViewerEx.cs` + designer)
- **Rola:** edytor map 2D/3D, osi, operacje na komórkach.
- **Zależności:** `Services/` (MapOperationService, SmoothingService, UndoRedoService, MapRenderingService, TooltipService), `Components/` (MapGrid, Chart2D/3D), `Models/MapData`, `TransactionLog`.
- **Pattern:** C.

### frmSearchMaps — wyszukiwanie map (`Services/SearchService`)
### frmSymbolSelect, ctrlAxisEditor (`ctrlAxisEditor.cs`) — edycja osi
### frmCodeBlocks — bloki kodu (`CodeBlock.cs`)

## Moduł: Narzędzia diagnostyczne/identyfikacyjne

### frmDecodeVIN (`VINDecoder.cs`) — dekodowanie VIN
### frmPartnumberLookup / frmPartNumberList (`partNumberConverter.cs`, `PartnumberCollection.cs`) — numery części
### frmFirmwareInfo — info o firmware
### frmEEPromEditor (`EDC15P_EEPROM.cs`) — edytor EEPROM
### frmChecksumIncorrect — ostrzeżenie o checksumie
- **Pattern:** B.

## Moduł: Analizy obliczeniowe

### frmTurboCompressorAnalysis
- **Rola:** wykres mapy doładowania na mapie sprężarki (GT12/GT15/GT20...).
- **Zależności:** `Services/TurboCompressorService`, `Rendering/CompressorMapRenderer`, `Models/TurboAnalysisModels`, ZedGraph, `Helpers/SymbolQueryHelper`.
- **Pattern:** A. **Reference implementation dla nowych analiz.**

### frmEOICalculator (`Helpers/EOICalculator.cs`, `EOIMapFinder.cs`, `Services/EOICalculatorService.cs`, `Models/EOI*`)
### ctrlAirmassResult — wyniki air mass
### ctrlCompressorMap — kontrolka mapy sprężarki
- **Pattern:** A.

## Moduł: Projekty i transakcje (logbook)

### frmProjectSelection, frmProjectProperties, frmProjectLogbook (`ProjectLog.cs`)
### frmTransactionLog (`TransactionLog.cs`, `TransactionCollection.cs`, `TransactionEntry.cs`), frmProjectTransactionPurge
- **Zależności:** `Services/ProjectService`, `Services/TransactionService`; zapis projektów lokalnie.
- **Pattern:** B.

## Moduł: Ustawienia, aktualizacje, info

### frmSettings (`AppSettings.cs` — rejestr HKCU)
### frmUpdateAvailable + `msiupdater.cs` + ctrlReleaseNotes — updater (UWAGA: część URLi HTTP — patrz CODE_REVIEW.md)
### frmAbout, frmEast (easter egg), frmInfoBox, frmProgress, frmChangeNote, frmSplash
- **Pattern:** B / shell pomocniczy.

## Moduł: Warstwa danych (bez UI)

| Plik | Rola |
|---|---|
| `IEDCFileParser.cs` + `EDC15*/MSA*/EDC16/EDC17*FileParser.cs` | parsery per ECU (Pattern D) |
| `EDC15P_MapRules.xml` + `MapDetectionEngine.cs` + `MapDetectionRules.cs` + `MapRuleRepository.cs` | deklaratywna detekcja map |
| `*_checksum.cs` | checksumy per ECU (`Services/ChecksumService`) |
| `SymbolCollection.cs` / `SymbolHelper.cs` / `SymbolTranslator.cs` | symbole i osie |
| `Tools.cs` | singleton stanu + niski poziom I/O (`readdatafromfileasint`) |
| `XDFWriter.cs`, `ExcelInterface.cs`, `Services/ImportExportService.cs` | eksport XDF / Excel / CSV |
| `HexViewer.cs` | hex viewer (Be.Windows.Forms.HexBox) |
| `ScannedFile.cs`, `VListBox.cs`, `CompareResults.cs` | pomocnicze |
