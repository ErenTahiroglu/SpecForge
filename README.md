<div align="center">

# SpecForge

**The spec says `10 bar`. The purchasing sheet says `900 kPa`. Which one will you order?**

A deterministic auditor that finds contradictions between two engineering documents. Each conflict cites the file, line and original text of both rows.

[![Python CI](https://github.com/ErenTahiroglu/SpecForge/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ErenTahiroglu/SpecForge/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![LLM](https://img.shields.io/badge/LLM%20in%20the%20audit%20path-none-lightgrey)

[Hosted app](https://kirospecforge.streamlit.app/) · [Demo video](https://youtu.be/7PDI352eFmg) · [Architecture](#architecture) · [Quick start](#quick-start) · [Technical reference](#local-and-hosted-operation) · [Known limits](#known-limits-of-the-review)

**▶ [Watch the demo video (YouTube)](https://youtu.be/7PDI352eFmg)** · **[Open the hosted app](https://kirospecforge.streamlit.app/)**

</div>

---

## The problem

Specifications and bills of materials drift apart. One document writes pressure in `bar`, the other in `kPa`. One writes flow in `L/min`, the other in `m^3/s`. A person who compares them by eye can miss a real conflict. A language model can state a wrong number with confidence, and its answer can change from run to run.

SpecForge takes the other road. It reads structured rows such as `P-101 | pressure | 10 bar`, converts every value to SI with [Pint](https://pint.readthedocs.io/), compares the values with a stated tolerance, and shows both original lines side by side. The audit engine uses no language model and no external AI API, makes no network calls of its own, and decides every comparison deterministically.

The rule that shapes the whole code base: **a row the engine recognizes but cannot compare is never counted as a pass.** It is reported as a warning, and the result says `coverage_complete: false`. A row in a layout the recognizer does not know can still be missed (see [What is recognized, and what may be missed](#what-is-recognized-and-what-may-be-missed)).

```text
spec.md    line 3   P-101 | pressure | 10 bar        ->  1,000,000 Pa
bom.md     line 3   P-101 | pressure | 900 kPa       ->    900,000 Pa
                                                         10 % apart  ->  CONFLICT
```

SpecForge is a Kiroween 2026 **Frankenstein** candidate, developed with Kiro. The specifications, steering files, hook and MCP tool are tracked in [`.kiro/`](.kiro/).

**Status:** a working application that runs locally. A public Streamlit Community Cloud app exists, but the running commit of that app is unknown (see [Hosted operation](#hosted-operation-streamlit-community-cloud)). SpecForge is **not a certification** of any document, and a result without conflicts covers only the rows that were actually compared. For the contest status, see [Kiroween submission status](#kiroween-submission-status).

## What you get

| Capability | Behavior |
|---|---|
| **Unit-aware comparison** | `12 L/min` equals `0.0002 m^3/s`. `25 mm` equals `0.025 m`. Dimensions that differ (for example `bar` against `m`) are reported, not compared. |
| **Evidence, not opinions** | A conflict cites document, line and the original text of both rows. Items that were not compared (unmatched rows, unsupported units, unparsed rows) show the evidence that exists, which can be a single row from one document. A PDF row cites `file.pdf:page-N` (local opt-in only). |
| **Honest verdicts** | Four outcomes: `CONFLICTS_FOUND`, `NOTHING_COMPARED`, `NO_CONFLICTS_PARTIAL_COVERAGE`, `NO_CONFLICTS_IN_COMPARED_ROWS`. `NO_CONFLICTS_IN_COMPARED_ROWS` needs a comparison and no coverage gap, and it covers supported rows only. |
| **Self-contradiction detection** | If one file repeats a tag and property and the values disagree by more than the effective tolerance, the result carries `INTERNAL_CONTRADICTION` and that item is not compared across files. Repeats within the tolerance are consistent. |
| **Known blind spots** | The recognizer reports measurement-like rows that it cannot compare. A layout that it does not recognize can go undetected, and then no warning appears. See [What is recognized, and what may be missed](#what-is-recognized-and-what-may-be-missed). |
| **Refuses to guess** | `ton`, `gallon`, `hp`, `Btu`, `bbl` and similar units have several meanings. They are refused, not guessed. `degC` is read as absolute or as a difference only when the unit or a clear label says so. |
| **Three front doors** | A Streamlit web UI, a FastAPI JSON endpoint and a Kiro MCP tool. All three call the same function. |
| **Bounded input** | Size limits, a server-side PDF gate, a check for invisible text-direction characters in file names, and numeric range checks. Inputs that break a limit give an error code. Limits are listed in [Source format and limits](#source-format-and-limits). |

## Architecture

All three interfaces end in one pure function, `audit_documents` in [`app/core.py`](app/core.py). The UI adds ingestion (files to text) and presentation (result to cards and Markdown). The API and the MCP tool pass text straight in.

```mermaid
graph TD
    U["Browser user"] --> UI
    H["curl / automation"] --> API
    K["Kiro IDE or CLI"] --> MCP

    subgraph "Interfaces (app/)"
        UI["ui.py<br/>Streamlit app"]
        API["api.py<br/>GET /health, POST /audit"]
        MCP["mcp_server.py<br/>tool: compare_engineering_rows"]
    end

    UI -->|"1. file names"| UP["upload_policy.py<br/>PDF off unless env flag is exactly 1"]
    UI -->|"2. file bytes"| ING["ingest.py<br/>.md .txt .csv, and .pdf only with the opt-in<br/>byte, page and stream limits"]
    UI -->|"3. documents + tolerance"| CORE
    API -->|"1 to 12 documents + tolerance"| CORE
    MCP -->|"spec + bom + tolerance"| CORE

    subgraph "Engine (app/core.py: no network, no LLM)"
        CORE["audit_documents"] --> PARSE["_parse<br/>row grammar, CSV quote blocks,<br/>unsupported-row recognizer"]
        PARSE --> CMP["Pint conversion, unit and temperature rules,<br/>group by tag + property,<br/>min/max per source vs tolerance"]
        CMP --> VER["audit_verdict<br/>verdict + coverage_complete"]
    end

    VER --> RES["result dict<br/>findings, matches, unmatched, warnings, coverage<br/>(API and MCP tool return it as is)"]
    RES --> REP["report.py: build_view, render_markdown<br/>(web UI only)"]
    REP --> OUT["Cards, Markdown and JSON downloads"]
```

How one audit runs in the web UI:

```mermaid
sequenceDiagram
    actor User
    participant UI as ui.py
    participant Pol as upload_policy.py
    participant Ing as ingest.py
    participant Core as core.audit_documents
    participant Rep as report.py

    User->>UI: choose Source, press "Run audit"
    UI->>Pol: refused_pdf_names(names)
    alt PDF refused (default)
        Pol-->>UI: names that the policy refuses
        UI-->>User: PDF_DISABLED_IN_WEB_UI, whole pair blocked, nothing audited
    else allowed
        UI->>Ing: ingest_pair(A, B)
        Ing-->>UI: documents + input issues
        UI->>Core: audit_documents(docs, tolerance)
        Core-->>UI: findings, matches, warnings, verdict
        UI->>Rep: build_view + render_markdown
        Rep-->>UI: AuditView + report text
        UI-->>User: Overview / Detailed evidence, MD and JSON downloads
    end
```

**Design decisions that matter**

- **One engine, three adapters.** Behavior cannot drift between the UI, the API and the MCP tool, because none of them contains comparison logic.
- **Presentation state never re-runs the audit.** The Overview and Detailed evidence views read one stored result. Switching views, filters or the selected finding does not call the engine.
- **Extremes instead of pairs.** For repeated rows, the engine compares only the minimum and the maximum of each source. For consistent groups this equals checking every pair, and it keeps the cost linear. The proof is in the comments of `audit_documents`.
- **Tolerance floor.** The enforced tolerance is `max(requested, 1e-12)`, because unit conversion uses binary floating point. The result reports both `tolerance` and `effective_tolerance`.

## Tech stack: why each piece is here

| Tool | Version pin | The role it plays | Why this one |
|---|---|---|---|
| **Pint** | `0.25.3` (Python 3.11), `0.26.2` (Python 3.12+) | Unit parsing, dimensional analysis and SI conversion. Runs with `autoconvert_offset_to_baseunit=True`. | The numbers must come from a tested unit library, not from a model or hand-written factors. Dimensionality objects also catch `bar` against `m` before any arithmetic. |
| **Streamlit** | `1.67.0` | The web UI: Source selector, Run audit, Overview and Detailed evidence views, downloads. Upload limit set in [`.streamlit/config.toml`](.streamlit/config.toml). | A reviewer can use the tool with no front-end build step. Local runs disable usage statistics. |
| **FastAPI** + **uvicorn** | `0.162.6`, `0.54.0` | `POST /audit` and `GET /health` for scripts and CI. | Request validation is declarative. The model enforces 1 to 12 documents and a tolerance from 0 to 0.2 before the engine runs. |
| **Pydantic** | `2.14.3` | The `AuditRequest` model. | Bounds are checked at the trust boundary. |
| **pypdf** | `6.21.4` | Text extraction for PDFs, only in explicitly opted-in local runs. | Pure Python, so no system dependency. The page, stream and form-object limits in `app/ingest.py` were written for this exact version. |
| **mcp** (`FastMCP`) | `1.30.0` | Exposes `compare_engineering_rows` over stdio to Kiro. | Lets the agent call the auditor directly instead of re-deriving unit conversions in a prompt. |
| **pytest** + **Hypothesis** | `9.2.0`, `6.170.15` | 801 test functions in `tests/`. Hypothesis generates the property-based cases. | Parsers and numeric boundaries fail on inputs nobody wrote by hand. Property tests find those inputs. |
| **httpx** | `0.28.1` | HTTP client used by the API tests. | Needed by the FastAPI test client. |

Only direct dependencies are pinned. Transitive dependencies are resolved by `pip` and are not locked.

## Quick start

Requires Git and Python 3.11 or 3.12. The maintainer ran these commands on macOS. Windows and Python 3.13 are untested.

```bash
git clone https://github.com/ErenTahiroglu/SpecForge.git
cd SpecForge
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
```

Direct dependencies are pinned to the versions tested on Python 3.11 and 3.12 (see [`requirements.txt`](requirements.txt); Pint differs by Python version because Pint 0.26 needs Python 3.12). Transitive dependencies are not locked.

### Web interface

```bash
python -m streamlit run app/ui.py
```

This is the interface of this source tree. The hosted interface depends on the deployed `main` revision (see [Hosted operation](#hosted-operation-streamlit-community-cloud)).

- **Source.** Choose one of three sources: **Basic** (`examples/spec.md` and `examples/bom.md`, synthetic), **Pump station** (`examples/pump_station/`, synthetic) or **My files**. For My files, choose Document A and Document B (`.md`, `.txt` or `.csv`) in the upload boxes. Choosing a file switches the source to My files.
- **PDF upload is off by default.** The web interface accepts `.md`, `.txt` and `.csv` only. A `.pdf` (in any letter case) in either upload box is refused, and the whole pair is not audited. The interface shows: "PDF upload is disabled in the public demo; use Markdown, TXT or CSV. The PDF engine remains available only in explicitly opted-in local operation." The refusal is checked on the server, after the files are received and before any PDF reader runs. It does not depend on the browser's file filter only.
- **Local PDF opt-in.** To read text-based PDFs on your own machine, start the app with the environment variable set to exactly `1`: `SPECFORGE_ENABLE_LOCAL_PDF_UI=1 python -m streamlit run app/ui.py`. Any other value (`true`, `yes`, `0`, empty) keeps PDF off. The opt-in enables the PDF engine and its [PDF limits](#pdf-limits); those limits are not a CPU-time or memory guarantee. Do not set this variable on a public deployment. On Streamlit Community Cloud, root-level secrets are also exposed as environment variables, so do not add it as a Cloud secret either. The JSON API and the MCP tool accept text only; they are not changed.
- **Run audit.** Press **Run audit** to start an audit. The audit engine runs once for each press. Changing the source, the files or the tolerance after a run removes the old result, so press **Run audit** again.
- **View.** After a run, choose **Overview** or **Detailed evidence** under **View**. Both views show the same stored audit. The View switch only changes the presentation. It never runs an audit again.
- **Downloads.** The Markdown report and the JSON data come from the same audit and do not change when you switch the view.
- **Limits.** The **Formats & limits** control lists the supported files and rows. A file name that contains invisible text-direction characters blocks **Run audit** until you rename the file. This guards one known spoofing case. It does not prevent every misleading file name.

### JSON API

```bash
python -m uvicorn app.api:app --port 8000
```

```bash
curl -s http://127.0.0.1:8000/health
curl -s http://127.0.0.1:8000/audit -H 'content-type: application/json' \
  -d '{"documents":{"spec.md":"P-101 | pressure | 10 bar","bom.md":"P-101 | pressure | 900 kPa"}}'
```

`POST /audit` takes 1 to 12 named documents and an optional `tolerance` (default `0.01`, range 0 to 0.2). Each document is limited to 200,000 characters and 5,000 lines.

### Kiro MCP tool

The server is registered in [`.kiro/settings/mcp.json`](.kiro/settings/mcp.json) as `specforge` (`python -m app.mcp_server`). Read the setup conditions and limits in [Kiro MCP tool](#kiro-mcp-tool-1).

### Environment variables

The application needs **no `.env` file and no API key**. The repository has no `.env.example`. These are the only variables that the code reads:

| Variable | Read by | Effect |
|---|---|---|
| `SPECFORGE_ENABLE_LOCAL_PDF_UI` | `app/upload_policy.py` | Exactly `1` turns on PDF upload in the web UI. Any other value, or none, keeps PDF off. Do not set it on a public deployment, and do not add it as a Streamlit Cloud secret. |
| `CHECKPOINT_PRIVATE_PATHS` | `scripts/checkpoint_state.py` | `:`-separated directories that the code index must never reach. Development tooling only. |
| `CHECKPOINT_ALLOW_PATHS` | `scripts/checkpoint_state.py` | `:`-separated non-git sibling directories that may be indexed. Development tooling only. |

```bash
SPECFORGE_ENABLE_LOCAL_PDF_UI=1 python -m streamlit run app/ui.py
```

There is no `Makefile` and no `pyproject.toml`. The commands above are the complete set.

## Try it: the built-in demos

Comparing `examples/spec.md` with `examples/bom.md` gives exactly one conflict and two equivalent pairs:

| Item | Spec | BOM | Result |
|---|---|---|---|
| `P-101 / pressure` | `10 bar` | `900 kPa` | **Conflict**, 10 % difference |
| `P-101 / flow` | `12 L/min` | `0.0002 m^3/s` | Equivalent |
| `V-201 / inner_diameter` | `25 mm` | `0.025 m` | Equivalent |

The **Pump station** case in [`examples/pump_station/`](examples/pump_station/) is synthetic and shows the honest side of the engine. It gives `CONFLICTS_FOUND` with `coverage_complete = false` and four items that are not compared, each with its source row:

- `5 hp` is not matched to `3.7 kW`, because `hp` has more than one meaning.
- `"T-301","design_temperature","95 degC"` is a quoted CSV row, which is not supported.
- Two rows have no partner in the other document.

`tests/test_r6a_pump_station_case.py` checks these numbers with plain arithmetic, independent of Pint.

## Directory structure

```text
SpecForge/
├── app/
│   ├── core.py             # Audit engine: row grammar, Pint conversion, unit and temperature rules, verdict
│   ├── ingest.py           # Uploads to text: .md/.txt/.csv/.pdf, size and PDF structure limits
│   ├── upload_policy.py    # One policy for allowed file types; PDF off unless the env flag is "1"
│   ├── report.py           # Result to cards, coverage items and the Markdown report
│   ├── ui.py               # Streamlit app: Source, Run audit, Overview / Detailed evidence
│   ├── api.py              # FastAPI app: GET /health, POST /audit
│   ├── mcp_server.py       # FastMCP stdio server: compare_engineering_rows
│   └── ste_checker.py      # P2 foundation: protected spans only, no findings, not wired to any interface
├── tests/                  # pytest + Hypothesis suites, one file per regression theme (801 test functions)
├── examples/
│   ├── spec.md, bom.md     # Demo: 1 conflict + 2 equivalences
│   └── pump_station/       # Synthetic case with spec.md and purchasing.csv
├── scripts/
│   ├── checkpoint_refresh.sh   # Optional dev tooling: refresh local code indexes
│   └── checkpoint_state.py     # State and safety checks for that script
├── .kiro/
│   ├── specs/              # Requirements, design and tasks per feature (specforge, engineering-auditor, p1-*, p2-*, r6a-*)
│   ├── steering/           # product.md and engineering_rules.md
│   ├── hooks/              # Run tests/test_core.py and tests/test_api.py when app/ or tests/ Python files are saved
│   └── settings/mcp.json   # Registers the MCP server for Kiro
├── .streamlit/config.toml  # maxUploadSize = 2 (MB); gatherUsageStats = false for local runs
├── .github/workflows/ci.yml# pytest on Python 3.11 and 3.12 (pull requests to development; pushes to development and main)
├── .devcontainer/          # Dev Container / Codespaces setup (see known limits)
├── docs/                   # Kiro CLI bootstrap session and its execution log
├── requirements.txt        # Direct dependencies, pinned
└── LICENSE                 # MIT
```

## Local and hosted operation

### Local operation

- When you run `python -m streamlit run app/ui.py` on your own machine, the audit is computed on that machine. Uploaded files go only to the local Streamlit server on your computer.
- The deterministic audit uses no external AI API and no language model.
- [`.streamlit/config.toml`](.streamlit/config.toml) sets `gatherUsageStats = false`, so Streamlit's own usage statistics are not collected in local runs that read this file (start Streamlit from the repository root).

### Hosted operation (Streamlit Community Cloud)

A public app runs on Streamlit Community Cloud at <https://kirospecforge.streamlit.app/>.

- **Deployed version.** The Cloud app tracks the `main` branch. The hosted interface is the interface of whichever `main` revision the platform has deployed. It can differ from the Source and View interface described in this README. Historical observation: on 2026-11-17, before the Source and View interface was promoted to `main`, the public app showed an older interface with the checkbox "Use an example (synthetic documents) instead of my own files". The running commit SHA of the public app is **UNKNOWN** (`RUNTIME_SHA_UNKNOWN`): the page does not show it and the platform startup log does not contain one. This README makes no claim about hosted quality checks of the interface that is currently deployed.
- **Historical startup receipt.** The Cloud startup log of 2026-11-17 (about 15:39 UTC) records Python 3.12.16, Streamlit 1.67.0, and a platform replacement of PyArrow 26.0.1 by 24.0.0 after the platform detected a known crash risk in 26.0.1. This is a record of one past startup. It does not prove which packages or which commit run now, and a later deployment can differ.
- **Server-side processing.** Documents you upload on the hosted app are transmitted to the hosting server and processed there. **Do not upload confidential documents.** Upload only synthetic or non-confidential documents. The app shows this notice above the upload controls. To keep documents on your own machine, run SpecForge locally.
- **Platform telemetry and third-party requests.** The hosting provider's own logging, analytics and privacy policies apply. On Streamlit Community Cloud, the platform sets `gatherUsageStats = true` and overrides the repository setting ([Community Cloud status and limitations](https://docs.streamlit.io/deploy/streamlit-community-cloud/status)). The repository configuration does **not** disable that telemetry. In one read-only observation the hosted page requested analytics and asset hosts of the platform (for example `cdn.segment.com`, `cdn.heapanalytics.com` and `data.streamlit.io`). The page is **not** free of third-party requests. The statement "the audit engine makes no network calls of its own" covers the audit code only, not the hosting platform or the browser page.
- **Hosting limits.** The free app can sleep when unused and may need time to wake up. The upload limit is about 2 MB for each file (see [Source format and limits](#source-format-and-limits)). Availability is not guaranteed.

## What it checks

- Rows are matched by tag and property (case-insensitive) across the two documents.
- Values are converted with Pint and compared with a relative tolerance (default 1 %, allowed range 0–20 %). The relative difference is `|a − b| / max(|a|, |b|)`.
- Unsupported or ambiguous rows are reported as warnings or incomplete coverage. They are never counted as a pass.
- **Repeated rows in one file.** If one file repeats a tag and property, every repeat must agree with every other repeat, not only with the first one. The smallest and the largest value (after conversion to SI) must be within the effective tolerance (this is equivalent to checking every pair, because the allowed difference is below 1; see the comment in `app/core.py`). Otherwise the file contradicts itself: the result carries an `INTERNAL_CONTRADICTION` finding with both decisive rows, nothing from that file is compared with the other file for this item, and `coverage_complete` is `false`. This does not depend on the row order. Pages of one PDF count as one file. **Between two files**, every value of one file must also be within the tolerance of every value of the other file, not only the first rows: the result shows the worst pair of rows (for example `A: 100 m, 101 m` against `B: 99.5 m` is a conflict, because 101 m against 99.5 m differs by 1.49 %). Only the extreme values of each file are compared, which is equivalent to checking all pairs because each file is already consistent. With three or more files, each other file is still compared with the first file only (known limit, issue #19).
- Equal dimensions are **not** proof of equal meaning: for example torque and energy share a dimension. The engine does not know what a property means, and it does not check gauge versus absolute pressure.

## Result fields: `status`, `verdict`, `coverage_complete`

Every result (core, `POST /audit`, the MCP tool and the JSON export) carries three top-level outcome fields. Consumers should branch on `verdict` and `coverage_complete`.

- `status`: the original comparison outcome, kept for backward compatibility: `DIFFERENCES`, `NO_COMPARABLE_ROWS` or `NO_DIFFERENCES_FOUND`. **`NO_DIFFERENCES_FOUND` alone never means the audit was complete**; it can appear together with warnings and unmatched rows.
- `verdict`: the authoritative outcome, shared with the web interface and the Markdown report. Precedence, first match wins: `CONFLICTS_FOUND` (any finding; this wins even when coverage is incomplete), `NOTHING_COMPARED` (no comparison was made), `NO_CONFLICTS_PARTIAL_COVERAGE` (compared rows agree, but at least one coverage gap exists), `NO_CONFLICTS_IN_COMPARED_ROWS` (compared rows agree and there is no gap).
- `coverage_complete`: `true` only if at least one comparison was made and there is no coverage gap *within the supported structured-row scope*. It is not a certification of an entire document. Gaps are unparsed or unsupported rows (`UNPARSED_ROW`, `UNSUPPORTED_UNIT`, `AMBIGUOUS_UNIT`), unmatched rows, dimension or temperature mismatches, ambiguous comparisons and inconsistent repeats. A consistent repeat of the same value in one file is an informational note, not a gap. A conflict with complete coverage gives `CONFLICTS_FOUND` with `coverage_complete: true`; a conflict with a gap gives `CONFLICTS_FOUND` with `coverage_complete: false`.

The web interface's JSON download adds the same two fields at its top level; there they also count input problems such as an unreadable file, which the audit engine never sees.

## Kiro MCP tool

[`.kiro/settings/mcp.json`](.kiro/settings/mcp.json) registers a read-only stdio server with one tool, `compare_engineering_rows`:

```json
{ "command": "python", "args": ["-m", "app.mcp_server"] }
```

Kiro's MCP configuration has no working-directory field, so this entry works only if both conditions hold:

1. `python` on `PATH` is the interpreter that has the dependencies installed (activate the virtual environment before starting Kiro from that shell).
2. The server process starts in the repository root so that `app.mcp_server` can be imported.

The tool accepts pipe-delimited rows only. It receives no filenames, so it **does not enable CSV grammar** (that is chosen from a `.csv` filename): comma-separated rows are **not parsed or compared** by this interface. A clearly measurement-like comma row is reported as an `UNPARSED_ROW` warning with its line and text, so the result is incomplete (`coverage_complete = false`); other unrecognized layouts may be missed (see [What is recognized](#what-is-recognized-and-what-may-be-missed)). Use the web interface or `POST /audit` with `.csv` document names to compare CSV. Its result carries `verdict` and `coverage_complete` as described above.

If either is not true, replace `command` with the absolute path of the project's Python. Do not add the tool to `autoApprove`. The stdio handshake and tool call were verified with this configuration from the repository root; a call from inside the Kiro IDE has **not** been verified.

## Source format and limits

One measurement per line: `P-101 | pressure | 10 bar`. Markdown table rows with outer pipes also work. In `.csv` files, `P-101,pressure,10 bar` and `P-101,pressure,10,bar` also work (quoted CSV fields are not supported). In the web interface, PDF upload is off unless a local run opts in (see [Web interface](#web-interface)). With the opt-in, PDFs are read as text, best effort, up to 10 pages per file; evidence for a PDF is page-level. See [PDF limits](#pdf-limits) and [Number handling](#number-handling) below.

Units with more than one meaning are refused, not guessed: `ton`, `gallon`, `quart`, `pint`, `cal`, `hp`, `Btu`, `bbl`/`barrel` and their short or plural forms. Use an explicit unit such as `short_ton`, `tonne`, `US_liquid_gallon`, `imperial_gallon`, `international_calorie`, `metric_horsepower` or `oil_barrel`.

**Quoted CSV fields that span several lines.** In a `.csv` file the text is first split into records with the quote rules of Python's `csv` module (a quote opens a quoted field only at the start of a field, `""` is an escaped quote, a line break inside quotes belongs to the field). A physical line inside such a field is never read as a row, even when it looks like `TAG,property,number unit` or a pipe row. The whole quoted region is also read as ONE logical record: if that record is measurement-shaped by the same cell rules as a one-line unsupported row (for example `P-9,"pressure⏎",999,bar`, where no single physical line looks like a row), it is reported even though each physical line looks harmless. Before the cell rules run, each field is normalized in one linear pass: leading whitespace, invisible format characters, qualifier marks and qualifier words (`max`, `min`, `approx` ...) are skipped, so the amount of padding in front of a value, or the length of an unrelated note in the same record, cannot decide whether the record is reported. What cannot be inspected is reported, not skipped: a record with more than 256 fields, and a field longer than 2,000 characters that contains `,` or `|`. If the region contains measurement-like text, a line too long to inspect, or the quote is never closed, the opening line is reported once as `UNPARSED_ROW` (`detail: MULTILINE_QUOTED_FIELD` or `UNCLOSED_QUOTE`, with `end_line`) and `coverage_complete` is `false`. A note of plain words stays silent; a quoted note whose third field starts with a number is treated as measurement-shaped, as for one-line rows (a conservative false positive). Quoted engineering values are still not supported; this is not a general CSV importer. The MCP tool reads no `.csv` grammar and is unchanged.

Numbers use the ASCII digits `0`-`9` only. A row whose number is written in another decimal script (Arabic-Indic, Devanagari, full-width, mathematical digits ...) is not read: it is reported as `UNPARSED_ROW` (`detail: NON_ASCII_DIGITS`) with its document, line and text, and `coverage_complete` is `false`. Digits are never converted from one script to another.

Not supported: scanned PDFs, OCR, drawings, P&ID images, free text, decimal commas (`10,5`), scientific notation (`1e3`), and gauge/absolute pressure units (`barg`, `bara`). Rows with a decimal comma, an exponent or an unsupported unit are reported as `UNPARSED_ROW` or `UNSUPPORTED_UNIT` warnings and are not compared. Quoted fields (`"P-101","pressure","10 bar"`, also in pipe rows) are not supported: a measurement-like row that uses them is **not compared** and is reported as an `UNPARSED_ROW` warning with its document, line and text, so the audit shows as incomplete (never as a clean pass). A non-measurement quoted line, such as a header, is not reported.

### Temperature semantics

A value in `degC` or `degF` converts differently as an absolute temperature (0 degC = 273.15 K) and as a temperature difference (5 degC = 5 K), and the relative difference depends on that choice. SpecForge does not guess the kind. It takes it only from:

- the **unit**: `delta_degC` and `delta_degF` are differences;
- a **clear property label**, from a finite grammar. The whole name must fit; one matching word inside a longer name is not enough.
  - *Absolute*: every word is `temperature` or `temp` or one of these qualifiers (`design`, `operating`, `operation`, `ambient`, `maximum`, `max`, `minimum`, `min`, `normal`, `nominal`, `rated`, `working`, `process`, `inlet`, `outlet`, `supply`, `return`, `setpoint`, `set`, `point`, `storage`, `test`, `service`), and at least one is `temperature` or `temp`. Example: `design temperature`.
  - *Difference*: every word is `temperature`, `temp`, `t`, `delta`, a qualifier above or a difference word (`difference`, `differential`, `rise`, `drop`, `delta`, `interval`), and at least one is a difference word. Examples: `temperature rise`, `delta T`, `max temperature difference`.
  - Words are split at spaces, underscores, hyphens and camelCase (`deltaT` is `delta T`), without regard to case.

The whole name must be readable: if it holds any character other than ASCII letters, spaces, `_` and `-` (a Greek `Δ` as in `temperature_Δ`, an accented or look-alike letter, a digit, a symbol), its kind is **unknown**. Nothing is deleted, transliterated or guessed, and a `delta_` unit still decides by itself. Every other name has an **unknown** kind. This includes abbreviations (`DT`, `dT`, `diff`, `dTemp`), domain terms (`superheat`, `approach`, `range`, `margin`), uncertainty, error, deviation, tolerance or accuracy words (`temperature uncertainty`, `uncertainty of temperature`), any unlisted word, and a name without any of these words. One Celsius degree of uncertainty is a difference of 1 K, so such a name is never read as an absolute temperature. This is a short conservative rule, not an ontology: to compare a temperature, name the property as above or use a `delta_` unit.

**Temperature scales.** SpecForge reads only these pure-temperature units: `K` (and SI-prefixed kelvin such as `mK`), `degR`, `degC`, `degF`, `delta_degC` and `delta_degF`, with the Pint aliases of the same units (for example `kelvin`, `celsius`, `fahrenheit`, `rankine`, `°C`, `°F`). Any other unit of the temperature dimension, for example Réaumur (`degRe`, `delta_degRe`) or Planck temperature, is refused before conversion as `UNSUPPORTED_UNIT` with `reason: UnsupportedTemperatureScale`, `detail: TEMPERATURE_SCALE_NOT_SUPPORTED` and the Pint name in `scale`; it is a coverage gap. The list is the same on Python 3.11 (Pint 0.25.3) and 3.12 (Pint 0.26.2).

Result: a difference is never compared with an absolute temperature (`detail: interval_vs_absolute`) or with an unknown kind (`uncertain`). A `degC` or `degF` value of unknown kind is not compared with a different value (`detail: unknown_kind`). Identical text (same number and same unit) is compared, because every reading gives the same answer. Plain `K` and `degR` of unknown kind are compared with each other, because no offset is involved. All refusals are reported as `TEMPERATURE_SEMANTICS` with both rows, and `coverage_complete` is `false`. To compare temperatures, name the property `temperature` or use `delta_degC` / `delta_degF`.

### Unit text syntax

Unit text is read by Pint only after a small text check (`unit_syntax_problem` in `app/core.py`): at most 64 characters and 8 terms, joined by `*` or `/`; each term is a name with at most one exponent (`m^2`, `m**2`, `m2`, `m²`, `s^-1`, `m^0.5`); an exponent is a literal of at most 2 digits and 9 decimals. Chained exponents (an exponent that contains an exponent), non-literal exponents, brackets, spaces and other expressions are refused. A refused row is not dropped: it is reported as `UNSUPPORTED_UNIT` with `reason: UnitSyntaxError` and a `detail` code (`CHAINED_EXPONENT`, `BAD_EXPONENT`, `EXPONENT_TOO_LARGE`, `TOO_LONG`, `TOO_MANY_TERMS`, `BAD_SYNTAX`, `EMPTY`), with its document, line and text, and `coverage_complete` is `false`. In a table row that the recognizer reports as `UNPARSED_ROW`, an exponent-shaped unit column is recognized by text only. This is bounded syntactic rejection. It is not a promise that every input is processed quickly.

### PDF limits

These limits apply to the PDF engine (`app/ingest.py`), which the web interface uses only with the local opt-in `SPECFORGE_ENABLE_LOCAL_PDF_UI=1`.

- **Per file:** at most 10 pages. The page count comes from the PDF page tree, not from the page count the file declares.
- **Across both uploads:** at most **12 audit documents in total**. Each PDF page is one document and each text file is one document, so two 6-page PDFs (or a 10-page and a 2-page PDF) run, while 7 + 6 or 7 + 7 pages are refused **before** any text is read, with the message `DOCUMENT_LIMIT_EXCEEDED`. Blank pages count too. Nothing is audited when the pair is refused. The same 12-document limit applies to `POST /audit` (HTTP 422).
- **Refused as a whole file (`PDF_LIMIT_EXCEEDED`, nothing from that file is audited):** more than 400,000 bytes of decoded page content on one page, more than 1,000,000 bytes over all pages, more than 64 content streams on one page, more than 500,000 characters of extracted text over all pages, more than 3 form-object invocations on one page, more than 16 form objects (or nesting deeper than 4) reachable from one page, or a page tree or stream that exceeds the pypdf 6.21.4 safety limits set per upload (`apply_configuration`, which is local to the running thread and does not change global state). The size checks run before text extraction starts.
- **Not guaranteed:** these are size and structure ceilings, not a CPU-time or memory guarantee. A PDF inside the limits can still take about a second of CPU time (measured on one developer machine with synthetic files), and parsing is not run in a separate process with enforced time and memory limits. Public hosting of untrusted PDFs is still a risk that the project owner has to accept or remove (for example by disabling PDF upload on the hosted app).
- `pypdf==6.21.4` is a direct dependency, already pinned in `requirements.txt` (line 11). The limits above were written for and tested with that exact version. A different `pypdf` version needs a new review of these limits.

### Evidence in the interface and the Markdown report

A gap that comes from two rows (`DIMENSION_MISMATCH`, `TEMPERATURE_SEMANTICS`) or from repeated rows (`DUPLICATE_IDENTIFIER`, `AMBIGUOUS_COMPARISON`) shows every original row separately, each with its file (for a PDF page: `file.pdf:page-N`), its line and its whole text. In the Markdown report each row is one indented list entry; a line break inside an excerpt is shown as a visible `⏎` marker and is never cut off. A conflict or equivalent card shows the pair with the largest difference between the two documents when a document repeats the item. The JSON result is unchanged.

### Number handling

- The effective tolerance is `max(allowed difference, 1e-12)`. Two values are treated as equal when their relative difference `|a - b| / max(|a|, |b|)` is not larger than that number. At an allowed difference of 0 the comparison is therefore **not exact equality**: values that differ by 1e-12 or less (relative) are treated as equal, and such a difference is not reported. The floor exists because unit conversion uses binary floating point: `12 L/min` and `0.0002 m^3/s` differ by about 2e-16 after conversion to SI. Measured conversion error over the tested unit pairs stays below 1e-14. A relative difference above 1e-12 (for example `1e-11`) is still reported at an allowed difference of 0. The reported `tolerance` stays the value you chose (and `effective_tolerance` shows what was enforced). If your data needs a comparison finer than 1 part in 10^12, this tool does not provide it. The result reports both numbers: `tolerance` is the request and `effective_tolerance` is what was enforced (`1e-12` when the request is smaller); the Markdown report says "requested … enforced …" when they differ. The comparison is **inclusive**: a pair whose relative difference is exactly the limit is within it (99 m against 100 m at 1 %). For values that are exactly representable in binary and for unit factors that are exact, this holds exactly; a decimal text that is not exact in binary (0.099) or a unit factor that rounds (mm to m) can move a pair that is exactly on the limit by about 1e-16 to either side, and no extra epsilon is added. The interface writes `=` only for differences at rounding-noise level (at most 1e-12); any other pair inside the tolerance is shown as `≈ … (within tolerance)`.
- The calculation cannot overflow: values are scaled before they are subtracted (`1.7e308` against `-1.7e308` gives a relative difference of 2). Zero against zero is equal; zero against a non-zero value is a relative difference of 1.
- A number that is too large for a 64-bit float, a non-zero number that rounds to zero, or a converted value below the smallest normal float (about 2.2e-308) is **not compared**. The row is reported as `UNSUPPORTED_UNIT` with the reason `NumericRangeError` and the audit is incomplete.
- Results, JSON and Markdown never contain `NaN` or `Infinity`. If a non-finite number ever appeared in a result, the API answers HTTP 422 with `NUMERIC_RANGE`, the MCP tool returns an error, and the web interface shows `AUDIT_ERROR`; no partial output is produced.

### What is recognized, and what may be missed

Recognizable unsupported measurement-like rows are listed and remain un-compared; other unrecognized formats may be missed. A result without conflicts applies only to the rows that were compared. The recognizer is a shape heuristic; its precision and recall have **not** been measured.

- **Recognized (reported as `UNPARSED_ROW`, never compared):** a line split by `|` or by `,` into three or more cells where some cell from the third on is a number, optionally led by `max`, `min`, `nom`, `typ`, `approx`, `about`, `ca` or a sign/approximation symbol, and optionally followed by one unit word. Unit words include the engineering glyphs `Ω` (Greek omega and the ohm sign), `℃` and `℉`, recognized by shape only: nothing is converted, and no other character is rewritten for matching. Examples: `| P-102 | Feed pump | pressure | 10 bar |`, `| RACK-3 | heater | resistance | 10 Ω |`, `P-102 | pressure | bar | 10`, `PUMP | pressure | max 10 bar`, `P-102,Feed pump,pressure,10 bar` in a `.csv`, and `P-102,pressure,10 bar` in a `.txt`, a `.md` or the MCP tool. A tag does not need to contain a digit. Comma rows outside `.csv` must start with an identifier-like first cell.
- **Parsing is unchanged.** Comma rows are still parsed and compared only in `.csv` files (`P-101,pressure,10 bar` or `P-101,pressure,10,bar`). A comma row in a `.txt`, a `.md` or the MCP tool is now warned about instead of being ignored, but it is not compared.
- **Table headings and horizontal rules.** The line above a genuine Markdown table delimiter row (`| --- | --- | --- |`, with the same number of columns, counting only unescaped pipes) is a table heading and is not read as a row. A bare `---` line (a horizontal rule or a heading underline) is **not** a delimiter row and never hides the line above it.
- **Known false positives (conservative warnings):** `Rev | Date | 2026-11-13`; list-like rows such as `Item,count,3 pieces`; columns named with a word that the unit library accepts as a unit, such as `pc`, `pcs` or `A` (`| BV-44 | Isolation valve | pc | 4 |`); and metadata rows in a `.csv` whose third cell starts with a digit.
- **Known to be missed (no warning):** description-first comma rows outside `.csv` (`Feed pump,P-102,pressure,10 bar`), a value inside a sentence (`design value is 10 bar`), two-cell rows (`P-102 | 10 bar`), a unit followed by extra words (`10 bar design`), semicolon or tab delimiters, ranges and scientific notation or decimal commas in a late cell, a zero-width space inside a qualifier, a row that mixes `|` and `,` inside one line, unit glyphs other than `Ω`, `℃` and `℉` (for example `Å`, `‰` and the compatibility signs `㎜` and `㎏`), full-width delimiters, and a bare number after an unknown unit word. Do not read "no warning" as "no such row". On Python 3.11 (Pint 0.25.x) a bare number after an `Nm` cell is recognized and on Python 3.12 (Pint 0.26.x) it is not.
- **Line limit and speed:** a line that contains `|` or `,` and is longer than 2,000 characters is not read. It is reported as `LINE_TOO_LONG` (coverage incomplete). Blank lines and lines without `|` or `,` are skipped. The 200,000-character and 5,000-line document limits are unchanged. Row matching is bounded, **not linear-time for every supported line**: an independent serial run of 99 lines of exactly 2,000 characters took about 1.9 s.
- **Input limits.** `.streamlit/config.toml` sets `server.maxUploadSize = 2` (megabytes). In the one browser that was tested, Brave on macOS with Streamlit 1.67.0, the upload widget refused a 2,000,001-byte file and accepted 2,000,000 bytes. That is not a general statement about all browsers: the installed Streamlit frontend chooses its megabyte base from the platform (an offline run of its own functions gave 2,097,152 bytes for a Windows platform string and 2,000,000 for macOS or Linux), and a real Windows browser run was **not verified**. Streamlit's server-side check uses 2 MiB (2,097,152 bytes) plus its multipart framing. The application keeps an exact guard of 2,000,000 bytes (`FILE_TOO_LARGE`) for uploaded files. The JSON API is a different path: `POST /audit` takes document text, never calls uploaded-file ingestion and returns HTTP 422 at the 200,000-character or 5,000-line limit, not `FILE_TOO_LARGE`. A text file is also limited to 200,000 characters, much less than the byte limit.

The optional field `dimension_key` in results is informational (sorted `[dimension]^exponent` terms, or `dimensionless`). The engine compares Pint dimensionality directly.

## P2 foundation (not a writing review)

[`app/ste_checker.py`](app/ste_checker.py) is a list-free foundation for a future technical-writing review: it protects numbers, identifiers, quoted text, explicit math and caller-supplied project terms with exact source offsets, marks `WARNING`/`CAUTION` paragraphs, and abstains when a boundary is ambiguous. It returns **no findings, no suggestions and no rewritten text**, it consults no word list, and it is not connected to the UI, API or MCP tool. The writing rules themselves are blocked pending owner decisions. See [`.kiro/specs/p2-ste-writing-review/`](.kiro/specs/p2-ste-writing-review/). This is not an ASD-STE100 checker and makes no conformance claim.

## Working with Kiro

- [`.kiro/specs/`](.kiro/specs/): requirements, design and tasks (`specforge/` is the bootstrap MVP; `engineering-auditor/`, `p1-evidence-first-audit/` and `p2-ste-writing-review/` are the implementation specifications).
- [`.kiro/steering/`](.kiro/steering/): product and engineering rules.
- [`.kiro/hooks/test-python-on-save.json`](.kiro/hooks/test-python-on-save.json): runs `tests/test_core.py` and `tests/test_api.py` when a Python file in `app/` or `tests/` is saved. The hook command itself was run and passes; a live trigger inside the Kiro IDE has **not** been observed.
- [`docs/KIRO_CLI_SESSION_01.md`](docs/KIRO_CLI_SESSION_01.md) holds the bootstrap instructions; [`docs/KIRO_CLI_SESSION_01_EXECUTION_LOG.md`](docs/KIRO_CLI_SESSION_01_EXECUTION_LOG.md) is the execution log of the first implementation session, with its provenance note.
- [`scripts/checkpoint_refresh.sh`](scripts/checkpoint_refresh.sh) and `scripts/checkpoint_state.py` are optional development tooling that refresh local code indexes. They need the external tools `codebase-memory-mcp` and `graphify` and are not needed to run or test the application. After each refresh the script checks that the code index cannot reach a private directory: every non-git directory next to the repository (plus `CHECKPOINT_PRIVATE_PATHS`, minus `CHECKPOINT_ALLOW_PATHS`; both are `:`-separated paths) is protected, and an indexed project inside, equal to or above one, or a symlink in the repository leading to one, marks the index stale. If the check cannot run, the index is also marked stale. The script reports success (`RESULT: INDEX_REFRESHED` or `NO_CHANGE`, exit 0) only after both baseline writes returned 0 and the state file read back from disk (`verify-recorded`) holds both indexes as fresh for the same scan; otherwise it prints `RESULT: BASELINE_NOT_PERSISTED` and exits 4 (the state may be partially updated, and the message says so). `verify-cbm` accepts the coverage answer only if the child command exited 0, the returned paths are exactly the requested paths (no missing, extra, duplicate or re-spelled path), the result is not truncated and the index generation is confirmed. The summary line states `llm_tokens=0` only when graph.json carries both token counters as zero; otherwise it says `llm_tokens=UNKNOWN`. These checks cover trusted, manual tooling; they were tested with stubs and no real index was refreshed.

## Known limits of the review

- **Coverage is bounded.** SpecForge reads the formats and row layouts listed in [Source format and limits](#source-format-and-limits). It does not support every file or layout, and "not listed" does not mean "checked". It is not a certification of any document.
- **File-name check.** The uploader can show a misleading name when it contains invisible text-direction characters. SpecForge blocks 12 such characters. It does not prevent all Unicode look-alike names.
- **Accessibility.** No accessibility conformance is claimed. Keyboard and layout checks were run only in a headless Brave browser on macOS with synthetic files. Physical keyboard use, screen readers, real browser zoom, real devices and other browsers have **not** been tested. Known gaps: at narrow widths a selector label can sit partly under the page header, the focus border of the finding selector is thin, some targets are 24 to 32 px, and the native copy button of a code block is not reliably reachable by keyboard.
- **Review.** Checks were made by the author, by automated tests (GitHub Actions on Python 3.11 and 3.12) and by earlier independent reviews of earlier states. They are not a full independent review of the final release candidate.
- **Dev Container (development only, issue #39, not fixed).** `.devcontainer/devcontainer.json` starts Streamlit with `--server.enableCORS false --server.enableXsrfProtection false`, uses a moving image tag (`1-3.11-bookworm`), and its setup commands are not fail-fast and install `streamlit` unpinned. These settings apply only to a Dev Container or Codespace started from that file. They are **not** the settings of the Streamlit Community Cloud app, which does not read that file. Do not expose a Dev Container port to untrusted users. Remediation is planned after the contest.
- **Public PDF upload.** From this revision on, the web interface refuses PDF unless a local run sets `SPECFORGE_ENABLE_LOCAL_PDF_UI=1`. A deployed revision that predates this change still accepts PDF. This README does not claim that the hosted app refuses PDF: the running commit is unknown, and no hosted check of this change has been made. With the local opt-in, PDFs are untrusted input: the limits in [PDF limits](#pdf-limits) reduce the risk but do not bound CPU time or memory (no isolated worker). No independent security review of the PDF engine was completed.
- **Hosted app.** The running commit of the public app is **UNKNOWN**, and this README does not claim hosted quality checks of the interface that is currently deployed (see [Hosted operation](#hosted-operation-streamlit-community-cloud)).

## Kiroween submission status

The contest requires meaningful use of Kiro, a public repository with an open-source license and a tracked `.kiro/` directory, a working application URL, and a public video under three minutes. Official rules: <https://kiroween.devpost.com/rules>.

- **Source, license and `.kiro/`:** covered by this repository.
- **Application URL:** a public Cloud app exists (see [Hosted operation](#hosted-operation-streamlit-community-cloud)). The running commit of that app is **UNKNOWN**, and this README does not claim hosted quality checks of the interface that is currently deployed.
- **Demo video:** public on YouTube: <https://youtu.be/7PDI352eFmg> ("SpecForge - Engineering Spec & SI-Unit Auditor | Kiroween 2026 Demo"). When this README was updated, YouTube listed it as public, not unlisted, with a length of 177 seconds (2:57).
- **Devpost submission:** this README does **not** claim that the Devpost submission is complete.

## Contributing and CI

GitHub Actions (`.github/workflows/ci.yml`) runs `pip install -r requirements.txt`, `pip check` and `pytest -q` on Python 3.11 and 3.12 (Ubuntu 24.04). It runs for pull requests to `development` and for pushes to `development` and `main`.

- **Confirmed by CI:** run [47235113594](https://github.com/ErenTahiroglu/SpecForge/actions/runs/47235113594) on commit `bd095f1` passed on Python 3.11 and on Python 3.12. This is a record of that commit. A later commit needs its own CI run.
- **Local results (not CI):** on the maintainer's macOS machine, the full suite passed with 3,070 test cases on Python 3.11 and on Python 3.12 at that commit. The test suite has 801 test functions. Parametrized tests make up the difference.

Run `python -m pytest -q` before you open a pull request.

## License

MIT © 2026 Eren Tahiroğlu. See [LICENSE](LICENSE). Third-party packages keep their own licenses. None is copied into this repository.
