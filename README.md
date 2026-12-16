### Data Scientist | Experimentation, ML & AI | Software Engineer

> *I help companies make better decisions with data — and I can build the systems that make those decisions reliable.*

My work starts from a business question and ends in a decision: a ship / don't-ship memo, a metric a team can steer by, a forecast judged in dollars, an AI assistant that is tested before anyone trusts it. The engineering side is how I make that work reproducible.

**How I work**

- **Decide the rule before opening the data.** Hypothesis, primary metric and ship threshold are written down first.
- **Every finding carries its limitations.** If a number can't support a decision, the report says so.
- **Audit my own definitions.** In the Olist project I found and corrected two of my own metric errors, and documented how large each one was.
- **Evaluate AI systems like experiments.** Held-out test questions, confidence intervals and red-team attacks, not a few good-looking demos.

**Currently:** building a multi-agent decision system (LangGraph + MCP) on top of my earlier projects. Open to Data Scientist and AI Engineer roles, and to MSc programs in Data Science & AI.

---

## Portfolio

Each project lives in its own repository and follows the same structure: **Problem → Data → Method → Key Findings → How to run**. The projects are built in order, and each level adds one new set of tools.

### Level 0 — Foundations

<table>
<tr>
<td width="45%" valign="top">
<a href="https://github.com/veysellball/olist-ecommerce-sql-eda"><img src="https://raw.githubusercontent.com/veysellball/olist-ecommerce-sql-eda/main/reports/05_delivery_satisfaction.png" alt="Delivery time vs. customer satisfaction"></a>
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/olist-ecommerce-sql-eda">Olist E-Commerce — SQL &amp; EDA</a></b>
<br><br>
Five business decisions from 96,478 Brazilian marketplace orders. Late deliveries score <b>2.02 points lower</b> (2.27 vs. 4.29 out of 5), and 29% of misses are only 1–3 days late: padding the delivery estimate fixes them without touching logistics.
<br><br>
<code>SQL</code> <code>DuckDB</code> <code>pandas</code> <code>Matplotlib</code>
<br><br>
<a href="https://github.com/veysellball/olist-ecommerce-sql-eda/blob/main/notebooks/04_findings.ipynb">Findings report →</a>
</td>
</tr>
</table>

### Level 1 — Statistics, Experiments & Causality

<table>
<tr>
<td width="45%" valign="top">
<a href="https://github.com/veysellball/cookie-cats-ab-test"><img src="https://raw.githubusercontent.com/veysellball/cookie-cats-ab-test/main/reports/04_effect_summary.png" alt="A/B test effect with 95% confidence interval"></a>
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/cookie-cats-ab-test">Cookie Cats — A/B Test</a></b>
<br><br>
Should a mobile game move its first progress gate from level 30 to 40? Across 90,189 players the answer is <b>don't ship</b>: 7-day retention falls 0.82 points (95% CI [−1.33, −0.31]). Includes a power analysis, SRM and A/A checks, and a peeking simulation (5.1% → 16.3% false positives).
<br><br>
<code>SciPy</code> <code>statsmodels</code> <code>bootstrap</code> <code>power analysis</code>
<br><br>
<a href="https://github.com/veysellball/cookie-cats-ab-test/blob/main/reports/decision_memo.md">Decision memo →</a>
</td>
</tr>
</table>

<table>
<tr>
<td width="45%" valign="top">
<a href="https://github.com/veysellball/causal-inference"><img src="https://raw.githubusercontent.com/veysellball/causal-inference/main/reports/dag.png" alt="Causal DAG: delivery delay and review score"></a>
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/causal-inference">Olist — Causal Inference: Delivery Delays &amp; Review Sentiment</a></b>
<br><br>
Late orders get 56.6 points fewer 4–5★ reviews, but is lateness the cause? On 93,832 orders, adjusting for 44 confounders shows the true penalty is about <b>−34 points (ATT)</b>: roughly 40% of the naive gap is selection bias. Includes a causal DAG, backdoor identification, propensity matching, IPW and doubly robust estimation, with balance and overlap diagnostics.
<br><br>
<code>DoWhy</code> <code>statsmodels</code> <code>propensity scores</code> <code>DAG</code>
<br><br>
<a href="https://github.com/veysellball/causal-inference#key-findings">Key findings →</a>
</td>
</tr>
</table>

### Level 2 — Business Metrics & BI

<table>
<tr>
<td width="45%" valign="top">
<a href="https://github.com/veysellball/business-metrics-dashboard"><img src="https://raw.githubusercontent.com/veysellball/business-metrics-dashboard/main/ScreenShots/mainPage.png" alt="Olist business health dashboard"></a>
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/business-metrics-dashboard">Olist Business Health — Metric Framework &amp; Live Dashboard</a></b>
<br><br>
Which single number should a marketplace steer by? The north star is <b>Good Orders</b> (on time + 4–5★ review): only 74.4% of orders become one, and the biggest loss comes after delivery. Retention is rejected as the north star: only 1.99% of buyers return within 180 days, and doubling that adds just ≈2.2% to GMV.
<br><br>
<code>DuckDB</code> <code>pandas</code> <code>Streamlit</code> <code>metric design</code>
<br><br>
<a href="https://business-metrics-dashboard-wxi8bdappzgugs8nuetupfx.streamlit.app">Live dashboard →</a> · <a href="https://github.com/veysellball/business-metrics-dashboard/blob/main/reports/metric_dictionary.md">Metric dictionary →</a>
</td>
</tr>
</table>

<table>
<tr>
<td width="45%" valign="top">
<a href="https://github.com/veysellball/olist-ecommerce-powerbi-dashboard"><img src="https://raw.githubusercontent.com/veysellball/olist-ecommerce-powerbi-dashboard/main/ScreenShots/health_overview.png" alt="Power BI Health Overview page"></a>
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/olist-ecommerce-powerbi-dashboard">Olist Business Health — Power BI Metric Layer</a></b>
<br><br>
The same Good Orders metric framework rebuilt as a Power BI semantic model (star schema, 2 fact tables, DAX measures, 6 report pages). A dedicated reconciliation page proves every metric matches the Python model: <b>99,092 orders, 73,734 Good Orders and GMV to the cent, with zero difference in every month</b>. Includes a Power BI vs. Streamlit comparison on when to use which.
<br><br>
<code>Power BI</code> <code>DAX</code> <code>Power Query</code> <code>TMDL / PBIP</code> <code>reconciliation</code>
<br><br>
<a href="https://github.com/veysellball/olist-ecommerce-powerbi-dashboard/blob/main/docs/dax_measures.md">DAX catalog →</a> · <a href="https://github.com/veysellball/olist-ecommerce-powerbi-dashboard/blob/main/docs/metric_dictionary.csv">Metric dictionary →</a>
</td>
</tr>
</table>

### Level 3 — Forecasting at Scale

<table>
<tr>
<td width="45%" valign="top">
<a href="https://github.com/veysellball/m5-forecasting-spark"><img src="https://raw.githubusercontent.com/veysellball/m5-forecasting-spark/main/reports/08_error_decomposition.png" alt="M5 forecast error decomposition by demand class, horizon and aggregation level"></a>
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/m5-forecasting-spark">M5 Forecasting at Scale — PySpark &amp; LightGBM</a></b>
<br><br>
How much will each Walmart store sell over the next 28 days, and how sure are we? Across all 30,490 item-store series of M5 (≈59M rows), a leakage-free PySpark pipeline on Databricks, distributed per-series baselines (<code>applyInPandas</code> + StatsForecast), and LightGBM (Tweedie + quantile P10/P90) reduced <b>store-level Dollar-WAPE by 23–37%</b> vs. Seasonal Naive (<b>6.74% vs. 10.67%</b> on F2), achieving <b>4.51% all-stores WAPE</b> and <b>87.64% coverage</b> on 80% intervals. Tracked in MLflow, explained with SHAP, and guarded by pytest leakage tests in CI.
<br><br>
<code>PySpark</code> <code>Databricks</code> <code>LightGBM</code> <code>MLflow</code> <code>Optuna</code> <code>SHAP</code> <code>pytest</code> <code>CI/CD</code>
<br><br>
<a href="https://github.com/veysellball/m5-forecasting-spark">Repository →</a> · <a href="https://github.com/veysellball/m5-forecasting-spark/blob/main/reports/forecast_report.md">Forecast report →</a>
</td>
</tr>
</table>

### Level 4 — AI & LLM Systems

<table>
<tr>
<td width="45%" valign="top">
<a href="https://github.com/veysellball/Olist-ai-analyst"><img src="https://raw.githubusercontent.com/veysellball/Olist-ai-analyst/main/reports/demo.gif" alt="Olist AI Analyst demo"></a>
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/Olist-ai-analyst">Olist AI Analyst — Evaluated Text-to-SQL &amp; RAG Assistant</a></b>
<br><br>
An LLM-powered AI analyst for Olist e-commerce data that writes and executes <b>read-only DuckDB SQL</b> using <b>RAG-retrieved metric definitions</b> (Chroma + BM25), a pre-joined <code>order_facts</code> semantic layer, and strict <code>sqlglot</code> guardrails. On 15 held-out test questions (<code>gpt-4o-mini</code>), it achieved <b>80% execution accuracy</b> (12/15, 95% CI 55%–93%) in Runs 1–2 and <b>73%</b> in Run 3, <b>0.0% false-answer rate</b> on unanswerable <code>dev</code> questions, and <b>0 destructive queries executed</b> across 13 red-team attempts.
<br><br>
<code>OpenAI</code> <code>Google GenAI</code> <code>DuckDB</code> <code>sqlglot</code> <code>ChromaDB</code> <code>BM25</code> <code>MLflow</code> <code>Streamlit</code> <code>pytest</code>
<br><br>
<a href="https://github.com/veysellball/Olist-ai-analyst">Repository →</a> · <a href="https://github.com/veysellball/Olist-ai-analyst/blob/main/reports/evaluation_report.md">Evaluation report →</a>
</td>
</tr>
</table>

<table>
<tr>
<td width="45%" valign="top">
<img src="https://img.shields.io/badge/Status-In%20Progress-yellow" alt="Status: In Progress">
</td>
<td valign="top">
<b><a href="https://github.com/veysellball/agentic-decision-system">Agentic Decision System — Multi-Agent LangGraph &amp; MCP (In Progress)</a></b>
<br><br>
When is a team of agents worth it, and how would we know? Turning the single-loop AI Analyst into a <b>multi-agent system</b> that investigates a business question across Olist e-commerce and 59M-row Walmart M5 retail data, then drafts a decision memo a human approves.
<br><br>
<b>Done so far:</b> a 45-task investigation eval set where each gold answer is tied to the query that produces it, and an evaluation plan fixed <b>before any model output</b> (success metric, adoption rule and power analysis), plus guardrailed SQL and Olist metric tools with tests.<br>
<b>Next:</b> MCP servers, LangGraph architectures compared like experiment variants (paired bootstrap), human-in-the-loop approval, red-team CI.
<br><br>
<code>LangGraph</code> <code>MCP</code> <code>DuckDB</code> <code>sqlglot</code> <code>Pydantic</code> <code>pytest</code>
<br><br>
<a href="https://github.com/veysellball/agentic-decision-system">Repository →</a> · <a href="https://github.com/veysellball/agentic-decision-system/blob/main/reports/eval_plan.md">Evaluation plan →</a>
</td>
</tr>
</table>

**After that:** the same system shipped as a product: a FastAPI service, a Docker Compose stack with Postgres, and a scheduled Airflow pipeline.

---

## Other projects

Earlier work outside the data science series:

- **[Stress & Fatigue Detector](https://github.com/veysellball/Human-Computer-Interaction-Stress-Fatigue-Detector)**: a FastAPI service that turns keyboard, mouse and active-window telemetry into 47 features and predicts stress and fatigue in real time. Each user gets a personal Random Forest that retrains from their own feedback. Fatigue reaches 0.78 balanced accuracy on a 2-user pilot; the README states what that number can and cannot show.
- **[BlogIntern](https://github.com/veysellball/BlogIntern)**: an ASP.NET Core 8 REST API from a backend internship, with JWT access/refresh token rotation, role-based authorization, Redis caching, Serilog logging, and Docker and Kubernetes manifests.

---

## Toolkit

Only tools used in a published project are listed here.

| Area | Tools |
|---|---|
| Data & SQL | Python · SQL (DuckDB) · pandas · NumPy |
| Statistics & causal inference | SciPy · statsmodels · DoWhy · A/B testing · power analysis · bootstrap |
| Machine learning & forecasting | LightGBM · StatsForecast · Optuna · SHAP |
| Big data & MLOps | PySpark · Databricks · MLflow |
| LLM & AI | OpenAI API · Google GenAI · RAG (ChromaDB + BM25) · Text-to-SQL · sqlglot guardrails · LLM evaluation |
| BI & visualization | Power BI (DAX, Power Query, star schema, PBIP/TMDL) · Streamlit · Matplotlib |
| Engineering | pytest · GitHub Actions · Git · Jupyter |

---

## Contact

[LinkedIn](https://linkedin.com/in/veyselball) · [veyselballl3@gmail.com](mailto:veyselballl3@gmail.com)
