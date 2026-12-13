# Hi, I'm Manuel 👋

### Building AI-ready data platforms and the AI agents that run on them, for regulated industries

**Analytics Engineer · Data Engineer · AI Engineer**

🟢 **Open to roles. Available now.** Especially teams building AI on governed data: semantic layers, embedding pipelines, evaluation-gated agents.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mr410-0077B5?logo=linkedin)](https://www.linkedin.com/in/mr410/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?logo=gmail&logoColor=white)](mailto:manuelreyesv410@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-data--portfolio-667eea)](https://github.com/manuel-reyes-ml/data-portfolio)
[![Roadmap](https://img.shields.io/badge/Roadmap-v10.0-28a745)](https://manuel-reyes-ml.github.io/learning_journey/roadmap.html)

I build data pipelines that have to be right, because a wrong number becomes a wrong tax form. Then I put AI to work on top of them.

- **Pipelines for analysis:** tested dbt models, a declared grain, a semantic layer.
- **Pipelines inside the product:** feeding retrieval, agents and the evaluation gates that decide what ships.
- **In production today:** a reconciliation pipeline in an ERISA-regulated retirement-plan operation, and QA review agents at Daybright Financial.

**Background:** 15+ years in business operations · 2 years in ERISA retirement-plan operations · 5+ years of independent trading. I model the business before I model the data.

---

## 🧾 Start here: two systems in production

### Data: [1099 Reconciliation Pipeline → DataVault](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline)

[![CI](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline/actions/workflows/ci.yml)

Reconciles retirement-plan distributions across two recordkeeping systems, derives the expected 1099-R Box-7 code, and produces correction files for human review.

| Metric | Impact |
|---|---|
| ⚡ Effort | **~95% reduction** in weekly reconciliation effort |
| 📈 Scale | The **full distribution book**, without added headcount |
| 🛡️ Correctness | **Box-7 validation gate**: mismatches quarantined before distribution |
| ✅ Reliability | Success rate held against a stated **freshness SLA** |

**Now (Stage 2):** dbt models with a unit test per rule → Polars ingestion with row-level contracts → Airflow → Docker/ECS → monitoring and a postmortem. The shipped pandas version stays frozen as the *before*, so the measured delta is the headline.

### AI: QA review agents at Daybright Financial

Prompt-only agents I built in **Microsoft 365 Copilot** to QA-review retirement-plan operations. The operations team adopted them and still uses them for live quality review.

`Distributions` · `Internal transfers` · `Enrollments` · `Contributions` · `Investment updates`

**Next: [PostCheck](https://github.com/manuel-reyes-ml/postcheck)** rebuilds the distribution reviewer as an engineered agent:

1. Parse the posted export deterministically.
2. Run the rules before the model.
3. Read the scanned packet with a multimodal model.
4. Block on an eval gate: false-NIGO rate.

My own Copilot reviewer is the incumbent it has to beat.

> 🔒 Public repos use **synthetic data only**. Claims cover mechanism and relative change, never participant, plan or client data. The agents' prompts and outputs stay with the employer.

---

## 🏆 Portfolio

**Shipping next:** DataVault S2 · PolicyPulse S1 · PostCheck S1, one flagship per role I'm targeting.

| Hiring for… | Start with |
|---|---|
| Analytics or Data Engineering | DataVault, then PostCheck |
| AI Engineering | PolicyPulse, then PostCheck |

AI is **powered** where the model does the core job and **assisted** where a deterministic core decides.\
Status: ✅ live · 🏗️ in build · 📐 designed · 📅 planned

| Project | What it proves | For | Status |
|---|---|---|---|
| **[DataVault](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline)**<br>*AI-assisted 1099 data platform* | Live ETL → dbt-tested models, data contracts, a semantic layer. An LLM explains exceptions; a human approves every write | AE · DE | ✅ S1 live · 🏗️ S2 |
| **[PostCheck](https://github.com/manuel-reyes-ml/postcheck)**<br>*AI-powered QA review agent* | Reviews scanned packets against a versioned SOP: rules first, LLM on the rest. Feeds a dbt quality mart | AE · DE · AI Eng | 📐 |
| **[PolicyPulse](https://github.com/manuel-reyes-ml/policypulse)**<br>*AI-powered policy assistant* | Cited-answer RAG → GraphRAG, access control at retrieval, eval gates that block merges, a FastMCP server | AI Eng | 🏗️ |
| **[Crucible](https://github.com/manuel-reyes-ml/crucible)**<br>*AI-assisted trading research* | An LLM proposes hypotheses; a deterministic core owns every order; human sign-off and a kill switch | AI Eng · safety | 🏗️ |
| [AFC](https://github.com/manuel-reyes-ml/attention-flow-catalyst)<br>*AI-powered trigger analysis* · supporting | ML + an LLM filing analyst on a point-in-time event study, reported as calibrated lift, never returns | AI Eng · data | 🏗️ |
| [FormSense](https://github.com/manuel-reyes-ml/formsense)<br>*AI-powered form validator* · supporting | Reads distribution forms against a frozen Pydantic contract; low-confidence forms go to a person | AI Eng | 📅 |

**Full write-ups** (Production · Cost · Architecture, scope documents, the production standard) → **[data-portfolio](https://github.com/manuel-reyes-ml/data-portfolio)**

---

## 🛠️ How I build

**🧱 Data**
- **Two kinds of pipeline, one standard.** Analytics pipelines end in tested marts; product pipelines feed retrieval, agents and evals.
- **Business logic lives in dbt.** A declared grain, a test per rule, contracts at the edges.

**🤖 AI**
- **Eval gates block merges.** Thresholds are CI conditions, and each metric fits the cost of being wrong.
- **Agents act, humans approve.** Agents read freely; every write passes an approval gate.

**⚙️ Engineering**
- **Reproducible.** Python 3.14, a committed `uv.lock`, pre-commit hooks as a strict subset of CI.
- **Observable and PII-safe.** One `structlog` chain, with redaction built in.
- **Decisions written down.** ADRs and a C4 diagram in every repo. Agents can't commit; I review every line.

---

## 🧰 Stack

| Tier | Tools |
|---|---|
| **Shipped** | Python · pandas · openpyxl · pytest · GitHub Actions · uv · pre-commit · Pydantic · Faker (synthetic data) · Microsoft 365 Copilot (prompt-only agents) |
| **Building now** | SQL · dbt Core + DuckDB · Polars · Docker · structlog · Anthropic SDK · RAG · FastMCP · DeepEval · RAGAS |
| **Stage 2** | Snowflake · Airflow · Great Expectations · AWS (S3, ECS) · Terraform · PySpark · Tableau (BI layer, logic in dbt) |
| **Stage 3** | GraphRAG (Neo4j) · LangGraph · Azure AI Foundry · Vercel AI SDK (TypeScript last mile) |

**Domain:** 1099-R reporting and distribution codes · ERISA retirement-plan operations (403(b), 457, IRA, Roth) · Relius · Matrix · OnBase

---

## 🗺️ Path: 3 stages, evidence-gated

| Stage | Focus | Status |
|---|---|---|
| **1** · Months 1–8 | Production Python, SQL + dbt, eval-first AI (*the build work*) | 🟢 Active, exits when DataVault S2 ships |
| **2** · Months 9–20 | **Analytics Engineer** (first door) · **Data Engineer** · **AI Engineer** | 🎯 Target roles |
| **3** · Months 21–32 | Applied AI Engineer → Forward-Deployed Engineer | 🎯 Long term |

What I'm studying and why → **[learning_journey](https://github.com/manuel-reyes-ml/learning_journey)** · every decision and its rationale → **[roadmap](https://manuel-reyes-ml.github.io/learning_journey/roadmap.html)**

---

## 🎓 Education & credentials

- 🎓 **B.S., Industrial & Systems Engineering**
- 📅 **University of Colorado Boulder:** graduate Data Structures & Algorithms pathway (MS-CS, 3 credits), from Nov 2026
- 📅 **Georgia Tech OMSCS:** M.S. Computer Science (Computing Systems), applying Aug 2027
- 🧾 **Next exams:** Azure AI Fundamentals (AI-901) · Fabric Data Engineer (DP-700) · AWS Data Engineer – Associate ([full plan](https://github.com/manuel-reyes-ml/learning_journey#-credentials))

---

📫 [manuelreyesv410@gmail.com](mailto:manuelreyesv410@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mr410/) · ♟️ chess player · 🌅 4:30 AM study routine, 25 hrs/week
