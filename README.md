# Endometriosis Lesion Segmentation Using Self-Supervised Vision Transformers

A research-oriented, label-efficient medical image segmentation project that explores Self-Supervised Learning (SSL) and Vision Transformers (ViT) to identify and segment endometriotic lesions in laparoscopic images.

## Project Overview

Endometriosis is a condition in which tissue similar to the lining of the uterus grows outside the uterus. Identifying endometriotic lesions during laparoscopic procedures can be challenging because lesions may have different appearances, colours, shapes and textures.

This project explores an AI-based approach to segment lesion regions in laparoscopic images while reducing dependence on large amounts of manually annotated data.

## Problem Statement

Training medical image segmentation models generally requires pixel-level annotations, which are expensive and time-consuming to create.

This project investigates whether self-supervised pretraining on unlabeled surgical images can improve feature learning and support segmentation with a smaller amount of annotated data.

## Project Objectives

- Explore Self-Supervised Learning for laparoscopic image representation learning.
- Use a Vision Transformer-based approach for visual feature extraction.
- Investigate Masked Autoencoder (MAE) pretraining on unlabeled surgical images.
- Fine-tune the pretrained model using annotated endometriosis images, subject to mask availability.
- Evaluate segmentation performance using appropriate metrics.

## Proposed Methodology

1. **Dataset Preparation:** Prepare laparoscopic images for model training.
2. **Preprocessing:** Resize images, normalize pixel values and prepare image patches.
3. **Self-Supervised Pretraining:** Train a Vision Transformer using a Masked Autoencoder approach on unlabeled surgical images.
4. **Fine-Tuning:** Adapt the pretrained model to the endometriosis lesion segmentation task using available annotations.
5. **Evaluation:** Assess model performance and visualize predictions.

## Datasets

The planned dataset sources are:

- **GynSurg:** Intended for self-supervised pretraining using unlabeled surgical images.
- **GLENDA:** Intended for downstream endometriosis-related model development and evaluation.

Dataset usage, annotation availability and licensing will be checked before experimentation. Raw datasets are not included in this repository.

## Technologies Used

- Python
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- Google Colab
- Vision Transformers (ViT)
- Masked Autoencoders (MAE)

## Project Progress

**Current status: Work in Progress**

- [x] Initial project design
- [x] Dataset sources identified
- [ ] Dataset preprocessing
- [ ] Self-supervised pretraining
- [ ] Downstream fine-tuning
- [ ] Segmentation evaluation
- [ ] Prediction visualization
- [ ] Final experimental analysis

Progress will be updated as experiments are completed and validated.

## Evaluation Metrics

The planned segmentation evaluation metrics include:

- Dice Similarity Coefficient (Dice)
- Intersection over Union (IoU)
- Precision
- Recall

These metrics will be reported after obtaining valid ground-truth segmentation masks and completing the corresponding experiments.

## Repository Structure

```text
Endometriosis-Lesion-Segmentation-using-Self-Supervised-ViT/
│
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── ssl_pretraining.ipynb
│   ├── fine_tuning.ipynb
│   └── evaluation.ipynb
│
├── src/
│   ├── preprocessing/
│   ├── models/
│   ├── training/
│   └── evaluation/
│
├── results/
│   └── visualizations/
│
├── docs/
│
├── requirements.txt
├── .gitignore
└── README.md
```

*The repository structure will be updated to reflect the actual files and notebooks added to the project.*

## Research Focus

This project focuses on exploring the combination of self-supervised visual representation learning and label-efficient medical image segmentation for endometriosis-related laparoscopic images.

## Disclaimer

This is an academic research project and an experimental AI approach. It is not intended to replace medical professionals or provide clinical diagnoses.

## Author

B.Tech Final Year Project

**Project:** Endometriosis Lesion Segmentation Using Self-Supervised Vision Transformers
