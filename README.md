# Hi, I'm Manuel 👋

### Analytics Engineer · Data Engineer · AI Engineer
**AI-ready data platforms, and the AI agents that run on them, in regulated finance.**

🟢 **Open to Analytics Engineer, Data Engineer and AI Engineer roles** — especially teams building AI on governed data (semantic layers, embedding pipelines, evaluation-gated agents). **Available now.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mr410-0077B5?logo=linkedin)](https://www.linkedin.com/in/mr410/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?logo=gmail&logoColor=white)](mailto:manuelreyesv410@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-data--portfolio-667eea)](https://github.com/manuel-reyes-ml/data-portfolio)
[![Roadmap](https://img.shields.io/badge/Roadmap-v10.0-28a745)](https://manuel-reyes-ml.github.io/learning_journey/roadmap.html)

I build data pipelines that have to be right — where a wrong number becomes a wrong tax form — and I put AI to work on top of them. Some of my pipelines feed analysis: tested dbt models with a declared grain and a semantic layer. Others run inside the product: they feed retrieval, agents and the evaluation gates that decide what ships. Two systems I built run in production today: a reconciliation pipeline in an ERISA-regulated retirement-plan operation, and QA review agents used by the operations team at Daybright Financial. I bring **15+ years of business operations** (manufacturing, digital marketing), **2 years of ERISA retirement-plan operations** (1099-R reporting, distribution QA) and **5+ years of independent trading** — so I model the business before I model the data.

---

## 🧾 Start here — two systems in production

### Data: [1099 Reconciliation Pipeline → DataVault](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline)

[![CI](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline/actions/workflows/ci.yml)

Reconciles retirement-plan distributions across two recordkeeping systems, derives the expected 1099-R Box-7 code, and produces correction files for human review.

| Metric | Impact |
|---|---|
| ⚡ Effort | **~95% reduction** in weekly reconciliation effort |
| 📈 Scale | The **full distribution book**, without added headcount |
| 🛡️ Correctness | **Derived-vs-reported Box-7 validation gate** — mismatches quarantined before distribution |
| ✅ Reliability | Reconciliation success rate held against a stated **freshness SLA** |

**Now (DataVault, Stage 2):** reconciliation rules rebuilt as **dbt models with a unit test per rule** (`dbt build` gating every PR, published dbt docs) → Polars ingestion with row-level contracts → Airflow → Docker/ECS → monitoring and a written postmortem. The shipped pandas version stays frozen as the *before*; the measured delta is the headline.

### AI: QA review agents at Daybright Financial

Prompt-only QA review agents I built in **Microsoft 365 Copilot** for retirement-plan operations: **distributions, internal transfers, enrollments, contributions and investment updates**. The operations team adopted them and still uses them for live quality review.

**Next ([PostCheck](https://github.com/manuel-reyes-ml/postcheck)):** the distribution reviewer rebuilt as an engineered agent — the posted export parsed deterministically, rules before the model, a multimodal read of the scanned packet, and a blocking eval gate on false-NIGO rate. My own Copilot reviewer is the incumbent it has to beat.

> 🔒 Public repos use **synthetic data only**. Claims are limited to mechanism and relative deltas — no participant, plan or client data, and the agents' prompts and outputs stay with the employer.

---

## 🏆 Portfolio

Every project puts AI to work — **powered** where the model does the core job, **assisted** where a deterministic core must make the decision. **Shipping next: DataVault S2, PolicyPulse S1 and PostCheck S1 — one flagship for each role I'm targeting.**

**Hiring for Analytics or Data Engineering?** Start with DataVault, then PostCheck. **Hiring for AI Engineering?** Start with PolicyPulse, then PostCheck.

Status: ✅ live · 🏗️ in build · 📐 designed · 📅 planned

| Project | What it proves | For | Status |
|---|---|---|---|
| **[DataVault](https://github.com/manuel-reyes-ml/1099_reconciliation_pipeline)**<br>*AI-assisted 1099 data platform* | Live reconciliation ETL → dbt-tested models with a declared grain, data contracts and a semantic layer. An LLM explains exceptions and, in Stage 3, proposes corrections — a human approves every write | AE · DE | ✅ S1 live · 🏗️ S2 |
| **[PostCheck](https://github.com/manuel-reyes-ml/postcheck)**<br>*AI-powered QA review agent* | Multimodal extraction of scanned packets + agentic adjudication against a versioned SOP (rules first, LLM on the residual). Exactly-once ingestion → dbt quality mart; the blocking gate is false-NIGO rate | AE · DE · AI Eng | 📐 |
| **[PolicyPulse](https://github.com/manuel-reyes-ml/policypulse)**<br>*AI-powered policy assistant* | Cited-answer RAG → GraphRAG over policy documents; access control enforced at retrieval; RAGAS/DeepEval gates block merges; FastMCP server | AI Eng | 🏗️ |
| **[Crucible](https://github.com/manuel-reyes-ml/crucible)**<br>*AI-assisted trading research* | An LLM analyst reads aggregated backtests and proposes hypotheses; a deterministic core owns every order; human sign-off + kill-switch on the live path | AI Eng · safety | 🏗️ |
| [AFC](https://github.com/manuel-reyes-ml/attention-flow-catalyst)<br>*AI-powered predictive trigger analysis* · supporting | ML meta-labeling + an LLM filing analyst on a point-in-time event study — calibrated lift with false-discovery control, never returns | AI Eng · data | 🏗️ |
| [FormSense](https://github.com/manuel-reyes-ml/formsense)<br>*AI-powered form validator* · supporting | Multimodal extraction of distribution forms against a frozen Pydantic contract; schema-adherence gates; low-confidence routing | AI Eng | 📅 |

**Full write-ups** — Production · Cost · Architecture for every project, scope documents and the production standard → **[data-portfolio](https://github.com/manuel-reyes-ml/data-portfolio)**

---

## 🛠️ How I build

- **Two kinds of pipeline, one standard.** Analytical pipelines end in tested marts and a semantic layer; operational pipelines feed retrieval, agents and evals while the system runs. Both get contracts, tests and lineage.
- **Agents act, humans approve.** In production an agent reads freely but writes only through an approval gate — DataVault's proposed corrections, PostCheck's advisory verdicts, PolicyPulse's MCP write tools.
- **Evaluation gates block merges.** RAGAS / DeepEval / GEval thresholds are CI conditions, and the metric fits the cost of being wrong — a review agent that cries wolf loses the trust it needs.
- **Business logic lives in tested dbt models.** Declared grain, a test per rule, contracts at the boundaries. Polars owns ingestion; pandas stays only at the Excel-template and plotting edges — recorded as an ADR.
- **Reproducible and enforced.** Python 3.14 pinned once, a committed `uv.lock`, `uv sync --frozen` in CI and Docker. Pinned pre-commit hooks (a strict subset of CI) with `gitleaks` and `nbstripout` make *synthetic data only* mechanical.
- **Observable by construction.** `structlog` renders my logs and my dependencies' through one chain with a PII-redaction processor; typed config (`pydantic-settings`); capped retries (`stamina`).
- **Decisions are written down, and AI assists — it doesn't author.** ADRs with rejected alternatives and a C4 diagram in every repo; branch → PR → review → merge; agents can't commit, so every line is reviewed by me.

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

## 🗺️ Path — 3 stages, evidence-gated

| Stage | Focus | Status |
|---|---|---|
| **1** · Months 1–8 | Production Python, SQL + dbt, eval-first AI — *the build work* | 🟢 Active — exits when DataVault S2 ships |
| **2** · Months 9–20 | **Analytics Engineer** (first door) · **Data Engineer** · **AI Engineer** — AI-ready data and production AI | 🎯 Target roles |
| **3** · Months 21–32 | Applied AI Engineer → Forward-Deployed Engineer | 🎯 Long term |

What I'm studying and why → **[learning_journey](https://github.com/manuel-reyes-ml/learning_journey)** · every decision and its rationale → **[roadmap](https://manuel-reyes-ml.github.io/learning_journey/roadmap.html)**

---

## 🎓 Education & credentials

- 🎓 **B.S., Industrial & Systems Engineering**
- 📅 **University of Colorado Boulder** — graduate Data Structures & Algorithms pathway (MS-CS, 3 credits), from Nov 2026
- 📅 **Georgia Tech OMSCS** — M.S. Computer Science (Computing Systems), applying Aug 2027
- 🧾 **Next exams:** Azure AI Fundamentals (AI-901) · Fabric Data Engineer (DP-700) · AWS Data Engineer – Associate — [full plan](https://github.com/manuel-reyes-ml/learning_journey#-credentials)

---

📫 [manuelreyesv410@gmail.com](mailto:manuelreyesv410@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mr410/) · ♟️ chess player · 🌅 4:30 AM study routine, 25 hrs/week
