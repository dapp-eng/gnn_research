# ATGCR · Forecasting Research Collaborations

**Adaptive Temporal Graph-based Collaboration Ranking (ATGCR)** predicts which researchers will publish together in the next year. One model ranks both **new** and **returning** collaborators.

The [OpenAlex](https://openalex.org/) corpus contains [136,330 publications and 105,369 researcher IDs](outputs/nb01_output/audit_summary_openalex.csv) across UNESA, UM, and UNY. The benchmark covers 2021–2025, with separate [transfer evaluations at ITB and UI](outputs/nb02_output/campus_summary.csv).

![Annual counts of first-time and recurring coauthor pairs in the study corpus from 2011 to 2025](outputs/nb02_output/figures/annual_coauthorship.png)

## How ATGCR works

ATGCR builds four annual graph snapshots linking authors, papers, topics, and keywords. It learns how much weight to give each year and how much information to draw from papers and coauthors for each task.

The model combines these representations with 23 historical pair features. For repeat collaborations, it also considers how often and how recently the authors published together. Validation on 2020 data selected equal weighting of the graph and pair branches for this task.

## Benchmark results

ATGCR achieved the highest five-year average precision (AP) for recurring collaborations in the [main benchmark](outputs/nb02_output/overall_scores.csv). For first-time collaborations, the separately trained ATGCR specialist scored slightly higher.

| Task | ATGCR AP | Specialist AP | Best NB01 baseline by AP | ATGCR MRR |
| --- | ---: | ---: | --- | ---: |
| First-time | 0.4378 | 0.4380 | Logistic Regression · 0.3935 | 0.7435 |
| Recurring | 0.3331 | 0.3271 | DHGNN · 0.3204 | 0.7211 |

<p align="center">
  <a href="outputs/nb02_output/figures/evaluation_ap_by_year_first_time.png"><img src="outputs/nb02_output/figures/evaluation_ap_by_year_first_time.png" width="49%" alt="First-time AP by model and year on sampled candidates"></a>
  <a href="outputs/nb02_output/figures/evaluation_ap_by_year_recurrence.png"><img src="outputs/nb02_output/figures/evaluation_ap_by_year_recurrence.png" width="49%" alt="Recurring AP by model and year on all eligible historical pairs"></a>
</p>

### Reading the scores

The benchmark weights all five test years equally and uses seed 42. Each annual test reserves the previous year for validation. For example, the 2025 test uses training targets from 2012–2023 and publication history through 2024.

- **First-time** pairs have no prior joint publication in the corpus. Evaluation includes all eligible positives and up to 100 sampled negatives per positive before deduplication.
- **Recurring** pairs have published together before. Evaluation covers every eligible historical pair.
- **Mean reciprocal rank (MRR)** measures where the first observed partner ranks for researchers with at least one positive match. A separate [256-researcher panel](outputs/nb02_output/panel.csv) ranks all eligible new partners for each researcher.

Across [three initializations](outputs/nb02_output/initialization_summary.csv), removing learned message passing slightly improved first-time AP and had little effect on recurring AP.

## Notebooks and outputs

| Notebook | Research focus | Results |
| --- | --- | --- |
| [NB01 · GNN Baselines](NB01_GNN_Baselines.ipynb) | Corpus construction, temporal splits, seven neural baselines, logistic regression, and network heuristics | [Baseline tables and figures](outputs/nb01_output/) |
| [NB02 · ATGCR](NB02_ATGCR_Proposed.ipynb) | Joint and specialist models, ablations, researcher recommendations, and cross-campus transfer | [ATGCR tables and figures](outputs/nb02_output/) |

The separate [2026 forecast](outputs/nb02_output/forecast_2026_protocol.json) uses publication records through 2025 and is excluded from the benchmark scores.
