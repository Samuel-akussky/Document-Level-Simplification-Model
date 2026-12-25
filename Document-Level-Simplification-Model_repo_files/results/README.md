# Results files

Names carry the run tag, e.g. `plain_s42` = plain variant, seed 42; `full_s43` = full variant, seed 43.

| File | Content |
|---|---|
| `results_<tag>.json` | Test scores of the run at its tuned length penalty (D-SARI and parts, FKGL, length ratio, entity retention, pronoun anchor, confidence intervals). |
| `decoding_<tag>.json` | The length-penalty search on 150 validation documents and the penalty chosen. |
| `manifest_<tag>.json` | Data sample, split sizes, seeds, hashes. Check these are identical across runs. |
| `per_doc_<tag>.csv` | Per-document test scores (used for the paired bootstrap). |
| `length_diagnostics_<tag>.csv` | Output length against source and reference length. |
| `baseline_table_<tag>.csv` | Baselines (copy, lead-k, zero-shot Flan-T5) next to the model. |
| `dsm_t5_<variant>_s<seed>_history.json` | Per-epoch training and validation history. |
| `redecode_results_<tag>_lp1.json` | Scores of the same trained model decoded at the common penalty 1.0. |
| `redecode_per_doc_<tag>_lp1.csv` | Per-document scores of the re-decode. |
| `redecode_check_<tag>.json` | Reproduction check: 100 test documents re-decoded at the original penalty must match the saved predictions. All are 100/100. |
| `redecode_summary_lp1.csv`, `redecode_contrasts_lp1.csv` | Mean ± sd per variant, and the paired full-minus-plain contrasts with bootstrap intervals. |
| `main_table.csv`, `main_table.tex`, `contrasts.csv`, `baselines.csv` | Summary tables at the tuned penalties. |
| `requirements_lock.txt` | Complete package list of the Kaggle machine used. |

Predictions (`test_predictions_*.csv`, `redecode_predictions_*.csv`, about 11 MB each) are not stored here. They can be attached to a GitHub release.
