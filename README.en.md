# PDF-to-Word

[简体中文](README.md) · [English](README.en.md) · [Deutsch](README.de.md)

A local-first PDF-to-DOCX conversion tool with a CLI, PySide6 desktop GUI and post-conversion validation. It separates **editable content** from **fixed-layout visual fidelity**. Designed for reconstructing and comparing text-bearing papers, reports and tables, not for perfect reconstruction of arbitrary PDFs.

Python ≥ 3.11 · package version `1.0.4` ([pyproject.toml](pyproject.toml)) · Apache-2.0 declared in project metadata (no standalone root LICENSE in this checkout; third-party rights are separate). Archive v1.0.x labels identify historical acceptance artifacts, not the package version.

## Quick start

macOS / Linux, from the repository root:

```bash
./scripts/setup.sh
./start.sh
```

For CLI-only installation, use `SKIP_GUI=1 ./scripts/setup.sh`. On Windows, in Command Prompt:

```bat
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt -r requirements-gui.txt
.venv\Scripts\python -m pip install -e .
start.bat
```

Visual validation needs LibreOffice (macOS: `brew install --cask libreoffice`; install the appropriate Linux/Windows version). If auto-detection fails, set `PDF2WORD_SOFFICE` in your local `.env` or environment to the executable path. See [platform notes](docs/PLATFORM.md) and [LibreOffice setup](docs/SETUP_LIBREOFFICE.md). Historical full CLI/GUI acceptance was on macOS; Linux/Windows launch support is provided without complete cross-platform CI or Word/WPS/Pages acceptance.

### CLI

```bash
./scripts/cli.sh convert input.pdf --out output.docx --dump-ir
./scripts/cli.sh convert input.pdf --pages 1,3-5 --mode editable --strict-visual --out editable.docx
./scripts/cli.sh batch ./input_pdfs/ --out ./output_docs/ --mode positioned
```

On Windows after setup, replace `./scripts/cli.sh` with `.venv\Scripts\python -m pdf2word`. Batch mode is non-recursive, matching `*.pdf` / `*.PDF` and naming DOCX files by input stem. Use unique stems and unused output paths to avoid overwriting.

| Flag | Meaning |
| --- | --- |
| `--mode` | positioned (default), editable, hybrid or fidelity |
| `--pages` | 1-based, e.g. 1, 1-11 or 1,3-5; omit for all |
| `--workspace` | Job workspace (default workspace) |
| `--dump-ir` | Export intermediate representation JSON for convert |
| `--strict-visual` | Treat visual warnings as failures; visualization may still be skipped without LibreOffice |
| `--no-validate` / `--no-visual-diff` | Skip validation / skip visual comparison only |

### GUI

Drop PDF → Preflight → select mode → Convert → review validation summary and side-by-side previews (when renders are available) → Open output. The default is positioned. On macOS, consult `logs/start.log` if startup fails. Qt provides a comparison preview, not an embedded Word editor; edit the DOCX in the intended office application.

## Four modes

| Mode | Normal conversion path | Recommended use |
| --- | --- | --- |
| `positioned` | Movable full-page source pictures with page-number footer | Fixed-layout delivery, page-by-page comparison |
| `editable` | Native flow paragraphs, runs and Word tables; best-effort fonts, scripts and simple formulas or text fallback | Editing, reflow and table changes |
| `hybrid` | Page pictures plus hidden text/formula objects, without native table or inferred grid overlays | Visual-first with attempted text search |
| `fidelity` | Page pictures with page-number footer; no inferred grid lines | Appearance reference and archiving |

Fixed layout does not mean character-level editability or exact pixel identity: rasterization and the page-number footer can affect appearance (a page-number field may exist yet be visually covered by the full-page image). Hybrid hidden text is not guaranteed complete or searchable in every editor. Complex multiline/nested OMML formulas, multi-page/nested tables, font substitutions and cover leader lines remain limitations; automatic agent repair is not implemented.

## Scanned documents and data

Preflight detects text layers and records preferred, available and actually executed parsers. The core uses native pdfplumber; Docling is an optional execution path with native fallback on failure. MinerU/PaddleOCR resources can be detected but their complete parsers are not wired into this conversion service. Setting `PDF2WORD_ENABLE_EXTERNAL_PARSERS=1` alone does not enable working OCR. For image-only pages use fixed pictures, or obtain a text-bearing PDF through trustworthy OCR before editing. Do not send sensitive files to untrusted OCR services.

Job folders can retain source renders (visual validation can even render unselected pages), extracted images, preflight, optional IR and validation JSON; reports can contain text excerpts. Hidden text is not redaction. Inspect the workspace and DOCX before sharing; do not commit `workspace/jobs/`, local `.env`, `logs/`, `_recycle_bin/` or downloaded external models.

## Validation and historical regression

```bash
PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -q
```

The full test suite includes an [external resource test](tests/unit/test_open_source_resources.py) requiring three complete local clones documented in [third_party](third_party/README.md); ordinary Git clones do not include them, so that test fails until the prerequisites exist. GUI smoke is skipped by default.

Pipeline: preflight → routing → Canonical IR → DOCX rendering → structure, text, table, image and visual validation. CER compares normalized parser IR body text to extracted DOCX body text, not original-PDF recognition accuracy; it can be zero if both are empty and uses a bounded approximation for long text. MAD is the mean grayscale pixel difference after resizing paired renders (0–1), not a fidelity percentage or proof of color, small formula or table retention. Prefix pairing on mismatched page counts is diagnostic only. Before delivery check that the visual layer actually ran, counts and pairing align, and inspect pages in the target editor. Overall PASS or a normal CLI exit does not prove every layer ran or met acceptance criteria.

Historical benchmark: the [Attention paper](NIPS-2017-attention-is-all-you-need-Paper.pdf), 11 pages. These archived reports are not a new test of current main or a cross-editor promise:

| Historical version | Mode | Rendered pages | CER | mean MAD |
| --- | --- | ---: | ---: | ---: |
| v1.0.4 | editable | 11 | 0.0022 | 0.0737 (visual warn) |
| v1.0.4 | positioned | 11 | — | 0.0194 |
| v1.0.5 | positioned / hybrid / fidelity | 11 each | — | 0.0194 each |

Sources: [v1.0.4 reports](workspace/archive/v1.0.4-paper-90/validation/) · [v1.0.5 reports](workspace/archive/v1.0.5-table-clean/) · [v1.0.8 DOCX archive](workspace/archive/v1.0.8-page-numbers/docx/) (no complete matching validation reports). The handoff requires fresh measurement: exact page counts, positioned mean MAD ≤ 0.055, editable CER ≤ 0.005, and manual inspection of formulas, tables and pagination. The historical 47-test run (one skipped) is not the present test count.

## Structure and documentation

- [src/pdf2word/](src/pdf2word/): core, CLI, GUI, parsing and validation
- [tests/](tests/): unit and integration tests
- [scripts/](scripts/): installation, CLI and LibreOffice detection
- [MVP](docs/MVP.md) · [Quality report](docs/QUALITY_REPORT.md) · [Delivery report](docs/DELIVERY_REPORT.md) · [Handoff and acceptance gate](docs/NEXT_MODEL_HANDOFF.md)
