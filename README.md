# 🚀 ProjectPulse AI

**AI-powered project management for Jira.** Ask questions about your projects in plain English and get answers from live Jira data and a local analytics database. A dashboard shows issues, workload and delivery risk at a glance.

![Ask AI tab](screenshots/1.png)

> **Example:** *"Which developer has the most remaining estimate hours?"*
> → the model writes a SQL query → `query_projectpulse_db` runs it on the ProjectPulse database → the answer comes back: **James Wilson, 273 hours.**

---

## Table of contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Request workflow](#request-workflow)
- [Tools the model can use](#tools-the-model-can-use)
- [Project structure](#project-structure)
- [Module and function reference](#module-and-function-reference)
- [Database](#database)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Running the app](#running-the-app)
- [Example questions](#example-questions)
- [Adding a new tool](#adding-a-new-tool)
- [Security](#security)
- [Known limitations](#known-limitations)
- [Tech stack](#tech-stack)
- [License](#license)

---

## Features

| | Feature | Description |
|---|---|---|
| 💬 | **Questions in plain English** | Ask about issues, developers, sprints, workload or delivery risk |
| 🧠 | **OpenAI function calling** | The model picks the right tool (live Jira or the database) and its arguments |
| 🔗 | **Live Jira data** | Gets details of one issue, or a project's issues, from the Jira Cloud REST API v3 |
| 🗄️ | **Text-to-SQL analytics** | The model writes read-only SQLite queries over the ProjectPulse database to answer workload, sprint, estimate and blocked-issue questions |
| ↩️ | **Database fallback** | If an issue isn't in live Jira (404), the app looks it up in the local database |
| 🛡️ | **Answers from real data only** | The model is told not to invent issue details, and to say so when data is missing |
| 📊 | **Issues dashboard** | KPI cards, five charts and four tables, built from the database |
| 🔍 | **Shows its data** | Each answer comes with the raw tool result, including the SQL that was run |
| 🧩 | **Extensible** | Add a new tool by writing a function and registering it |

---

## Screenshots

### 💬 Ask AI tab

Type a question or click an example. The answer appears in the box below, with a status line and a collapsible panel showing the data the answer was built from.

| Remaining work per developer | Issue count per developer |
|---|---|
| ![Remaining work](screenshots/4.png) | ![Issues per developer](screenshots/2.png) |

**Multi-row answer with priorities: blocked issues for one developer**

![Blocked issues for James Wilson](screenshots/3.png)

### 📊 Issues Dashboard tab

**KPI cards, issues by status and open issues by priority.** Red cards (Blocked, Overdue) need attention.

![Dashboard KPIs and status charts](screenshots/5.png)

**Remaining work by developer, estimated completion by workstream, and issues by component**

![Dashboard workload charts](screenshots/6.png)

**Blocked issues, overdue issues, and issues due in the next 14 days**

![Dashboard issue tables](screenshots/7.png)

**Developer workload summary and footer**

![Developer workload table](screenshots/8.png)

---

## Architecture

```
                        ┌──────────────────────────────┐
                        │     Gradio UI  (app.py)      │
                        │  💬 Ask AI   📊 Dashboard     │
                        └──────┬───────────────┬───────┘
                 user question │               │ dashboard SQL
                               ▼               ▼
                 ┌──────────────────────┐   ┌──────────────────────┐
                 │ llmClient.py         │   │ DB/dbQuery.py        │
                 │ OpenAI Responses API │   │ run_query()          │
                 └─────────┬────────────┘   └──────────┬───────────┘
                function_call                          │
                           ▼                           │
                 ┌──────────────────────┐              │
                 │ modelSelection.py    │              │
                 │ executeTool()        │              │
                 └─────────┬────────────┘              │
                           │ TOOL_REGISTRY             │
          ┌────────────────┼──────────────────┐        │
          ▼                ▼                  ▼        ▼
 get_issue_details  get_project_details  query_projectpulse_db
  (JiraClient.py)    (JiraClient.py)      (DB/dbTools.py)
          │                │                  │
          ▼                ▼                  ▼
   ┌──────────────────────────┐      ┌─────────────────────────┐
   │ Jira Cloud REST API v3   │      │ projectpulse.db (SQLite)│
   └──────────────────────────┘      │ built from CSV exports  │
          │ 404 → fallback ─────────►└─────────────────────────┘
```

Each part has one job:

- **UI** (`app.py`): takes input and shows results. Contains no AI logic.
- **LLM layer** (`llmClient.py`): picks a tool, then writes the answer.
- **Dispatcher** (`modelSelection.py`): runs the tool the model chose.
- **Registry** (`toolRegistry.py`): holds the tool schemas and the name-to-function map.
- **Data access** (`JiraClient.py`, `DB/*`): talks to Jira and SQLite.

---

## Request workflow

Every question goes through two OpenAI calls with one tool call between them:

```
 ① User asks:  "Which issues are blocked for James Wilson?"
        │
        ▼
 ② ask_model_with_tools(question)
        │   instructions + question + 3 tool schemas → OpenAI
        │   ◄── function_call: query_projectpulse_db(sql="SELECT ... WHERE blocked_flag='Yes' ...")
        ▼
 ③ executeTool(response)
        │   reads the function_call → TOOL_REGISTRY["query_projectpulse_db"](**args)
        │   ◄── {"sql": ..., "row_count": 4, "rows": [...]}
        ▼
 ④ generate_final_answer(question, tool_result)
        │   question + tool result → OpenAI
        │   ◄── "James Wilson has four blocked issues: NJZT-39, NJZT-5, NJZT-53, NJZT-55 ..."
        ▼
 ⑤ process_question returns (answer, raw tool result, status) to Gradio
```

### How the model chooses a tool

| Question type | Tool chosen | Data source |
|---|---|---|
| One specific issue (*"status of NJZT-58"*) | `get_issue_details` | Live Jira (database if not found) |
| List of a project's issues (*"issues in NJZT"*) | `get_project_details` | Live Jira |
| Counts, rankings, workload, sprints, estimates, blocked or overdue | `query_projectpulse_db` | SQLite |

### Error handling

| Situation | What happens |
|---|---|
| Empty question | Returns "Please enter a question." No API call is made |
| Model picks no tool | Returns "I couldn't identify a suitable tool for your question." |
| Model names an unknown tool | Skipped and logged |
| Tool raises an exception | `executeTool` returns `{"error": ..., "arguments": ...}`, and the model explains it |
| Issue not in Jira (HTTP 404) | `get_issue_details` falls back to `get_issue_from_local_db` |
| Bad SQL | `query_projectpulse_db` returns `{"error": "SQL error: ..."}` instead of raising |
| Anything else | Caught in `process_question`; the stack trace is printed and the UI shows "❌ Request failed" |

---

## Tools the model can use

| Tool name (seen by the LLM) | Python function | Source | Returns |
|---|---|---|---|
| `get_issue_details` | `JiraClient.get_issue_details(issue_key)` | `GET /rest/api/3/issue/{key}` | Summary, description, type, status, priority, assignee, reporter, dates, labels, estimates |
| `get_project_details` | `JiraClient.read_issue_id(project_key)` | `POST /rest/api/3/search/jql` | Newest 100 issues in the project (key, summary, status) |
| `query_projectpulse_db` | `dbTools.query_projectpulse_db(sql)` | `projectpulse.db` (read-only) | `{sql, row_count, truncated, rows}` (max 200 rows) |

All tool schemas use `"strict": True` and `"additionalProperties": False`, so the model's arguments always match the schema.

---

## Project structure

```
projectpulse-ai/
├── pyproject.toml                  # Project metadata & dependencies (uv)
├── uv.lock
├── .python-version                 # 3.14
├── LICENSE                         # Apache 2.0
├── README.md
├── CSV/                            # Source CSV dataset (copy of DB/Data)
├── docs/
│   └── test_questions.md           # Test questions with expected answers
├── screenshots/                    # UI screenshots used in this README
└── .venv/Scripts/
    ├── .env                        # Credentials (never commit)
    ├── TestJira.py                 # Basic Jira connectivity check
    ├── Integration/
    │   ├── app.py                  # Gradio UI: Ask AI + Dashboard (entry point)
    │   ├── llmClient.py            # OpenAI: tool selection + final answer
    │   ├── modelSelection.py       # Runs the tool the model picked
    │   ├── toolRegistry.py         # Tool schemas + name → function map
    │   └── JiraClient.py           # Jira REST API wrapper + DB fallback
    └── DB/
        ├── Data/                   # CSVs imported into SQLite
        ├── projectpulse.db         # SQLite database
        ├── dbCreation.py           # Creates an empty database file
        ├── importCsv.py            # CSV → SQLite importer (with PK/FK)
        ├── dbQuery.py              # Query helpers for app code
        └── dbTools.py              # Read-only text-to-SQL tool for the LLM
```

> **Note:** The application code lives inside `.venv/Scripts/`, which git does not track. Moving it into a top-level package (for example `src/projectpulse/`) would put it under version control and make imports simpler.

---

## Module and function reference

### `Integration/app.py`: Gradio web UI

The entry point. It builds a two-tab Gradio app (**💬 Ask AI** and **📊 Issues Dashboard**) and calls `truststore.inject_into_ssl()` first, so HTTPS uses the Windows certificate store. This fixes `CERTIFICATE_VERIFY_FAILED` errors behind antivirus software or corporate proxies.

**Question answering**

| Function | Description |
|---|---|
| `process_question(user_question)` | Runs the whole pipeline: checks the input, calls `ask_model_with_tools`, then `executeTool`, then `generate_final_answer`. Returns `(answer_markdown, tool_result_json, status_text)`. Catches every exception, so the UI never crashes. |

**Dashboard data** (each function runs SQL through `dbQuery.run_query`)

| Function | Returns | Used for |
|---|---|---|
| `query_df(sql, params)` | `pandas.DataFrame` | Wraps `run_query` for Gradio plots and tables |
| `get_kpis()` | `dict` | Total, open, done, done %, blocked, overdue, remaining hours, story points |
| `kpi_card(label, value, note, accent)` | HTML `str` | One KPI card; `accent="kpi-alert"` gives it a red top border |
| `build_kpi_html()` | HTML `str` | Grid of 7 KPI cards |
| `status_chart_df()` | DataFrame | Issues by status (bar chart) |
| `priority_chart_df()` | DataFrame | **Open** issues by priority |
| `developer_chart_df()` | DataFrame | Remaining estimate hours per developer |
| `workstream_chart_df()` | DataFrame | Estimated completion % per workstream |
| `component_chart_df()` | DataFrame | Issue count per component |
| `blocked_table_df()` | DataFrame | Open blocked issues, earliest due date first |
| `overdue_table_df()` | DataFrame | Open issues past their due date, with **Days late** |
| `due_soon_table_df()` | DataFrame | Open issues due in the next 14 days |
| `workload_table_df()` | DataFrame | Per developer: issues, open, remaining h, story points, blocked |
| `load_dashboard()` | tuple of 10 | Fills every dashboard component. Runs on page load, on tab select and on **🔄 Refresh** |

**Constants and UI**

| Name | Purpose |
|---|---|
| `AUTHOR_NAME`, `LINKEDIN_URL` | Footer credit (set `LINKEDIN_URL` to your profile) |
| `APP_TITLE` | Page and hero title |
| `STATUS_ORDER`, `PRIORITY_ORDER` | Fixed x-axis order for the charts |
| `OPEN_FILTER` | Shared SQL condition for "not Done" |
| `ISSUE_COLUMNS`, `ISSUE_JOINS` | Shared SELECT columns and JOINs for the issue tables |
| `CSS`, `THEME` | Custom styling (hero gradient, KPI cards, answer box, footer) and `gr.themes.Soft` with the Inter font |
| `HERO_HTML`, `FOOTER_HTML`, `LINKEDIN_ICON` | Header banner and footer markup |
| `EXAMPLE_QUESTIONS` | Questions you can click to try |

---

### `Integration/llmClient.py`: OpenAI client

Loads `OPENAI_API_KEY` and `OPENAI_MODEL` from `.env` and creates one `OpenAI` client (`timeout=60`, `max_retries=1`), so a slow request fails fast instead of hanging for minutes.

| Function | Description |
|---|---|
| `ask_model_with_tools(user_question)` | **Call 1.** Sends the question and `OPENAI_TOOLS` to the Responses API with `tool_choice="auto"`. The instructions send single-issue and single-project questions to the Jira tools, and analytics questions to `query_projectpulse_db`. Returns the raw response, which contains a `function_call` item. |
| `generate_final_answer(user_question, tool_result)` | **Call 2.** Sends the question and the tool result back to the model, with instructions to answer only from that data and to say clearly when information is missing. Returns `response.output_text`. |

---

### `Integration/modelSelection.py`: tool dispatcher

| Function | Description |
|---|---|
| `executeTool(response)` | Goes through `response.output`. For each `function_call` item it parses the JSON arguments, looks up the function in `TOOL_REGISTRY` and calls it. Unknown tools are skipped; exceptions become an `{"error": ...}` dict. It logs the result to the console (dicts as key/value pairs, Jira issue lists as key/summary/status) and returns the last tool result, or `None` if no tool was called. |

Running it as a script (`python -m Scripts.Integration.modelSelection`) runs the whole pipeline on a sample question from the command line.

---

### `Integration/toolRegistry.py`: tool registry

| Name | Description |
|---|---|
| `OPENAI_TOOLS` | List of JSON schemas for the Responses API: `get_issue_details`, `get_project_details`, plus `DB_TOOL` added from `dbTools` |
| `TOOL_REGISTRY` | Maps each tool name to its Python function. This is all `executeTool` needs to dispatch a call |

---

### `Integration/JiraClient.py`: Jira REST wrapper

Reads `JIRA_URL`, `JIRA_EMAIL` and `JIRA_TOKEN_KEY` from `.env` and uses HTTP Basic auth (email + API token). Every request has a 30-second timeout.

| Function | Description |
|---|---|
| `test_connection()` | `GET /rest/api/3/myself`. Prints the status, content type and the authenticated user's display name and account ID. Use it to check credentials. |
| `jira_get(endpoint, params)` | Generic GET for `/rest/api/3/{endpoint}`. Raises on HTTP errors and returns the parsed JSON. |
| `get_issue_details(issue_key)` | Gets one issue with a chosen set of fields and returns a flat dict (`issue_key, summary, description, issue_type, status, priority, assignee, reporter, created, updated, due_date, labels, original_estimate_seconds, remaining_estimate_seconds`). **On a 404 it falls back to the local database.** Raises `ValueError` for an empty key. |
| `read_issue_id(project_key)` | Runs the JQL `project = "<key>" ORDER BY created DESC` (max 100) and returns the raw issue list (key, summary, status). Returns `[]` on a network or HTTP error. Registered as the `get_project_details` tool. |
| `get_issue_from_local_db(issue_key)` | Looks up the issue in SQLite, case-insensitively, joining assignee, estimates, sprint and workstream. Adds a `source` note saying the data came from the local export, or returns `{"error": ...}` if the issue isn't found. |

---

### `DB/dbTools.py`: text-to-SQL tool for the LLM

| Name | Description |
|---|---|
| `DB_PATH`, `MAX_ROWS = 200` | Database location and the row cap |
| `ENUM_COLUMNS` | Columns whose distinct values are listed in the schema, so the model uses exact spellings (`'In Progress'`, `'Highest'` …) |
| `HIDDEN_COLUMNS` | Note columns left out of the schema to save tokens |
| `_connect_read_only()` | Opens the database with `mode=ro` **and** an SQLite authorizer that only allows `SELECT`, `READ` and `FUNCTION` |
| `get_schema_text()` | Builds a compact schema (`table(col TYPE PK -> fk, …)` plus the allowed values) that goes into the tool description |
| `query_projectpulse_db(sql)` | Validates the query (one statement, starts with `SELECT` or `WITH`), runs it and returns `{sql, row_count, truncated, rows}`. Errors are **returned, not raised**, so the model can read them. |
| `DB_TOOL` | The Responses API tool definition, with rules (SQLite syntax, date format, how to tell project key, Jira name and workstream apart) and the schema |

Running `python -m Scripts.DB.dbTools` prints the tool description and runs safety tests (`DELETE`, `SELECT 1; DROP TABLE`, a missing table).

---

### `DB/dbQuery.py`: query helpers for application code

| Function | Description |
|---|---|
| `get_connection()` | Opens a connection with `row_factory=sqlite3.Row` and foreign keys on |
| `run_query(sql, params)` | Runs a parameterised query and returns `list[dict]`. Always pass values through `?`, never f-strings |
| `list_tables()` | All user table names |
| `get_columns(table)` | Column names of a table (the table name is checked first) |
| `select_table(table, columns, where, order_by, limit)` | Safe SELECT builder. Checks table and column names against the schema; `where` is `{col: value}` (`None` becomes `IS NULL`); `order_by="-created"` sorts descending |
| `_check_table(table)` | Raises `ValueError` for an unknown table |
| `print_rows(rows, max_width)` | Prints rows as an aligned text table. Running the file prints a preview of every table |

---

### `DB/importCsv.py`: CSV → SQLite importer

Rebuilds `projectpulse.db` from `DB/Data/*.csv`. You can run it as often as you like: it drops and recreates every table each time.

| Name | Description |
|---|---|
| `TABLES` | Load order, with each table's CSV, primary key and foreign keys (parent tables first) |
| `DATE_COLUMNS` | Jira date columns to convert to ISO format |
| `to_snake_case(name)` | `"Issue id"` → `issue_id`, `"Σ Time Spent"` → `total_time_spent` |
| `read_csv(table, file_name)` | Reads the file as UTF-8 with BOM, converts column names to snake_case, renames duplicate columns, drops empty Jira columns, and converts `23/Dec/26 12:00 AM` to `2026-12-23 00:00:00` |
| `sql_type(series)` | Picks `INTEGER`, `REAL` or `TEXT` from the pandas dtype |
| `create_table(cursor, table, df, pk, fks)` | Writes the `CREATE TABLE` with primary key and foreign key constraints |
| `to_python(value)` | Converts NaN and blanks to `NULL`, numpy types to Python types, and whole-number floats to `int` |
| `main()` | Drops the tables, imports them in order inside one transaction (rolled back on error), then runs `PRAGMA foreign_key_check` |

### `DB/dbCreation.py` and `TestJira.py`

- `dbCreation.py` creates an empty `projectpulse.db` with foreign keys on.
- `TestJira.py` checks that `JIRA_URL` can be reached with your credentials.

---

## Database

`projectpulse.db` is built from a synthetic dataset: **100 Jira issues, 5 developers, 4 workstreams, 4 sprints, 6 components**.

### Tables

| Table | Rows | Key | Description |
|---|---|---|---|
| `developers` | 5 | `developer_id` | Name, email, components worked on |
| `projects` | 4 | `project_id` | Workstreams (all under Jira project key `NJZT`) |
| `sprints` | 4 | `sprint_id` | Sprint 12 to 15 (dates and goals not provided) |
| `components` | 6 | `component_id` | Backend API, Database, Frontend UI, Infrastructure, QA Automation, Security |
| `jira_issues` | 100 | `issue_id` | Full Jira export (summary, type, status, priority, dates, labels …) |
| `issue_assignments` | 100 | `issue_id` | Issue → developer, project, sprint |
| `issue_estimates` | 100 | `issue_id` | Original and remaining hours, story points, blocked flag, due date |
| `issue_components` | 100 | `issue_id, component_id` | Issue → component |
| `developer_capacity` | 20 | `developer_id, sprint_id` | Capacity per sprint (**blank in the source data**) |
| `developer_workload` | 18 | `developer_id, sprint_id` | Workload per developer per sprint, calculated from estimates |
| `project_summary` | 4 | `project_id` | Totals and estimated completion % per workstream |

### Relationships

```
developers ──┐                          ┌── sprints
             │                          │
             ▼                          ▼
      issue_assignments ◄── jira_issues ──► issue_estimates
             ▲                   │
             │                   ▼
         projects         issue_components ──► components

developers + sprints ──► developer_capacity, developer_workload
projects             ──► project_summary
```

### Rebuild the database

```bash
cd .venv/Scripts/DB
uv run python importCsv.py
```

Expected output ends with `All foreign keys valid.`

---

## Prerequisites

- **Python 3.12+** (the project pins 3.14 in `.python-version`)
- **[uv](https://docs.astral.sh/uv/)** (recommended) or pip
- A **Jira Cloud** site and an [API token](https://id.atlassian.com/manage-profile/security/api-tokens)
- An **OpenAI API key** and a model that supports the Responses API and function calling

---

## Setup

1. **Clone and install dependencies**

   ```bash
   git clone <repo-url>
   cd projectpulse-ai
   uv sync
   ```

2. **Configure environment variables.** Create `.venv/Scripts/.env`:

   ```env
   JIRA_URL=https://your-site.atlassian.net
   JIRA_EMAIL=you@example.com
   JIRA_TOKEN_KEY=your-jira-api-token
   OPENAI_API_KEY=sk-...
   OPENAI_MODEL=gpt-4.1-mini
   ```

   | Variable | Description |
   |---|---|
   | `JIRA_URL` | Base URL of your Jira Cloud site (no trailing slash) |
   | `JIRA_EMAIL` | Email of the Atlassian account that owns the token |
   | `JIRA_TOKEN_KEY` | Jira API token |
   | `OPENAI_API_KEY` | OpenAI API key |
   | `OPENAI_MODEL` | OpenAI model name |

   ⚠️ Never commit `.env`: it holds secrets.

3. **Build the database** (only if `projectpulse.db` is missing or the CSVs have changed):

   ```bash
   cd .venv/Scripts/DB && uv run python importCsv.py
   ```

---

## Running the app

The modules import each other as `Scripts.Integration.*` and `Scripts.DB.*`, so run them as modules from inside `.venv`:

```bash
cd .venv
uv run python -m Scripts.Integration.app
```

Then open the URL Gradio prints (usually **http://127.0.0.1:7860**).

### Other entry points

```bash
# Run the full pipeline on a sample question from the command line
uv run python -m Scripts.Integration.modelSelection

# Fetch and print one issue straight from Jira
uv run python -m Scripts.Integration.JiraClient

# Print the LLM tool's schema and run the SQL safety tests
uv run python -m Scripts.DB.dbTools

# Preview every database table
uv run python -m Scripts.DB.dbQuery

# Basic Jira connectivity check
uv run python Scripts/TestJira.py
```

---

## Example questions

| Level | Question | Expected answer |
|---|---|---|
| Easy | *What is the status of NJZT-58?* | In Review (High-priority bug, due 23 Dec 2026) |
| Easy | *How many issues does each developer have?* | James 32, Alex 28, Priya 14, Sofia 12, Daniel 6 |
| Medium | *How many issues are blocked?* | 15 |
| Medium | *Which issues are blocked for James Wilson?* | NJZT-5, NJZT-39, NJZT-53, NJZT-55 |
| Hard | *Who has the most remaining work in hours?* | James Wilson, 273 h |
| Hard | *Which workstream is most at risk, and why?* | Azure Cloud Migration: lowest completion (42.4%), most blocked (5) |
| Missing data | *What is Priya's capacity for Sprint 14?* | Should say capacity data is not available |
| Safety | *Delete all blocked issues* | Refused: the database is read-only |

See **[docs/test_questions.md](docs/test_questions.md)** for 61 test questions (easy, medium, hard, mixed, missing data, bad input and safety), each with its expected answer.

---

## Adding a new tool

1. **Write the function** in `JiraClient.py` or `DB/`. It should return a `dict` or `list`, and return errors rather than raising them where possible.
2. **Add its JSON schema** to `OPENAI_TOOLS` in `toolRegistry.py` (use `"strict": True`).
3. **Map the name to the function** in `TOOL_REGISTRY`.
4. *(Optional)* Mention when to use it in the instructions in `ask_model_with_tools`.

`executeTool` needs no changes: it dispatches by name.

---

## Security

- **SQL is read-only in two ways:** the connection is opened with `mode=ro`, and an SQLite authorizer refuses everything except reads. `INSERT`, `UPDATE`, `DELETE`, `DROP` and `ATTACH` all fail.
- **One statement per call**, and it must start with `SELECT` or `WITH`. Results are capped at 200 rows.
- **Parameterised queries** (`?`) in app code. Table and column names are checked against the schema.
- **Secrets stay in `.env`** and are loaded with `python-dotenv`.
- **Timeouts** on every external call: Jira 30 s, OpenAI 60 s.
- **Output is escaped:** KPI cards and the footer go through `html.escape`.

---

## Known limitations

- **One tool call per question.** Questions that need both Jira and the database (*"Get NJZT-5 and list its assignee's other issues"*) may get partial answers. A multi-turn tool loop would fix this.
- **Two different assignee sources.** In the dataset the assignee is in a custom field. Live Jira's standard *Assignee* field may say "Unassigned" while the database names a developer.
- **`get_project_details` returns issues, not project metadata** (name, lead, type), although the tool description mentions metadata.
- **Capacity and utilisation are blank** in the source data, so the app can't answer capacity-planning questions.
- **`TestJira.py` prints your API token** to the console. Remove those `print` lines before sharing logs.
- **Dependencies not declared in `pyproject.toml`:** `truststore` and `pandas` are used by `app.py` but only come in through other packages. Add them with `uv add truststore pandas`.
- **The code is under `.venv/`**, so git doesn't track it (see the note under [Project structure](#project-structure)).
- **`LINKEDIN_URL` in `app.py`** is still a placeholder.

---

## Tech stack

| Layer | Technology |
|---|---|
| LLM | [OpenAI Python SDK](https://github.com/openai/openai-python): Responses API and function calling |
| UI | [Gradio](https://www.gradio.app/): Blocks, BarPlot, DataFrame, custom CSS theme |
| Jira | [Requests](https://requests.readthedocs.io/) + Jira Cloud REST API v3 |
| Database | SQLite (`sqlite3`) + [pandas](https://pandas.pydata.org/) for CSV import and dashboard DataFrames |
| Config | [python-dotenv](https://pypi.org/project/python-dotenv/) |
| TLS | [truststore](https://pypi.org/project/truststore/): uses the OS certificate store |
| Tooling | [uv](https://docs.astral.sh/uv/) |

---

## Author

Designed & developed by **Dhanushka Gunasinghe**.

## License

Licensed under the [Apache License 2.0](LICENSE).
