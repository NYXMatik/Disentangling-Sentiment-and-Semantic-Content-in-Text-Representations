# Results

The final results reported in the thesis: the result figures and the numbers behind them.
All values come from the saved outputs of the notebooks in [`../notebooks/`](../notebooks/README.md)
(seed 42, test split, unless stated otherwise). Raw run outputs such as checkpoints and
per-example predictions are written by the notebooks to Colab or Google Drive and are not kept here.

## `thesis_figures/`

The result figures exactly as they appear in the thesis PDF.

| File | Figure | What it shows | Notebook |
|---|---|---|---|
| `fig_3_3_mtl_before_after_rotten_stsb.png` | 3.3 | Five tasks before and after MTL training | 03 |
| `fig_3_4_mtl_ort_tss_rotten_stsb.png` | 3.4 | MTL vs. ORT vs. TSS (ORT/TSS: mean ± SD over 3 seeds) | 04 * |
| `fig_3_5_ort_tss_leakage_rotten_stsb.png` | 3.5 | ORT and TSS block probes and leakage | 04 * |
| `fig_3_6_mtl_mi_ort_tss_rotten_stsb.png` | 3.6 | MI compared with MTL, ORT and TSS | 05 |
| `fig_3_7_mi_leakage_rotten_stsb.png` | 3.7 | MI block probes and leakage | 05 |
| `fig_3_8_adv_vs_methods_rotten_stsb.png` | 3.8 | ADV compared with the previous methods | 06 |
| `fig_3_9_adv_leakage_rotten_stsb.png` | 3.9 | ADV block probes and leakage | 06 |
| `fig_3_10_hybrid_vs_methods_rotten_stsb.png` | 3.10 | Hybrid compared with all methods | 07 |
| `fig_3_11_hybrid_leakage_rotten_stsb.png` | 3.11 | Hybrid block probes and leakage | 07 |
| `fig_4_1_mtl_lora_vs_methods_rotten_stsb.png` | 4.1 | MTL-LoRA vs. full fine-tuning MTL and all methods | 09 |
| `fig_4_2_six_methods_imdb_sick.png` | 4.2 | All six methods on IMDB + SICK-R | 08 |

Figures 3.3–4.1 use Rotten Tomatoes + STS-B and Figure 4.2 uses IMDB + SICK-R.

\* The three-seed run of notebook 04 is not part of the repository.

## `numbers/`

| File | Contents |
|---|---|
| `main_comparison_rotten_stsb.csv` | Five downstream tasks for every method on Rotten Tomatoes + STS-B, from the frozen encoder up to MTL-LoRA |
| `main_comparison_imdb_sick.csv` | The same five tasks for the six methods on IMDB + SICK-R |
| `mtl_before_after_rotten_stsb.csv` | Frozen encoder vs. MTL on all metrics, including accuracy, NMI, Precision@1/5/20 and AUROC |
| `block_probes_rotten_stsb.csv` | Linear probes on the 320-d semantic and 64-d sentiment blocks before and after LoRA (ORT, MI, ADV, Hybrid) |
| `frozen_baselines_rotten_stsb.csv` | Notebooks 01–02: choice of the regularization constant, majority baseline, STS correlations per split |

The five tasks are sentiment classification (macro-F1), sentiment clustering (ARI), STS
(Spearman), sentiment retrieval (Precision@10) and similarity-pair classification (balanced
accuracy). In the block-probe table, a *target* readout measures what a block should encode,
for example sentiment in the sentiment block. A *cross-task* readout measures leakage, for
example sentiment in the semantic block.

Notes:

- ORT and TSS in `main_comparison_rotten_stsb.csv` are means over seeds 42, 123 and 2026, as
  in Fig 3.4. Their standard deviations appear only as error bars in the figure.
- The ORT block probes come from the seed-42 run of notebook 04, so they can differ slightly
  from the three-seed bars in Fig 3.5. TSS block probes exist only in the three-seed run and
  are not included.
