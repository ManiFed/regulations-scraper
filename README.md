# regulations-scraper

This repo contains scraper code for maintaining a complete copy of all data on [Regulations.gov](http://regulations.gov) (consisting mainly of Federal Register documents and public comments), extracting text from said documents, and doing named entity recognition (using [Oxtail](https://github.com/sunlightlabs/oxtail)) and plagiarism detection/clustering (using [cluster-explorer](https://github.com/sunlightlabs/cluster-explorer)). Additionally, the project includes scrapers for a couple non-participating agencies, the SEC and CFTC, and shoehorns their content into the Regulations.gov data model.

## Repository layout

- `regscrape/`: core scraping/extraction pipeline and command entrypoint.
- `analysis/`: reporting/export scripts and tests for downstream analysis.
- `duplicates/`: duplicate detection and clustering helpers.
- `one_offs/`: one-time repair/migration scripts.
- `ec2/`: helper scripts for cloud setup.

## Requirements

- Python 2.7 (this codebase uses Python 2 syntax).
- MongoDB.
- Redis (for sync/work-queue helpers used by some commands).
- Java/Elasticsearch service if you plan to use search indexing commands.
- System libraries needed by `lxml`/`Pillow` and document extraction tooling.

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Optional automation dependencies:

```bash
pip install -r auto/requirements.txt
```

## Configuration

The project reads defaults from `regscrape/settings.py`, then overrides them with `regscrape/local_settings.py` if present.

1. Create `regscrape/local_settings.py`.
2. Start by copying/overriding the values you need.

Example starter configuration:

```python
# regscrape/local_settings.py
DEBUG = True
DB_NAME = 'regulations'
DB_SETTINGS = {
    'host': '127.0.0.1',
    'port': 27017,
}
DATA_DIR = '/absolute/path/to/data'
ES_HOST = 'thrift://localhost:9500'
ES_INDEX = 'regulations'
INSTANCES = 2
THREADS_PER_INSTANCE = 2
EXTRACTORS = 2
SITES = ['regsdotgov', 'sec_cftc']
```

Notes:

- `DOWNLOAD_DIR` and `DUMP_DIR` are auto-derived from `DATA_DIR` if omitted.
- The entrypoint and modules import `settings` directly, so run commands from `regscrape/` (or set `PYTHONPATH` accordingly).

## Running commands

Primary entrypoint:

```bash
cd regscrape
python run.py <command> [options]
```

If no command is provided, runner usage is:

```bash
python run.py
# Usage: ./run.py <command>
```

### Discover available commands

Commands are loaded from:

- `regscrape/regs_common/commands`
- `regscrape/regsdotgov/commands`
- `regscrape/sec_cftc/commands`

Quick way to list command module names:

```bash
find regscrape/regs_common/commands regscrape/regsdotgov/commands regscrape/sec_cftc/commands -name '*.py' -maxdepth 1
```

### Typical Regulations.gov pipeline

The long-running pipeline script (`regscrape/pipeline.py`) executes this default sequence per agency:

1. `rdg_dump_api`
2. `rdg_parse_api`
3. `rdg_scrape`
4. `rdg_download`
5. `extract`
6. `create_dockets`
7. `rdg_scrape_dockets`
8. `add_to_search`
9. `run_aggregates`

Run one command manually:

```bash
cd regscrape
python run.py rdg_scrape -a EPA -m 8
```

Run parsing/extraction/indexing steps explicitly:

```bash
python run.py rdg_parse_api -a EPA
python run.py extract -a EPA
python run.py add_to_search -a EPA
```

Run the orchestrated pipeline loop:

```bash
cd regscrape
python pipeline.py
```

The pipeline:

- Reads agencies from `db.pipeline`.
- Tracks completion state in `pipeline.completed`.
- Resets failed trailing steps when it sees non-dict failure markers.
- Stops when no runnable work remains.

### Parsable mode for automation

Any command can be run with `--parsable` to suppress normal stdout and emit JSON output for scripting:

```bash
python run.py rdg_scrape -a EPA --parsable
```

## Complete command reference

The table below covers every runnable command module currently in the codebase (invoked as `python run.py <command>` from `regscrape/`).

### Core / shared (`regscrape/regs_common/commands`)

| Command | What it does | Common options |
|---|---|---|
| `add_to_search` | Builds and pushes docket/document search records into Elasticsearch, then marks records as indexed in Mongo. | `-a/--agency`, `-d/--docket`, `-A/--all` |
| `administer_search` | Creates and/or deletes the Elasticsearch index and prints index stats. | `-c/--create`, `-d/--delete` |
| `annotate_fr_agencies` | Fetches Federal Register agencies and stores FR agency IDs on local agency records. | none |
| `annotate_fr_docs` | Attaches Federal Register metadata to documents using FR number/citation/title matching heuristics. | `-a/--agency`, `-d/--docket`, `-s/--source`, `-A/--all` |
| `create_dockets` | Creates missing docket records by aggregating docket IDs found on documents. | `-a/--agency`, `-d/--docket` |
| `create_entities` | Loads influence explorer entities, normalizes aliases, and stores searchable entity records. | `-U/--update` |
| `export_text` | Exports extracted document/attachment text into flat files for downstream analysis. | `-a/--agency`, `-d/--docket` |
| `extract` | Runs text extraction/entity extraction for docs/attachments that still need processing. | `-t/--type`, `-a/--agency`, `-d/--docket` |
| `mark_searchable_entities` | Flags entities as searchable based on current document/entity usage. | none |
| `match_text` | Performs similarity/plagiarism matching/clustering passes across extracted document text. | `-a/--agency`, `-d/--docket`, `-A/--all`, `-m/--multi` |
| `reset_downloads` | Resets download-related status fields so files can be re-downloaded. | none |
| `reset_extraction` | Resets extraction status fields so text/entity extraction can be rerun. | none |
| `run_aggregates` | Computes aggregate metadata (contributors, organizations, top entities, etc.) and saves to dockets/docs. | `-a/--agency`, `-d/--docket`, `-A/--all`, `-p/--pretend`, `-n/--no-children`, `-r/--resume`, `-m/--multi` |

### Regulations.gov-specific (`regscrape/regsdotgov/commands`)

| Command | What it does | Common options |
|---|---|---|
| `rdg_create_agencies` | Initializes/refreshes agency records using Regulations.gov data. | none |
| `rdg_download` | Downloads document and attachment source files referenced by stored metadata. | `-a/--agency`, `-d/--docket` |
| `rdg_dump_api` | Dumps raw API responses from Regulations.gov to local dump storage. | `-a/--agency`, `-d/--docket` |
| `rdg_parse_api` | Parses dump files into normalized docket/document records and reconciles updates. | `-m/--multi`, `-k/--keep-cache`, `-u/--use-cache`, `-A/--add-only`, `-a/--agency`, `-d/--docket` |
| `rdg_scrape` | Scrapes metadata for docs/comments from Regulations.gov (non-docket detail records). | `-m/--multi`, `-a/--agency`, `-d/--docket` |
| `rdg_scrape_dockets` | Scrapes docket-level metadata/details from Regulations.gov. | `-m/--multi`, `-a/--agency`, `-d/--docket` |
| `rdg_simple_update` | Runs a time-bounded incremental update pass against newer Regulations.gov records. | `-s/--since` |

### SEC/CFTC-specific (`regscrape/sec_cftc/commands`)

| Command | What it does | Common options |
|---|---|---|
| `cftc_extract_current` | Crawls current CFTC pages to build/update source metadata for active dockets/documents. | `-v/--verbose`, `-d/--docket`, `-D/--document` |
| `cftc_scrape_dockets` | Scrapes CFTC docket lists and stores docket-level records. | none |
| `cftc_scrape_documents` | Scrapes CFTC docket document/comment pages using supported scraping strategies. | `-v/--verbose`, `-d/--docket`, `-s/--strategy` |
| `sec_cftc_import` | Imports scraped SEC/CFTC raw records into the shared docs/dockets model. | `-v/--verbose`, `-u/--update`, `-a/--agency` |
| `sec_cftc_name_dockets` | Derives/populates missing SEC/CFTC docket titles from associated documents. | none |
| `sec_scrape_dockets` | Scrapes SEC rulemaking docket pages and docket metadata. | none |
| `sec_scrape_documents` | Scrapes SEC docket document/comment entries and attachments. | `-v/--verbose`, `-d/--docket` |
| `suppress_duplicates` | Suppresses overlapping SEC/CFTC vs Regulations.gov FR documents/dockets and prunes duplicate search docs. | none |

## SEC/CFTC ingestion workflow

The `sec_cftc` site is enabled by default (`SITES = ['regsdotgov', 'sec_cftc']`). Common commands live under `regscrape/sec_cftc/commands`.

Typical sequence:

```bash
cd regscrape
python run.py sec_scrape_dockets
python run.py sec_scrape_documents
python run.py cftc_scrape_dockets
python run.py cftc_scrape_documents
python run.py sec_cftc_name_dockets
python run.py sec_cftc_import
```

Then run shared processing/indexing commands (`extract`, `create_dockets`, `add_to_search`, etc.) as needed.

## Data and output directories

By default (from `DATA_DIR`):

- dumps: `$DATA_DIR/dumps`
- downloads: `$DATA_DIR/downloads`

Plan disk space for large raw API dumps and downloaded attachments.

## Analysis and maintenance scripts

Useful scripts outside the main runner:

- `analysis/export.py`, `analysis/export_dockets.py`: export data for downstream use.
- `analysis/tests.py`, `duplicates/tests.py`: lightweight validation scripts.
- `one_offs/pdf_repair/*`: detect and repair problematic PDFs.

Run directly, e.g.:

```bash
python analysis/tests.py
python duplicates/tests.py
```

## Troubleshooting

- **Import errors for project packages**: ensure you are running from repo root or `regscrape/` and dependencies are installed.
- **Mongo connection issues**: verify `DB_SETTINGS` host/port and Mongo availability.
- **No command found**: command name must match a module in one of the `*/commands` packages.
- **No output in automation**: if using `--parsable`, only JSON return payload is printed.
- **Pipeline stalls**: inspect `db.pipeline` documents for stuck `completed` statuses and command-level failures.

## Development notes

- This is a legacy Python 2 scraper stack with vendored dependencies in `src/`.
- Prefer adding new operational logic as command modules so they can run through `run.py`.
