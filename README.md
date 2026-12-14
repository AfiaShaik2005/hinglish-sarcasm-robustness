# Robustness of Sarcasm Detection in Hinglish

An empirical study of how spelling variation and code-mixing affect sarcasm detection in Hinglish. The project compares multilingual and language-specific transformer models across spelling perturbation, normalization, language-switching, and cross-lingual transfer experiments.

## Research Questions

1. **Spelling robustness:** How does Romanized spelling variation affect sarcasm detection?
2. **Normalization:** Can text normalization reduce the impact of spelling variation?
3. **Code-mixing:** How are language-switching patterns associated with classification errors?
4. **Cross-lingual transfer:** How well do models trained on English or Hinglish generalize to the other language?

## Methodology

The experiments use the SWAMI Hinglish sarcasm dataset and SemEval-2018 Task 3 English sarcasm data.

The pipeline includes dataset auditing, leakage checks, group-aware splitting, TF-IDF baselines, transformer fine-tuning, controlled spelling perturbations, normalization, error analysis, cross-lingual evaluation, and statistical testing.

Models evaluated include HingBERT, MuRIL, IndicBERT-v2, mBERT, XLM-R, and English RoBERTa.

## Key Findings

- **Spelling variation:** Controlled spelling perturbations reduced F1 across the five models with usable saved results.
- **Normalization:** Neither character-elongation collapse nor phonetic normalization fully recovered the clean baseline performance.
- **Code-mixing:** Language-switching patterns showed a statistically significant association with classification outcomes.
- **Cross-lingual transfer:** Transfer performance was asymmetric, with Hinglish-to-English transfer outperforming English-to-Hinglish transfer in the reported experiments.

Detailed metrics, statistical results, and interpretations are available in [`results/results.md`](results/results.md).

## Reproducibility

The notebook contains the experimental workflow. The datasets are not included in this repository and must be obtained separately from their respective sources. See [`docs/data_and_reproduction.md`](docs/data_and_reproduction.md) for setup and reproduction details.

GPU acceleration is recommended for transformer experiments.
