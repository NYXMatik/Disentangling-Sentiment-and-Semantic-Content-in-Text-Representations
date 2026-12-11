# Disentangling Sentiment and Semantic Content in Text Representations

This repository contains the experiments for my Master of Science thesis in **Computer Science
and Intelligent Systems** at the [AGH University of Krakow](https://www.agh.edu.pl/en)
(Faculty of Electrical Engineering, Automatics, Computer Science and Biomedical Engineering),
written under the supervision of
[Prof. Marcin Szpyrka](https://home.agh.edu.pl/~mszpyrka/).

**Author:** Mateusz Janowski · **Year:** 2026 · **Thesis:** [`thesis/`](thesis/)

## What the thesis is about

A sentence embedding usually encodes both *what* a text says (its semantic content) and *how
the writer feels* about it (its sentiment). Because both properties live in the same vector,
improving one of them can interfere with the other. The thesis asks whether it helps to store
them separately: can a sentence embedding be split into a **semantic block** and a
**sentiment block** that keep the information each task needs, and does such a separation
beat a single shared representation trained on both tasks?

**Setup.** A pretrained Sentence-BERT encoder
([`all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2), 384
dimensions) is kept frozen. A learned transformation *Q* splits its embedding into a 320-d
semantic block and a 64-d sentiment block, and each block is then specialized with its own
LoRA adapter. The methods compared are:

| Method | Idea |
|---|---|
| **MTL** | Multi-task learning: one shared, fully fine-tuned encoder for both tasks (reference) |
| **TSS** | Task-Supervised Split: the same split and supervision, without any separation constraint (control) |
| **ORT** | Orthogonal transformation: *Q* is kept orthogonal, so the two blocks are geometrically separate |
| **MI** | Mutual-information penalty (CLUB-style upper bound) between the two blocks |
| **ADV** | Adversarial predictors with gradient reversal that try to read one task from the other block |
| **Hybrid** | ORT + MI + ADV combined |
| **MTL-LoRA** | Shared-LoRA multi-task baseline with a frozen encoder (added in the discussion) |

**Evaluation.** Every representation is tested on five downstream tasks: sentiment
classification (macro-F1), sentiment clustering (ARI), semantic textual similarity
(Spearman), sentiment retrieval (Precision@10) and similarity-pair classification (balanced
accuracy). Block-level probes also measure **information leakage**, i.e. how much sentiment
can still be read from the semantic block and vice versa.

**Data.** Two dataset pairs, each combining a sentiment dataset with a semantic-similarity dataset:

- Rotten Tomatoes + STS Benchmark (main experiments)
- IMDB + SICK-R (additional comparison)

**Main finding.** Across both dataset pairs, none of the disentanglement methods gave a
consistent advantage over shared multi-task learning. The comparison with TSS shows that *how*
the separation is encouraged clearly matters, and some methods beat the frozen-encoder
MTL-LoRA baseline on individual tasks. Overall, keeping useful shared information
appears more promising than enforcing a strict separation.

A more detailed description of the methods, the experimental setup and the results can be
found in the [thesis](thesis/).

## Results

Test-set scores as reported in the thesis: Fig. 3.3 for the frozen encoder, Fig. 4.1 for
Rotten Tomatoes + STS-B and Fig. 4.2 for IMDB + SICK-R. Higher is better, and the best trained
model in each column is in bold. Figures and CSV tables are in [`results/`](results/).

**Rotten Tomatoes + STS-B**

| Method | Sentiment F1 | Clustering ARI | STS Spearman | Retrieval P@10 | Pair bal. acc. |
|---|---|---|---|---|---|
| Frozen SBERT (no training) | 0.7505 | -0.0004 | 0.8203 | 0.6224 | 0.9024 |
| MTL | **0.8290** | 0.3828 | **0.8433** | **0.7963** | 0.9198 |
| ORT | 0.8161 | 0.3477 | 0.8352 | 0.7381 | 0.9130 |
| TSS | 0.8002 | 0.3492 | 0.8293 | 0.7353 | 0.9148 |
| MI | 0.8130 | **0.3900** | 0.8260 | 0.7500 | 0.9200 |
| ADV | 0.8058 | 0.3781 | 0.8294 | 0.7504 | 0.9146 |
| Hybrid | 0.8038 | 0.3399 | 0.8361 | 0.7395 | **0.9314** |
| MTL-LoRA | 0.8188 | 0.3554 | 0.8403 | 0.7795 | 0.9151 |

ORT and TSS are means over three seeds; the other rows are single runs.

![Fig. 4.1: all methods and MTL-LoRA on Rotten Tomatoes + STS-B](results/thesis_figures/fig_4_1_mtl_lora_vs_methods_rotten_stsb.png)
*Fig. 4.1: all methods on Rotten Tomatoes + STS-B.*

**IMDB + SICK-R**

| Method | Sentiment F1 | Clustering ARI | STS Spearman | Retrieval P@10 | Pair bal. acc. |
|---|---|---|---|---|---|
| MTL | **0.859** | **0.516** | **0.824** | **0.833** | **0.956** |
| ORT | 0.846 | 0.488 | 0.784 | 0.793 | 0.955 |
| TSS | 0.824 | 0.409 | 0.744 | 0.752 | 0.928 |
| MI | 0.839 | 0.431 | 0.735 | 0.773 | 0.923 |
| ADV | 0.839 | 0.456 | 0.723 | 0.786 | 0.917 |
| Hybrid | 0.845 | 0.469 | 0.791 | 0.774 | 0.953 |

![Fig. 4.2: six methods on IMDB + SICK-R](results/thesis_figures/fig_4_2_six_methods_imdb_sick.png)
*Fig. 4.2: six methods on IMDB + SICK-R.*

<details>
<summary><b>All result figures from the thesis (Figs 3.3–3.11, Rotten Tomatoes + STS-B)</b></summary>

**Fig. 3.3.** Frozen encoder vs. MTL

![Fig. 3.3](results/thesis_figures/fig_3_3_mtl_before_after_rotten_stsb.png)

**Fig. 3.4.** MTL vs. ORT vs. TSS (ORT/TSS: mean ± SD over three seeds)

![Fig. 3.4](results/thesis_figures/fig_3_4_mtl_ort_tss_rotten_stsb.png)

**Fig. 3.5.** ORT and TSS: what each block encodes, before and after LoRA

![Fig. 3.5](results/thesis_figures/fig_3_5_ort_tss_leakage_rotten_stsb.png)

**Fig. 3.6.** MI compared with MTL, ORT and TSS

![Fig. 3.6](results/thesis_figures/fig_3_6_mtl_mi_ort_tss_rotten_stsb.png)

**Fig. 3.7.** MI: what each block encodes, before and after LoRA

![Fig. 3.7](results/thesis_figures/fig_3_7_mi_leakage_rotten_stsb.png)

**Fig. 3.8.** ADV compared with the previous methods

![Fig. 3.8](results/thesis_figures/fig_3_8_adv_vs_methods_rotten_stsb.png)

**Fig. 3.9.** ADV: what each block encodes, before and after LoRA

![Fig. 3.9](results/thesis_figures/fig_3_9_adv_leakage_rotten_stsb.png)

**Fig. 3.10.** Hybrid compared with all methods

![Fig. 3.10](results/thesis_figures/fig_3_10_hybrid_vs_methods_rotten_stsb.png)

**Fig. 3.11.** Hybrid: what each block encodes, before and after LoRA

![Fig. 3.11](results/thesis_figures/fig_3_11_hybrid_leakage_rotten_stsb.png)

</details>

In short:

- Training on both tasks gives the frozen encoder a much better sentiment structure. For
  example, sentiment clustering ARI rises from about 0 to 0.38 with MTL, while STS improves
  slightly.
- Fully fine-tuned MTL is the strongest model overall. It is best on three of five tasks on
  Rotten Tomatoes + STS-B and on all five on IMDB + SICK-R.
- No disentanglement method wins consistently. On Rotten Tomatoes + STS-B, MI is best on
  clustering and Hybrid on similarity-pair classification. ORT, MI, ADV and Hybrid each beat
  the unconstrained TSS split on most tasks, so *how* the separation is enforced matters.
- MTL-LoRA also keeps the encoder frozen, which makes it a closer reference. Against it, MI,
  ADV and Hybrid do better on clustering or pair classification. MTL-LoRA stays ahead on
  sentiment F1 and STS.

## Repository structure

```text
notebooks/          experiment notebooks 01–09, one per method and dataset pair
results/
  thesis_figures/   result figures exactly as they appear in the thesis
  numbers/          the reported results as CSV tables
thesis/             the thesis (PDF)
papers/             key papers the thesis builds on (SBERT, SimCSE, STS, MTL, disentanglement)
```

Notebooks are named `NN_<Method>_<DatasetPair>_COLAB.ipynb`: 01–02 analyse the frozen encoder,
03 trains the MTL baseline, 04–07 implement the disentanglement methods (ORT/TSS, MI, ADV,
Hybrid), 08 runs all methods in one pipeline and 09 adds the MTL-LoRA baseline. The saved
outputs are those reported in the thesis. Four notebooks have not been run yet: 06, 07 and 09
for IMDB + SICK-R, and 08 for Rotten Tomatoes + STS-B. They complete the second dataset pair.

## Running the experiments

1. Open a notebook in [Google Colab](https://colab.research.google.com/): *File → Upload
   notebook*, or *File → Open notebook → GitHub* and paste the link to this repository.
2. Choose *Runtime → Run all*. Each notebook installs the packages it needs, downloads the
   datasets and the encoder from the Hugging Face Hub, and saves its configuration together
   with the results.

The main libraries are PyTorch, Hugging Face Transformers / Datasets, Sentence-Transformers
and scikit-learn.

### Setting up a GPU in Colab

Notebooks 01–02 also run on a CPU. Notebooks 03–09 need a GPU. Set it up before running:

1. In Colab, open *Runtime → Change runtime type*.
2. Under *Hardware accelerator*, select a GPU, for example **T4 GPU** (free tier) or **A100 GPU**
   (Colab Pro), and click *Save*.
3. Check that the GPU is visible by running `!nvidia-smi` in a code cell. It should print the
   GPU name.

Changing the runtime type restarts the session. Choose the GPU first, then run the notebook.
