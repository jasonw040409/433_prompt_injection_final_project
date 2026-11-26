# Prompt Injection Detection in Large Language Models

A team course project investigating how prompt injection detectors generalize
across datasets and how training data diversity affects robustness.

**Team:** Ethan Yan, Tongyang (Jason) Wang, and Tavia Liu  
**Date:** April 2026

## Overview

We formulate prompt injection detection as binary text classification:
distinguishing malicious injection prompts from benign inputs.

Beyond in-domain performance, this project examines whether detectors transfer
to datasets with different attack patterns and writing styles.

## Models

- TF-IDF with logistic regression
- PIGuard, evaluated without additional fine-tuning
- Feedforward neural network using BGE-small sentence embeddings
- Fine-tuned DistilBERT
- Fine-tuned RoBERTa

## Datasets

Three Hugging Face datasets are used:

| ID | Dataset |
|---|---|
| A | `neuralchemy/Prompt-injection-dataset` |
| B | `xTRam1/safe-guard-prompt-injection` |
| C | `S-Labs/prompt-injection-dataset` |

The notebook loads the training portion of each source dataset.
Experiments include single-dataset training, cross-dataset evaluation,
and combined-dataset training.

## Experimental Design

- Stratified training, validation, and test splits
- Validation-based classification threshold selection
- In-domain and cross-domain model comparisons
- FNN experiments with different training dataset combinations
- Error analysis across fine-grained attack categories and broader attack groups

Evaluation metrics include F1, precision, recall, accuracy, specificity,
and false negative rate.

## Selected Results

The following results are reported in the final project report:

| Experiment | F1 |
|---|---:|
| RoBERTa: A → A | 0.983 |
| RoBERTa: A → B | 0.521 |
| FNN: B → A | 0.639 |
| FNN: B+C → A | 0.866 |

Strong in-domain performance did not consistently translate into strong
cross-domain performance. Adding Dataset C to FNN training improved F1
on Dataset A from 0.639 to 0.866 and reduced the false negative rate
from 0.498 to 0.208 in the reported experiments.

## Repository Contents

- `433final_structured_with_visualizations.ipynb`:
  Data loading, model training, evaluation, error analysis, and visualization
- `Prompt injection detection in LLMs_written_group_20.pdf`:
  Final group report

## Running the Notebook

Open the notebook in Google Colab or a Jupyter environment.
A GPU is recommended for transformer fine-tuning.

The notebook includes installation cells for several dependencies.
The main libraries are:

- PyTorch
- Hugging Face Transformers and Datasets
- Sentence Transformers
- scikit-learn
- NumPy and pandas
- Matplotlib and Seaborn
- NLTK and SciPy

Run the setup and data-loading cells before the model experiments.
Dataset and pretrained-model downloads require internet access.

## Scope and Limitations

Results describe performance on the selected datasets and experimental splits.
They do not establish robustness against all prompt injection strategies
or effectiveness in a deployed LLM system.

PIGuard is an externally pretrained reference model; overlap between its
training data and the evaluation datasets has not been independently verified.

## My Contributions — Tongyang (Jason) Wang

This was a collaborative team project. My contributions included:

- Selected the datasets for in-domain and cross-domain evaluation.
- Established the experimental pipeline framework, including data preparation,
  training, validation, and cross-dataset testing.
- Implemented data preprocessing and stratified train/validation/test splits.
- Fine-tuned DistilBERT and RoBERTa for binary prompt injection classification
  and evaluated their in-domain and cross-domain performance.
