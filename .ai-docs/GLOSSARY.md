# VAG EDC Suite — Glossary

## Business Terms (domena ECU / tuningu)

| Term | Meaning | Also Known As |
|------|---------|---------------|
| ECU | Engine Control Unit — sterownik silnika; aplikacja czyta/edytuje jego plik binarny (.bin) | sterownik, „ komp" |
| EDC15 / EDC16 / EDC17 | Rodziny sterowników Bosch (Electronically Controlled Diesel Injection) — każda ma własny parser (`EDC15PFileParser.cs` itd.) | — |
| Map / mapa | Tabela wartości w ECU (np. dawka paliwa vs obroty) — podstawowa jednostka edycji | „tabela", symbol |
| Symbol | Wpis w pliku opisujący jedną mapę: nazwa, adres flash, rozmiary osi X/Y, korekcje (`SymbolHelper`) | — |
| Flash address | Adres w pamięci ECU, gdzie siedzi mapa (`SymbolHelper.Flash_start_address`) | — |
| Axis (oś X/Y) | Wektor wartości opisujących wiersze/kolumny mapy (np. RPM, IQ); ma długość, opis, jednostkę, korekcję i offset | break point axis |
| IQ | Injected Quantity — dawka wtrysku [mg/suw] | dawka |
| RPM | Obroty silnika [obr/min] | obroty |
| Boost map | Mapa ciśnienia doładowania (KFLDRL / LDRXN) | mapa doładowania |
| SVBL | Software version block — blok wersji oprogramowania w pliku | — |
| Checksum | Suma kontrolna pliku ECU; ECU odrzuca plik ze złą sumą (`*_checksum.cs`) | suma kontrolna |
| VIN | Vehicle Identification Number — numer VIN pojazdu, dekodowany z ECU (`VINDecoder.cs`) | — |
| XDF | Format opisu map dla TunerPro; eksport przez `XDFWriter.cs` | — |
| EEPROM | Pamięć danych ECU (immobilizer, VIN...) — edytor `frmEEPromEditor` | — |
| EOI | End Of Injection — kalkulator `frmEOICalculator` | — |
| Compressor map | Mapa sprężarki turbosprężarki (surge line, choke line, wyspy sprawności); wektorowe dane w `Rendering/CompressorMapRenderer.cs` | mapa turbo |
| SAE J1724 | Norma korekcji przepływu masowego powietrza do warunków standardowych — w `TurboCompressorService.CalculateCorrectedMassAirflow` | korekcja przepływu |
| CFM | Cubic Feet per Minute — przepływ objętościowy powietrza | — |
| GT12/GT15/GT20/GT28... | Modele turbosprężarek Garrett; enum `CompressorMapType` | — |
| A/R | Area/Radius obudowy turbiny | — |
| KFLDRL / LDRXN | Nazwy map doładowania w EDC15 (szukane przez `GetAllBoostMaps`) | — |
| TunerPro | Zewnętrzne narzędzie do edycji map; aplikacja eksportuje do niego XDF | — |

## Technical Terms (specyficzne dla tego codebase'u)

| Term | Meaning | Where Used |
|------|---------|------------|
| `Tools.Instance` | Globalny singleton trzymający aktualny plik (`m_currentfile`), symbole (`m_symbols`), typ pliku (`m_currentFileType`); legacy — nowy kod ma używać wstrzykiwania przez konstruktor | w całym legacy, `Tools.cs:484` |
| `readdatafromfileasint` | Metoda `Tools` czytająca `length` 16-bitowych wartości z adresu w pliku; otwiera plik przy każdym wywołaniu | `Tools.cs:893`, parsery, serwisy |
| `IEDCFileParser` | Abstrakcyjna klasa bazowa parserów ECU: `parseFile`, `ExtractPartnumber`, `ExtractInfo`, `NameKnownMaps`, `FindSVBL` | `IEDCFileParser.cs`, wszystkie `*FileParser.cs` |
| `MapDetectionEngine` + `EDC15P_MapRules.xml` | Deklaratywny silnik nazywania map: reguły XML zamiast hardcodowanego kodu | detekcja map po otwarciu pliku |
| CodeBlock | Blok kodu w ECU (`CodeBlock.cs`), grupuje symbole | `parseFile` output |
| Correction / Offset | Liniowa korekcja wartości: `wartość = raw * correction + offset` (osie i mapy) | `SymbolHelper`, wszędzie przy odczycie |
| `KryptonForm` / Krypton Ribbon | Baza formularzy i wstążka menu z Krypton Toolkit; motyw dark przez `VAGEDCThemeManager` | wszystkie `frm*` |
| `Services/I*Service` | Interfejsy nowej warstwy serwisowej; implementacje w `Services/` | nowy kod (Pattern A/C) |
| TransactionLog | Log zmian (undo/redo) przy edycji map | `MapViewerEx`, `Services/UndoRedoService` |
| `debug_output.log` / `debug_error.log` | Logi zapisywane do katalogu roboczego przez `Program.cs` (obecnie committowane do repo — do usunięcia) | `Program.cs` |
| partNumberConverter | Gigantyczna klasa (16,8 tys. linii) mapująca numer części Bosch na parametry silnika (pojemność, cylindry) | `TurboCompressorService`, lookupy |
