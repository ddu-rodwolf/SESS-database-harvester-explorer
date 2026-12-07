# SIOS SESS Recommendation Explorer

## ⚠️ Project Overview

The SIOS SESS Recommendation Explorer is a Python desktop application designed to harvest, explore and extract scientific recommendations from the **SESS (State of Environmental Science in Svalbard)** reports published by the [SIOS Knowledge Centre](https://sios-svalbard.org/).

The project aims to transform recommendations embedded in PDF reports into structured, searchable information that can eventually support a dedicated knowledge database.

The application is currently evolving from an initial Excel and Power Query solution towards a standalone Python-based harvesting and processing system.

## 🧭 Current Application

The Python application provides an integrated workflow for retrieving SESS issue information, downloading PDF reports, extracting individual recommendations and building a table of the scientific chapters with their citations.

### Core capabilities

- **SESS Issue Harvesting:** Retrieves issue numbers, report titles, webpage URLs and Summary PDF download links.
- **Issue Selection:** Provides a Tkinter interface to select issues and configure processing actions.
- **PDF Downloading:** Downloads selected SESS PDF reports into a configurable working directory.
- **Chapter Table:** Builds `SESS_Chapters.csv` with the chapters of each issue: short title, DOI, authors, year, keywords and the citation text published by SIOS.
- **PDF Exploration:** Scans PDF pages to identify chapter headings and potential recommendation sections (diagnostic option).
- **Recommendation Extraction:** Uses `pdfplumber`, geometric bounding-box detection and colour-based fallback detection to identify the boxes titled RECOMMENDATIONS, reads them paragraph by paragraph and column by column, and extracts the individual recommendations.
- **Structured Export:** Generates CSV datasets containing the recommendations, the chapters and extraction diagnostics, and optionally an Excel version of the recommendations grouped by issue.
- **Progress Display:** Shows a progress bar, a status line and a colour-coded log while the workflow runs.

## 🏗️ Application Architecture

The application consists of four principal Python modules and two supporting modules.

| Module | Responsibility |
|---|---|
| [`sess_issue_harvest.py`](sess_issue_harvest.py) | Retrieves SESS issue information and generates `SESS_Issues.csv` |
| [`sess_issue_selector.py`](sess_issue_selector.py) | Provides the graphical interface for issue selection and workflow configuration |
| [`sess_recommendations.py`](sess_recommendations.py) | Coordinates PDF downloading, exploration and recommendation extraction |
| [`sess_chapter_harvest.py`](sess_chapter_harvest.py) | Builds the chapter table `SESS_Chapters.csv` from the issue pages and the Zenodo API |
| [`sess_pdf_layout.py`](sess_pdf_layout.py) | Reads recommendation boxes with paragraphs and two columns (supporting module) |
| [`progress_panel.py`](progress_panel.py) | Progress bar, status line and log of the selector window (supporting module) |

The application is launched through:

```bash
python sess_recommendations.py
```

The main processing workflow is:

1. Harvest SESS issue information.
2. Select the issues to process.
3. Configure the desired actions.
4. Download the corresponding PDF reports.
5. Optionally explore PDF pages.
6. Extract individual recommendations (optionally also as an Excel file).
7. Optionally build the chapter table.
8. Generate structured outputs.

The actions can be combined freely and are executed in the order shown above.

## 📊 Data Outputs

| File | Content |
|---|---|
| `SESS_Issues.csv` | SESS issue metadata and Summary PDF URLs |
| `SESS_Chapters.csv` | One row per chapter: identifiers, DOI, authors, year, keywords, pages and the SIOS citation text |
| `recommendations.csv` | Individual extracted recommendations and source references |
| `recommendations.xlsx` | Optional: the same recommendations, grouped by issue in collapsible outline groups |
| `extraction_log.csv` | PDF detection results and raw extracted text |

Downloaded PDF reports are retained in the configured working directory.

Recommendations and chapters are linked by the identifiers described in [Data flow](docs/architecture/DATA_FLOW.md):

- `ReferenceID = 100 * ChapterNo + 10000 * IssueNo` identifies a chapter (and its citation).
- `RecordID = ReferenceID + RecNo` identifies a recommendation.
- `ReferenceID` is the join key between `recommendations.csv` and `SESS_Chapters.csv`.

The CSV files are written as UTF-8 with a byte-order mark, so that Excel displays accented characters correctly.

## 📚 Project Documentation

Detailed technical documentation is maintained in the [`docs/`](docs/) directory.

| Document | Description |
|---|---|
| [`docs/STRUCTURE.md`](docs/STRUCTURE.md) | Project organization and module inventory |
| [`docs/WORKFLOW.md`](docs/WORKFLOW.md) | Application execution workflow |
| [`docs/architecture/PROCESSING_PIPELINE.md`](docs/architecture/PROCESSING_PIPELINE.md) | PDF exploration and recommendation extraction mechanisms |
| [`docs/architecture/DATA_FLOW.md`](docs/architecture/DATA_FLOW.md) | Information flow, outputs and identifiers |
| [`docs/modules/SESS_ISSUE_HARVEST.md`](docs/modules/SESS_ISSUE_HARVEST.md) | Issue harvesting module |
| [`docs/modules/SESS_ISSUE_SELECTOR.md`](docs/modules/SESS_ISSUE_SELECTOR.md) | Issue selection interface module |
| [`docs/modules/SESS_RECOMMENDATIONS.md`](docs/modules/SESS_RECOMMENDATIONS.md) | PDF downloading, exploration and extraction module |
| [`docs/modules/SESS_CHAPTER_HARVEST.md`](docs/modules/SESS_CHAPTER_HARVEST.md) | Chapter table module |
| [`docs/modules/SESS_PDF_LAYOUT.md`](docs/modules/SESS_PDF_LAYOUT.md) | Layout-aware reading of recommendation boxes |
| [`docs/modules/PROGRESS_PANEL.md`](docs/modules/PROGRESS_PANEL.md) | Progress panel of the selector window |
| [`docs/DEVELOPMENT_NOTES.md`](docs/DEVELOPMENT_NOTES.md) | Technical observations and improvement opportunities |
| [`docs/DOCUMENTATION_HANDOVER.md`](docs/DOCUMENTATION_HANDOVER.md) | Documentation status and handover for continuing the project |

All links between documents are relative, so that they work unchanged in the repository, in a local clone and in Visual Studio Code.

## 📈 Project Evolution and Future Development

The project originated from an Excel-based solution using Power Query and VBA macros.

The workbook `Harvest_PQ - stable.xlsm` provides the foundation for the current development. Its Power Query harvesting mechanisms have been ported to Python for the issue list and for the chapter table, and its approach to exploring structured recommendation data remains a source of ideas.

Its statistical and dashboard concepts, including the analysis of chapter downloads from the Zenodo portal, also remain useful sources of inspiration.

The longer-term objective is to develop a standalone Python-based harvesting and parsing system connected to a structured database.

Planned development includes:

- Automated harvesting and updating of SESS source information.
- A structured relational database for issues, chapters and recommendations.
- Metadata enrichment using external sources such as the Zenodo API (already used for the chapter table).
- Database maintenance and update mechanisms.
- Analytics and reporting.
- Integration with a Drupal-based knowledge database.

These are development objectives rather than capabilities of the current Python application.

## 🛠️ Technologies

- Python
- Tkinter
- pdfplumber
- pandas
- requests
- BeautifulSoup (`beautifulsoup4`)
- openpyxl (optional Excel export)
- Pillow (optional, smooth scaling of the logo)
- CSV and JSON data handling
- Excel Power Query and VBA (original project foundation)

## ⚙️ Installation and Execution

Install the required Python dependencies:

```bash
pip install pandas pdfplumber requests beautifulsoup4
```

Optional packages:

```bash
pip install openpyxl pillow
```

`openpyxl` is needed only for the Excel export of the recommendations. `pillow` only improves the display of the logo.

Run the application from its project directory:

```bash
python sess_recommendations.py
```

The application opens the SESS issue-selection interface.

The working directory for downloaded PDFs and generated files can be configured through the interface.

The settings of the interface are stored per user, on each computer, outside the project directory. This allows several users to share the project folder, for example through OneDrive, without sharing their paths. See [Issue selector](docs/modules/SESS_ISSUE_SELECTOR.md).

An optional logo `sios_logo.png` (PNG with a transparent background) placed next to the scripts is displayed under the issue list.

**End of README.md**
