# Clock Surrogacy

## 1. Overview
This repository contains the code and analyses associated with the article "The mortality advantage of transcriptomic clocks is smaller than reported".

The project investigates the predictive performance of transcriptomic aging clocks from *Tyshkovskiy et al.*, focusing on their ability to capture the effects of interventions on lifespan. In particular, it evaluates the generalizability of published mortality and chronological age clocks under different validation strategies, including Leave-One-Dataset-Out (LODO) and Leave-One-Intervention-Out (LOIO) validation.

The repository includes the data processing procedures, model training and validation pipelines, statistical analyses, and scripts used to generate the figures and results presented in the article.

The code is organized into the following main directories:

- `data/`: Curated datasets and metadata required for the analyses.
- `experiments/`: Statistical and supplementary analyses.
- `src/`: Clock replication, model training, hyperparameter tuning, validation pipelines and result generation.
- `results/`: Generated results and intermediate outputs.

## 2. Repository Structure

```text
clock_surrogacy/
├── data/
│   ├── curated/
│   │   ├── interventions_families_components.csv
│   │   └── table_zenodo_mpd_id.csv
│   └── raw/                  # Not tracked by Git
│
├── experiments/
│   ├── LODO_LOIO/
│   │   ├── R_LODO_LODO_chronoage.Rmd
│   │   ├── R_LODO_LOIO_mortality.Rmd
│   │   ├── R_LODO_chronoage_LOIO_mortality.Rmd
│   │   ├── R_LODO_mortality_control_LOIO.Rmd
│   │   └── R_every_model.Rmd
│   │
│   ├── interventions_families_components/
│   │   └── interventions_families_components.Rmd
│   │
│   ├── model_results/
│   │   └── model_results_chronoage_vs_mortality.Rmd
│   │
│   ├── power/
│   │   ├── power.Rmd
│   │   ├── power_corr_models.Rmd
│   │   └── power_lodo_loio.Rmd
│   │
│   ├── preprocessing/
│   │   ├── metadata_preprocessing.Rmd
│   │   └── metadata_preprocessing_full.Rmd
│   │
│   ├── replication/
│   │   └── tAge_replication.Rmd
│   │
│   ├── results_comparison_figure/
│   │   └── results_comparison_figure.Rmd
│   │
│   └── verify_ridge/
│       ├── verify_ridge.py
│       └── verify_ridge_values.Rmd
│
├── results/
│
├── src/
│   ├── clocks/
│   │   ├── __init__.py
│   │   ├── hyperparameter_tuning.py
│   │   ├── lodo.py
│   │   ├── lodo_mortality_control.py
│   │   ├── loio.py
│   │   ├── model_training.py
│   │   ├── tage.py
│   │   └── training_data.py
│   │
│   └── pipelines/
│       ├── pipeline_LODO.py
│       ├── pipeline_LODO_chronoage.py
│       ├── pipeline_LODO_control.py
│       ├── pipeline_LOIO.py
│       ├── pipeline_tage.py
│       ├── pipeline_tage_LODO_mortality_control.py
│       ├── pipeline_tage_chronoage.py
│       ├── pipeline_tuning_chronoage_LODO.py
│       ├── pipeline_tuning_mortality_LODO.py
│       └── pipeline_tuning_mortality_LOIO.py
│
├── README.md
└── requirements.txt
```

## 3. Reproducibility

### 3.1. Computational Environment

The analyses were performed using Python and R. The specific versions used are:


**Python**: 3.14.0

**R**: 4.6.0

**Python packages**
```text
scikit-learn              1.8.0
pandas                    2.3.3
numpy                     2.3.5
statsmodels               0.14.6
```
**R libraries**
```text
here                      1.0.2
stringr                   1.6.0
boot                      1.3-32
dplyr                     1.2.1
reticulate                1.47.0
tAge                      1.5.0
ggplot2                   4.0.5
readxl                    1.6.0
MASS                      7.3-66
Biobase                   2.72.0
showtext                  0.9-8
```

### 3.2. Installation

Clone the repository:

```bash
git clone https://github.com/joaoalvess2116/clock_surrogacy.git
cd clock_surrogacy
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment.

Windows:

```bash
.venv\Scripts\activate
```

Linux:

```bash
source .venv/bin/activate
```

Install the Python dependencies:

```bash
python -m pip install -r requirements.txt
```

### 3.3. Data Availability

The repository includes curated datasets and metadata required for the analyses in data/.

Curated datasets can be found in `data/curated/` and include `interventions_families_components.csv` and `table_zenodo_mpd_id.csv`.

Raw datasets are not included in the repository. They must be obtained separately and placed in `data/raw/`. To replicate this study, the necessary datasets are `Data_annotation_absolute_rodents.xlsx` and `Expression_data_absolute_rodents_Scaled.csv`, which can be downloaded from https://doi.org/10.5281/zenodo.22166800.

To replicate the original study, the original files containing the models are needed. These are `EN_Chronoage_Mouse_Multitissue_scaleddiff.pkl`,`EN_Chronoage_Rodents_Liver_scaleddiff.pkl`, `EN_Chronoage_Rodents_Multitissue_scaleddiff.pkl`, `EN_Mortality_Mouse_Multitissue_scaled diff.pkl`, `EN_Mortality_Rodents_Liver_scaleddiff.pkl` and `EN_Mortality_Rodents_Multitissue_scaled diff.pkl`, also found in https://doi.org/10.5281/zenodo.22166800.

### 3.4. Reproducing the Analyses

The analyses are organized into Python pipelines and R Markdown notebooks.

The Python modules in `src/` implement the model training, hyperparameter tuning, and validation procedures. The notebooks, statistical and supplementary analyses are located in `experiments/`.

The complete execution order, script descriptions, and dependencies between analysis steps are provided in Section 5.

## 4. Scripts and Notebooks

This section describes the purpose of the scripts and notebooks included in the repository.

### 4.1. Source Code

The Python source code is divided into two main components: `src/clocks/`, which contains the core functions used throughout the analyses, and `src/pipelines/`, which contains the executable scripts that combine these functions into specific workflows and should be run with `PYTHONPATH=src`.

**Core Modules (`src/clocks/`)**

`hyperparameter_tuning.py`: Implements the hyperparameter tuning procedures.

`model_training.py`: Contains the functions used to train the transcriptomic clock models.

`training_data.py`: Handles the preparation of training data.

`tage.py`: Implements the procedures associated with tAge prediction.

`lodo.py`: Contains the functions required for LODO validation.

`loio.py`: Contains the functions required for LOIO validation.

`lodo_mortality_control.py`: Implements the functions used in the LODO mortality control experiment.

`__init__.py`: Initializes the clocks Python package.

**Pipelines (`src/pipelines/`)**

`pipeline_tuning_chronoage_LODO.py`: Hyperparameter tuning for the chronological age clock under LODO validation.

`pipeline_tuning_mortality_LODO.py`: Hyperparameter tuning for the mortality clock under LODO validation.

`pipeline_tuning_mortality_LOIO.py`: Hyperparameter tuning for the mortality clock under LOIO validation.

`pipeline_tage.py`: Mortality clock replication pipeline.

`pipeline_tage_chronoage.py`: Chronological age clock replication pipeline.

`pipeline_LODO.py`: Mortality clock training and prediction under LODO validation.

`pipeline_LODO_chronoage.py`: Chronological age clock training and prediction under LODO validation.

`pipeline_LOIO.py`: Mortality clock training and prediction under LOIO validation.

`pipeline_LODO_control.py`: Pipeline for the LODO control experiment.

`pipeline_tage_LODO_mortality_control.py`: Mortality prediction pipeline for the LODO control experiment.

### 4.2. Experiments

The `experiments/` directory contains the R Markdown notebooks and supplementary Python scripts used for data preprocessing, statistical analyses, model comparisons, replication, and figure generation.

**LODO and LOIO Analyses (`experiments/LODO_LOIO/`)**

`R_LODO_LODO_chronoage.Rmd`: Analysis of mortality and chronological clock performance under LODO validation.

`R_LODO_LOIO_mortality.Rmd`: Comparison of mortality clock performance under LODO and LOIO validation.

`R_LODO_chronoage_LOIO_mortality.Rmd`: Comparison of chronological age and mortality clocks across validation settings.

`R_LODO_mortality_control_LOIO.Rmd`: Analysis of the LODO mortality control experiment and its comparison with LOIO validation.

`R_every_model.Rmd`: Consolidated analysis of the results from the different models.
  
**Intervention Classification (`experiments/interventions_families_components/`)**

`interventions_families_components.Rmd`: Processes intervention metadata and classifies interventions into families and components.

**Model Comparison (`experiments/model_results/`)**

`model_results_chronoage_vs_mortality.Rmd`: Compares the results obtained with chronological age and mortality clocks.

**Statistical Power Simulations (`experiments/power/`)**

`power.Rmd`: Evaluates statistical power under different simulated correlation scenarios.

`power_corr_models.Rmd`: Evaluates statistical power using the observed correlation between the chronological age and mortality clocks.

`power_lodo_loio.Rmd`: Evaluates statistical power for comparisons between LODO and LOIO validation.

**Data Preprocessing (`experiments/preprocessing/`)**

`metadata_preprocessing.Rmd`: Preprocesses metadata restricted to ITP samples.

`metadata_preprocessing_full.Rmd`: Preprocesses the complete metadata dataset, including the GSE149029 control lifespan correction.

**Replication (`experiments/replication/`)**

`tAge_replication.Rmd`: Replicates the published $\Delta$tAge analyses using the available transcriptomic data.

**Results Visualization (`experiments/results_comparison_figure/`)**

`results_comparison_figure.Rmd`: Generates the comparison figure presenting the main results of the study.

**Ridge Verification (`experiments/verify_ridge/`)**

`verify_ridge.py`: Performs the computational verification of elastic net and Ridge predictions.

`verify_ridge_values.Rmd`: Analyzes and compares the prediction values obtained with elastic net and Ridge models.


## 5. Workflow

The following steps describe the recommended execution order for reproducing the analyses. Each step specifies the required inputs and the expected outputs.

### 5.1. Data Preparation

**Step 1 — Metadata preprocessing**

Run:

`experiments/preprocessing/metadata_preprocessing_full.Rmd` and `experiments/preprocessing/metadata_preprocessing.Rmd`

*Input*

`data/raw/Data_annotation_absolute_rodents.xlsx` and `data/curated/table_zenodo_mpd_id.csv`

*Output*

`results/table_Zenodo_full.csv`
`results/table_Zenodo_complete.csv`

**Step 2 — Intervention classification**

Run:

`experiments/interventions_families_components/interventions_families_components.Rmd`

*Input*

`data/curated/interventions_families_components.csv`

*Output*

`results/table_Zenodo_complete.csv`

### 5.2. Model Training and Validation

**Step 3 — Hyperparameter tuning**

Run:

`src/pipelines/pipeline_tuning_chronoage_LODO.py`

`src/pipelines/pipeline_tuning_mortality_LODO.py`

`src/pipelines/pipeline_tuning_mortality_LOIO.py`

*Input*

`data/raw/Expression_data_absolute_rodents_Scaled.csv`

`results/table_Zenodo_complete.csv`

*Output*

`results/hyperparameters_chronoage_LODO.csv`

`results/hyperparameters_mortality_LODO.csv`

`results/hyperparameters_mortality_LOIO.csv`

**Step 4 — Model training**

Run:

`src/pipelines/pipeline_LODO.py`

`src/pipelines/pipeline_LOIO.py`

`src/pipelines/pipeline_LODO_chronoage.py`

`src/pipelines/pipeline_LODO_control.py`


*Input*

`data/raw/Expression_data_absolute_rodents_Scaled.csv`

`results/table_Zenodo_complete.csv`

`results/hyperparameters_chronoage_LODO.csv`

`results/hyperparameters_mortality_LODO.csv`

`results/hyperparameters_mortality_LOIO.csv`

*Output* 

`results/predictions_age_LODO.csv`

`results/predictions_mortality_LODO.csv`

`results/predictions_mortality_LOIO.csv`

`results/predictions_mortality_LODO_control.csv`

### 5.3. Additional Experiments and Statistical Analyses

**Step 5 — Calculation of $\Delta$tAge and Lifespan Effect**

Run:

`src/pipelines/pipeline_tage.py`

`src/pipelines/pipeline_tage_chronoage.py`

`src/pipelines/pipeline_tage_LODO_mortality_control.py`

*Input*

`results/predictions_age_LODO.csv`

`results/predictions_mortality_LODO.csv`

`results/predictions_mortality_LOIO.csv`

`results/predictions_mortality_LODO_control.csv`

`results/table_Zenodo_complete.csv`

*Output*

`results/tage_LODO_chronoage.csv`

`results/tage_LODO.csv`

`results/tage_LOIO.csv`

`results/tage_LODO_mortality_control.csv`

`results/family_mean_LODO_chronoage.csv`

`results/family_mean_LODO.csv`

`results/family_mean_LOIO.csv`

`results/family_mean_LODO_mortality_control.csv`

**Step 6 — Statistical analyses**

Run:

`experiments/LODO_LOIO/R_LODO_LODO_chronoage.Rmd`

`experiments/LODO_LOIO/R_LODO_LOIO_mortality.Rmd`

`experiments/LODO_LOIO/R_LODO_chronoage_LOIO_mortality.Rmd`

`experiments/LODO_LOIO/R_LODO_mortality_control_LOIO.Rmd`

`experiments/LODO_LOIO/R_every_model.Rmd`

`experiments/model_results/model_results_chronoage_vs_mortality.Rmd`

*Input*

`results/tage_LODO_chronoage.csv`

`results/tage_LODO.csv`

`results/tage_LOIO.csv`

`results/tage_LODO_mortality_control.csv`

*Output*

`results/primary_result.csv`

`results/secondary_result.csv`

`results/correlation_results.csv`

`results/LODO_mortality_vs_chronoage_result.csv`

`results/LODO_mortality_control_vs_LOIO_result.csv`

`results/drug_effects.csv`

**Step 7 — Additional experiments**

The following analyses can be performed separately

Run:

`experiments/power/power.Rmd`

`experiments/power/power_corr_models.Rmd`

`experiments/power/power_lodo_loio.Rmd`

`experiments/replication/tAge_replication.Rmd`

`experiments/verify_ridge/verify_ridge.py`

`experiments/verify_ridge/verify_ridge_values.Rmd`

*Input*

`results/drug_effects.csv`

`data/raw/Expression_data_absolute_rodents_Scaled.csv`

`results/table_Zenodo_complete.csv`

`results/ridge_vs_elasticnet_LODO_mortality.csv`

`results/ridge_vs_elasticnet_LOIO_mortality.csv`

`results/ridge_vs_elasticnet_LODO_chronoage.csv`

*Output*

`results/power_results.csv`

`results/power_results_corr_models.csv`

`results/power_lodo_loio.csv`

`results/tAge_replication_results.csv`

`results/ridge_vs_elasticnet_LODO_mortality.csv`

`results/ridge_vs_elasticnet_LOIO_mortality.csv`

`results/ridge_vs_elasticnet_LODO_chronoage.csv`

`results/ridge_vs_elasticnet_values_lodo.csv`

`results/ridge_vs_elasticnet_values_loio.csv`

`results/ridge_vs_elasticnet_values_chronological.csv`

### 5.4. Figure Generation

**Step 8 — Results comparison figure**

To generate the comparison figure (Fig. 1) presented in the article.

Run:

`experiments/results_comparison_figure/results_comparison_figure.Rmd`

*Input*

`results/correlation_results.csv`

*Output*

`results/published_vs_study.pdf`