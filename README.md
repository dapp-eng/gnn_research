# ATGCR

Adaptive Temporal Graph-based Collaboration Ranking

Dynamic heterogeneous GNN for annual coauthorship prediction at UNESA, UM, and UNY with transfer to ITB and UI. The benchmark covers 2021–2025. The 2026 forecast uses records through 2025.

## Results

- `outputs/nb01_output/` contains the baseline evaluation, tuning and corpus statistics.
- `outputs/nb02_output/` contains ATGCR scores, ablations, transfer results and the forecast protocol.
- `MANIFEST.csv` records the exported files and any unavailable items.

First-time AP uses sampled candidates. Recurrence covers eligible historical pairs. Overall scores weight each test year equally. Check `run.json` for campus coverage.

The message passing tables report ATGCR minus its control without learned propagation. History group differences use the matched model without the group correction at seed 42. Fusion selection uses 2020 validation only. The paired fusion table subtracts the unselected rule from ATGCR.

Benchmark margins compare ATGCR with the strongest five-year average for each metric, including specialists. Annual wins require a strict lead over all comparators.

Initialization summaries hold the NB01 draws fixed and average the five years within each seed.

The private input archive, model weights and individual rankings are excluded. NB01 accepts NB01_SOURCE or NB01_DRIVE_ID. NB02 reads NB01_GNN_Baselines.zip. Use `TRAINING_MODE = "fresh"` for a new run or `"continue"` to reuse compatible checkpoints.
