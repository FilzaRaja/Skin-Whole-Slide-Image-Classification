# Skin Whole Slide Image Classification

A collaborative machine learning research project exploring patient-level skin whole slide image (WSI) classification using attention-based Multiple Instance Learning (MIL) and selective ensemble optimization.

## Project overview

Whole slide images contain many image patches, while diagnostic labels may be available only at the patient level. The project studies a weakly supervised approach that treats each patient's patches as a bag and aggregates patch-level features into a patient-level prediction.

The research paper describes a pipeline involving:

- A frozen ImageNet-pretrained ResNet-50 backbone for patch feature extraction.
- Gated Deep Attention Multiple Instance Learning.
- Multi-Head Attention Multiple Instance Learning.
- Selective weighted ensemble fusion of the two MIL models.
- Patient-level training, validation, and test splits.

## Reported results

The paper reports an ensemble ROC-AUC of 1.000 and balanced accuracy of 96.43% on its test set. These figures are reproduced from the project report and have not been independently verified as part of this documentation repository.

## Repository contents

- `docs/Research-Paper-Redacted.pdf` — project research paper with student roll numbers removed.
- `presentation/Project-Presentation.pptx` — project presentation.

## Important scope and limitations

This repository contains the project's documentation and presentation only. It does not include source code, trained model weights, dataset files, or a runnable implementation. Consequently, the reported experiments cannot be independently reproduced from this repository.

The paper describes the CR_A14SKIN dataset as a private clinical imaging dataset. The dataset itself is not included. Do not interpret this project as a clinically validated diagnostic tool or use its reported results for medical decision-making.

## Team

- Filza Raja
- Malaika Minhas
- Azka Ali
- Menal Shahid
- Moumer Zaryab
- Aliyan Khan
- Muhammad Talha
- Ansar Hayar

## Academic context

Machine Learning Project, submitted January 16, 2026.
