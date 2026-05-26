# SciTrek: Evaluating and Improving Long-Context Numerical Reasoning over Scientific Articles

[![arXiv](https://img.shields.io/badge/arxiv-2509.21028-lightgrey)](https://arxiv.org/pdf/2509.21028) [![dataset](https://img.shields.io/badge/dataset-SciTrek-orange)](https://huggingface.co/datasets/scitrek/SciTrek) [![code](https://img.shields.io/badge/GitHub-SciTrek-darkblue)](https://github.com/SciTrek/SciTrek)

SciTrek is a benchmark for long-context numerical reasoning over scientific articles. The input consists of multiple full-text scientific articles paired with a numerical reasoning question; the output is the corresponding answer. For a complete description of the data curation methodology, refer to the accompanying paper.

## Dataset Structure

Each sample contains the following fields:

```text
# 'articles': article ids comprising the context (see benchmark/article/papers_final.json)
# 'sample_level': context concatenation strategy, e.g., multi_ran_64, multi_dfs_64, multi_bfs_64
#                 (ran: random, bfs: breadth-first traversal, dfs: depth-first traversal)
# 'sql_type': reasoning skill required, e.g., multi_graph_filtering
# 'focus': question focus, e.g., reference_count
# 'sql': SQL query
# 'template': original SQL query template
# 'question': question derived from the SQL query
# 'answer': answer from SQL query execution
# 'label': data split, e.g., training, dev, test

# sql_type reference:
# "multi_graph_filtering"    -> "Graph Filtering"
# "multi_ran_aggregating"    -> "Aggregating"
# "multi_ran_filtering_foa"  -> "Filtering + Aggregating"
# "multi_ran_filtering_foo"  -> "Filtering + Sorting"
# "multi_ran_filtering_ofo"  -> "Filtering"
# "multi_ran_organizing"     -> "Sorting"
```

## Repository Layout

```
/
├── benchmark/       Data construction code and dataset loading utilities
├── docs/            Project website
├── eval_test/       Evaluation (EM, F1) and fine-grained analysis
├── other/           Additional analyses: failure patterns, question difficulty
├── pilot_study/     Preliminary model evaluation scripts and data
├── prerequisite/    Analysis of numerical reasoning in LongBench v2, LoONG, ScholarQABench
├── results_test/    Model generation outputs
├── test_full/       Inference scripts for full-context evaluation (14 models)
├── test_meta/       Inference scripts for metadata-context evaluation (14 models)
├── train_full/      Post-training scripts for open-weight models on SciTrek
└── README.md
```

## Prompt Templates

All prompt templates are located in `benchmark/dataset/instructions/`. The benchmark provides chain-of-thought (CoT) and direct-answer (non-CoT) prompts for both metadata and full-context settings.

| File | Description |
|---|---|
| `instruction_full_scitrek.txt` | Full-context prompt, direct answer |
| `instruction_meta_scitrek.txt` | Metadata-context prompt, direct answer |
| `reasoning_instruction_full_scitrek.txt` | Full-context chain-of-thought prompt |
| `reasoning_instruction_meta_scitrek.txt` | Metadata-context chain-of-thought prompt |

CoT prompts are used for reasoning-capable models; non-CoT prompts are used for standard models. For post-training, CoT prompts are used for RLVR and non-CoT prompts for SFT.

## Loading the Dataset from Hugging Face

```python
from datasets import load_dataset

dataset = load_dataset("scitrek/scitrek")
train_dataset = dataset["train"]
dev_dataset   = dataset["val"]
test_dataset  = dataset["test"]
print(len(train_dataset), len(dev_dataset), len(test_dataset))

# Full-context, direct answer generation
for sample in test_dataset:
    prompt_full    = sample["prompt_full"]
    question       = prompt_full["question"]
    answer         = prompt_full["answer"]
    context        = prompt_full["context"]
    instruction    = prompt_full["instruction_direct"]
    instruction    = instruction.replace("<question>", question)
    prompt_content = instruction.replace("<articles>", context)
    conversation   = [{"role": "user", "content": prompt_content}]

# Full-context, chain-of-thought prompting
for sample in test_dataset:
    prompt_full    = sample["prompt_full"]
    question       = prompt_full["question"]
    answer         = prompt_full["answer"]
    context        = prompt_full["context"]
    instruction    = prompt_full["instruction_reasoning"]
    instruction    = instruction.replace("<question>", question)
    prompt_content = instruction.replace("<articles>", context)
    conversation   = [{"role": "user", "content": prompt_content}]

# Metadata-context, direct answer generation
for sample in test_dataset:
    prompt_meta               = sample["prompt_meta"]
    question                  = prompt_meta["question"]
    answer                    = prompt_meta["answer"]
    table_articles_text       = prompt_meta["table_articles_text"]
    table_article_author_text = prompt_meta["table_article_author_text"]
    table_citing_cited_text   = prompt_meta["table_citing_cited_text"]
    instruction = prompt_meta["instruction_direct"]
    instruction = instruction.replace("<question>", question)
    instruction = instruction.replace("<table-articles>", table_articles_text)
    instruction = instruction.replace("<table-article_author>", table_article_author_text)
    instruction = instruction.replace("<table-citing_cited>", table_citing_cited_text)
    conversation = [{"role": "user", "content": instruction}]

# Metadata-context, chain-of-thought prompting
for sample in test_dataset:
    prompt_meta               = sample["prompt_meta"]
    question                  = prompt_meta["question"]
    answer                    = prompt_meta["answer"]
    table_articles_text       = prompt_meta["table_articles_text"]
    table_article_author_text = prompt_meta["table_article_author_text"]
    table_citing_cited_text   = prompt_meta["table_citing_cited_text"]
    instruction = prompt_meta["instruction_reasoning"]
    instruction = instruction.replace("<question>", question)
    instruction = instruction.replace("<table-articles>", table_articles_text)
    instruction = instruction.replace("<table-article_author>", table_article_author_text)
    instruction = instruction.replace("<table-citing_cited>", table_citing_cited_text)
    conversation = [{"role": "user", "content": instruction}]
```

## Loading the Dataset from Downloaded Files

Download the dataset files from [Google Drive](https://drive.google.com/drive/folders/10LoC8ga5qoxK1axDYD_Hxpi9Pv0bz9KN?usp=sharing) (pdfs, clusters, samples) and place them under the corresponding directories:

```
pdfs/     -> SciTrek/benchmark/pdfs
clusters/ -> SciTrek/benchmark/dataset/clusters
samples/  -> SciTrek/benchmark/dataset/samples
```

Then load the data using `SciTrek/benchmark/dataset/data_loading.py`.

## Model Generations and Evaluation Results

Download `results_test/` from the Google Drive link and replace `SciTrek/results_test/`. This directory contains model generation outputs in JSON Lines format, produced by the inference scripts in `test_full/` (full context) and `test_meta/` (metadata context).

Evaluation is handled by `SciTrek/eval_test/evaluating_generations.py`, which computes EM and F1 scores and supports fine-grained error analysis.

## Post-Training Open-Weight Models on SciTrek

Supervised fine-tuning (SFT) and Reinforcement Learning with Verifiable Rewards (RLVR) scripts are available in `train_full/`.

## Citation

If you use SciTrek in your work, please cite the following paper:

```bibtex
@inproceedings{scitrek_2026,
  title     = {SciTrek: Evaluating and Improving Long-Context Numerical Reasoning over Scientific Articles},
  author    = {Li, Miao and Gurung, Alexander and Saparina, Irina and Lapata, Mirella},
  booktitle = {arXiv 2509.21028},
  year      = {2026}
}
```
