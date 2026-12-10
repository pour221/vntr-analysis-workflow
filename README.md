![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-ML-blue)
![Optuna](https://img.shields.io/badge/Optuna-Optimization-blue)
![Research](https://img.shields.io/badge/type-Research-purple)

# VNTR analysis workflow

## Overview

> This repository contains the Python code related to the article **Systematic evaluation of VNTR loci as predictive features for *Yersinia pestis* strains in machine learning approaches**.

The study investigates the discriminatory power of variable number tandem repeat (VNTR) in *Yersinia pestis* using machine learning approaches for three classification tasks:

- Source of isolation
- Biovar
- Phylogenetic lineage

## Input data format

The input dataset contains VNTR profiles represented by repeat copy numbers at individual loci, together with the corresponding classification labels. 
VNTR profiles were generated using vntrprofiler.

Each row represents an isolate, and each VNTR locus is represented by a separate column.

An illustrative example of the input dataset is provided below:

| Isolate | VNTR_1 | VNTR_2 | VNTR_3 | VNTR_4 | host | biovar | phyloline |
|---|---:|---:|---:|---:|---|---|---|
| Isolate_001 | 4 | 7 | 3 | 12 | Host_A | 1 | Lineage_A |
| Isolate_002 | 5 | 7 | 3 | 10 | Host_B | 2 | Lineage_B |
| Isolate_003 | 4 | 9 | 2 | 12 | Host_A | 1 | Lineage_A |
| Isolate_004 | 6 | 7 | 4 | 11 | Host_C | 3 | Lineage_C |

## Analysis workflow

The Jupyter notebook includes:

- Exploratory data analysis and visualization of VNTR profiles.
- Data preprocessing and stratified group-based splitting.
- Hyperparameter optimization of Logistic Regression, Random Forest, and XGBoost using Optuna.
- Model evaluation using held-out datasets and repeated stratified grouped cross-validation.
- Random-label baseline analysis.
- Pairwise classification.
- Consensus-based identification of informative VNTR loci.

## Repository structure

- `analysis.ipynb` — complete analysis workflow.
- `requirements.txt` — Python dependencies required to reproduce the analysis.
- `README.md` - current file 

## Installation and usage

0. Install the required Python packages:

```bash
pip install -r requirements.txt
```

1. Configure analysis parametrs:

```python
n_cpus = 22
RANDOM_STATE = 42

N_SPLITS = 5
N_TRIALS = 100
TEST_SIZE = 0.2
N_JOBS_CV = 10
N_JOBS_MODEL = 10 
```

2. Specify path to table with VNTR profiles in notebook:

```python
data = pd.read_csv('dataset.csv', index_col=0)
```

3. Run all cells

Random seeds are fixed to increase reproducibility.

## Citation
> Full citation details and DOI will be added upon publication.

**Systematic evaluation of VNTR loci as predictive features for *Yersinia pestis* strains in machine learning approaches**


