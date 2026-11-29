# Bruno P. Brito

**Analytics engineering, data governance and BI** — I build analytical solutions that connect data, processes, semantic models, quality, security and decision support.

Data and AI generalist focused on analytics engineering, data governance, reliable AI applications and decision-support systems.

[Português](README.md) · [LinkedIn](https://www.linkedin.com/in/brunopbrito) · [Email](mailto:contato@brunopbrito.com.br)

---

## What I do

I turn heterogeneous operational sources into governed analytical products. My work covers the full path: source integration, transformation, dimensional modelling, semantic models, quality controls, access security and dashboards for business and leadership.

I do not treat BI as the final layer of a data stack. It is one delivery layer of a broader process, and the decisions behind it — environment separation, dataset segmentation, refresh strategy, row-level access and data quality — hold most of the value.

## Focus areas

- Analytics engineering and BI engineering
- Dimensional modelling, semantic models and metric definitions
- Data governance, data quality and access security
- Analytical pipelines and multi-source integration
- Automation of operational processes
- Decision-support solutions and executive reporting
- AI model evaluation and AI governance (in development)

## Stack

**Analytics and BI**
Power BI, DAX, Power Query, semantic models, star schema, star/snowflake modelling, RLS, executive and operational dashboards

**Data**
SQL, SQL Server, Power BI Data Flows, ETL, data cleaning, dimensional modelling, multi-source integration

**Automation and backend**
Power Automate, SharePoint, Python, Flask, advanced Excel, VBA

**AI and evaluation**
LLM concepts, data annotation and review, model response evaluation, factual accuracy and safety criteria, RLHF and RLAIF fundamentals

**Currently developing**
dbt, DuckDB, orchestration, CI/CD for data, pipeline observability

## Featured projects

### Information Security Governance Analytics Architecture

End-to-end architecture that replaced manual governance reporting consolidation with automated collection, a layered semantic model and governed dashboards.

- Six layers, from 55 data sources to 44 governed dashboards
- 49 automation flows split by intent: monitoring, creation, update and deletion
- 3 independent datasets with 51 tables, segmented by domain, audience and refresh cadence
- Star schema reorganised by purpose, with new fact tables attached automatically
- Single `Modo` parameter switching between DEV and PROD loads
- Row-Level Security as a second access boundary, complementing platform permissions
- Daily quality checks: overdue items and blank rows handled before reaching a dashboard
- Measured gain: 420 hours per year, roughly 0.205 FTE

`Power Query` · `Power Automate` · `Power BI` · `DAX` · `SharePoint` · `RLS`

Repository: https://github.com/bpb-bruno/is-governance-analytics

### Operational Diagnostics

Corporate BI built on millions of records, focused on automating critical indicators and operational analysis.

- SQL Server as source and Power BI Data Flows for ingestion
- Dimensional model with time intelligence
- YTD, rolling year and same-store KPIs
- Performance tuning in DAX and at the model level

`Power BI` · `DAX` · `SQL Server` · `Data Flows` · `Dimensional Modelling`

Repository: https://github.com/bpb-bruno/diagnostico-operacional

### Samaritano Finanças

Web platform for simulating the buying and selling of financial assets, with a focus on analytical backend and business rules.

- Authentication and data persistence
- Integration with an external pricing API
- Financial logic and portfolio control

`Python` · `Flask` · `SQLite` · `REST API`

Repository: https://github.com/bpb-bruno/samaritano-financas

### Controle Financeiro Premium

Financial system in Excel treated as a platform, not a spreadsheet.

- VBA macro-driven automation
- Projections and financial logic
- Error handling and data protection

`Excel` · `VBA` · `Business Logic`

Repository: https://github.com/bpb-bruno/controle-financeiro-premium

## In progress

A lean portfolio that adds AI engineering and evaluation on top of the analytics foundation, instead of repeating dashboards:

- **DataTrust Pipeline** — ingestion, schema and quality validation, lineage, metric catalogue and a reliability dashboard
- **PolicyLens** — RAG assistant over fictional policy documentation, answering with sources and refusing when there is no evidence
- **TrustEval Lab** — evaluation lab for LLM applications: factuality, groundedness, consistency, refusal quality, latency and cost
- **ContractGuard** — data contract analysis that flags incompatible schema changes and the affected consumers

## Education

- Specialisation in **Software Engineering**
- Postgraduate degree in **Economics**
- Degree in **Systems Analysis and Development**
- **CS50 — Introduction to Computer Science** (Harvard / edX)

## Contact

- LinkedIn: [brunopbrito](https://www.linkedin.com/in/brunopbrito)
- Email: contato@brunopbrito.com.br

---
