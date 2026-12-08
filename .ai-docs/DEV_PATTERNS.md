# VAG EDC Suite — Development Patterns

## New Feature Checklist (dla każdego nowego narzędzia/formularza)

1. **Utwórz formularz:** `frmNazwaNarzędzia.cs` + `.Designer.cs` + `.resx` w rootcie; klasa dziedziczy po `KryptonForm`.
2. **Dodaj do projektu:** wpisy `<Compile Include>` w `VAGSuite.csproj` (UWAGA: HintPath muszą być relatywne — patrz CODE_REVIEW.md punkt o NUnit).
3. **Podłącz motyw:** w konstruktorze `VAGEDCThemeManager.Instance.ApplyThemeToForm(this)` oraz ikona z `Application.StartupPath` (nie ścieżka względna — patrz CODE_REVIEW.md).
4. **Dodaj przycisk do wstążki:** `frmMain.KryptonRibbon.cs`, handler w `frmMain.cs` (wzorzec: `frmMain.cs:2373` dla `frmTurboCompressorAnalysis`).
5. **Logika poza formularzem:** nowy serwis w `Services/` z interfejsem `I*.cs`, modele w `Models/`, zależności przez konstruktor (NIE przez `Tools.Instance` w nowym kodzie).
6. **Testy:** NUnit w `Tests/` dla nowego serwisu (NUnit 2.6.4, atrybuty `[TestFixture]`/`[Test]`).

---

## Pattern A: Narzędzie analizy danych z otwartego pliku ECU (najczęstszy)

**When to use:** wymaganie typu „pokaż/oblicz coś na podstawie map z aktualnie otwartego pliku" (np. analiza turbosprężarki, kalkulator EOI, wyniki air mass).

**File structure:**
```
frmTurboCompressorAnalysis.cs        # logika formularza (code-behind)
frmTurboCompressorAnalysis.Designer.cs
Services/TurboCompressorService.cs   # ekstrakcja danych + obliczenia (interfejs w Services/)
Models/TurboAnalysisModels.cs        # modele: EngineParameters, BoostMapData, CompressorPlotPoint
Rendering/CompressorMapRenderer.cs   # tylko rysowanie (wektorowe krzywe na wykresie)
```

**Standard structure:** formularz dostaje `(IEDCFileParser parser, SymbolCollection symbols)` przez konstruktor → serwis czyta aktualny plik przez `Tools.Instance.m_currentfile` → modele → renderer/wykres (ZedGraph 2D lub OpenTK 3D) → tooltips z wartościami punktów.

**Data flow:**
1. `LoadInitialData()` — ekstrakcja parametrów silnika z pliku (`ExtractEngineParameters`).
2. Użytkownik wybiera mapę z listy symboli (`GetAllBoostMaps`) → `ExtractBoostMap` → slice mapy 2D.
3. `GeneratePlotPoints` — obliczenia fizyczne (SAE J1724) → punkty na wykresie → `UpdatePlot()` czyści `GraphPane.CurveList` i rysuje od nowa.

**Reference:** `frmTurboCompressorAnalysis.cs` + `Services/TurboCompressorService.cs`.

---

## Pattern B: Formularz-narzędzie jednorazowe (lookup/dekoder/edytor)

**When to use:** „dekoduj VIN", „wyszukaj numer części", „edytuj EEPROM", „scal binarki" — jedno konkretne zadanie, często bez otwartego pliku ECU.

**File structure:** pojedynczy `frm*.cs` + Designer + resx; logika w samym formularzu lub w `Helpers/`.

**Data flow:** formularz sam zbiera input (plik/pole tekstowe) → wynik prezentuje w kontrolce (lista, HexBox, siatka) → opcjonalnie zapis przez `Services/ExportService` / `ImportExportService`.

**Reference:** `frmDecodeVIN.cs`, `frmPartnumberLookup.cs`, `frmEEPromEditor.cs`, `frmBinmerger.cs`.

---

## Pattern C: Edycja map w MapViewerEx

**When to use:** zmiana wartości komórek map 2D/3D, osi, operacje (smoothing, interpolacja), undo/redo, eksport XDF.

**File structure:** `MapViewerEx.cs` (kontrola) + `Services/MapOperationService.cs`, `SmoothingService.cs`, `UndoRedoService.cs`, `MapRenderingService.cs` + `Components/MapGridComponent.cs`, `Chart2D/3DComponent.cs`.

**Data flow:** zmiana komórki → `TransactionLog` (undo) → `MapDataService` aktualizuje `MapData` → komponent renderujący odświeża widok → zapis pliku przez `FileOperationsManager` z korektą checksum (`*_checksum.cs`).

**Reference:** `MapViewerEx.cs`, `Services/MapViewerController.cs`.

---

## Pattern D: Nowy parser rodziny ECU

**When to use:** wsparcie nowego modelu ECU (np. EDC17).

**File structure:** `EDCxxFileParser.cs` dziedziczący `IEDCFileParser` (`parseFile`, `ExtractPartnumber`, `ExtractInfo`, `NameKnownMaps`, `FindSVBL`) + opcjonalnie `EDCxx_checksum.cs` + reguły w XML (`EDC15P_MapRules.xml`).

**Reference:** `EDC16FileParser.cs` / `EDC17FileParser.cs` (najmniejsze, najczystsze przykłady).

**Pułapka:** parsery EDC15P/V/M/C/P6/MSA to w dużej części kopie — nowy kod współdzielony wkładaj do klasy bazowej/wspólnego helpera, nie kopiuj po raz kolejny (patrz CODE_REVIEW.md punkt 10).
