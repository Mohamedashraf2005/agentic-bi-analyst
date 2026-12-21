# Agentic BI Analyst
## Development roadmap and progress tracker

[GitHub repository](https://github.com/Mohamedashraf2005/agentic-bi-analyst) · [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) · [First week](#first-week) · [Project structure](#project-structure) · [Resources](#resources)

Build a LangGraph system that turns business questions into reproducible DuckDB queries, statistical analyses, charts, and evidence-backed reports. Start with Olist and a command-line interface. Add orchestration once the individual workers pass their own tests.

**First working demo** — Ask “Which five product categories generated the most product sales in 2017?” and inspect the SQL, results, and assumptions in the terminal. Aim to reach this by Stage 04.

## Progress tracker

Change `- [ ]` to `- [x]` in the Markdown source as you finish each task. After passing a stage's acceptance test, update its status below and replace the dash with a commit hash, test run, or screenshot link. The table is maintained manually.

| Stage | Workdays | Target | Status | Evidence |
|---|---:|---|---|---|
| [00 · Project setup](#stage-00---project-setup) | 0.5 | Development environment | Open | — |
| [01 · Olist exploration](#stage-01---olist-exploration) | 2 | Ten reference answers | Open | — |
| [02 · Database and metrics](#stage-02---database-and-metrics) | 2 | v0.1 · Queryable database | Open | — |
| [03 · Execution engine](#stage-03---execution-engine) | 2–3 | Tested execution tools | Open | — |
| [04 · SQL agent](#stage-04---sql-agent) | 3 | v0.2–0.3 · Self-correcting CLI | Open | — |
| [05 · Analysis and charts](#stage-05---analysis-and-charts) | 3 | v0.4 · Analytical worker | Open | — |
| [06 · Supervisor](#stage-06---supervisor) | 3–4 | v0.5 · Multi-agent workflow | Open | — |
| [07 · Verification and reporting](#stage-07---verification-and-reporting) | 2–3 | v0.6 · Evidence-backed reports | Open | — |
| [08 · Memory and interface](#stage-08---memory-and-interface) | 2–3 | v0.7–0.8 · Conversational UI | Open | — |
| [09 · Evaluation and release](#stage-09---evaluation-and-release) | 3–4 | v1.0 · Evaluated release | Open | — |

Allow roughly five weeks at 3–4 focused hours per workday. Adjust the estimate after testing local inference and execution isolation.

## First week

| Day | Focus | Finish the session with |
|---|---|---|
| 1 | Set up Git, Python, and the dataset | First commit and a notebook that opens all nine CSVs |
| 2 | Inspect table grain, keys, and missing data | Relationship notes and a list of join risks |
| 3 | Answer ten business questions manually | Reference SQL or Pandas calculations and expected results |
| 4 | Load the data into DuckDB | A repeatable ingestion command |
| 5 | Document schema, joins, and business definitions | Compact schema and metric files |
| 6 | Run read-only SQL in isolation | An executor returning a preview and a Parquet path |
| 7 | Test failures and resource limits | Passing execution tests and notes on remaining risks |

## Stage 00 - Project setup

**Goal** — Start from a clean checkout and make the development environment reproducible.

### 1. Prepare the Windows environment

- [ ] Clone the repository or open your existing checkout.
- [ ] Create a virtual environment with Python 3.11 or 3.12 and select its kernel in Jupyter.
- [ ] Install only the initial data and testing dependencies. Pin the tested versions in `requirements.txt`.

```powershell
git clone https://github.com/Mohamedashraf2005/agentic-bi-analyst.git
Set-Location agentic-bi-analyst
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install duckdb pandas numpy matplotlib seaborn jupyterlab ipykernel pytest
python -m pip freeze | Set-Content -Encoding ascii requirements.txt
```

### 2. Prepare the repository

- [ ] Create `data/raw/`, `data/processed/`, `notebooks/`, `src/data/`, `tests/`, and `workspace/`. Add package initializers under `src/` and `src/data/`.
- [ ] Add `.env.example` with placeholder values. Keep credentials in an ignored local `.env`.
- [ ] Ignore virtual environments, caches, raw archives, CSVs, DuckDB files and logs, Parquet files, checkpoints, and generated artifacts.
- [ ] Write a short README describing the first demo, dataset source, installation, and roadmap link.
- [ ] Review staged files, commit the scaffold, and push it to GitHub.

**Acceptance test**

- [ ] A fresh environment can install the pinned dependencies and import DuckDB and Pandas. Git shows no secrets, local data, or generated artifacts.

## Stage 01 - Olist exploration

**Goal** — Establish what each row means and calculate trusted answers before introducing a model.

### 1. Profile all nine files

- [ ] Download [Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), extract it into `data/raw/`, and record the dataset version or file hashes.
- [ ] Create `notebooks/01_olist_eda.ipynb`. For every table, record shape, data types, sample rows, nulls, duplicates, distinct counts, and candidate keys.
- [ ] Test the expected relationships below and document exceptions.

| Table | Expected row meaning | Check before joining |
|---|---|---|
| orders | One order | Uniqueness of order_id and coverage of customer_id |
| order_items | One item entry | Composite key of order_id and order_item_id |
| customers | One order-associated customer record | customer_unique_id identifies repeat buyers |
| payments | One payment entry | Multiple payments can belong to one order |
| reviews | One review record | Check how many reviews belong to each order |
| products | One product | Missing category names |
| sellers | One seller | Coverage of seller_id in order_items |
| geolocation | One geographic observation | Multiple rows can share a ZIP prefix |
| product_category_name_translation | One category mapping | Uniqueness and coverage of Portuguese names |

### 2. Investigate analytical risks

- [ ] Demonstrate how three items and two payments can produce six joined rows. Compare totals before and after aggregating each table to order level.
- [ ] Examine missing delivery dates by order status and define which orders qualify for delay analysis.
- [ ] Check whether the first and last months contain full periods. Flag incomplete months in trend comparisons.
- [ ] Decide how to handle unmapped categories, duplicate ZIP prefixes, and multiple reviews per order.

### 3. Create the first ten reference cases

Save each question, metric definition, date range, filters, query or calculation, expected result, and comparison tolerance. Keep these development cases separate from the final held-out evaluation.

- [ ] Q01 — How many distinct orders were delivered?
- [ ] Q02 — What were monthly gross product sales in BRL?
- [ ] Q03 — Which ten product categories led by gross product sales?
- [ ] Q04 — Which customer states generated the most sales?
- [ ] Q05 — What was average order value for delivered orders?
- [ ] Q06 — What percentage of eligible deliveries arrived late?
- [ ] Q07 — Which payment method appeared most often by payment entry?
- [ ] Q08 — Which sellers ranked highest by gross product sales?
- [ ] Q09 — What share of distinct buyers placed at least two delivered orders?
- [ ] Q10 — How did review scores differ between late and on-time deliveries?

**Acceptance test**

- [ ] Restart the notebook and run all cells. Reproduce all ten answers and explain why each join preserves the intended unit of analysis.

## Stage 02 - Database and metrics

**Goal** — Rebuild the database from the raw files and give the SQL agent consistent business definitions.

### 1. Implement ingestion

- [ ] In `src/data/ingestion.py`, implement file discovery, database creation, table loading, validation, and a main entry point.
- [ ] Map the nine filenames to stable table names. Preserve leading zeros in identifiers, parse timestamps, and use fixed-point decimals for money.
- [ ] Run `python -m src.data.ingestion` to produce `data/processed/olist.duckdb`.
- [ ] Compare row counts with the CSVs, test key uniqueness, and report unmatched foreign keys. Rebuild twice to detect accidental duplicates.

### 2. Build the schema and metric catalog

- [ ] Implement `get_db_schema()` in `src/data/schema.py`. Return compact Markdown with table grain, columns, types, validated keys, and a few safe sample values.
- [ ] Record verified join conditions and cardinalities in `relationships.yaml`. CSV ingestion alone cannot establish every business relationship.
- [ ] Define metrics in `metrics.yaml`. Specify the population, unit, date column, aggregation, exclusions, and handling of missing values.
- [ ] Join category translations for English labels and preserve unmatched rows with a documented fallback.

Use these proposed definitions as a starting point. Confirm them against the notebook and surface assumptions when a question is ambiguous.

| Metric | Proposed definition |
|---|---|
| Gross product sales | Sum item prices on delivered orders, excluding freight, grouped by purchase date in BRL |
| Average order value | Gross product sales divided by distinct delivered orders in the same population |
| Unique buyers | Distinct customer_unique_id values among eligible orders |
| Late delivery rate | Delivered orders with an actual delivery date after the estimated date divided by delivered orders with both dates present |
| Repeat buyer rate | Buyers with at least two delivered orders divided by buyers with at least one in the same period |

**Acceptance test**

- [ ] Rebuild the database from scratch and reproduce the ten Stage 01 answers in SQL. Explain any difference before using the database for agent testing.

## Stage 03 - Execution engine

**Goal** — Execute and validate analytical work independently of the LLM.

### 1. Standardize tool results

- [ ] Add Pydantic and define `ExecutionResult` in `src/execution/schemas.py` with success, stdout, stderr, error type, duration, row count, preview, and artifact path.
- [ ] Assign each run its own directory under `workspace/`. Save SQL, Parquet results, generated code when applicable, figures, and the report together.
- [ ] Pass paths, column names, row counts, and bounded previews through graph state. Keep full DataFrames in the execution process.

### 2. Restrict execution

- [ ] Separate trusted ingestion from query execution. Open DuckDB read-only for questions, disable external access and unnecessary extensions, and allow only approved queries against known tables.
- [ ] Run generated SQL in an isolated worker. Enforce execution time, memory, output size, and row limits. Treat a timeout as a failed run.
- [ ] Let trusted host code write approved results to the run directory. Validate paths and prevent one run from reading another run's artifacts.
- [ ] Start with reviewed Python functions for summary statistics, growth, correlation, line charts, and bar charts.
- [ ] Before enabling generated Python, isolate it in a restricted environment with no network or secrets, read-only inputs, a limited output mount, and resource limits. A subprocess timeout alone does not isolate code.

### 3. Test success and failure paths

- [ ] Test valid queries, syntax errors, unknown tables and columns, empty results, timeouts, prohibited operations, oversized outputs, and invalid paths.
- [ ] Distinguish a valid empty result from a failed query. Capture warnings separately from fatal errors.

**Acceptance test**

- [ ] Execute a handwritten query, save its result, and generate a chart without an LLM. Confirm that prohibited operations fail and a timeout leaves no running worker.

## Stage 04 - SQL agent

**Goal** — Deliver the first working CLI that answers business questions and corrects recoverable SQL mistakes.

### 1. Build v0.2 with one model

- [ ] Review StateGraph, TypedDict, reducers, conditional edges, START, END, and structured outputs.
- [ ] Add LangGraph, LangChain Core, and one provider integration. Implement `get_llm()` in `src/llm.py` and pin tested dependencies.
- [ ] Try a local Ollama model such as `qwen2.5-coder:7b` or a Groq-hosted model. Record model name, latency, and memory use on a representative prompt.
- [ ] Define private SQL state with the question, schema, generated SQL, execution result, error feedback, retry count, and status.
- [ ] Prompt the model with DuckDB syntax, relevant schema, approved joins, business definitions, and the user question. Require structured fields for SQL, tables used, and assumptions.
- [ ] Connect the generator to the Stage 03 validator and executor. Display generated SQL and a result preview in `main.py`.

### 2. Add bounded correction for v0.3

- [ ] Route recoverable errors back to the generator with the last query and concise diagnostic feedback.
- [ ] Allow one initial attempt and at most three retries per task. Stop on policy violations, exhausted retries, or unresolved ambiguity.
- [ ] Track first-pass success, retries, latency, final correctness, and the reason for each failure.

**Acceptance test**

- [ ] Run Q01–Q10 from the CLI. Aim for at least eight correct answers out of ten as a development target. Record actual results and investigate every mismatch.
- [ ] Inject one recoverable error and one persistent error. Verify correction in the first case and a controlled stop after at most four attempts in the second.

[Back to tracker](#progress-tracker)

## Stage 05 - Analysis and charts

**Goal** — Turn a verified Parquet result into reproducible statistics and an appropriate visualization.

### 1. Define the analytical worker

- [ ] Define private state for task, input path, preview, analysis type, selected tool or code, statistics, chart paths, error feedback, and retries.
- [ ] Build a structured planner that selects the calculation, required columns, and whether a chart would help.
- [ ] Support descriptive statistics, trends, growth, distributions, correlation, ranking, and segmentation.
- [ ] Start with reviewed functions. Only allow generated Python after the isolation tests in Stage 03 pass.

### 2. Generate and validate artifacts

- [ ] Choose a chart based on what the user wants to compare.

| Question | Chart |
|---|---|
| How did sales change over time? | Line chart |
| Which categories ranked highest? | Sorted bar chart |
| How widely did delivery times vary? | Histogram or box plot |
| How do two numeric variables relate? | Scatter plot |
| How do several numeric variables relate? | Correlation heatmap |

- [ ] Sort time periods, handle missing months, and mark growth as undefined when the prior value is missing or zero.
- [ ] Label axes, units, currency, and time range. Confirm the plotted values match the saved table.
- [ ] Implement the subgraph to plan, execute, validate, retry within budget, and return structured findings and artifact references.

**Acceptance test**

- [ ] Give the worker a known monthly sales file without the supervisor. Ask for month-over-month growth and a line chart. Recalculate two months manually and verify the chart opens.

## Stage 06 - Supervisor

**Goal** — Route business questions to the right workers while keeping debugging history private.

### 1. Define the plan and parent state

- [ ] Review LangGraph subgraphs, state reducers, structured output, and `Command`.
- [ ] Define parent state for question, plan, current step, data artifacts, analysis artifacts, verified findings, final report, and status.
- [ ] Define an `AnalysisStep` with a unique ID, assigned worker, task, and dependencies. Validate that dependencies exist and the plan has no cycles.
- [ ] Give artifacts stable IDs so retries replace failed outputs without duplicating results.

### 2. Connect the workers

- [ ] Wrap SQL and analysis workers as subgraphs. Map inputs explicitly and return only the status, useful metadata, and validated artifacts.
- [ ] Keep generated drafts, tracebacks, and retry counters inside the relevant worker. Expose approved SQL and code through artifact references for the UI.
- [ ] Use `Command` for routing and state updates. Set a global step limit and carry retry counts across repeated supervisor calls for the same task.
- [ ] Let simple questions skip analysis. Ask for clarification when the metric is ambiguous and decline unsupported forecasts.

### 3. Exercise the routing logic

| Test question | Expected behavior |
|---|---|
| How many orders exist? | Run SQL, verify the count, and report |
| Show monthly sales as a chart. | Run SQL, analyze, verify, and report |
| What do you mean by product sales? | Use the metric catalog |
| Compare our best regions. | Clarify the ranking metric and region definition |
| Predict next year's sales. | Explain that forecasting is outside v1.0 |

**Acceptance test**

- [ ] Ask for monthly sales growth across the three highest-selling customer states in 2017. Rank states by full-year sales, retrieve monthly values for that fixed group, calculate growth per state, and generate the comparison chart. Check that failed steps block dependent work.

## Stage 07 - Verification and reporting

**Goal** — Catch plausible but incorrect answers and connect every numerical claim to evidence.

### 1. Validate results

- [ ] Check execution status, required columns, expected grain, duplicate keys, missing values, and artifact readability.
- [ ] Validate bounded rates against their permitted range. Allow legitimate growth rates above 100%.
- [ ] Test a query that executes successfully but double-counts sales after joining payments. Compare it with an independent control total.
- [ ] Ask the critic to review the question, definitions, filters, query, result preview, and relevant checks. Return issues and one action from `accept`, `retry_sql`, `retry_analysis`, `clarify`, or `fail`.
- [ ] Route errors to the responsible worker within the existing retry budget. Never turn a failed task into a confident numerical answer.

### 2. Produce an executive report

- [ ] Store each verified finding with a metric ID, value, unit, period, filters, and source artifact or query ID.
- [ ] Generate Markdown with an executive summary, key findings, supporting metrics, visuals, recommendations, assumptions, limitations, and sources.
- [ ] Insert verified numbers programmatically where practical. Check rounding and units against the source.
- [ ] Separate observed relationships from causal explanations. Flag hypotheses that need additional evidence.

**Acceptance test**

- [ ] Trace every numerical claim in a sample report back to a query or calculation. Confirm that a deliberately incorrect total is rejected and a valid empty result is explained.

## Stage 08 - Memory and interface

**Goal** — Support follow-up questions in a Streamlit session without carrying stale results into new work.

### 1. Add conversational memory for v0.7

- [ ] Begin with `InMemorySaver` and a unique thread ID per conversation. Use `SqliteSaver` when conversations should survive restarts.
- [ ] Carry forward the active metric, period, grouping, and filters. Reset per-question counters and invalidate artifacts when the scope changes.
- [ ] Test this sequence in one thread, then start a second thread and check that it begins independently.

1. Show monthly product sales in 2017.
2. Compare them with 2018.
3. Only include São Paulo state.
4. Visualize the difference for months covered in both years.

### 2. Build the Streamlit UI for v0.8

- [ ] Add model and session settings, a new-chat button, and a chat input.
- [ ] Show the plan, active worker, step status, retry feedback, and expandable SQL or Python code.
- [ ] Render result previews, charts, source references, the executive summary, and download buttons for approved outputs.
- [ ] Handle unavailable models, missing data, invalid questions, unsupported analyses, timeouts, exhausted retries, and expired artifacts.
- [ ] Verify that a Streamlit rerun does not repeat a completed query or duplicate a report.

**Acceptance test**

- [ ] Run `streamlit run app.py`. Complete the four-turn scenario, inspect the applied filters, download the report, and confirm a fresh chat cannot see the previous run's artifacts.

## Stage 09 - Evaluation and release

**Goal** — Measure whether the added complexity improves answers and publish reproducible results.

### 1. Build a 50-case benchmark

- [ ] Create `evaluation/questions.json` and `evaluation/reference_queries.sql`. Give each case an ID, category, expected behavior, reference result or rubric, and comparison rule.
- [ ] Reserve unseen cases before tuning prompts. Identify any overlap with the ten development questions and report held-out results separately.
- [ ] Cover all eight groups below. Count a multi-turn scenario as one case and record the outcome of each turn.

| Category | Cases |
|---|---:|
| Simple SQL | 8 |
| Multi-table joins | 10 |
| Aggregations | 6 |
| Time series | 6 |
| Statistical analysis | 5 |
| Visualization | 5 |
| Follow-up questions | 5 |
| Ambiguous or invalid requests | 5 |
| **Total** | **50** |

### 2. Compare three architectures

- [ ] Run a single model call, a single agent with retries, and the supervisor workflow on the same cases. Keep the model, dataset snapshot, execution safeguards, and scoring rules consistent.
- [ ] Compare returned values using explicit money and floating-point tolerances. Normalize row order unless ranking is part of the question.
- [ ] Record execution success, first-pass and final correctness, recovery among initially failed cases, routing accuracy, chart validity, and numerical faithfulness.
- [ ] Track average latency, token usage, and cost per query. Mark unavailable values as such. Report the denominator for each metric.
- [ ] Save per-case outcomes and summarize the most common failure causes. Use the measurements to decide when to bypass the supervisor.

| Architecture | First-pass accuracy | Final accuracy | Mean latency | Cost per query |
|---|---:|---:|---:|---:|
| Single model call | — | — | — | — |
| Single agent with retries | — | — | — | — |
| Supervisor with workers | — | — | — | — |

### 3. Prepare v1.0

- [ ] Document the business problem, architecture, agent responsibilities, dataset, setup, configuration, example questions, screenshots, evaluation, security boundaries, and limitations.
- [ ] Record a 2–3 minute demo covering a simple query, a multi-table join, a chart, a corrected error, a follow-up, and an executive report.
- [ ] Run `python -m pytest` and repeat installation, ingestion, CLI, and UI startup from a clean checkout.
- [ ] Review the repository for secrets, local databases, checkpoints, and unintended data exports. Publish the measured results and tag v1.0.

**Acceptance test**

- [ ] Another developer can reproduce the first demo using the README, inspect the source of each result, and rerun the benchmark with documented settings.

[Back to tracker](#progress-tracker)

## Architecture reference

The supervisor selects a worker based on the current plan. The SQL worker validates, executes, and corrects its queries privately. The analysis worker receives verified data. The reporter receives only approved findings.

```mermaid
flowchart TD
    Q[User question] --> S[Supervisor]
    M[Schema and metrics] --> S
    S -->|Data needed| D[SQL subgraph]
    S -->|Ambiguous request| U[Ask for clarification]
    D --> V{Data verified?}
    V -->|Retry available| D
    V -->|Direct answer| R[Executive reporter]
    V -->|Analysis needed| A[Analysis subgraph]
    A --> C{Analysis verified?}
    C -->|Retry available| A
    C -->|Approved| R
    V -->|Budget exhausted| F[Explain failure]
    C -->|Budget exhausted| F
    R --> I[CLI or Streamlit]
```

## Project structure

Create each module when its stage begins. Keep datasets, checkpoints, and run artifacts local.

| Location | Contents |
|---|---|
| `data/raw/`, `data/processed/` | Original CSVs and reproducible DuckDB database |
| `notebooks/01_olist_eda.ipynb` | Data profiling and reference calculations |
| `src/data/` | ingestion.py, schema.py, metrics.yaml, relationships.yaml |
| `src/execution/` | sql_executor.py, python_executor.py, validators.py, schemas.py |
| `src/agents/` | supervisor.py, sql_agent.py, analyst.py, critic.py, reporter.py |
| `src/graph/` | state.py, main_graph.py, sql_subgraph.py, analyst_subgraph.py, routing.py |
| `src/prompts/` | supervisor.py, sql.py, analyst.py, critic.py, reporter.py |
| `src/config.py`, `src/llm.py` | Configuration and provider selection |
| `evaluation/` | questions.json, reference_queries.sql, evaluate.py, results/ |
| `tests/` | test_ingestion.py, test_execution.py, test_agents.py, test_graph.py |
| `workspace/<run_id>/` | query.sql, result.parquet, analysis.py, chart.png, report.md |
| `docs/` | architecture.md and demo images |
| Repository root | main.py, app.py, .env.example, .gitignore, requirements.txt, README.md, ROADMAP.md, LICENSE |

## Resources

| Stage | Read when needed |
|---|---|
| 01–02 | [Olist data card](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) · [DuckDB Python API](https://duckdb.org/docs/stable/clients/python/overview) |
| 03 | [Securing DuckDB](https://www.duckdb.org/docs/current/operations_manual/securing_duckdb/overview) |
| 04 | [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Structured output](https://docs.langchain.com/oss/python/langchain/structured-output) |
| 05–06 | [Subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs) · [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) |
| 07–09 | [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [Streamlit documentation](https://docs.streamlit.io/) |

## After v1.0

Consider additional datasets such as Superstore for simple regression tests or DataCo for logistics questions. Prioritize future features using measured failures and user feedback. Candidates include document retrieval, vector search, MCP integration, additional SQL databases, forecasting, voice input, PDF export, FastAPI, React, authentication, cloud deployment, and fine-tuning.
