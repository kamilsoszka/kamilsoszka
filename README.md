# Kamil Soszka, PhD

**Enterprise Data & Analytics Architect | Microsoft Fabric & Power BI (DP-700, DP-600, PL-300)**

Bridging **modern data engineering and Analytics-as-Code** with **executive financial controlling** and **academic research on enterprise BI adoption** (PhD, SGH Warsaw School of Economics). I design auditable, cost-efficient analytics platforms built for CFO and board-level decision-making.

- **Core Stack:** Microsoft Fabric, Power BI (TMDL, PBIR, DAX), PySpark, Delta Lake, Data Governance & Security, Capacity FinOps, CI/CD (GitHub Actions)
- **Certifications:** Microsoft Certified — Fabric Data Engineer Associate (`DP-700`), Fabric Analytics Engineer Associate (`DP-600`), Power BI Data Analyst Associate (`PL-300`) · *Currently pursuing: SQLBI Data Modeling & DAX Certification track*
- **Additional Focus:** Azure AI & SQL Development
- **Connect:** [LinkedIn](https://www.linkedin.com/in/kamilsoszka/)

---

### Start Here

Four repositories that best represent how I approach data engineering, semantic modeling, financial correctness, and AI governance:

| Project | Domain | Why It Matters |
|---|---|---|
| [`06_fabric-commerce-project`](https://github.com/kamilsoszka/06_fabric-commerce-project) | Lakehouse & Direct Lake BI | End-to-end Medallion Lakehouse (SCD Type 2, watermarks, 5% DQ quarantine circuit breaker), strict `directLakeOnly` TMDL (**35 DAX measures**), REST-deployed 5-page PBIR, explicit test-scope & ALM limitations docs |
| [`16_fabric-bi-analytics-pbir`](https://github.com/kamilsoszka/16_fabric-bi-analytics-pbir) | Semantic Modeling & BI-as-Code | Star-schema TMDL model (**0 BPA violations**), Tabular Editor C# automation, and XMLA validation |
| [`17_fabric-ai-data-agent`](https://github.com/kamilsoszka/17_fabric-ai-data-agent) | AI Governance | Governed Text-to-DAX agent with read-only guardrails, audit logging, and Golden QA regression tests |
| [`13_Fabric_Supply_Chain_Graph_Analytics`](https://github.com/kamilsoszka/13_Fabric_Supply_Chain_Graph_Analytics) | Financial Correctness & Graph | Header-line grain refactoring eliminating a **30× financial overstatement**, paired with GQL quality checks |

---

### Portfolio Map (18 Repositories)

Most repositories follow a **code-first** model combining automated GitHub Actions checks where supported (`pytest`, `ruff`, and TMDL/PBIR validators) with live Microsoft Fabric validation for cloud-native workloads.

#### 1. Semantic Modeling, BI-as-Code & UI *(5)*
- [`00_fabric-analytics-hub`](https://github.com/kamilsoszka/00_fabric-analytics-hub) — Central Org App hub unifying PBIR reports, thin-report automation, and static export galleries.
- [`16_fabric-bi-analytics-pbir`](https://github.com/kamilsoszka/16_fabric-bi-analytics-pbir) — Star-schema TMDL, Tabular Editor C# automation, XMLA validation.
- [`05_power-bi-lab`](https://github.com/kamilsoszka/05_power-bi-lab) — Offline lab with DAX UDFs, dynamic Light/Dark SVG themes, and structural CI gates.
- *Plus 2 enterprise analytics repositories* covering Warehouse modeling, 10M-row processing, and `sempy` auditing.

#### 2. Data Engineering & Data Quality *(6)*
- [`06_fabric-commerce-project`](https://github.com/kamilsoszka/06_fabric-commerce-project) — Medallion Lakehouse, PySpark/Delta, SCD Type 2, Direct Lake TMDL, programmatic PBIR.
- [`11_Fabric_Data_Quality_Dev`](https://github.com/kamilsoszka/11_Fabric_Data_Quality_Dev) — Parameterized, DRY data quality and observability framework enforced via GitHub Actions.
- *Plus 4 repositories* covering retail analytics, OData orchestration, OneLake shortcuts, and branch-protected CI/CD.

#### 3. AI Governance, DataSecOps & Domain Analytics *(4)*
- [`17_fabric-ai-data-agent`](https://github.com/kamilsoszka/17_fabric-ai-data-agent) — Governed Text-to-DAX agent with read-only guardrails, audit logging, and Golden QA checks.
- [`15_fabric-security-compliance-engine`](https://github.com/kamilsoszka/15_fabric-security-compliance-engine) — Automated PII discovery (checksum-validated), risk scoring, OneLake RLS, and evidence packs.
- [`13_Fabric_Supply_Chain_Graph_Analytics`](https://github.com/kamilsoszka/13_Fabric_Supply_Chain_Graph_Analytics) — Header-line grain refactoring and GQL quality checks.
- *Plus 1 predictive maintenance platform* using LightGBM and MLflow governance.

#### 4. Real-Time Intelligence & Translytical Apps *(3)*
- [`08_Fabric_Real-Time_Operations`](https://github.com/kamilsoszka/08_Fabric_Real-Time_Operations) & [`12_Fabric_Real-Time_Bike_Analytics`](https://github.com/kamilsoszka/12_Fabric_Real-Time_Bike_Analytics) — Eventstream ingestion, KQL tumbling windows, and Activator alerts.
- [`10_Fabric_Operational_Sales_API`](https://github.com/kamilsoszka/10_Fabric_Operational_Sales_API) — Translytical architecture: idempotent T-SQL stored procedures, least-privilege GraphQL APIs, and OneLake mirroring.

---

### Quality & Verification Standard

Every architecture separates deterministic automated checks from live cloud-only verification:

1. **Data & Transformation Layer:** PySpark / DuckDB logic, schema contracts, and linting verified in GitHub Actions (`pytest`, `chispa`, `ruff`).
2. **Semantic Layer:** Plain-text `TMDL` models versioned in Git and checked against Best Practice Analyzer (BPA) rules where applicable.
3. **Reporting Layer:** Source-controlled `PBIR` definitions enabling line-by-line PR reviews and scripted deployment via Fabric REST APIs.
4. **Operational Transparency:** Repository documentation clearly states test boundaries, sample-scale constraints, restore dependencies, and remaining ALM gaps rather than hiding them.
