![Emerald Intelligence — Graduation Project II](assets/emerald-research.svg)

# The Impact of Combining Evasion Attacks on AI-Driven Intrusion Detection Systems in IoT Environments

**Graduation Project II** · AI robustness · IoT security

[Overview](#overview) · [Structure](#repository-structure) · [Notebooks](#notebook-index) · [Environment](#environment-and-requirements) · [Evaluation](#methodology-and-evaluation) · [Results](#experimental-results)

## Overview

This graduation project evaluates the robustness of AI-driven intrusion detection systems in IoT environments.

## Repository Structure

| Research stage | Focus |
|---|---|
| 01 | Data preparation |
| 02 | Baseline models |
| 03 | Individual experiments |
| 04 | Combined experiments |

## Notebook Index

### Data preparation and baseline models

- [Data preparation](Copy_of_GP2_rebuild_sample.ipynb)
- [Logistic Regression](Copy_of_GP2_model_LR.ipynb)
- [Naive Bayes](Copy_of_GP2_model_NB.ipynb)

### Individual experiments

| Experiment | Model |
|---|---|
| FGSM | RF / SVM |
| MIM | RF / SVM |
| JSMA | RF / SVM |
| HopSkipJump | RF / SVM |
| ZOO | SVM |

### Combined experiments

[![RF notebook](https://img.shields.io/badge/Random_Forest-Notebook-087F5B?style=for-the-badge)](GP2_RF_combined_union.ipynb) [![SVM notebook](https://img.shields.io/badge/SVM-Notebook-087F5B?style=for-the-badge)](GP2_SVM_combined_union.ipynb)

## Environment and Requirements

Library versions will be documented from the project materials.

## Methodology and Evaluation

The project compares baseline classification and robustness experiments in an IoT research setting.

## Experimental Results

Refer to the saved notebook outputs. A consolidated results summary is pending verification.
