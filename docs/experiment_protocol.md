# Experimental Protocol

This document describes the experimental workflow implemented in the research notebook.

## 1. Datasets

The study uses two datasets:

- **SWAMI:** Hinglish sarcasm detection data.
- **SemEval-2018 Task 3:** English sarcasm detection data.

The notebook first parses the source files and performs consistency checks, exploratory analysis, duplicate inspection, and manual language-tag quality audits.

The original dataset files are not included in this repository.

## 2. Data Preparation

The preprocessing workflow includes:

- HTML entity decoding.
- URL replacement with a common placeholder.
- User mention replacement with `@user`.
- Removal of label-bearing hashtags associated with sarcasm or irony.
- Whitespace normalization.
- Alignment checks between cleaned text and token-level language annotations.

The notebook also examines potential label leakage, duplicate texts, and differences between the SemEval training files.

## 3. Data Splitting

Different splitting strategies are used for the two datasets.

**SWAMI**

- Five-fold stratified group cross-validation.
- Identical cleaned texts are assigned to the same group.
- Random seed: 42.
- Cross-fold duplicate-text overlap is checked.

**SemEval**

- Duplicate-aware preparation of the training data.
- Stratified 85:15 training-validation split.
- Random seed: 42.
- The cleaned test set is kept separate for evaluation.

## 4. Baseline Models

Two TF-IDF-based classifiers are evaluated:

- Logistic Regression with balanced class weights.
- Linear Support Vector Classification (LinearSVC) with balanced class weights.

A majority-class dummy classifier is also included as a baseline.

## 5. Transformer Models

The main model comparison includes six pretrained transformer checkpoints:

| Model | Checkpoint |
|---|---|
| HingBERT | `l3cube-pune/hing-bert` |
| MuRIL | `google/muril-base-cased` |
| IndicBERT-v2 | `ai4bharat/IndicBERTv2-MLM-only` |
| mBERT | `bert-base-multilingual-cased` |
| XLM-R | `xlm-roberta-base` |
| RoBERTa-EN | `roberta-base` |

The models are fine-tuned for binary sarcasm classification.

### Training configuration

The main transformer experiments use:

- Maximum sequence length: 128 tokens.
- Batch size: 32.
- Training epochs: 3.
- Optimizer: AdamW.
- Learning rate: 2 × 10⁻⁵.
- Weight decay: 0.01.
- Learning-rate scheduling: Linear schedule with warm-up.
- SWAMI class-weighted loss: `[1.0, 2.5]`.
- Random seeds: 42 for initial runs and 42 + fold index for SWAMI fold runs.

GPU acceleration and mixed-precision training are used when available in the notebook environment.

## 6. Research Experiments

### Q1 — Spelling Robustness

Controlled spelling perturbations are generated to simulate Romanized spelling variation.

For Hinglish, the transformations include:

- Alternative spellings of common words.
- Aspiration changes.
- Vowel variations.
- Character-level spelling differences.

A token-change probability of 0.6 is used for SWAMI.

For the English SemEval test data, a separate set of controlled typo transformations is applied with a token-change probability of 0.35.

Models are evaluated on both clean and perturbed text using the same test examples.

### Q2 — Text Normalization

Three normalization conditions are investigated:

1. **Character-elongation collapse:** Repeated characters occurring three or more times are reduced to two.
2. **Phonetic canonical normalization:** Selected spelling variants are mapped to predefined canonical forms.
3. **Devanagari transliteration:** Romanized Hinglish tokens are transliterated as a diagnostic condition.

The saved performance comparison focuses on HingBERT using five-fold evaluation.

A prediction-flip analysis examines sarcastic examples whose classifications change after phonetic normalization.

### Q3 — Code-Mixing Analysis

Language-switching patterns are extracted from the SWAMI token-level language annotations.

The analysis calculates:

- English and Hindi token counts.
- Total token count.
- Language-switch count, excluding intervening non-English/non-Hindi tags.
- Strict adjacent language-switch count.
- Code-Mixing Index (CMI).

A logistic regression model examines classification error using:

`is_error ~ sw_skip + n_tokens + cmi + label`

This analysis investigates associations between language-switching patterns and model errors while controlling for the listed variables.

### Q4 — Cross-Lingual Transfer

Zero-shot transfer is evaluated using HingBERT and mBERT.

The two transfer directions are:

- English-trained models evaluated on Hinglish.
- Hinglish-trained models evaluated on English.

The English training subset is constructed using 504 positive examples and up to 1,500 negative examples, sampled with random seed 42.

The experiments compare transfer performance with in-domain reference scores.

## 7. Evaluation and Statistical Testing

The notebook evaluates classification performance using:

- Precision.
- Recall.
- F1-score.
- Matthews Correlation Coefficient (MCC).

Additional statistical procedures include:

- Bootstrap confidence intervals for F1 using 1,000 resamples.
- Paired McNemar tests for prediction comparisons.
- Holm-Bonferroni correction for multiple comparisons.
- Logistic regression odds ratios, confidence intervals, and p-values.

The statistical procedures and saved outputs are implemented in the notebook's evaluation section.

## 8. Reproducibility

The notebook uses Google Colab and Google Drive for dataset access, intermediate files, model checkpoints, and cached predictions.

The main data directory is configured as:

`/content/drive/MyDrive/thesis_data/`

The original source datasets and generated intermediate files must be available at the expected locations before running the complete workflow.

See [`data_and_reproduction.md`](data_and_reproduction.md) for setup requirements and data organization.
