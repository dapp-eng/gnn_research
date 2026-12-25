# ATGCR · Forecasting Research Collaborations
[Explore the Interactive Dashboard ↗](https://atgcr-gnn.streamlit.app/)

**Adaptive Temporal Graph-based Collaboration Ranking (ATGCR)** is a graph neural network framework for forecasting research collaborations through evolving academic networks, semantic similarity, and collaboration history.

Building on recent studies distinguishing new and recurring interactions in temporal networks [[1]](https://arxiv.org/abs/2604.01379) [[2]](https://proceedings.iclr.cc/paper_files/paper/2025/hash/db5ca61dbc08cf5143c05ad2d1b0b2ca-Abstract-Conference.html), ATGCR jointly addresses two complementary prediction tasks.

- **First-time collaboration** - Identifying potential collaborators with no previous joint publication.
- **Recurring collaboration** - Identifying previous collaborators who may publish together again.

<p align="center">
  <img src="outputs/figures/Fig01_Tasks.png" width="80%" alt="First-time and recurring collaboration prediction">
</p>

<p align="center">
  <em>Illustration of first-time and recurring coauthorship across consecutive years.</em>
</p>

## Research Overview

The study constructs a temporal heterogeneous academic network using publication records from [OpenAlex](https://openalex.org/). Three Indonesian universities form the primary dataset, with two additional universities for external evaluation.

| Characteristic | Description |
| --- | --- |
| Publications | 136,330 |
| Researcher profiles | 105,369 |
| Unique coauthor pairs | 215,777 |
| Source universities | UNESA, UM, UNY |
| External evaluation | ITB, UI |
| Test period | 2021–2025 |
| Forecast year | 2026 |

Annual graph snapshots capture relationships among researchers, publications, research topics, and keywords.

[Dataset summary](outputs/nb01_output/audit_summary_openalex.csv) · [Graph schema](outputs/nb01_output/figures/graph_01_heterogeneous_schema.png) · [Collaboration dynamics](outputs/nb02_output/figures/annual_coauthorship.png)

## Proposed Method

### ATGCR Architecture

ATGCR combines heterogeneous graph learning, temporal attention, and adaptive expert selection to generate personalized collaborator rankings.

<p align="center">
  <img src="outputs/figures/Fig02_ATGCR.png" width="100%" alt="ATGCR architecture and task-specific collaboration ranking">
</p>

<p align="center">
  <em>ATGCR architecture integrating temporal graph encoding, expert gating, and task-specific scoring.</em>
</p>

| Component | Function |
| --- | --- |
| Annual Graph Snapshots | Captures academic relationships across four consecutive years. |
| Path Attention | Weighs publication and topic representations. |
| Relation Updates | Aggregates heterogeneous information through attention and gating. |
| Temporal Attention | Learns the relevance of each historical snapshot for each task. |
| Expert Gating | Adaptively weights evidence according to collaboration history. |
| Pair Scoring | Combines researcher representations and pair features to rank candidates. |

Each researcher receives a 64-dimensional representation per task. The elementwise product and absolute difference of two representations form a symmetric 128-dimensional pair vector, complemented by 23 historical features.

[Attention mechanisms](outputs/figures/FigS2_Attention.png) · [Pair scoring and learning objectives](outputs/figures/FigS3_Decoder.png)

### Adaptive Expert Selection

ATGCR uses three specialized experts to capture different sources of evidence for new and returning collaborators.

<p align="center">
  <img src="outputs/figures/Fig03_Experts.png" width="92%" alt="Adaptive expert selection and recurrence history groups">
</p>

<p align="center">
  <em>Expert activation and historical collaboration groups based on publication frequency and recency.</em>
</p>

| Evidence | First-time | Recurring |
| --- | :---: | :---: |
| Semantic similarity | ✓ | ✓ |
| Structural overlap | ✓ | - |
| Collaboration history | - | ✓ |
| History-based correction | - | ✓ |

A learned gating mechanism determines the relative contribution of each active expert for every candidate pair.

First-time predictions use the graph score. Recurring predictions combine graph and pair scores with equal weights selected through validation.

### Research Contributions

- **Unified collaboration forecasting.** A jointly trained model addresses both first-time and recurring research partnerships.
- **Adaptive temporal graph encoding.** Path attention, relation-specific gates, and temporal attention capture task-dependent research dynamics.
- **History-aware expert selection.** Evidence weights adapt to the historical relationship between researchers.
- **Personalized collaboration ranking.** A multi-objective framework integrates pair classification, researcher-level ranking, and graph message supervision.
- **Computational efficiency.** Shared representation learning supports both prediction tasks within a single training process.

## Experimental Design

The evaluation uses five expanding-window temporal folds. Each fold reserves the year preceding the test for validation.

<p align="center">
  <img src="outputs/figures/Fig04_Folds.png" width="88%" alt="Expanding-window temporal evaluation protocol">
</p>

<p align="center">
  <em>Training, validation, and testing windows across five temporal folds.</em>
</p>

### Comparison Methods

| Category | Methods |
| --- | --- |
| Network heuristics | Common Neighbors, Adamic-Adar, Historical Co-publication Count |
| Statistical learning | Logistic Regression |
| Heterogeneous GNNs | RGCN, HGT |
| Temporal GNNs | DySAT, HTGNN, DHGNN, DyGFormer |
| Hypergraph learning | HyperGCN |
| Proposed models | ATGCR, ATGCR Specialist |

### Evaluation Metrics

**Average Precision (AP)** serves as the primary evaluation metric, supported by complementary measures of ranking quality, discrimination, and calibration.

- **Classification** - AP, ROC-AUC, Brier Score
- **Global ranking** - Precision@K, NDCG@K
- **Personalized ranking** - MRR, Hits@K, Recall@K
- **Computational cost** - Training time and peak GPU memory consumption

First-time evaluation includes all eligible observed collaborations and up to 100 sampled negatives per positive before deduplication. Recurring evaluation covers every eligible historical coauthor pair.

A separate [full-roster evaluation](outputs/nb02_output/panel.csv) ranks all eligible first-time partners for 256 researchers per year.

## Benchmark Results

ATGCR achieved the highest five-year average precision for recurring collaboration and ranked second for first-time collaboration, closely following its single-task specialist.

| Task | ATGCR AP | Specialist AP | Best baseline AP | ATGCR MRR |
| --- | ---: | ---: | ---: | ---: |
| First-time | 0.4378 | **0.4380** | 0.3935 | 0.7435 |
| Recurring | **0.3331** | 0.3271 | 0.3204 | 0.7211 |

### Performance Highlights

- **+11.24%** relative AP improvement over Logistic Regression for first-time collaboration.
- **+3.96%** relative AP improvement over DHGNN for recurring collaboration.
- **Top-two AP ranking** across all five first-time evaluations.
- **First-place AP ranking** in four of five recurring evaluations.

### Annual Performance Gains

<p align="center">
  <img src="outputs/figures/Fig05_Annual_gains.png" width="95%" alt="Annual AP and MRR improvements over validation-selected neural baselines">
</p>

<p align="center">
  <em>Annual differences in average precision (AP) and mean reciprocal rank (MRR).</em>
</p>

ATGCR outperformed the validation-selected neural baseline in both AP and MRR across all ten task-year comparisons.

The main benchmark uses seed 42 and assigns equal weight to each test year.

[Overall benchmark](outputs/nb02_output/overall_scores.csv) · [Annual rankings](outputs/nb02_output/annual_ranks.csv) · [Detailed comparisons](outputs/nb02_output/comparison_by_year.csv)

### Computational Efficiency

ATGCR achieved higher AP than all seven neural baselines on both tasks while recording the lowest median training time among the compared neural models.

<p align="center">
  <a href="outputs/nb02_output/figures/training_cost_first_time.png">
    <img src="outputs/nb02_output/figures/training_cost_first_time.png" width="49%" alt="First-time collaboration performance versus training time">
  </a>
  <a href="outputs/nb02_output/figures/training_cost_recurrence.png">
    <img src="outputs/nb02_output/figures/training_cost_recurrence.png" width="49%" alt="Recurring collaboration performance versus training time">
  </a>
</p>

<p align="center">
  <em>Average precision versus median training time for first-time (left) and recurring (right) collaboration. The upper-left region indicates higher predictive performance with shorter training time.</em>
</p>

| Model | Median training time | First-time AP | Recurring AP |
| --- | ---: | ---: | ---: |
| **ATGCR** | **21.80 s** | **0.4378** | **0.3331** |
| DyGFormer | 62.28 s | 0.3139 | 0.2976 |
| HyperGCN | 261.20 s | 0.2297 | 0.2459 |
| RGCN | 364.42 s | 0.2830 | 0.3069 |
| DySAT | 518.99 s | 0.3394 | 0.2798 |
| HGT | 707.57 s | 0.3584 | 0.2624 |
| HTGNN | 1,258.81 s | 0.2297 | 0.2459 |
| DHGNN | 2,004.05 s | 0.3198 | 0.3204 |

ATGCR jointly trained both tasks in a median of **21.80 seconds**, with a median peak GPU memory usage of **438.80 MiB**.

Compared with two task-specific DHGNN models, ATGCR recorded a **98.91% reduction in training time** under the experimental conditions.

[Training cost](outputs/nb02_output/training_cost.csv) · [Baseline measurements](outputs/nb01_output/model_evaluation_per_seed.csv)

## Additional Evaluation

Further experiments examine architectural contributions, initialization stability, collaboration history, and cross-campus generalization.

| Analysis | Research Focus | Results |
| --- | --- | --- |
| Component ablation | Architectural components and learning objectives | [Figure](outputs/figures/Fig06_Ablation.png) · [Results](outputs/nb02_output/ablation_summary.csv) |
| Alternative configurations | Pair features, ranking strategies, and fusion mechanisms | [Figure](outputs/figures/FigS1_Controls.png) · [Results](outputs/nb02_output/ablation_sensitivity.csv) |
| Initialization stability | Performance across seeds 42, 123, and 2025 | [Results](outputs/nb02_output/initialization_summary.csv) |
| Collaboration history | Publication frequency and recency | [Results](outputs/nb02_output/recurrence_by_group.csv) |
| Cross-campus evaluation | Generalization to ITB and UI | [Figure](outputs/figures/Fig07_Transfer.png) · [Results](outputs/nb02_output/campus_summary.csv) |

### Cross-Campus Generalization

External evaluation covers ITB and UI, including researcher pairs previously unseen in the source network.

Across the combined ITB–UI corpus, ATGCR achieved **0.3923 AP** for first-time collaboration and **0.2969 AP** for recurring collaboration among historically known researchers.

## Research Notebooks

| Notebook | Description | Outputs |
| --- | --- | --- |
| [NB01 · GNN Baselines](NB01_GNN_Baselines.ipynb) | Data preparation, exploratory analysis, graph construction, temporal splitting, and baseline evaluation. | [Tables and figures](outputs/nb01_output/) |
| [NB02 · ATGCR](NB02_ATGCR_Proposed.ipynb) | Proposed architecture, joint training, benchmarking, ablation studies, transfer evaluation, and forecasting. | [Tables and figures](outputs/nb02_output/) |

All architectural diagrams, experimental protocols, and supplementary visualizations are available in the [research figures directory](outputs/figures/).

## Key References

### Collaboration Prediction and Task Formulation

1. Huang, F., & Kim, M. (2026). [Can LLMs predict academic collaboration? Topology heuristics vs. LLM-based link prediction on real co-authorship networks](https://arxiv.org/abs/2604.01379). *arXiv preprint*.

2. Yi, L., Peng, J., Zheng, Y., Mo, F., & Wei, Z. (2025). [TGB-Seq Benchmark: Challenging temporal GNNs with complex sequential dynamics](https://proceedings.iclr.cc/paper_files/paper/2025/hash/db5ca61dbc08cf5143c05ad2d1b0b2ca-Abstract-Conference.html). *ICLR*.

### Heterogeneous and Temporal Graph Learning

3. Xie, X., Wu, J., Xiang, M., Tang, J., & Sheng, Y. (2025). [DHGNN: A dynamic heterogeneous graph neural network for interpretable inventor collaboration prediction](https://doi.org/10.1007/s44443-025-00255-4). *Journal of King Saud University Computer and Information Sciences*.

4. Li, M., & Xie, X. (2026). [Identifying scientific collaboration opportunities based on heterogeneous hypergraph link prediction](https://doi.org/10.1007/s44443-026-00474-3). *Journal of King Saud University Computer and Information Sciences*.

5. Yi, L., Lei, R., Mo, F., Zheng, Y., Wei, Z., & Ye, Y. (2025). [Future link prediction without memory or aggregation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/036912a83bdbb1fd792baf6532f102d8-Abstract-Conference.html). *NeurIPS*.

## Data Source

Publication metadata, authorship records, institutional affiliations, and research topics are obtained from [OpenAlex](https://openalex.org/).
