# Chensheng Wen

**Healthcare BI Specialist · Epic Cogito / Clarity / Caboodle · SQL & Python**

Business Intelligence Specialist at Northwell Health. I build reporting and
analytics for clinical and operational leaders — and I like work where the
number has to be *right*, not just plausible: reconciled, documented, and
explained in plain language. The projects below are my public portfolio;
all data in them is public or synthetic.

## Featured projects

- **[healthcare-reporting-warehouse](https://github.com/wenchensheng/healthcare-reporting-warehouse)** — A hospital reporting warehouse built the way reporting teams build them: normalized source layer, SQL ETL into a star schema, validation checks run as tests, and 10 documented monthly reports, with a searchable data dictionary and ERD site.
- **[telehealth-access-explorer](https://github.com/wenchensheng/telehealth-access-explorer)** — Where do Medicare patients still use telehealth, and who depends on it most? SQL + Python analysis of public CMS data (2020–2026) behind a phone-first app with state trends, rural/urban and equity gaps.
- **[clinic-pocket-huddle](https://github.com/wenchensheng/clinic-pocket-huddle)** — A phone app for the clinic manager's 8am huddle: today's no-show risk with a suggested action per appointment, yesterday's KPIs vs target, and 12-week trends. SQL, Python, scikit-learn on synthetic data.
- **[hybrid-clinic-kpi-dashboard](https://github.com/wenchensheng/hybrid-clinic-kpi-dashboard)** — Virtual vs in-person primary care compared on access, attendance, productivity and revenue across a six-clinic network, with CMS Medicare data as national context.
- **[healthcare-cost-prediction](https://github.com/wenchensheng/healthcare-cost-prediction)** — Gradient-boosting pipelines for individual healthcare cost prediction, packaged as a modular, unit-tested Python project with CI: a public-dataset baseline (R² 0.8485) and a full Kaggle competition run (below).

## Kaggle

- **Predictive Modeling for Healthcare Costs in Vietnam** (community competition) — **1st of 78 teams**, public leaderboard RMSE **2.24397** (as of Nov 25, 2026). Six submissions improving 2.69057 → 2.24397, driven by leakage-safe household features, segment target encoding, and household age-composition features with a CatBoost blend. [Writeup](https://github.com/wenchensheng/healthcare-cost-prediction/tree/main/kaggle-vietnam)

## Open source

- **OHDSI / HADES** — [Add reusable workflow for the HADES package check](https://github.com/OHDSI/actions/pull/1): implements the long-standing request in [OHDSI/Hades#10](https://github.com/OHDSI/Hades/issues/10) for central GitHub Actions shared by all HADES R packages. The original attempt stalled because a composite action cannot access the calling repository's secrets; the PR solves it with a reusable workflow invoked with `secrets: inherit`, porting the per-package check + release workflow unchanged.

## Writing

- **[I Traced My Healthcare Claims Agent with Sentry](https://dev.to/wenchensheng/i-traced-my-healthcare-claims-agent-with-sentry-the-loop-got-cheaper-then-the-trace-caught-a-35np)** (DEV, Dec 2026) — my Sentry Agent Tracing Challenge submission: the full [CareLens](https://github.com/wenchensheng/carelens-sentry) story — harness waste measured in traces, an efficiency headline humbled by a real model, and a trace catching a confidently wrong denial rate, plus the fix verified in the traces.

## Skills

- **Epic reporting:** Cogito, Clarity Data Model, Caboodle Data Model (certified)
- **Data:** SQL (window functions, ETL, star-schema modeling, data-quality testing), Python (pandas, scikit-learn)
- **BI & delivery:** Tableau, GitHub Pages dashboards and reporting sites
