<img src="assets/avatar.png" width="64" height="64" align="left" alt="Photo of Daniel Livingston">

**Daniel Livingston**<br>
Senior Data Scientist, Greer, SC<br>
<img src="https://img.shields.io/badge/M.S._Applied_Statistics-16283f?style=flat-square" alt="M.S. Applied Statistics"> <img src="https://img.shields.io/badge/AWS_Certified_ML-16283f?style=flat-square" alt="AWS Certified ML">

# Models that change the decision.

Twelve years building, deploying and monitoring production models in finance and energy. I design the platform patterns and build on them: Snowflake and Databricks feature stores and semantic layers, forecasts that feed optimizers, and RAG systems and LLM agents with guardrails and the tests to prove they work. Today I also evaluate how frontier AI models handle statistics and data science.

| **\$36M** | **\$40M** | **50%** | **>10%** |
|:---|:---|:---|:---|
| Incremental revenue in six months from my propensity models at TIAA, measured with a randomized matched-pairs experiment I designed | Previously uncaptured funds at Attain Finance, uncovered by replacing a 300-line SQL query with optimized Snowflake views | Less data-preparation and model-building time at Duke Energy, from one SAS feature store in place of fragmented programs | Less churn in target segments at TIAA, with SHAP explanations telling advisors why each client was flagged |

- **Decisions over metrics.** Models tuned to the business cost of an error, not a leaderboard score.
- **Built to be questioned.** Interpretable models, fair-lending compliance, and every agent's numbers checked against its tools.
- **Platforms that scale.** Governed Snowflake and Databricks patterns: isolated schemas with audit logging, feature stores, and champion/challenger promotion.

[![Try a demo](https://img.shields.io/badge/Try_a_demo-5fc4c0?style=flat-square)](#try-it)
[![See the projects](https://img.shields.io/badge/See_the_projects-16283f?style=flat-square)](#projects)
[![Portfolio](https://img.shields.io/badge/Portfolio-16283f?style=flat-square)](https://daniel-livingston.streamlit.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-16283f?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-w-livingston)

### What a threshold costs

Expected cost of wrong calls on 1,000 loan applications

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/threshold-cost-dark.png">
  <img src="assets/threshold-cost-light.png" width="100%" alt="Expected cost of wrong lending decisions against the decision threshold. Total cost bottoms out at a threshold of 0.25 ($285k); the usual 0.50 costs $341k. Missed defaults rise with the threshold and good loans turned away fall.">
</picture>

Illustrative lending book, scored by a calibrated default model. A missed default loses \$3,000; turning away a good borrower gives up \$1,000 of profit. With calibrated scores the cheapest threshold is

```math
t^{*} = \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}} = \frac{1{,}000}{1{,}000 + 3{,}000} = 0.25
```

That's not the usual 0.50, which costs \$56k more. The same choice, made on real applicants, is in [Loan Default Prediction](https://github.com/livingdw67/loan-default-prediction).

<details>
<summary>The numbers behind the chart</summary>

| Threshold | Total cost | Missed defaults | Good loans turned away |
|---|---|---|---|
| 0.10 | $370.4k | $57.6k | $312.8k |
| **0.25** | **$285.5k** | **$178.5k** | **$106.9k** |
| 0.50 | $341.4k | $327.8k | $13.6k |
| 0.75 | $384.6k | $384.1k | $0.5k |

Predicted risk follows Beta(0.5, 3.5), a 12.5% default rate. Code: [scripts/make_threshold_chart.py](scripts/make_threshold_chart.py).
</details>

## Try it

Six working demos. No sign-in, and nothing you click costs anyone money.

<table>
<tr>
<td width="50%" valign="top">
<sub>RUNS HERE · SOLVES IN ABOUT A SECOND</sub><br>
<b><a href="https://daniel-livingston.streamlit.app/container-planner">Plan an empty-container network</a></b><br><br>
A demand forecast for 15 depots feeds a mixed-integer program that decides which empties to truck where. Change the costs or the forecast's accuracy and watch it re-plan.<br><br>
<i>Shows: Forecasting into optimization, and what forecast accuracy is worth in dollars.</i>
</td>
<td width="50%" valign="top">
<sub>DATABRICKS PROJECT · FROZEN SNAPSHOT</sub><br>
<b><a href="https://park-crowd-forecast.streamlit.app">Retrain a crowd forecast</a></b><br><br>
Tune the production LightGBM model, backtest it on years it never saw, and test it against the champion with a block bootstrap, the same gate the weekly Databricks job uses.<br><br>
<i>Shows: Champion/challenger promotion and out-of-time validation.</i>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>LIVE ON DATABRICKS · 50 QUESTIONS A DAY</sub><br>
<b><a href="https://ask-the-fleet.streamlit.app">Ask 709 jet engines a question</a></b><br><br>
Plain-English questions go to a Databricks Genie space that writes SQL against governed Unity Catalog metric views of engine reliability. Allow a minute on the first question while the warehouse starts.<br><br>
<i>Shows: Semantic layers, text-to-SQL with guardrails, a public app on a budget.</i>
</td>
<td width="50%" valign="top">
<sub>RUNS HERE · REPLAYS RECORDED RUNS</sub><br>
<b><a href="https://daniel-livingston.streamlit.app/agent-runs">Step through an AI agent's tests</a></b><br><br>
Thirty graded runs of an agent that routes questions to specialists, calls an optimizer, and has every number checked against its tools. Then try to get past its guardrails.<br><br>
<i>Shows: Tool orchestration, failure handling, guardrails and evaluation.</i>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>LIVE DEMO · RESULTS PRECOMPUTED</sub><br>
<b><a href="https://grid-gnn.streamlit.app">Screen power-grid outages with a GNN</a></b><br><br>
When a power line trips, which other lines overload? Change how a graph neural network sees the IEEE 118-bus grid and see how it does on outages it never trained on, against XGBoost and the operators' DC power-flow estimate.<br><br>
<i>Shows: Heterogeneous GNNs, physics-informed learning, honest held-out testing.</i>
</td>
<td width="50%" valign="top">
<sub>RUNS HERE · NO AI MODEL</sub><br>
<b><a href="https://daniel-livingston.streamlit.app/ask">Ask about my work</a></b><br><br>
Say what you're hiring for (applied AI, data science, data platforms or energy), pick a question, and get the answer in my own words: verbatim quotes from the project write-ups and my portfolio, with the source beside each one.<br><br>
<i>Shows: Grounded answers, and knowing when a model isn't the right tool.</i>
</td>
</tr>
</table>

## Projects

Nine end-to-end builds, each with the data, the model and the decision it supports. Open one to read the full write-up.

<sub>CUSTOMER ANALYTICS · APPLIED AI</sub>
### [Crowd Forecast and Staffing Optimizer](https://github.com/livingdw67/park-crowd-forecast)
Forecasts daily crowds at Universal Orlando's parks 90 days out on Databricks and feeds them to a mixed-integer program (OR-Tools) that plans 14 days of shifts, trading wages against guest wait time. Forecast errors run 12 to 19 points against 17 to 22 for the best simple baseline. A daily monitor scores past forecasts, measures drift and starts a retune when the model slips, and a challenger replaces the champion only if a bootstrap test says it's better. A synthetic-control study suggests Epic Universe cut Universal Studios' crowds by 20% to 30% (suggestive only: with seven comparison parks, no placebo p-value can go below 1/8), and an LLM agent answers questions from the forecast and optimizer, with every number checked against tool output.

`Databricks` `Unity Catalog` `MLflow` `LightGBM` `Drift monitoring` `OR-Tools MILP` `Synthetic control` `LLM agent`<br>
[Live app](https://park-crowd-forecast.streamlit.app) · [Agent test runs](https://daniel-livingston.streamlit.app/agent-runs)

<sub>APPLIED AI · ENERGY & INDUSTRY</sub>
### [Tire Industry Report Analyst](https://github.com/livingdw67/michelin-rag)
A LangGraph agent that answers questions over 1,250 pages of tire-industry annual reports with page citations. It got 40 of 41 hand-checked questions right and refused every off-topic and prompt-injection attempt. A harder 400-question test, crossing company, question type and wording, scored 93% on its 300 held-out questions (94% when a judge from another model family graded them again), well ahead of the best local model after tuning. Comparisons and false premises are still the hardest, and one of its 18 injection attempts got an answer, a request to ignore the reports that the guardrails now block.

`LangGraph` `RAG` `FastAPI` `Streamlit` `Docker`<br>
[How it was tested](https://github.com/livingdw67/michelin-rag/blob/main/eval/factorial/README.md)

<sub>ENERGY & INDUSTRY · APPLIED AI · ANALYTICS ENGINEERING</sub>
### [Predictive Maintenance on a Governed Semantic Layer](https://github.com/livingdw67/cmapss-predictive-maintenance)
Tandem XGBoost models flag turbofan engines 50 and 15 cycles before failure, catching about 91% of failures on held-out NASA C-MAPSS engines. One Snowflake semantic view feeds a report, Cortex Analyst and an MCP server under a read-only role, with all 80 metrics reconciled against hand-written SQL. Ported to Databricks as a Unity Catalog feature table, MLflow champion models, a Kedro pipeline registered as one model, and the metric views behind the live Genie app.

`Snowflake feature store` `Semantic views` `MCP` `Databricks` `Unity Catalog` `MLflow` `XGBoost`<br>
[Live app](https://ask-the-fleet.streamlit.app)

<sub>ENERGY & INDUSTRY · APPLIED AI</sub>
### [Graph Neural Networks for Power-Grid Outages](https://github.com/livingdw67/grid-contingency-gnn)
When a line or transformer trips, which other lines overload? A heterogeneous graph neural network in PyTorch Geometric screens outages on the IEEE 118-bus grid, starting from the DC power-flow estimate operators already use and learning the AC correction. On double outages it never trained on, it cut XGBoost's loading error by 41% on every seed; on outages XGBoost had seen in training, XGBoost stayed slightly ahead. Test sets were scored once, with a bootstrap that resamples whole outages.

`PyTorch Geometric` `Heterogeneous GNN` `pandapower` `XGBoost` `NetworkX` `Optuna` `Streamlit`<br>
[Live app (GNN Lab)](https://grid-gnn.streamlit.app)

<sub>CUSTOMER ANALYTICS · APPLIED AI</sub>
### [Customer Segmentation](https://github.com/livingdw67/snowpark-customer-segmentation)
Segments 4,261 customers by predicted next-quarter value and buying style. The top 20% capture 71% of next-quarter revenue, against 56% for standard RFM. Includes Segment Assistant, an LLM chat app for exploring the segments.

`Snowpark` `scikit-learn` `LangGraph` `Streamlit`<br>
[How it was tested](https://daniel-livingston.streamlit.app/power-test)

<sub>ANALYTICS ENGINEERING · CUSTOMER ANALYTICS</sub>
### [Automated Root Cause Analysis](https://github.com/livingdw67/semantic-rca)
When a KPI drops, it works out why by crawling the dbt Semantic Layer in 8 to 11 warehouse statements, then splits the change across causes with Owen values and bootstrap intervals. On its showcase dataset it finds all four planted incidents with the right mechanism and sign.

`dbt Semantic Layer` `MetricFlow` `DuckDB` `Owen values` `Forecasting`

<sub>FINANCE</sub>
### [Loan Default Prediction](https://github.com/livingdw67/loan-default-prediction)
An ECOA-compliant model with an F2-tuned threshold, chosen on training data and checked on a true holdout. Along the way it caught training-data leakage that had inflated the first estimate. It was rebuilt on Databricks, where one Optuna-tuned LightGBM matches the three-model ensemble and a paired bootstrap gates champion changes.

`Azure ML AutoML` `Databricks` `Optuna` `SHAP` `Threshold optimization`

<sub>ENERGY & INDUSTRY</sub>
### [Grid Stress Simulator](https://github.com/livingdw67/grid-stress-simulator)
Models how heat pump and EV adoption shift winter peak load across South Carolina counties. An 11 PM EV charging timer would create a new midnight peak above today's morning peak.

`NREL ResStock` `Streamlit` `Plotly`<br>
[Live app](https://grid-stress-simulator.streamlit.app)

<sub>APPLIED AI</sub>
### [Theme Park Event Extraction](https://github.com/livingdw67/theme-park-event-extraction)
Compares a rule-based tagger, zero-shot GLiNER and a fine-tuned DistilBERT for finding parks, attractions, events and dates in text, scored on 150 hand-labeled sentences from Wikipedia articles none of them were built from. Trained on the rules' labels, DistilBERT ties the rules (on every seed, the paired bootstrap interval for the difference in F1 runs from −0.04 to +0.04) because it learns to copy them. Zero-shot GLiNER finds names the rules can't, but with many false positives.

`Hugging Face Transformers` `DistilBERT` `GLiNER` `PyTorch` `Bootstrap intervals`

## Experience

Production models in finance and a utility, measured in revenue, recovered funds and hours saved. Now I evaluate how frontier AI models handle statistics and data science.

**2026 to now · Handshake AI Fellowship**<br>
<sub>Senior Data Scientist</sub><br>
Develop and evaluate domain-specific prompts that test LLM performance on statistics and data science problems, and analyze model outputs for accuracy, clarity and depth. On Project Mark, design real-world data-analysis tasks to stump frontier AI models, pairing an ambiguous business question with messy multi-file data.

**2026 · Attain Finance**<br>
<sub>Data Analyst (contract)</sub><br>
Replaced a 300-line SQL query with optimized Snowflake views, uncovering \$40M in previously uncaptured funds. Deployed a daily collections forecast served from the Snowflake Model Registry, designed a five-schema Snowflake architecture with isolated environments and audit logging, and built a Cortex Analyst semantic layer for finance users.

**2024 to 2025 · Duke Energy**<br>
<sub>Data Scientist (contract)</sub><br>
Consolidated fragmented SAS programs into a centralized feature store across smart meter, program and demographic data, cutting data preparation and model building time by 50%. Built the marketing models for a 200,000-piece direct-mail campaign, with a randomized control group to measure their lift over random targeting.

**2014 to 2023 · TIAA**<br>
<sub>Senior Data Scientist, Enterprise Analytics, 2016 to 2023 · Senior Analyst (contract), 2014 to 2016</sub><br>
Built the propensity models behind a recommendation system that drove \$36M in incremental revenue in six months, measured with a randomized matched-pairs experiment I designed. Built an XGBoost churn model with SHAP explanations that helped wealth advisors cut churn by more than 10% in target segments, and owned the model performance monitoring system that flagged degrading models for retraining.

## Toolkit

| Area | Tools and methods |
|---|---|
| **Applied AI** | LLM agents and tool orchestration, RAG with verified citations, MCP, text-to-SQL over semantic layers, guardrails, LLM evaluation with LLM judges checked against a second rater, named-entity recognition (fine-tuned DistilBERT, zero-shot GLiNER); LangGraph, LangChain, ChromaDB, Claude and OpenAI APIs, Ollama |
| **Snowflake** | Snowpark, stored procedures, Model Registry, Cortex forecasting, feature stores, Cortex Analyst semantic views and YAML semantic models, MCP server |
| **Databricks** | PySpark, Delta Lake, Unity Catalog, metric views, MLflow, Jobs, Asset Bundles, Apps, Genie |
| **Modeling** | LightGBM, XGBoost, logistic regression, scikit-learn, PyTorch, PyTorch Geometric, Hugging Face Transformers, Optuna, time-series backtests, survival analysis, SHAP |
| **Statistics and causal inference** | Power analysis, A/B tests and control groups, matched-pairs experiments, McNemar's test with Newcombe intervals, Wilson intervals, block and cluster bootstrap, difference-in-differences, synthetic control with placebo tests, Owen values |
| **MLOps** | Champion/challenger promotion in MLflow, drift monitoring that starts retunes, scheduled jobs with failure alerts, CI with GitHub Actions, FastAPI services in Docker |
| **Optimization** | Mixed-integer programming (OR-Tools, HiGHS), threshold optimization |
| **Engineering** | Python, SQL, Git, pytest, Kedro, Azure ML, AWS, SAS (Enterprise Guide), R, Power BI, PowerShell |
| **Credentials** | M.S. Applied Statistics. AWS Certified Machine Learning Engineer, Associate (2024) |
