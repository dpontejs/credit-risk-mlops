# credit-risk-mlops — Design & Roadmap

> Status: approved · Created 2026-11-10 · Moved to AWS 2026-11-26 · **Dates dropped 2026-12-12** · Owner: Diego Ponte
> **Order and pacing now live in the single study roadmap, `~/career-roadmap/ROADMAP.md`** (ML/AI lane, stages E1–E8 and E13).
> This file keeps the project design; phases run in the order below, without dates.
> This file is both the project design and the living progress tracker.
> Progress updates: tick the boxes and update the bars at the end of each milestone.

## 1. Intent

A credit default risk system on **AWS** that covers the **full lifecycle of a classical ML
project**: big-data feature engineering, training pipelines, registry, serving, monitoring and
operations. It is Diego's flagship classical-ML portfolio project, aimed at ML Engineer roles at
banks, credit bureaus and big tech (US market as the reference).

**Why:** Diego already trains and registers deep learning models in production (MLflow, champion
promotion, Kubernetes executors, GitLab CI). What he has not done himself — and cannot yet talk
about in interviews — is: Spark at scale, managed cloud ML pipelines (SageMaker), and *operating*
a model in production (monitoring, drift, alerts, rollout/rollback, incidents).

His production work (pathotech, digital pathology) is proprietary and cannot be shown publicly.
This repo is therefore his **public showcase**: the place where a reviewer can actually read the
code behind the experience on his CV.

**What a reviewer should conclude in 5 minutes:** "this person has run an ML system in production,
not just trained a model."

**Why AWS (changed from GCP on 2026-11-26):** AWS is the most used cloud in the target market
(US banks included); the **AWS Certified Machine Learning Engineer – Associate (MLA-C02)** beta
costs US$75 until 2027-01-13; and no cloud resource had been created yet, so switching was free.
The local AWS Emulator (`github.com/aws/aws-emulator`) helps with API-level development and CI,
but does not replace real SageMaker/EMR runs.

## 2. Goals, non-goals, anti-goals

**Goals**
- Learn the **AWS MLA-C02** content through the project (each domain when the project uses it); the exam is an optional milestone after M3, with no date (decided 2026-12-12: no time for the January beta).
- Cover the 9 lifecycle phases below, end to end, running on AWS.
- Finish, alongside the project: the book *Designing Machine Learning Systems* (Chip Huyen), the
  DataCamp **Machine Learning Engineer** track and the DataCamp **Big Data with PySpark** track.
  The book *Construindo Aplicações com Agentes de IA* supports the exam's agent topics and M5.
- One LinkedIn post per completed phase, tying what was built to the book chapter behind it.

**Non-goals**
- GenAI / agents **inside the M0–M3 box**. Explainability there is classical (SHAP,
  reason codes). An explanation agent comes later, as the optional extension M5. (The exam's
  GenAI domain is studied, not built, during the certification sprint.)
- Deep learning. A gradient-boosted model is the right tool for tabular credit data.
- Chasing leaderboard AUC. A solid model with honest evaluation beats a tuned-to-death one.
- Kafka / real-time streaming. Possible future extension (Kinesis + Spark Structured Streaming),
  not part of this roadmap.

**Anti-goals (failure even if it "works")**
- A notebook-driven project with a deployed endpoint and nothing else — that is what every
  portfolio has.
- Infrastructure clicked together in the console that nobody can reproduce.
- Surprise cloud bills.
- Copying course/tutorial code without understanding it — every phase must be explainable in an
  interview, which is what `docs/guide/` is for.

## 3. Constraints

- **Budget:** new AWS accounts get up to US$200 in credits (US$100 at sign-up + up to US$100 from
  console activities). The Free plan blocks EMR/Athena and expires after 6 months, so the project
  uses the **Paid plan**: credits still apply, and charges start silently when they run out.
  AWS Budgets alerts + Cost Anomaly Detection from day one; endpoints and jobs are torn down
  after every demo. The account already exists: a project in the new AWS experience, created on
  2026-11-26 on the **Free plan** (US$100 credits, plan expires 2027-05-26; nothing is charged
  while on it). It is upgraded to the Paid plan at M1 start, with a **spend limit** in AWS
  Settings (pauses the project when exceeded) on top of Budgets.
- **No timebox** (since 2026-12-12): a continuous project. Phases follow plan order; history of earlier
  date plans is in git.
- **After M3:** nothing keeps running in the cloud. All resources are destroyed with Terraform;
  the README keeps recorded results (screenshots, metrics, costs) and the system can be stood up
  again on demand.
- **Public repo:** `github.com/dpontejs/credit-risk-mlops`. No secrets, no credentials in git;
  CI authenticates to AWS with GitHub OIDC (an IAM role, no access keys).
- **Language:** code, docs and guide pages in English (same as Diego's other public repos).
- **AI-assisted coding:** this file is the context entry point for coding sessions. Each phase is
  planned in detail only when the previous one is done (what Diego learns changes the next plan).

## 4. Decisions already made

| Topic | Decision |
|---|---|
| Domain / data | Credit default risk, **Home Credit Default Risk** (Kaggle): 7 relational tables, `bureau_balance` ~27M rows, `installments_payments` ~13.6M — large enough to justify Spark. |
| Cloud | **AWS** (SageMaker AI, EMR Serverless, S3, Glue Data Catalog + Athena, CloudWatch). Changed from GCP on 2026-11-26, before any cloud resource existed. Region **us-east-2**: projects in the new AWS experience are locked to one Region, and some services may need "advanced features" activated (checked in the M0 layout task). |
| Big data | **PySpark**, developed locally, run on EMR Serverless. |
| Model | Gradient boosting (LightGBM or XGBoost) with a logistic-regression baseline. |
| IaC / CI | Terraform + GitHub Actions. |
| Local AWS | AWS Emulator for API-level tests (S3 I/O, resource definitions) where it helps; real AWS for SageMaker/EMR runs. Decided per phase. |
| Explainability | SHAP + per-prediction **reason codes** (mirrors US adverse-action notice requirements). |
| Docs | `docs/guide/NN-<topic>.md` per phase: concepts, decisions, commands, exercises, pitfalls. |
| Terraform timing | *(Claude's call)* From the **first cloud resource** in M1 — no console-clicked infra ever. M3 only completes and documents it. |
| Protected attributes | *(Claude's call)* `CODE_GENDER` and age (`DAYS_BIRTH`) are **excluded from model features** (ECOA) but kept for the fairness audit. Fairness metric: disparate impact ratio + equal-opportunity difference across those groups; promotion thresholds set in Phase 3 from the baseline's numbers. |
| Planning granularity | *(Claude's call)* Detailed plans cover one milestone/phase at a time. Cross-phase decisions (AWS account layout, how time/drift/label delay are simulated) are settled in the **first** phase plan that touches them: layout in M0, simulation in Phase 1. |

## 5. Lifecycle phases

| # | Phase | What gets built |
|---|---|---|
| 1 | Data + PySpark | Raw tables in S3 → Spark aggregations/joins on EMR Serverless → feature table (Parquet in S3, registered in the Glue Data Catalog, queried with Athena). |
| 2 | Data quality | Schema/completeness/range checks (Great Expectations); pipeline stops on bad data. |
| 3 | Experimentation | Baseline vs GBM, tuning, credit metrics (AUC, KS, calibration), fairness by group, tracked in SageMaker managed MLflow. |
| 4 | Training pipeline | SageMaker Pipelines: validate → features → train → evaluate; data and model versioned. |
| 5 | Registry + promotion | SageMaker Model Registry; challenger replaces champion only if it passes automatic gates. |
| 6 | Serving | SageMaker real-time endpoint with a latency SLO (p95 measured) + Batch Transform job. |
| 7 | Monitoring | Feature/prediction drift, performance when labels arrive (SageMaker Model Monitor and/or Evidently), CloudWatch alarms. |
| 8 | Operations | Canary via endpoint deployment guardrails (traffic shifting), rollback, drift-triggered retraining, simulated incidents with runbook + post-mortem. |
| 9 | Engineering | Terraform for all infra, CI/CD, tests, README with architecture, decisions, measured cost and latency. |

## 6. Roadmap

Each phase follows **Study → Build → Done when → Post**.
Book = *Designing Machine Learning Systems*. Agents = *Construindo Aplicações com Agentes de IA*.
MLE = DataCamp ML Engineer track. PS = DataCamp Big Data with PySpark track
(6 courses + 1 bonus project, ~25h — spread across M0, M1 and M3). SB = AWS Skill Builder.
The DataCamp PMLE with Google Cloud track was dropped with the move to AWS.

**LLM & agent foundations** (Karpathy, CS224N, CS336, Berkeley): spread across the stages of the career
roadmap; notes go to the separate repo `llm-foundations`.

### MC — AWS ML Engineer Associate (MLA-C02)
No exam date. The Skill Builder courses and domain reviews are interleaved with M0–M3 in the career
roadmap; the exam is an optional milestone after M3. Notes in `~/aws-mla-c02-prep`.

### M0 — Foundation
- **Study**
  - [x] Book ch. 1–2 (overview, ML systems design)
  - [ ] PS: Introduction to PySpark, Big Data Fundamentals with PySpark
  - [ ] MLE: course 1 (name to confirm), Introduction to Shell, Introduction to Docker, Introduction to MLflow *(quick reviews)*
  - [ ] MLE: MLOps Concepts
- **Build**
  - [ ] Repo skeleton (uv, ruff, pytest, pre-commit), GitHub Actions running tests
  - [ ] Download Home Credit; EDA notebook documenting tables, keys, sizes, target imbalance
  - [ ] AWS account layout written down (implemented in M1)
- **Done when:** CI is green on an empty-but-tested package; EDA explains every table and join key.
- **Post:** why this project, and what I plan to learn.

### M1 — End to end *(first CV-ready version)*
- **Setup:** [ ] Upgrade the AWS project to the Paid plan + spend limit + Budgets + Cost Anomaly Detection + Terraform state bucket + GitHub OIDC role
- **Phase 1 — Data + PySpark**
  - Study: [ ] Book ch. 3 · [ ] MLE: ETL and ELT in Python · [ ] PS: Cleaning Data with PySpark, Feature Engineering with PySpark
  - Build: [ ] Spark feature jobs (local + EMR Serverless) · [ ] feature table in S3 + Glue Data Catalog, queryable in Athena
  - Done when: job runs on EMR Serverless from a single command; runtime and cost recorded.
- **Phase 2 — Data quality**
  - Study: [ ] Book ch. 4 · [ ] MLE: Introduction to Data Quality with Great Expectations
  - Build: [ ] expectation suite on raw and feature data · [ ] failing check blocks the pipeline
  - Done when: a deliberately corrupted file makes the pipeline fail with a readable report.
- **Phase 3 — Experimentation**
  - Study: [ ] Book ch. 5–6 · [ ] PS: Machine Learning with PySpark (compare Spark MLlib vs LightGBM)
  - Build: [ ] baseline + GBM · [ ] AUC/KS/calibration report · [ ] runs in SageMaker managed MLflow
  - Done when: model choice is justified in a guide page with numbers.
- **Phase 4 — Training pipeline**
  - Study: [ ] Book ch. 10 · [ ] MLE: Introduction to Data Versioning with DVC
  - Build: [ ] SageMaker Pipeline validate → features → train → evaluate · [ ] dataset/model lineage
  - Done when: one command (or CI trigger) reproduces a trained model from raw data.
- **Phase 5 — Registry + promotion**
  - Study: [ ] MLE: MLOps Deployment and Life Cycling
  - Build: [ ] SageMaker Model Registry · [ ] automatic promotion gates (metric + fairness thresholds)
  - Done when: a worse challenger is rejected automatically, a better one is promoted.
- **Phase 6 — Serving**
  - Study: [ ] Book ch. 7
  - Build: [ ] real-time endpoint · [ ] Batch Transform job · [ ] load test with p95 latency and $/1k predictions
  - Done when: README shows measured p95 and cost; endpoint teardown is one command.
- **Post (one per phase):** what I built + the book chapter behind it.

### M2 — Production
- **Phase 7 — Monitoring**
  - Study: [ ] Book ch. 8 · [ ] MLE: Monitoring Machine Learning Concepts, Monitoring Machine Learning in Python
  - Build: [ ] simulated production traffic with injected drift and delayed labels · [ ] drift + performance monitors · [ ] CloudWatch alarms
  - Done when: injected drift fires an alarm within a defined window.
- **Phase 8 — Operations**
  - Study: [ ] Book ch. 9 · [ ] MLE: CI/CD for Machine Learning
  - Build: [ ] canary with traffic shifting + rollback · [ ] drift-triggered retraining · [ ] 2+ simulated incidents with runbook and post-mortem
  - Done when: each incident has a timeline, root cause, fix and prevention written up.

### M3 — Polish & responsible AI
- **Phase 9 — Engineering**
  - Study: [ ] Book ch. 11 · [ ] SB: SageMaker Clarify / responsible AI content
  - Build: [ ] all infra in Terraform · [ ] SHAP reason codes in responses · [ ] fairness report · [ ] final README (architecture diagram, decisions, cost, latency)
- **Remaining track courses**
  - [ ] PS: Building Recommendation Engines with PySpark
  - [ ] MLE / PS: any course not yet ticked (bonus projects optional)
- **Done when:** a stranger can stand the whole system up from the README; `terraform destroy` leaves the bill at zero.

### M5 — Explanation agent *(optional extension)*
An agent that answers "why was this application scored this way, and what would change it?" for
an analyst or applicant. It **explains, never decides**: the score and reason codes come from the
model (M3); the agent only reads them through tools.
- **Study:** [ ] Agents book · [ ] Book ch. 11 (responsible AI) again · Berkeley agents lectures and
  `llm-foundations` notes from the parallel track (weeks 13–15 overlap the start of M5 on purpose)
- **Build**
  - [ ] Tools: `get_score(application_id)`, `get_reason_codes(application_id)` (SHAP top-k), `get_feature_context(feature)` (definition + population distribution), `what_if(application_id, changes)` (re-scores via the model)
  - [ ] Guardrails: never cites a protected attribute, never invents a reason not in the SHAP output, declines to give approval advice
  - [ ] Human-in-the-loop: borderline scores are routed to an analyst queue instead of auto-explained
  - [ ] Eval set: faithfulness of each explanation to the SHAP output (LLM-judge + rule checks)
- **Done when:** eval faithfulness ≥ the threshold set at the start of M5; a demo answers 3 real applications end to end.
- **Cost:** M5 runs locally against batch-scored results + stored SHAP values, using a pay-per-token LLM API (Amazon Bedrock). No always-on endpoint.
- **Post:** grounding an LLM on a credit model's explanations without letting it decide.

## 7. Progress

| Milestone | Status |
|---|---|
| MC AWS MLA-C02 | ◐ content interleaved with M0–M3; exam optional, no date |
| M0 Foundation | ◐ skeleton + CI done; EDA and AWS layout left (career roadmap E1) |
| M1 End to end | ☐ (E2–E6) |
| M2 Production | ☐ (E7) |
| M3 Polish | ☐ (E8) |
| M5 Explanation agent *(optional)* | ☐ (E13) |

Book: 2/11 chapters · MLE track: 0 courses · PySpark track: 0/6 courses · MLA-C02: not booked

## 8. Left to the builder (decided per phase plan)

- Exact feature set and Spark job layout; LightGBM vs XGBoost.
- ~~Serving container~~ decided 2026-12-12: custom FastAPI container that honors the request/response
  contract defined by `lending-platform` and runs its consumer contract tests in CI (Phase 6).
- SageMaker Model Monitor vs Evidently (or both) for drift.
- How drift and label delay are simulated (Home Credit has no timestamps) — settled in the Phase 1 plan.
- Whether SageMaker Feature Store is used or S3 + Glue Catalog tables suffice.
- Which tests run against the AWS Emulator vs real AWS.
- Package layout, test strategy, guide page breakdown.
