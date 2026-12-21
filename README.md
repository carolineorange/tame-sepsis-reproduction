# Reproducing TAME for Patient Subphenotyping

A reproduction of [TAME](https://github.com/yinchangchang/TAME) (Yin et al., KDD 2020), a time-aware autoencoder that fills in missing clinical values and groups ICU patients into subphenotypes. Team project by **Caroline Orange** and **Theophilus Medeiros** for CSE 6250 (Big Data for Healthcare), Georgia Tech, Fall 2025. **Revised and retrained in December 2026**, after the course.

## Notebooks

1. `01_preprocessing.ipynb`: extracts first-24-hour vitals, labs, SOFA scores, medications and diagnoses from MIMIC-III
2. `02_tame_model.ipynb`: BiLSTM autoencoder with time-aware attention, imputation test and k-means clustering

## Imputation results

20% of observed vitals and labs were hidden from the model, and every method was scored on the same 195,233 hidden values from held-out adult ICU stays. Errors are in standardized units.

| Method | MSE | RMSE | MAE |
|---|---|---|---|
| Training mean | 1.0199 | 1.0099 | 0.7457 |
| Forward fill | 0.6353 | 0.7970 | 0.5101 |
| Linear interpolation | 0.4440 | 0.6663 | 0.4199 |
| **TAME** | **0.3023** | **0.5498** | **0.3394** |

TAME's MSE is 32% lower than linear interpolation, the strongest baseline. It had the lowest RMSE on 17 of 18 measurements; interpolation was better for white blood cell count.

## Subphenotypes

Clusters were fitted on training stays without using mortality. These are results for all 52,918 adult stays:

| Cluster | ICU stays | In-hospital mortality | Excluding deaths within 24 hours |
|---|---|---|---|
| 0 | 18,745 | 7.1% | 6.4% |
| 1 | 17,955 | 10.3% | 9.7% |
| 2 | 15,444 | 17.0% | 15.8% |
| 3 | 774 | 87.3% | 23.4% |

Mortality differs significantly across clusters (p < 0.001), including on held-out test stays and after excluding early deaths.

**Cluster 3 is not a clinical discovery.** About 84% of its patients died within 24 hours of ICU admission, so their records stop early (median 6 hours of data). The model is probably picking up on the missing hours as well as on how sick they were.

## What changed since the course project

The submitted report contained errors, corrected here. The earlier version is in the commit history.

- **Patient IDs** were matched to the wrong clusters, which produced the report's finding of no mortality difference (p = 0.287).
- **Newborns** were included in a cohort described as adult. Stays under age 16 are now excluded.
- **Sepsis and UTI flags** were always empty because of a code formatting mismatch.
- **Time-aware attention** was defined but never used. It is now part of the model.
- **Imputation** was scored without hiding any values, so the report's 64.61% improvement is not comparable to the results above.
- **SOFA score** is no longer a model input, because it is calculated from values the model predicts.

## Limitations

- Results come from one training run with one random seed, and validation error was still falling slowly at the 40-epoch limit.
- Values were hidden at random. Real missing values in the ICU are not random.
- Diagnosis codes are assigned at discharge, so this is not an early-warning model.
- Medication flags come only from the MetaVision system, so they are missing for stays recorded in CareVue.
- The original paper studied sepsis patients and clustered with dynamic time warping. This project uses all adult ICU stays and k-means.

## Who did what

- **Caroline Orange:** MIMIC-III preprocessing, SOFA scoring, clustering analysis, visualizations, and the 2026 revision
- **Theophilus Medeiros:** original TAME model architecture, preprocessing API, normalization and missing-data handling, and training pipeline
- **Both:** evaluation methods, baseline comparisons, literature review and the final report

## Data access

**This repository contains no patient data, and notebook outputs have been cleared.** MIMIC-III requires credentialed access through [PhysioNet](https://physionet.org/content/mimiciii/1.4/). Once approved, put the files in `mimic-iii-clinical-database-1.4/`. Do not commit the data or files derived from it.
