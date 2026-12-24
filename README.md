# BioRED: Biomedical Relation Novelty Classification

**Özlem Molu | CENG 599 — Generative AI for Interdisciplinary Research | İzmir Institute of Technology (Fall 2026–2027)**

## Research question

Does explicitly supplying an annotated biomedical relation type improve the ability of a generative language model to classify scientific novelty?

BioRED labels a relationship as Novel (presented as a finding of the current paper) or No (background information) for a specified entity pair. This label is not evidence that the relationship is globally unprecedented.

## Methods

- Majority, lexical rule-based, full-text TF-IDF + logistic regression and entity-pair-focused TF-IDF + logistic regression baselines.
- Paired Qwen2.5-7B-Instruct inference with and without gold relation-type information; 4-bit NF4 quantization and greedy decoding.
- 60 balanced annotated relation examples (40 distinct PMIDs) from the official held-out test split; 120 generations, seed 42.
- Macro-F1, accuracy, strict/recovered output format, evidence quote matching, inference cost and 2,000 paired document-cluster bootstrap draws.

## Recorded results

| Method | Accuracy | Macro-F1 |
|---|---:|---:|
| Majority | 0.5000 | 0.3333 |
| Rule-based | 0.5000 | 0.3333 |
| Full-text TF-IDF | 0.6167 | 0.6157 |
| Entity-pair TF-IDF | 0.7000 | 0.6997 |
| Qwen without relation type | 0.5333 | 0.4872 |
| Qwen with gold relation type | 0.5333 | 0.4976 |

The pair-focused classical baseline performed best. Supplying gold relation types changed which examples were correct (three improved and three regressed) but not overall accuracy. The Macro-F1 difference was 0.0104, 95% CI (−0.0907, 0.1021): there is no conclusive benefit. Both LLM variants matched source quotes 90% of the time despite limited classification performance.

![Novelty classification comparison](results/figures/novelty_performance.png)

[Confusion matrix](results/figures/confusion_matrix.png) · [Recorded metrics](results/metrics_from_notebook.csv) · [Paired cluster bootstrap](results/paired_bootstrap_from_notebook.csv)

**Result provenance:** The final experiment is recorded in the executed notebook and report, but the separate raw final result archive was not supplied. Aggregate tables in `results/` were extracted from the original saved notebook outputs; they were not recomputed. No example-level outputs are distributed.

**Study-specific limits:** Gold relation types constitute an oracle input, not predictions from a previous extraction model. This is not an end-to-end novelty detection system. The small held-out subset and single LLM limit generalization.

## Repository structure

```text
data/          # sources, download instructions and fingerprints (inputs excluded)
notebooks/     # biored_novelty_classification.ipynb
results/       # recorded aggregate metrics and figures
requirements.txt
README.md
```

## Data and running the project

See [data/README.md](data/README.md) for exact dataset and model references, download links, expected filenames and original file hashes.
Designed for Google Colab with a CUDA-enabled GPU (originally NVIDIA Tesla T4). Open the notebook, select a GPU runtime, and execute cells in order. The notebook installs/checks its pinned Transformers, Accelerate and Bitsandbytes versions; retain the GPU-enabled PyTorch installation. The default Colab fallback stores data in `/content/BioRED` and run outputs in `/content/CENG599/`. If the repository is cloned, its `data/` directory is supported as well. The original evaluation mode and seed are retained. The model and original dataset are fetched only when required; internet access and GPU resources are needed.

## Reproducibility and limitations

These are recorded results from the original course research experiments. Running the notebooks repeats an already evaluated partition and does not create a new independent test. The portfolio preparation did not retrain the models or re-run the entire benchmark. This is an educational research project, not a clinically validated decision system.

The saved notebook outputs were cleared to avoid distributing raw data, identifiers, article text, predictions and transient execution logs. The `results/` directory contains selected original aggregate results and figures; generated outputs are kept separate. Do not commit locally generated row-level data, raw model responses, or credentials.

## AI assistance disclosure

ChatGPT Plus (OpenAI) and OpenCode (Big Pickle) were used in the original work for code development, debugging, experimental workflow organization, and report drafting/editing. Numerical results came from the recorded experiments on real datasets. AI assistance was also used to prepare this portfolio edition.

## References

- Luo et al. (2022). BioRED: A rich biomedical relation extraction dataset. [Briefings in Bioinformatics](https://doi.org/10.1093/bib/bbac282).
- Yang et al. (2024). Qwen2.5 technical report. [arXiv:2412.15115](https://arxiv.org/abs/2412.15115).
- [Qwen2.5-7B-Instruct model card](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct).
