# Notebooks

Every experiment of the thesis is a self-contained Google Colab notebook. A notebook installs
its packages, downloads the data and the frozen encoder from the Hugging Face Hub, fixes the
random seed (42) and saves its configuration together with the results; it needs no other
files from this repository. Open it in Colab and choose *Runtime → Run all*. 01–02 also run on
a CPU, 03–09 need a GPU runtime. Results are written to the Colab disk. Most notebooks can also
save them to Google Drive or download them as a zip archive; see the configuration cell.

## Dataset pairs

Experiments 03–09 exist once for each dataset pair, named `NN_<Method>_<Pair>_COLAB.ipynb`.

| Pair | Sentiment data | Semantic-similarity data |
|---|---|---|
| `Rotten_STSB` (main experiments) | [Rotten Tomatoes](https://huggingface.co/datasets/cornell-movie-review-data/rotten_tomatoes), official 8530 / 1066 / 1066 splits | [STS Benchmark](https://huggingface.co/datasets/sentence-transformers/stsb), scores in 0–1 |
| `IMDB_SICK` (additional comparison) | [IMDB](https://huggingface.co/datasets/stanfordnlp/imdb), stratified 8530 / 1066 / 1066 sample, pinned revision | [SICK-R](https://zenodo.org/records/2787612), 9840 pairs, relatedness rescaled to 0–1 |

## Notebooks

| # | Experiment | Rotten Tomatoes + STS-B | IMDB + SICK-R |
|---|---|---|---|
| 01 | **Sentiment probe.** Can a linear classifier read sentiment from frozen SBERT embeddings? | `01_sentiment_probe_sbert` ✔ | – |
| 02 | **Semantic baseline.** How well does cosine similarity of frozen embeddings match human STS scores? | `02_frozen_sbert_semantic_baseline` ✔ | – |
| 03 | **MTL.** One shared encoder fully fine-tuned on both tasks; the main reference | `03_joint_MTL_Rotten_STSB_COLAB` ✔ | `03_joint_MTL_IMDB_SICK_COLAB` ✔ |
| 04 | **ORT vs. TSS.** Orthogonal split into a 320-d semantic and a 64-d sentiment block, compared with the unconstrained split, then one LoRA adapter per block | `04_Orthogonal_Rotten_STSB_COLAB` ✔ | `04_Orthogonal_IMDB_SICK_COLAB` ✔ |
| 05 | **MI.** Mutual-information penalty between the two blocks | `05_MI_Rotten_STSB_COLAB` ✔ | `05_MI_IMDB_SICK_COLAB` ✔ |
| 06 | **ADV.** Adversarial leakage predictors with gradient reversal | `06_Adversarial_Rotten_STSB_COLAB` ✔ | `06_Adversarial_IMDB_SICK_COLAB` ◯ |
| 07 | **Hybrid.** ORT + MI + ADV combined | `07_Hybrid_Rotten_STSB_COLAB` ✔ | `07_Hybrid_IMDB_SICK_COLAB` ◯ |
| 08 | **All methods in one pipeline.** MTL, ORT, TSS, MI, ADV and Hybrid trained and evaluated in a single run | `08_All_Methods_Rotten_STSB_COLAB` ◯ | `08_All_Methods_IMDB_SICK_COLAB` ✔ |
| 09 | **MTL-LoRA.** Shared-LoRA multi-task baseline with a frozen encoder | `09_MTL_LoRA_Rotten_STSB_COLAB` ✔ | `09_MTL_LoRA_IMDB_SICK_COLAB` ◯ |

✔ executed; the notebook contains the outputs of the run reported in the thesis.
◯ not executed yet. These notebooks complete the second dataset pair and are assembled from the
executed ones: the training and evaluation code is unchanged, only the data-loading steps and
data settings come from the other pair. Their comparison plots use reference scores from the
executed 08 run (IMDB + SICK-R) until they are run themselves.

Every evaluation reports the same five tasks: sentiment classification (macro-F1),
sentiment clustering (ARI), semantic similarity (Spearman), sentiment retrieval
(Precision@10) and similarity-pair classification (balanced accuracy). Notebooks 04–07 also
report block-level leakage probes.

## Where the thesis figures come from

| Thesis figure | Notebook |
|---|---|
| 3.3: MTL before vs. after training | `03_joint_MTL_Rotten_STSB_COLAB` |
| 3.4, 3.5: MTL vs. ORT vs. TSS, leakage | `04_Orthogonal_Rotten_STSB_COLAB`, run with seeds 42, 123 and 2026 * |
| 3.6, 3.7: MI | `05_MI_Rotten_STSB_COLAB` |
| 3.8, 3.9: ADV | `06_Adversarial_Rotten_STSB_COLAB` |
| 3.10, 3.11: Hybrid | `07_Hybrid_Rotten_STSB_COLAB` |
| 4.1: MTL-LoRA vs. all methods | `09_MTL_LoRA_Rotten_STSB_COLAB` |
| 4.2: all methods on IMDB + SICK-R | `08_All_Methods_IMDB_SICK_COLAB` |

\* The saved outputs of `04_Orthogonal_Rotten_STSB_COLAB` come from a later single-seed
(42) run. The three-seed run behind Figs 3.4–3.5 is not part of the repository.

The figures and the numbers behind them are collected in [`../results/`](../results/README.md).
