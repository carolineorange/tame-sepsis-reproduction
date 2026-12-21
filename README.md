# Reproducing TAME for Patient Subphenotyping

A reproduction of [TAME](https://github.com/yinchangchang/TAME) (Yin et al., KDD 2020), a time-aware autoencoder that fills in missing clinical values and groups ICU patients into subphenotypes. Team project by **Caroline Orange** and **Theophilus Medeiros** for CSE 6250 (Big Data for Healthcare), Georgia Tech, Fall 2025.

## Notebooks

1. `01_preprocessing.ipynb`: extracts first-24-hour vitals, labs, SOFA scores, medications and diagnoses from MIMIC-III
2. `02_tame_model.ipynb`: BiLSTM encoder with time-aware attention, imputation evaluation and k-means clustering

## Results

From the team's final report:

- Test MSE 0.2576 and RMSE 0.5076, a 64.61% improvement over mean imputation
- 60,168 ICU stays and 32 features
- Mortality did not differ significantly across the four clusters (p = 0.287), unlike in the original paper

Two choices differ from the original: we used all ICU patients instead of a sepsis cohort, and k-means instead of dynamic time warping, which was too expensive at this scale.

## Known issues

- **Cluster and patient IDs are misaligned.** Latent vectors are saved in train, validation, test order, but the characterization step pairs them with IDs in sorted order. The reported mortality comparison and cluster profiles should be rerun before anyone relies on them. The imputation results are not affected.
- **Some diagnosis flags are empty.** The sepsis and UTI codes are written with decimal points, while MIMIC-III stores ICD-9 codes without them, so those two features match no admissions.

## Who did what

Caroline led MIMIC-III preprocessing, SOFA scoring, clustering analysis and visualizations. Theophilus built the TAME model, normalization and missing-data handling, and the training pipeline. Both worked on evaluation and the final report.

## Data access

**This repository contains no patient data, and notebook outputs have been cleared.** MIMIC-III requires credentialed access through [PhysioNet](https://physionet.org/content/mimiciii/1.4/). Once approved, put the files in `mimic-iii-clinical-database-1.4/`. Do not commit the data or files derived from it.
