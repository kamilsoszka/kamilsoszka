### Kamil Soszka, PhD
**Enterprise Data & Analytics Architect | Microsoft Fabric & Power BI (DP-700, DP-600, PL-300)**

Bridging **modern data engineering and Analytics-as-Code** with **executive financial controlling** and **academic research on enterprise BI adoption** (PhD, SGH Warsaw School of Economics). I design auditable, cost-efficient analytics platforms aligned with CFO and board-level decision-making.

- **Core Stack:** Microsoft Fabric, Power BI (TMDL, PBIR, DAX), PySpark, Delta Lake, Data Governance & Security, Capacity FinOps, CI/CD (GitHub Actions).
- **Certifications:** Microsoft Certified: Fabric Data Engineer Associate (DP-700), Fabric Analytics Engineer Associate (DP-600), Power BI Data Analyst Associate (PL-300), Azure AI / SQL Developer. *Currently pursuing: SQLBI Data Modeling & DAX Certification track.*
- **Connect:** [LinkedIn](https://linkedin.com)

---

### Portfolio Architecture Map (18 Repositories)

All repositories follow a **code-first, local-first** paradigm backed by automated CI/CD quality gates (`pytest`, `ruff`, and TMDL/PBIR schema validators).

#### 1. Semantic Modeling, BI-as-Code & UI
* **Analytics Hub** (`00_fabric-analytics-hub`) — Central Org App hub unifying PBIR reports, thin-report automation, and static export galleries.
* **BI Analytics PBIR** (`16_fabric-bi-analytics-pbir`) — Star-schema TMDL model (0 BPA violations), Tabular Editor C# automation, and XMLA validation.
* **Power BI Lab** (`05_power-bi-lab`) — Offline lab featuring DAX user-defined functions, dynamic Light/Dark SVG themes, and structural CI gates.
* *Additional projects:* 2 enterprise analytics repositories covering Warehouse modeling, 10M-row processing, and `sempy` auditing.

#### 2. Enterprise Data Engineering & Data Quality
* **Commerce Lakehouse** (`06_fabric-commerce-project`) — End-to-end Medallion Lakehouse (PySpark, Delta Lake, SCD Type 2) with DQ quarantine and Direct Lake TMDL.
* **Data Quality Platform** (`11_Fabric_Data_Quality_Dev`) — Parameterized, DRY data quality and observability framework enforced via GitHub Actions.
* *Additional projects:* 4 repositories covering retail analytics, OData orchestration, OneLake shortcuts, and branch-protected CI/CD.

#### 3. AI Governance, DataSecOps & Domain Analytics
* **AI Data Agent** (`17_fabric-ai-data-agent`) — Governed Text-to-DAX agent with read-only guardrails, audit logging, and Golden QA regression tests.
* **Security & Compliance Engine** (`15_fabric-security-compliance-engine`) — Automated PII discovery (checksum-validated), risk scoring, OneLake RLS, and evidence packs.
* **Supply Chain Graph** (`13_Fabric_Supply_Chain_Graph_Analytics`) — Header-line grain refactoring eliminating 30x financial overstatement, paired with GQL quality checks.
* *Additional projects:* End-to-end predictive maintenance platform using LightGBM and MLflow governance.

#### 4. Real-Time Intelligence & Translytical Apps
* **Real-Time Operations & Telemetry** (`08_Fabric_Real-Time_Operations`, `12_Fabric_Real-Time_Bike_Analytics`) — Streaming ingestion via Eventstream, KQL tumbling windows, and Activator alerts.
* **Operational Sales API** (`10_Fabric_Operational_Sales_API`) — Translytical architecture combining idempotent T-SQL stored procedures, least-privilege GraphQL APIs, and OneLake mirroring.

---

### Engineering Standard (Local-First CI/CD)
Every solution is engineered for deterministic offline verification without mandatory cloud spend:
1. **Data Layer:** Local PySpark / DuckDB transformations and schema contracts verified via `pytest`.
2. **Semantic Layer:** Plain-text `TMDL` models validated against Best Practice Analyzer (BPA) rules.
3. **Reporting Layer:** Source-controlled `PBIR` definitions enabling line-by-line PR reviews.
