# PDF-to-Word

[简体中文](README.md) · [English](README.en.md) · [Deutsch](README.de.md)

Ein lokal arbeitendes Werkzeug zur Umwandlung von PDF in DOCX mit CLI, PySide6-Desktopoberfläche und nachgelagerter Validierung. Es trennt **bearbeitbare Inhalte** von **visueller Layouttreue**. Geeignet für die Rekonstruktion und den Seitenvergleich textbasierter Fachartikel, Berichte und Tabellen; keine Zusage einer perfekten Rekonstruktion beliebiger PDFs.

Python ≥ 3.11 · Paketversion `1.0.4` ([pyproject.toml](pyproject.toml)) · Apache-2.0 laut Projektmetadaten (keine separate LICENSE-Datei im Wurzelverzeichnis dieses Stands; Rechte an Drittmaterialien sind gesondert zu prüfen). Archivbezeichnungen v1.0.x kennzeichnen historische Abnahmeartefakte, nicht die Paketversion.

## Schnellstart

macOS / Linux im Repository-Wurzelverzeichnis:

```bash
./scripts/setup.sh
./start.sh
```

Für eine reine CLI-Installation: `SKIP_GUI=1 ./scripts/setup.sh`. Unter Windows in der Eingabeaufforderung:

```bat
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt -r requirements-gui.txt
.venv\Scripts\python -m pip install -e .
start.bat
```

Die visuelle Validierung benötigt LibreOffice (macOS: `brew install --cask libreoffice`; unter Linux/Windows die passende Version installieren). Falls die automatische Erkennung fehlschlägt, `PDF2WORD_SOFFICE` in der lokalen `.env` oder Umgebung auf die ausführbare Datei setzen. Siehe [Plattformhinweise](docs/PLATFORM.md) und [LibreOffice-Einrichtung](docs/SETUP_LIBREOFFICE.md). Die historische vollständige CLI-/GUI-Abnahme fand unter macOS statt. Für Linux/Windows gibt es Startunterstützung, aber keine vollständige plattformübergreifende CI oder Abnahme in Word/WPS/Pages.

### CLI

```bash
./scripts/cli.sh convert input.pdf --out output.docx --dump-ir
./scripts/cli.sh convert input.pdf --pages 1,3-5 --mode editable --strict-visual --out editable.docx
./scripts/cli.sh batch ./input_pdfs/ --out ./output_docs/ --mode positioned
```

Unter Windows nach der Installation `./scripts/cli.sh` durch `.venv\Scripts\python -m pdf2word` ersetzen. Die Stapelverarbeitung durchsucht das Verzeichnis nicht rekursiv, berücksichtigt `*.pdf` / `*.PDF` und benennt DOCX-Dateien nach dem Dateinamen ohne Erweiterung. Eindeutige Basisnamen und ungenutzte Ausgabepfade vermeiden Überschreiben.

| Option | Bedeutung |
| --- | --- |
| `--mode` | positioned (Standard), editable, hybrid oder fidelity |
| `--pages` | Ab 1, z. B. 1, 1-11 oder 1,3-5; ohne Angabe alle |
| `--workspace` | Arbeitsverzeichnis (Standard workspace) |
| `--dump-ir` | JSON der Zwischenrepräsentation bei convert exportieren |
| `--strict-visual` | Visuelle Warnungen gelten als Fehler; ohne LibreOffice kann die visuelle Prüfung dennoch entfallen |
| `--no-validate` / `--no-visual-diff` | Validierung / nur visuellen Vergleich überspringen |

### GUI

PDF hineinziehen → Preflight → Modus wählen → Convert → Validierungsübersicht und Vergleichsansicht prüfen (sofern Renderbilder vorliegen) → Open output. Standard ist positioned. Unter macOS bei Startproblemen `logs/start.log` prüfen. Qt bietet eine Vergleichsvorschau, keinen eingebetteten Word-Editor; die Bearbeitung erfolgt im gewünschten Office-Programm.

## Vier Modi

| Modus | Regulärer Konvertierungspfad | Empfohlene Nutzung |
| --- | --- | --- |
| `positioned` | Verschiebbare ganzseitige Quellbilder mit Seitenzahl-Fußzeile | Festes Layout, Seitenvergleich |
| `editable` | Native Fließtextabsätze, Textläufe und Word-Tabellen; bestmögliche Übernahme von Schrift, Hoch-/Tiefstellungen und einfachen Formeln oder Textersatz | Bearbeitung und Neusatz |
| `hybrid` | Seitenbilder plus ausgeblendete Text-/Formelobjekte, ohne native Tabellen oder abgeleitete Gitterlinien | Visueller Schwerpunkt mit versuchter Textsuche |
| `fidelity` | Seitenbilder mit Seitenzahl-Fußzeile, ohne abgeleitete Gitterlinien | Visuelle Referenz und Archivierung |

Festes Layout bedeutet weder zeichenweise Bearbeitbarkeit noch exakte Pixelgleichheit: Rasterung und Seitenzahl-Fußzeilen können das Erscheinungsbild beeinflussen (ein vorhandenes Seitenzahlfeld kann durch das ganzseitige Bild verdeckt sein). Die ausgeblendete Hybrid-Textebene ist nicht garantiert vollständig oder in jedem Editor durchsuchbar. Mehrzeilige/verschachtelte OMML-Formeln, seitenübergreifende/verschachtelte Tabellen, Schriftersetzungen und Füllzeichen auf Deckblättern bleiben Einschränkungen; automatische Agentenreparatur ist noch nicht implementiert.

## Scans und Daten

Die Vorprüfung erkennt Textebenen und protokolliert bevorzugte, verfügbare und tatsächlich ausgeführte Parser. Der Kern verwendet natives pdfplumber; Docling ist ein optionaler Ausführungspfad mit nativem Rückfall bei Fehlern. Ressourcen für MinerU/PaddleOCR können erkannt werden, ihre vollständigen Parser sind jedoch nicht in diesen Konvertierungsdienst eingebunden. Allein `PDF2WORD_ENABLE_EXTERNAL_PARSERS=1` aktiviert keine funktionsfähige OCR. Bei reinen Bildseiten feste Seitenbilder verwenden oder vor der Bearbeitung per vertrauenswürdiger OCR ein PDF mit Textebene erzeugen. Vertrauliche Dateien nicht an unvertrauenswürdige OCR-Dienste schicken.

Auftragsverzeichnisse können Quellseitenbilder (bei visueller Prüfung auch nicht ausgewählte Seiten), extrahierte Bilder, Vorprüfung, optionale IR und Validierungs-JSON enthalten; Berichte können Textauszüge enthalten. Ausgeblendeter Text ist keine Schwärzung. Arbeitsverzeichnis und DOCX vor dem Weitergeben prüfen; `workspace/jobs/`, lokale `.env`, `logs/`, `_recycle_bin/` und heruntergeladene externe Modelle nicht einchecken.

## Validierung und historische Regression

```bash
PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -q
```

Die vollständige Testsuite enthält einen [Test externer Ressourcen](tests/unit/test_open_source_resources.py), der drei vollständige lokale Klone gemäß [third_party](third_party/README.md) erfordert. Ein normaler Git-Klon enthält sie nicht; ohne diese Voraussetzungen schlägt der Test fehl. Der GUI-Smoke-Test wird standardmäßig übersprungen.

Ablauf: Vorprüfung → Parserwahl → Canonical IR → DOCX-Erzeugung → Struktur-, Text-, Tabellen-, Bild- und visuelle Validierung. CER misst die normalisierte Zeichendifferenz zwischen dem Haupttext der Parser-IR und dem aus DOCX extrahierten Haupttext, nicht die Erkennungsgenauigkeit des ursprünglichen PDFs. Bei zwei leeren Texten ist CER null; für lange Texte wird eine begrenzte Näherung verwendet. MAD misst nach Skalierung die mittlere Grauwertdifferenz gepaarter Seitenbilder (0–1), keine prozentuale Layouttreue und keinen Nachweis korrekter Farben, kleiner Formeln oder Tabellen. Bei ungleicher Seitenzahl dient die Präfixpaarung nur der Diagnose. Vor der Abgabe prüfen, ob die visuelle Validierung tatsächlich lief, Seitenzahl und Paarung übereinstimmen, und die Seiten im Zielprogramm begutachten. Gesamt-PASS oder normaler CLI-Endstatus beweist nicht, dass alle Prüfebenen ausgeführt wurden oder die Abnahmekriterien erfüllen.

Historisches Beispiel: [Attention-Fachartikel](NIPS-2017-attention-is-all-you-need-Paper.pdf), 11 Seiten. Die archivierten Berichte sind weder ein aktueller Test des main-Branches noch eine editorübergreifende Zusicherung:

| Historische Version | Modus | Gerenderte Seiten | CER | mean MAD |
| --- | --- | ---: | ---: | ---: |
| v1.0.4 | editable | 11 | 0.0022 | 0.0737 (visuelle Warnung) |
| v1.0.4 | positioned | 11 | — | 0.0194 |
| v1.0.5 | positioned / hybrid / fidelity | jeweils 11 | — | jeweils 0.0194 |

Quellen: [v1.0.4-Berichte](workspace/archive/v1.0.4-paper-90/validation/) · [v1.0.5-Berichte](workspace/archive/v1.0.5-table-clean/) · [v1.0.8-DOCX-Archiv](workspace/archive/v1.0.8-page-numbers/docx/) (ohne vollständige zugehörige Validierungsberichte). Die Übergabe verlangt neue Messungen: exakte Seitenzahl, positioned mean MAD ≤ 0.055, editable CER ≤ 0.005 und manuelle Prüfung von Formeln, Tabellen und Seitenumbrüchen. Der historische Lauf mit 47 Tests (einer übersprungen) ist nicht die aktuelle Testanzahl.

## Struktur und Dokumentation

- [src/pdf2word/](src/pdf2word/): Kern, CLI, GUI, Parsing und Validierung
- [tests/](tests/): Unit- und Integrationstests
- [scripts/](scripts/): Installation, CLI und LibreOffice-Erkennung
- [MVP](docs/MVP.md) · [Qualitätsbericht](docs/QUALITY_REPORT.md) · [Lieferbericht](docs/DELIVERY_REPORT.md) · [Übergabe und Abnahmekriterien](docs/NEXT_MODEL_HANDOFF.md)
