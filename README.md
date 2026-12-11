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
