# Document-Level Simplification Model (DSM)

Code, logs and results for a study of whether an entity-tracking module and an RL stage help document-level text simplification with Flan-T5-base.

The study compares plain fine-tuning with the full DSM model (entity module + RLOO reinforcement learning) over three seeds each, using 7,000 randomly drawn training documents. It also reports a re-decoding of all six models at one common length penalty, because D-SARI rewards shorter outputs.

## Main finding

At each model's own tuned length penalty, the full model scores 0.33 D-SARI below plain fine-tuning. This is mostly a length effect. When all six models are decoded at one common penalty (1.0), the gap falls to 0.10 (95% CI -0.20 to +0.001). We find no evidence that the components help in this setting. Full numbers are in `results/main/`; the paper is cited below once available.

## Contents

| Path | What it is |
|---|---|
| `notebooks/dsm_t5_v3.ipynb` | The complete notebook: data sampling, leakage audit, training (all variants), decoding, D-SARI evaluation, statistics, re-decode (section 14c), human-evaluation kit. |
| `src/D_SARI_official.py` | The D-SARI metric from the original D-Wikipedia repository (Sun et al., 2021), used unchanged. |
| `results/main/` | Final results for the six runs (plain and full, seeds 42-44) and their re-decode at penalty 1.0. |
| `results/pilot/` | Earlier pilot (963 test documents, other variants including `no_rl` and `no_entity`). Kept for transparency; not used for the main claims. |
| `logs/` | Kaggle run logs for every run. |
| `figures/` | Training curves and D-SARI by document length. |
| `LICENSE` | GNU GPL v3, the same licence as the D-Wikipedia repository. |

See `results/README.md` for what each results file contains.

## Data

The D-Wikipedia dataset is not included. Download it from the original repository (Sun et al., 2021, https://github.com/RLSNLP/Document-level-text-simplification) and convert it to CSV files with columns `source_doc` and `target_doc` (the notebook has a cell for this, section 12a). Set `BASE_DIR` in the notebook to that folder. The data licence note recorded in the notebook: the corpus was built from the 2020-08-20 English Wikipedia and Simple English Wikipedia dumps (CC BY-SA 3.0) and is distributed in a repository under GPL v3, which does not state a separate licence for the data files.

Protocol: 7,000 random training documents (seed 1234), 2,000 random validation documents (seed 1235, 1,906 after filtering), and the full official test split (8,000, 7,672 after filtering). The document identifiers actually used are recorded in `results/main/manifest_*.json`.

## How to reproduce

1. Open `notebooks/dsm_t5_v3.ipynb` on a GPU machine (it was run on a Kaggle T4). Run the first cell (installs packages; `transformers` must be below version 5 for `fastcoref`).
2. Set `BASE_DIR`, then in section 13 set `VARIANTS_TO_RUN` (`plain` or `full`) and `SEEDS`. One run takes about 2.5 h (plain) or 7 h (full) on a T4. Kaggle sessions last 12 h, so run one variant-seed per session and use `RESUME_FROM` to carry earlier output forward.
The notebook in this repository is the copy used for the second re-decode session (`full` runs): its paths point to Kaggle datasets of the authors, and `VARIANTS_TO_RUN` and `REDECODE_TAGS` must be edited for your own runs (`plain_s42..s44` for the first re-decode session).
3. For the common-penalty re-decode, run section 14c (`REDECODE_LP = 1.0`, about 3.2 h per run).

Model checkpoints (`*.pt`) are not in this repository because of size.

## Limits of the evidence

- Three seeds per variant; differences of a tenth of a D-SARI point are within what seeds and decoding choices produce.
- D-SARI is length-sensitive. The `pronoun_anchor` metric is a lower bound on dangling pronouns with a ceiling effect.
- The 7,000-document training subset is about 5% of the training split.
- Citations in the paper were checked for existence only.

## Citation

Paper under preparation. Authors: Samuel Adu-Gyimah, Michael Asante, Najim Ussiph, Prince Clement Addo, Yaw Marfo Missah, Joshua Caleb Dagadu. Please cite the D-Wikipedia dataset paper (https://arxiv.org/abs/2110.05071) for the data and metric.

## Licence

GNU GPL v3 (see `LICENSE`).
