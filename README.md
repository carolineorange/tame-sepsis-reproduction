# Reproducing TAME for Patient Subphenotyping

A reproduction of [TAME](https://github.com/yinchangchang/TAME) (Yin et al., KDD 2020), a time-aware autoencoder that fills in missing clinical values and groups ICU patients into subphenotypes. Team project by **Caroline Orange** and **Theophilus Medeiros** for CSE 6250 (Big Data for Healthcare), Georgia Tech, Fall 2025.

## Notebooks

1. `01_preprocessing.ipynb`: extracts first-24-hour vitals, labs, SOFA scores, medications and diagnoses from MIMIC-III
2. `02_tame_model.ipynb`: BiLSTM autoencoder, reconstruction evaluation and k-means clustering

## Results

**Reconstruction** (from the team's final report): test MSE 0.2576 and RMSE 0.5076, a 64.61% lower MSE (40.5% lower RMSE) than a mean baseline, across 60,168 ICU stays and 32 features.

**Mortality by cluster** (corrected after the report):

| Cluster | ICU stays | Mortality, all ages | Mortality, adults only |
|---|---|---|---|
| 0 | 15,926 | 20.9% | 20.9% |
| 1 | 4,661 | 15.2% | 15.2% |
| 2 | 6,875 | 2.0% | 23.3% |
| 3 | 32,706 | 7.2% | 7.4% |

**Cluster 2 is about 95% newborns.** The cohort was not limited to adults: 7,249 of the 60,168 stays are under age 16, nearly all of them newborns. That cluster's 2.0% mortality reflects newborn care, not a low-risk adult subphenotype.

Mortality still differs significantly across clusters among adults only (chi-square = 1882.2, 3 degrees of freedom, p < 0.001). The model and clusters were still built with newborns included, so an adult-only version needs retraining.

### Correction to the original report

The report found no significant mortality difference (p = 0.287). That came from a bug: latent vectors were saved in train, validation, test order but matched to patient IDs in sorted order. The notebook now keeps them aligned, and the table above was recomputed from the original saved latents. The report also described the cohort as adult, which was incorrect.

The sepsis and UTI flags were also always empty, because their ICD-9 codes included decimal points and MIMIC-III's do not. This is fixed in the preprocessing notebook, but **the model has not been retrained**, so the results above predate that fix.

## Limitations

- The vectors used for clustering are time-averaged model reconstructions, not the encoder's hidden states. They include vitals, labs and SOFA score, so some link with mortality is expected.
- The reconstruction metrics also count values that were filled in before training. No observed values were held out, so they do not directly measure imputation accuracy.
- The training code does not pass time steps to the model, so the time-aware attention layer is defined but not used.
- We used all ICU patients, including newborns, instead of a sepsis cohort, and k-means instead of dynamic time warping, which was too expensive at this scale.

## Who did what

Caroline led MIMIC-III preprocessing, SOFA scoring, clustering analysis and visualizations. Theophilus built the TAME model, the preprocessing API, normalization and missing-data handling, and the training pipeline. Both worked on evaluation and the final report.

## Data access

**This repository contains no patient data, and notebook outputs have been cleared.** MIMIC-III requires credentialed access through [PhysioNet](https://physionet.org/content/mimiciii/1.4/). Once approved, put the files in `mimic-iii-clinical-database-1.4/`. Do not commit the data or files derived from it.
