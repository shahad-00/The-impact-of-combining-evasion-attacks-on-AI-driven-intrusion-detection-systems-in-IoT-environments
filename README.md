![Animated cyber laser banner](assets/emerald-research.svg)

# The Impact of Combining Evasion Attacks on AI-Driven Intrusion Detection Systems in IoT Environments

![Research](https://img.shields.io/badge/Graduation_Project_II-684580?style=for-the-badge) ![Python](https://img.shields.io/badge/Python-684580?style=for-the-badge&logo=python&logoColor=white) ![Notebooks](https://img.shields.io/badge/13_Notebooks-684580?style=for-the-badge&logo=jupyter&logoColor=white)

**Contents:** [Overview](#project-overview) · [Workflow](#project-workflow) · [Structure](#repository-structure) · [Notebooks](#notebook-index) · [Requirements](#environment-and-requirements) · [Evaluation](#methodology-and-evaluation) · [Results](#experimental-results)

## Project Overview

This graduation project studies the robustness of AI-driven intrusion detection systems in IoT environments.

## Project Workflow

![Animated workflow: Data preparation → Baseline models → Individual experiments → Combined evaluation](assets/mauve-cyber-snake-workflow.svg)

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

<a name="environment-and-requirements"></a>

![Environment and Requirements](assets/soft-mauve-environment-and-requirements.svg)

The research uses Python and Jupyter notebooks. Refer to the project materials for exact dependency versions.

<a name="running-the-baseline"></a>

![Running the Baseline](assets/soft-mauve-running-the-baseline.svg)

The baseline notebooks document the classification stage and provide context for the research evaluation.

<a name="running-the-attack-experiments"></a>

![Running the Attack Experiments](assets/soft-mauve-running-the-attack-experiments.svg)

The experiment matrix above indexes the archived research notebooks by experiment and model. It is provided for academic documentation.

<a name="methodology-and-evaluation"></a>

![Methodology and Evaluation](assets/soft-mauve-methodology-and-evaluation.svg)

The project compares baseline classification and robustness experiments in an IoT research setting.

![Accuracy](https://img.shields.io/badge/Accuracy-684580?style=flat) ![Precision](https://img.shields.io/badge/Precision-684580?style=flat) ![Recall](https://img.shields.io/badge/Recall-684580?style=flat) ![F1-score](https://img.shields.io/badge/F1-score-684580?style=flat)

<a name="experimental-results"></a>

![Experimental Results](assets/soft-mauve-experimental-results.svg)

Experimental results are documented in the saved notebook outputs.

![Combined accuracy comparison: RF 96.33% to 0.00%; SVM 73.33% to 15.33%](assets/mauve-combined-results.svg)

*Source: saved outputs in the Random Forest and SVM combined experiment notebooks.*

<a name="reproducibility-and-scope"></a>

![Reproducibility and Scope](assets/soft-mauve-reproducibility-and-scope.svg)

The original notebook contents and saved outputs are preserved. Only files currently present in this repository are linked.

![Graduation Project II · AI Robustness · IoT Security](assets/soft-mauve-footer.svg)
