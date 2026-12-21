# Agentic BI Analyst

Agentic BI Analyst is a business intelligence project that aims to answer questions about relational data in plain English. The goal is to make each answer easy to verify by showing the SQL, metric definitions, and source data behind it.

**Status** — Stage 00, project setup. The first working release will be a command-line SQL assistant. See the [development roadmap](./ROADMAP.md) for milestones, task checklists, and acceptance tests.

## First milestone

> Which five product categories generated the most gross product sales in 2017?

The first demo will use the [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Answering this question requires joining orders, items, products, and category translations. It also requires a precise definition of sales.

For this demo, gross product sales will mean the sum of item prices in Brazilian reais (BRL), excluding freight, for delivered orders purchased in 2017. The CLI will display the five highest-ranked categories alongside the generated DuckDB query and its assumptions. A manually written reference query will provide an independent check on the ranking and totals.

## Planned architecture

LangGraph will coordinate specialized agents. Language models will plan the analysis and generate queries, while DuckDB and Python will perform the calculations.

| Component | Responsibility |
| --- | --- |
| Supervisor | Interpret the question, identify missing information, and assign tasks. |
| SQL agent | Select tables, generate read-only SQL, and return query results. |
| Analysis agent | Calculate statistics and create charts from verified results. |
| Verifier | Check joins, metric definitions, and calculated values. Request corrections when needed. |
| Executive reporter | Summarize findings and link numerical claims to supporting queries and calculations. |

Each worker will keep its debugging history inside a dedicated subgraph. After three unsuccessful retries, the system will explain what failed and identify any results it could not verify.

## Development setup

The following commands prepare a local environment for data exploration on Windows with Python 3.12 and PowerShell. No model credentials are needed at this stage.

```powershell
git clone https://github.com/Mohamedashraf2005/agentic-bi-analyst.git
Set-Location agentic-bi-analyst
```

Download the Olist dataset from Kaggle and extract its nine CSV files into `data/raw/`. Keep the raw files and generated databases out of version control.

## Evaluation plan

Development will begin with ten manually verified business questions. A broader 50-case benchmark will compare a single model call, a SQL agent with retries, and the full supervisor workflow. The evaluation will track answer accuracy, recovery from errors, response time, and cost per question.
