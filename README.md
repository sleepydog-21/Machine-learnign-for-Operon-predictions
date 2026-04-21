# Operon Prediction with Machine Learning and RNA-seq Integration

This repository contains the code and experiments developed as part of my Master's degree in Data Science. The project focuses on improving operon prediction in prokaryotic genomes by integrating transcriptomic data and modern machine learning methods.

## Problem

In prokaryotes, genes that participate in related biological functions are often organized into operons, meaning they are transcribed together into a single RNA molecule. Predicting whether two adjacent genes belong to the same operon is a binary classification problem with both biological and computational challenges.

Traditional approaches rely on genomic features such as intergenic distance and functional association scores. However, these models do not incorporate transcriptomic signals or structural information such as transcription termination.

## Approach

This project extends a previous operon prediction model by incorporating:

- RNA-seq derived features
- Transcription termination signals
- Updated machine learning models

The goal is to improve both predictive performance and generalization across species.

## Data

The dataset consists of pairs of adjacent genes across approximately 100 bacterial species.

Each sample includes:

- Intergenic distance
- STRING functional association score
- Gene read counts (RNA-seq)
- Intergenic read counts
- Adjusted read ratio
- Presence of transcription terminator

To reduce label noise, the training set is filtered to include only high-confidence samples (prediction certainty > 0.85).

## Models

The following models are implemented and compared:

- Multilayer Perceptron (MLP)
- Random Forest
- XGBoost

The problem is not linearly separable, so all models are designed to capture non-linear interactions between variables.

## Validation

To evaluate generalization, a cross-species validation strategy is used:

- 100 species are split into 5 groups
- Training is performed on 80 species
- Testing is performed on 20 unseen species
- 5-fold cross-validation is applied

This setup avoids leakage across organisms and provides a more realistic evaluation.

## Results

All models outperform the original baseline.

- XGBoost achieves the best performance overall
- Random Forest provides similar performance with lower computational cost
- Neural networks benefit from dataset curation
- RNA-seq and terminator features improve class separation when data quality is sufficient

## Repository structure
