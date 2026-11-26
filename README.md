# Dark Pattern Detection Using Machine Learning

This repository contains the research and code from my Master's thesis in Social Data Science, investigating how Reddit users discuss and describe experiences with dark patterns in digital interfaces.

## Project Overview

Dark patterns are design practices that influence or steer users towards decisions that may not align with their intentions. This study explores discussions in the Reddit community r/assholedesign to investigate which types of dark patterns are most frequently discussed and how users describe their experiences.

The research uses approximately 160,000 Reddit posts published between January 2019 and December 2025.

**Research question:**

*What types of dark patterns are most frequently discussed on Reddit, and how do Reddit users describe their experiences with dark patterns?*

## Methodology

The study combines supervised multi-label text classification with qualitative analysis of user narratives.

A theory-informed codebook was developed based on Mathur et al.'s (2019) dark pattern taxonomy. Following an iterative coding process, I manually annotated 2,736 posts to create a labelled dataset for model training and evaluation.

Two classification approaches were implemented and compared:

- **SBERT + Logistic Regression:** Used `all-MiniLM-L6-v2` to generate sentence embeddings, followed by separate binary classifiers for each category.
- **Fine-tuned RoBERTa:** Fine-tuned a transformer model for multi-label text classification using SimpleTransformers.

The final classification focused on four categories: forced action, misdirection, obstruction and sneaking.

## Results

RoBERTa achieved a macro F1-score of **0.54**, compared with **0.44** for SBERT + Logistic Regression, on the held-out test dataset.

The fine-tuned RoBERTa model was then applied to the full corpus. It identified 29,376 posts (18.41%) as containing at least one of the four dark pattern categories.

Forced action was the most frequently predicted category (9.10%), followed by misdirection (7.20%), obstruction (2.79%) and sneaking (2.01%).

These figures represent model predictions rather than manually verified counts. Qualitative analysis further explored how users describe experiences such as misleading interfaces, restricted choices, difficult cancellation processes and unexpected charges.

## Repository Structure

```text
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_sbert_logistic_regression.ipynb
│   ├── 03_roberta_classifier.ipynb
│   ├── 04_model_evaluation.ipynb
│   └── 05_results_and_comparison.ipynb
├── results/
└── images/
```

## Data Availability and Ethics

The original Reddit dataset and data collection scripts are not included due to ethical considerations. The notebooks document the research process but require access to the original data to run fully. No raw post content or identifying user information is shared.
