![Animated cyber laser banner](assets/emerald-research.svg)

# The Impact of Combining Evasion Attacks on AI-Driven Intrusion Detection Systems in IoT Environments

![Research](https://img.shields.io/badge/Graduation_Project_II-684580?style=for-the-badge) ![Python](https://img.shields.io/badge/Python-684580?style=for-the-badge&logo=python&logoColor=white) ![Notebooks](https://img.shields.io/badge/13_Notebooks-684580?style=for-the-badge&logo=jupyter&logoColor=white)

**Contents:** [Overview](#project-overview) · [Workflow](#project-workflow) · [Structure](#repository-structure) · [Notebooks](#notebook-index) · [Requirements](#environment-and-requirements) · [Evaluation](#methodology-and-evaluation) · [Results](#experimental-results)

## Project Overview

This graduation project studies the robustness of AI-driven intrusion detection systems in IoT environments.

## Project Workflow

| 🗂️ Data preparation | 🧠 Baseline models | 🔬 Individual experiments | 📊 Combined evaluation |
| --- | --- | --- | --- |
| Dataset preparation | Classification | Robustness research | Results comparison |

## Repository Structure

| Stage | Contents |
| --- | --- |
| 🗂️ 01 | Data preparation |
| 🧠 02 | Baseline classification |
| 🔬 03 | Individual experiments |
| 📊 04 | Combined experiments |

The original notebooks remain in the repository root.

## Notebook Index

### 🗂️ Data Preparation

[![prep notebook](assets/mauve-prep.svg)](Copy_of_GP2_rebuild_sample.ipynb)

### 🧠 Baseline Models

[![lr notebook](assets/mauve-lr.svg)](Copy_of_GP2_model_LR.ipynb) [![nb notebook](assets/mauve-nb.svg)](Copy_of_GP2_model_NB.ipynb)

### 🔬 Experiment Matrix

| Experiment | 🌲 Random Forest | 🧠 SVM |
| --- | --- | --- |
| FGSM | [![rf notebook](assets/mauve-rf.svg)](Copy_of_GP2_FGSM_RF_union.ipynb) | [![svm notebook](assets/mauve-svm.svg)](Copy_of_GP2_FGSM_SVM_union.ipynb) |
| MIM | [![rf notebook](assets/mauve-rf.svg)](Copy_of_GP2_attack_MIM_RF.ipynb) | [![svm notebook](assets/mauve-svm.svg)](Copy_of_GP2_attack_MIM_SVM.ipynb) |
| JSMA | [![rf notebook](assets/mauve-rf.svg)](Copy_of_GP2_attack_JSMA_RF.ipynb) | [![svm notebook](assets/mauve-svm.svg)](Copy_of_GP2_attack_JSMA_SVM.ipynb) |
| HopSkipJump | [![rf notebook](assets/mauve-rf.svg)](Copy_of_GP2_model_RF_HopSkipJump.ipynb) | [![svm notebook](assets/mauve-svm.svg)](Copy_of_GP2_HopSkip_SVM_union.ipynb) |
| ZOO | Not present | [![svm notebook](assets/mauve-svm.svg)](Copy_of_GP2_ZOO_SVM_union.ipynb) |

### 📊 Combined Experiments

[![union-rf notebook](assets/mauve-union-rf.svg)](GP2_RF_combined_union.ipynb) [![union-svm notebook](assets/mauve-union-svm.svg)](GP2_SVM_combined_union.ipynb)

## Environment and Requirements

The research uses Python and Jupyter notebooks. Refer to the project materials for exact dependency versions.

## Running the Baseline

The baseline notebooks document the classification stage and provide context for the research evaluation.

## Running the Attack Experiments

The experiment matrix above indexes the archived research notebooks by experiment and model. It is provided for academic documentation.

## Methodology and Evaluation

The project compares baseline classification and robustness experiments in an IoT research setting.

## Experimental Results

Refer to the saved notebook outputs. A consolidated results summary is pending verification.

## Reproducibility and Scope

The original notebook contents and saved outputs are preserved. Only files currently present in this repository are linked.

---
**Graduation Project II · AI Robustness · IoT Security**
