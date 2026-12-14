# Data and Reproduction Guide

This document describes the data requirements, environment setup, and steps needed to reproduce the experiments in this repository.

## 1. Dataset Sources

The project uses two research datasets:

- **SWAMI:** Hinglish sarcasm detection dataset.
- **SemEval-2018 Task 3:** English sarcasm detection dataset.

The original dataset files are not included in this repository. Users must obtain them independently and follow the applicable dataset access conditions and licenses.

## 2. Data Organization

The notebook uses local dataset paths configured for the original Google Colab environment.

To reproduce the experiments:

- Obtain the required dataset files independently.
- Upload or place them in your own working directory.
- Update the dataset paths in the notebook to match your directory structure.
- Ensure that all required source files are available before running the data-loading cells.

## 3. Environment

The experiments were developed in Google Colab.

The saved notebook environment records the following versions:

| Package | Recorded version |
|---|---|
| Python | 3.13.16 |
| PyTorch | 2.11.0+cu130 |
| scikit-learn | 1.6.1 |
| Transformers | 5.20.2 |

The repository's `requirements.txt` provides a starting point for installing dependencies. Package compatibility may vary across environments.

A GPU is recommended for fine-tuning the transformer models.

## 4. Running the Experiments

1. Open `notebooks/research_pipeline.ipynb` in Google Colab.
2. Connect your own Google Drive if using Drive for storage.
3. Obtain the required datasets and upload them to your working directory.
4. Update the dataset paths in the notebook.
5. Install the required dependencies.
6. Run the notebook cells in order.
7. Review the generated evaluation metrics, statistical tests, figures, and tables.

Some experiments require pretrained transformer checkpoints to be downloaded. Their first execution may take additional time.

## 5. Reproducibility Considerations

The notebook uses fixed random seeds in its data-splitting and sampling procedures. However, exact results may still vary because of differences in hardware, library versions, GPU operations, and pretrained model availability.

For a faithful reproduction, use the recorded environment where possible and preserve the original dataset splits and preprocessing procedures.

## 6. Important Notes

- Dataset files are not included in this repository.
- Dataset paths must be configured for the user's own environment.
- Intermediate files and model checkpoints may need to be regenerated.
- The saved notebook outputs provide reference results, but a fresh execution is required to independently reproduce them.
