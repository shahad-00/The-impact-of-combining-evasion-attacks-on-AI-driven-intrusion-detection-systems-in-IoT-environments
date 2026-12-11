![The Impact of Combining Evasion Attacks on AI-Driven Intrusion Detection Systems in IoT Environments](assets/emerald-research.svg)

![Graduation Project II](https://img.shields.io/badge/Graduation_Project_II-684580?style=for-the-badge) ![Python](https://img.shields.io/badge/Python-684580?style=for-the-badge&logo=python&logoColor=white) ![Google Colab](https://img.shields.io/badge/Google_Colab-684580?style=for-the-badge&logo=googlecolab&logoColor=white) ![18 Notebooks](https://img.shields.io/badge/18_Notebooks-684580?style=for-the-badge&logo=jupyter&logoColor=white)

![Dataset](https://img.shields.io/badge/Dataset-CIC_IIoT_2025-684580?style=flat) ![Models](https://img.shields.io/badge/Models-RF_·_DT_·_SVM_·_LR_·_NB-684580?style=flat) ![Attacks](https://img.shields.io/badge/Attacks-FGSM_·_MIM_·_JSMA_·_HopSkipJump_·_ZOO-684580?style=flat)

**Contents:** [Overview](#project-overview) · [Dataset](#dataset) · [Workflow](#project-workflow) · [Structure](#repository-structure) · [Notebooks](#notebook-index) · [Requirements](#environment-and-requirements) · [How to Run](#running-the-baseline) · [Why RF & SVM](#why-rf-and-svm) · [Methodology](#methodology-and-evaluation) · [Results](#experimental-results) · [Reproducibility](#reproducibility-and-scope) · [Citation](#citation)

<a name="project-overview"></a>

![Project Overview](assets/soft-mauve-project-overview.svg)

This graduation project studies how robust machine-learning intrusion detection systems (IDS) are in IoT environments when an attacker applies **evasion attacks**, small changes to the input that make the model misclassify it.

Each classifier is first trained and evaluated on clean traffic (the baseline). Five evasion attacks are then applied one at a time, and finally they are **combined**: a record counts as fooled if *any* of the five attacks changes its prediction. This worst-case view shows how much weaker a model becomes when an attacker can choose the best attack for each record.

<a name="dataset"></a>

![Dataset](assets/soft-mauve-dataset.svg)

The experiments use the **[DataSense: CIC IIoT Dataset 2025](https://www.unb.ca/cic/datasets/iiot-dataset-2025.html)** published by the Canadian Institute for Cybersecurity (CIC), University of New Brunswick.

DataSense is a realistic Industrial IoT benchmark collected from a testbed of 40 interconnected devices (industrial sensors, network equipment, IoT and edge devices, and attacker machines). It covers benign traffic and attacks from seven categories.

| Property | Value used in this project |
| --- | --- |
| Source files | 937 JSON files (attack and benign) |
| Records after cleaning and de-duplication | 1,912,634 |
| Stratified sample | 5% per class → **95,632 records** |
| Train / test split | 70 / 30, stratified → 66,942 / 28,690 |
| Classes (8) | `benign` · `ddos` · `dos` · `recon` · `web` · `bruteforce` · `mitm` · `malware` |
| Features after encoding | 127 (MQTT and device fields, one-hot encoded and standardised) |

> The dataset is **not included** in this repository. Download it from the official CIC page above.

<a name="project-workflow"></a>

![Project Workflow](assets/soft-mauve-project-workflow.svg)

![Workflow: Data preparation → Baseline models → Individual experiments → Combined evaluation](assets/mauve-cyber-snake-workflow.svg)

<a name="repository-structure"></a>

![Repository Structure](assets/soft-mauve-repository-structure.svg)

![Repository structure: Data preparation, Baseline classification, Individual experiments, Combined experiments](assets/mauve-repository-structure-v3.svg)

```text
.
├── 01_Data_Preparation/
│   └── GP2_rebuild_sample.ipynb        # clean, sample (5%) and split (70/30) the dataset
├── 02_Baseline_Models/
│   ├── GP2_model_RF.ipynb              # Random Forest baseline
│   ├── GP2_model_DT.ipynb              # Decision Tree baseline
│   ├── GP2_model_SVM.ipynb             # Support Vector Machine (RBF) baseline
│   ├── GP2_model_LR.ipynb              # Logistic Regression baseline
│   └── GP2_model_NB.ipynb              # Gaussian Naive Bayes baseline
├── 03_Individual_Attacks/
│   ├── Random_Forest/                  # RF baseline + FGSM, MIM, JSMA, HopSkipJump, ZOO
│   └── SVM/                            # SVM baseline + FGSM, MIM, JSMA, HopSkipJump, ZOO
├── 04_Combined_Attacks/
│   ├── GP2_RF_combined_union.ipynb     # union of the five attacks on RF
│   └── GP2_SVM_combined_union.ipynb    # union of the five attacks on SVM
├── assets/                             # README artwork
└── README.md
```

<a name="notebook-index"></a>

![Notebook Index](assets/soft-mauve-notebook-index.svg)

### 🗂️ Data Preparation

[![prep notebook](assets/mauve-prep.svg)](01_Data_Preparation/GP2_rebuild_sample.ipynb)

Rebuilds the 5% stratified sample from the original zip files, verifies it with a SHA-256 hash and saves the fixed 70/30 split.

### 🧠 Baseline Models

[![rf notebook](assets/mauve-rf-baseline.svg)](02_Baseline_Models/GP2_model_RF.ipynb) [![dt notebook](assets/mauve-dt.svg)](02_Baseline_Models/GP2_model_DT.ipynb) [![svm notebook](assets/mauve-svm-baseline.svg)](02_Baseline_Models/GP2_model_SVM.ipynb) [![lr notebook](assets/mauve-lr.svg)](02_Baseline_Models/GP2_model_LR.ipynb) [![nb notebook](assets/mauve-nb.svg)](02_Baseline_Models/GP2_model_NB.ipynb)

Five classifiers are trained on the same split. Random Forest and SVM are then used as the attack targets (see [why](#why-rf-and-svm)).

### 🔬 Experiment Matrix

| Attack | 🌲 Random Forest | 🧠 SVM |
| --- | --- | --- |
| FGSM | [![rf notebook](assets/mauve-rf.svg)](03_Individual_Attacks/Random_Forest/GP2_RF_FGSM.ipynb) | [![svm notebook](assets/mauve-svm.svg)](03_Individual_Attacks/SVM/GP2_SVM_FGSM.ipynb) |
| MIM | [![rf notebook](assets/mauve-rf.svg)](03_Individual_Attacks/Random_Forest/GP2_RF_MIM.ipynb) | [![svm notebook](assets/mauve-svm.svg)](03_Individual_Attacks/SVM/GP2_SVM_MIM.ipynb) |
| JSMA | [![rf notebook](assets/mauve-rf.svg)](03_Individual_Attacks/Random_Forest/GP2_RF_JSMA.ipynb) | [![svm notebook](assets/mauve-svm.svg)](03_Individual_Attacks/SVM/GP2_SVM_JSMA.ipynb) |
| HopSkipJump | [![rf notebook](assets/mauve-rf.svg)](03_Individual_Attacks/Random_Forest/GP2_RF_HopSkipJump.ipynb) | [![svm notebook](assets/mauve-svm.svg)](03_Individual_Attacks/SVM/GP2_SVM_HopSkipJump.ipynb) |
| ZOO | [![rf notebook](assets/mauve-rf.svg)](03_Individual_Attacks/Random_Forest/GP2_RF_ZOO.ipynb) | [![svm notebook](assets/mauve-svm.svg)](03_Individual_Attacks/SVM/GP2_SVM_ZOO.ipynb) |

### 📊 Combined Experiments

[![union-rf notebook](assets/mauve-union-rf.svg)](04_Combined_Attacks/GP2_RF_combined_union.ipynb) [![union-svm notebook](assets/mauve-union-svm.svg)](04_Combined_Attacks/GP2_SVM_combined_union.ipynb)

<a name="environment-and-requirements"></a>

![Environment and Requirements](assets/soft-mauve-environment-and-requirements.svg)

All notebooks run in **Google Colab** with Google Drive mounted. Main libraries:

| Library | Used for |
| --- | --- |
| `pandas`, `numpy` | data loading and feature preparation |
| `scikit-learn` | RF, SVM, LR, NB, encoding, scaling, metrics |
| `tensorflow` / Keras | surrogate network for FGSM |
| `adversarial-robustness-toolbox` (ART) | HopSkipJump and ZOO |
| `joblib` | saving and loading trained models |

```bash
pip install pandas numpy scikit-learn tensorflow adversarial-robustness-toolbox joblib
```

<a name="running-the-baseline"></a>

![Running the Baseline](assets/soft-mauve-running-the-baseline.svg)

1. Download the CIC IIoT 2025 archives and place them in `MyDrive` on Google Drive.
2. Run `01_Data_Preparation/GP2_rebuild_sample.ipynb`. It writes the sample and split to `GP2 Workspace/sample_data`.
3. Run the baseline notebooks. Each one verifies the sample hash, trains the model and saves `<MODEL>_baseline.joblib` and `baseline_results.csv` to `GP2 Workspace/model_results`.

<a name="running-the-attack-experiments"></a>

![Running the Attack Experiments](assets/soft-mauve-running-the-attack-experiments.svg)

1. Run the RF and SVM baseline notebooks first. They save the trained model that the attack notebooks load.
2. Run the remaining attack notebooks for each model. Each saves its per-record predictions.
3. Run the two notebooks in `04_Combined_Attacks/` to build the combined (union) result.

<a name="why-rf-and-svm"></a>

### Why Random Forest and SVM?

All five baselines were trained on the same split, then two were chosen as attack targets:

- **Random Forest** is the strongest baseline (94.55% test accuracy). Attacking the best detector shows how much a well-performing IDS can lose. Decision Tree scored almost the same (94.37%), but it belongs to the same tree family, so attacking it would add little new information.
- **SVM (RBF kernel)** is the strongest model from a different family (72.09%, ahead of Logistic Regression at 65.32% and Naive Bayes at 32.35%). It separates classes with a kernel margin instead of tree splits, so comparing it with Random Forest shows how the model type affects robustness.

<a name="methodology-and-evaluation"></a>

![Methodology and Evaluation](assets/soft-mauve-methodology-and-evaluation.svg)

| Attack | Type | Setting in this project |
| --- | --- | --- |
| **FGSM** | Gradient-based, transfer | Gradients from a Keras surrogate network, ε = 0.1 on the numeric MQTT features |
| **MIM** | Gradient-based, iterative with momentum | Gradients estimated by finite differences on predicted probabilities, ε = 0.3, 10 steps |
| **JSMA** | Saliency-map based | Changes the most influential features, θ = 1.0, γ = 0.10 |
| **HopSkipJump** | Decision-based black-box | ART, uses predicted labels only |
| **ZOO** | Score-based black-box | ART, estimates gradients from model queries |
| **Combined (Union)** | Worst case of all five | A record is fooled if **any** attack flips it |

Every attack is evaluated on the same fixed subset of **300 test records**. Reported metrics: Accuracy, Precision, Recall, F1-score (weighted), and **attack success rate** (share of correctly classified records that the attack flipped).

![Accuracy](https://img.shields.io/badge/Accuracy-684580?style=flat) ![Precision](https://img.shields.io/badge/Precision-684580?style=flat) ![Recall](https://img.shields.io/badge/Recall-684580?style=flat) ![F1-score](https://img.shields.io/badge/F1--score-684580?style=flat) ![Success rate](https://img.shields.io/badge/Attack_success_rate-684580?style=flat)

<a name="experimental-results"></a>

![Experimental Results](assets/soft-mauve-experimental-results.svg)

**Baseline (clean test set, 28,690 records)**

| Model | Accuracy | Precision | Recall | F1-score |
| --- | --- | --- | --- | --- |
| Random Forest | 94.55% | 94.50% | 94.55% | 94.47% |
| SVM (RBF) | 72.09% | 64.79% | 72.09% | 63.23% |
| Decision Tree | 94.37% | 94.34% | 94.37% | 94.30% |
| Logistic Regression | 65.32% | 61.83% | 65.32% | 56.72% |
| Naive Bayes | 32.35% | 59.99% | 32.35% | 36.36% |

**Attack success rate (300-record subset)**

| Attack | Random Forest | SVM |
| --- | --- | --- |
| FGSM | 40.83% | 6.82% |
| MIM | 73.01% | 22.73% |
| JSMA | 73.70% | 68.64% |
| HopSkipJump | 100.00% | 10.00% |
| ZOO | 93.08% | 43.18% |
| **Combined (Union)** | **100.00%** | **79.09%** |

![Combined accuracy comparison: RF 96.33% to 0.00%; SVM 73.33% to 15.33%](assets/mauve-combined-results.svg)

Combining the attacks drops Random Forest accuracy from 96.33% to 0.00% and SVM accuracy from 73.33% to 15.33%. For SVM, the union is 10.45 points stronger than the best single attack (JSMA).

*Source: saved outputs of the notebooks in this repository.*

<a name="reproducibility-and-scope"></a>

![Reproducibility and Scope](assets/soft-mauve-reproducibility-and-scope.svg)

- Fixed random seed **42** for sampling, splitting, models and the 300-record attack subset.
- The sample is checked against a fixed SHA-256 hash before every experiment.
- Encoding and scaling are fitted on the training data only.
- Notebook code and saved outputs are kept as they were run.

<a name="citation"></a>

![Citation](assets/soft-mauve-citation.svg)

If you use the dataset, please cite its authors:

> A. Firouzi, S. Dadkhah, S. A. Maret, and A. A. Ghorbani, "DataSense: A Real-Time Sensor-Based Benchmark Dataset for Attack Analysis in IIoT with Multi-Objective Feature Selection," *Electronics*, vol. 14, p. 4095, 2025.

![Graduation Project II · AI Robustness · IoT Security](assets/soft-mauve-footer.svg)
