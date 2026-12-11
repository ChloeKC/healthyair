# HealthyAir — Air Quality Category Prediction

**HealthyAir** is a data engineering and machine-learning project that uses historical environmental measurements to classify air quality and predict the air-quality category one hour ahead. It is built around a time-aware workflow, reproducible preprocessing, chronological data partitions, feature engineering, model comparison, and experiment tracking.

 **Project question:** Given measurements available now and historical context, what air-quality category is likely to be observed in the next hour?

## Project status

The project has progressed from data preparation into model development and experiment tracking.

| Stage | Status |
|---|---|
| Raw dataset acquisition and storage | Implemented |
| Data exploration and quality assessment | Implemented |
| Cleaning and timestamp handling | Implemented |
| Chronological train/evaluation/test partitions | Implemented |
| Next-hour target creation | Implemented |
| Historical and time-based feature engineering | Implemented |
| Baseline and model comparison | Implemented (Dummy, Logistic Regression, Random Forest) |
| Time-series cross-validation | Implemented using 8 folds and a one-observation gap |
| Random Forest hyperparameter search | In progress |
| MLflow experiment tracking | Configured locally |
| Final test-set evaluation | Reserved for final model selection and reporting |

## Prediction task

HealthyAir creates a classification target for the **following hour**. The model uses information available at the prediction time, including environmental measurements, historical measurements, and time-related features. The target classes are:

- `GOOD`
- `MODERATE`
- `POOR`

Concept:

```text
Measurements available at 12:00
        │
        ├── Current pollutant/sensor readings
        ├── Historical measurements (lags and rolling features)
        └── Time-related features
        │
        ▼
   Classification model
        │
        ▼
Predicted air-quality category for 13:00
        GOOD / MODERATE / POOR
```

## Dataset

The project uses the **UCI Air Quality (AirQualityUCI) dataset**, containing hourly air-quality and meteorological measurements from an urban monitoring location in Italy, collected in 2004–2005.

- Original repository: [UCI Machine Learning Repository — Air Quality](https://archive.ics.uci.edu/dataset/387/air+quality)
- Dataset mirror: [Kaggle — UCI Air Quality Dataset](https://www.kaggle.com/datasets/dakshbhalala/uci-air-quality-dataset/data)

The dataset represents one monitoring location and a historical period. Consequently, its patterns may not generalise to other locations, sensor configurations, seasons, or present-day conditions.

### Data quality and cleaning

The workflow includes timestamp parsing and validation, checks for missingness and data quality, handling the dataset's `-200` missing-value sentinel, removal of unusable columns, and retention of missing values where appropriate for downstream modelling. Missing predictor values are handled within the modelling pipeline rather than by fitting imputation on the complete dataset.

## Pipeline and workflow

The notebooks are designed to document the stages of the workflow:

```text
Raw data
   │
   ▼
Data exploration, validation and quality checks
   │
   ▼
Cleaning and transformation
   │
   ▼
Next-hour target creation
   │
   ▼
Chronological train / evaluation / test split
   │
   ▼
Feature engineering (historical lags, rolling stats, time features)
   │
   ▼
Model training and cross-validation
   │
   ▼
Model comparison and tuning
   │
   ▼
Final evaluation on test split
```

### Chronological data partitions

The data is partitioned in chronological order rather than randomly. The held-out evaluation and test periods are later in time than the training period, to reflect predicting future observations from past data.

Current split sizes:

| Split | Observation | Start time | End time |
|---|---:|---|---|
| Train | 5,398 | 2004-03-10 18:00 | 2004-12-21 17:00 |
| Evaluation | 1,156 | 2004-12-21 19:00 | 2005-02-14 03:00 |
| Test | 1,158 | 2005-02-14 05:00 | 2005-04-04 13:00 |

The next-hour target is aligned with its target timestamp, and observations whose target would cross a partition boundary are excluded from the relevant split. Partition  and target-boundary checks have been performed.

### Cross-validation

Model selection uses TimeSeriesSplit with 8 folds and `gap=1` on the training partition. This preserves chronological ordering and leaves a gap between training and validation portions of each fold. Cross-validation is conducted on the training period; the evaluation split is used for model comparison after training, and the test partition remains unused for final evaluation.

## Feature engineering

The engineered predictors include:

- Current sensor, pollutant and environmental measurements.
- Historical lags (including previous one- and two-hour measurements).
- Rolling statistics using preceding observations (i.e, three-hour rolling mean).
- Time features such as hour, day of week, month, day of year, and weekend.

Rolling and lag features are based on historical information. Missing feature values are retained and imputed within the model pipeline. The highly incomplete `NMHC(GT)` feature is excluded from modelling. Target and timestamp metadata are not used as predictors.

## Models

The current model comparison includes:

| Model | Purpose |
|---|---|
| Dummy Classifier (most frequent) | Baseline for comparison |
| Logistic Regression | Linear classification baseline with scaling and class weighting |
| Random Forest | Non-linear model with class weighting |

Preprocessing is kept inside Scikit-learn pipelines to ensure that imputation (and scaling where required) is fitted on training data within each validation fold. Class weighting is used to help address class imbalance, particularly the small proportion of `POOR` observations in the training split.

### Random Forest tuning

Random Forest hyperparameter tuning is performed using training-only cross-validation with a small grid of settings including:

- Number of trees (`n_estimators`)
- Maximum tree depth (`max_depth`)
- Minimum samples per leaf (`min_samples_leaf`)

The configuration is selected using **mean cross-validation Macro F1**, rather than accuracy alone, to account for the class imbalance.

### Reproducibility

A fixed seed, `RANDOM_STATE = 42`, is used for stochastic model components where applicable. Chronological partitions and `TimeSeriesSplit` do not require a random seed.

## Reproducibility

```
- Python version.
- Package versions.
- Random seeds.
- Dataset source and version.
- Chronological split boundaries.
- Feature columns and preprocessing.
- Model parameters.
- Git commit.
- MLflow tracking configuration.
```

```
numpy
pandas
scipy
pyarrow
matplotlib
seaborn
scikit-learn
joblib
mlflow
skops
google-cloud-storage
gcsfs
python-dotenv
jupyterlab
ipykernel
```

## Model comparison — current cross-validation results

The following results are from the current eight-fold time-series cross-validation on the training split, before final tuned-model verification.

| Model | CV Accuracy | CV Macro F1  | CV Macro Precision | CV Macro Recall |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.821 ± 0.050 | 0.648 ± 0.086 | 0.642 | 0.745 |
| Random Forest | 0.837 ± 0.032 | 0.644 ± 0.109 | 0.632 | 0.683 |
| Dummy (most frequent) | 0.511 ± 0.129 | 0.235 ± 0.043 | 0.179 | 0.354 |

Accuracy alone can conceal poor performance on minority classes (POOR). Macro-averaged metrics give each category equal weight, making Macro F1 a useful model-selection metric for this three-class, imbalanced task. These are CV results, not final test results.

## Experiment tracking with MLflow

MLflow is used to track modelling experiments, parameters, metrics, and model artefacts. Experiment runs can be compared through the MLflow UI.

For local tracking, start the MLflow server from the project environment and point it at the same tracking database URI used by the notebook. The database location is environment-specific and not committed as a personal absolute path.

```bash
mlflow server \
  --backend-store-uri sqlite:///mlflow.db \
  --host 127.0.0.1 \
  --port 5000
```

Then open [http://127.0.0.1:5000](http://127.0.0.1:5000) in a browser. If your notebook uses a different SQLite file or path, use that exact URI in the server command so the UI displays the same experiments.

## Repository structure

```text
healthyair/
├── data/
│   ├── raw/                 # Original dataset
│   ├── processed/            # Cleaned data and chronological partitions
│   └── features/             # Engineered model-ready features
├── notebooks/
│   ├── data_exploration.ipynb
│   ├── data_cleaning.ipynb
│   ├── data_storage_gcs.ipynb
│   ├── feature_engineering.ipynb
│   └── model_training*.ipynb
├── src/                      # Reusable Python modules for pipeline stages
├── tests/                     # Tests
├── reports/                    # Project reports, figures, references
├── environment.yml              # Conda environment specification
├── requirements.txt              # pip dependencies
├── .env.example                 # Configuration template (no credentials)
└── README.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/ChloeKC/healthyair.git
cd healthyair
```

Alternatively, download the repository as a ZIP from GitHub.

### 2. Create and activate Python virtual environment

**Windows Shell**

```bash
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS / WSL**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch JupyterLab

```bash
jupyter lab
```

## Running the project

### Local workflow

The notebooks provide the main documented workflow. Run them in sequence, using the locally available dataset and outputs where provided:

1. `data_exploration.ipynb` — inspect the dataset and understand its structure and quality.
2. `data_cleaning.ipynb` — parse timestamps, clean data, and perform data-quality checks.
3. `data_storage_gcs.ipynb` — create the next-hour target and chronological partitions; optionally use GCS storage.
4. `feature_engineering.ipynb` — generate historical and time-based predictors and align them with the data partitions.
5. `model_training.ipynb` — train and compare models, run time-series CV and tune model parameters.

Notebook names and execution order should be checked against the current repository as it evolves.

## Optional Google Cloud Storage (GCS)

GCS supports storing the raw dataset and processed outputs separately from local working files. Cloud usage is optional for the local workflow.

1. Create or select a Google Cloud project and a Cloud Storage bucket.
2. Copy the environment template:

   ```bash
   cp .env.example .env
   ```
3. Set your own project and bucket configuration in `.env` (do not commit secrets):

   ```dotenv
   PROJECT_ID=your-project-id
   BUCKET_NAME=your-bucket-name
   LOCATION=EU
   ```
4. Install and configure the Google Cloud CLI if needed, then authenticate:

   ```bash
   gcloud auth login
   gcloud auth application-default login
   gcloud config set project YOUR_PROJECT_ID
   gcloud services enable storage.googleapis.com
   ```
5. Run the GCS-enabled notebook or pipeline entry point supported by your checkout.

## Data storage layout

A suggested bucket layout separates the immutable raw file from versioned processing outputs:

```text
gs://YOUR_BUCKET/
├── raw/
│   └── uci-air-quality/
│       └── v1/
│           └── AirQualityUCI.csv
└── processed/
    └── v1/
        ├── cleaned data
        ├── chronological splits
        └── engineered features
```

The exact object names depend on the configuration used by the current pipeline.

## Dependencies and tools

- Python
- JupyterLab / IPykernel
- NumPy, Pandas, SciPy
- Matplotlib
- Scikit-learn
- MLflow
- Google Cloud Storage client libraries / `gcsfs` (for cloud mode)
- Google Cloud CLI (for GCS authentication)

The repository provides `requirements.txt` for pip and `environment.yml` for Conda-based setup. Use the environment definitions as the source of truth for exact package versions.


## Limitations and responsible use

- **Single monitoring location:** Data is from one urban location in Italy; models may not generalise to other locations.
- **Historical data:** Measurements from 2004–2005 do not represent current air quality or sensor technology.
- **Class imbalance:** `POOR` observations are relatively rare in the training data, which complicates classification.
- **Sensor and missing-data limitations:** Missing or imperfect sensor readings may affect feature quality and model predictions.
- **Prediction horizon:** This is a one-hour-ahead classification experiment, not a validated operational forecasting service.
- **Not a health or regulatory instrument:** Outputs should not be used as a substitute for official monitoring, public-health guidance, or regulatory measurements.

## Reproducibility and version control

To help reproduce the workflow:

- Use the dependency files (`requirements.txt` or `environment.yml`) to set up the environment.
- Keep the raw data unchanged and separate from cleaned data and derived features.
- Run preprocessing and feature engineering in the documented order.
- Preserve the chronological partitioning and training-only cross-validation design.
- Use the fixed random seed where stochastic model components are used.
- Track model parameters, metrics, and artefacts in MLflow.
- Do not use the test partition during model selection or tuning.

Typical Git workflow:

```bash
git status
git add README.md
git commit -m "Update HealthyAir project documentation"
git push
```

## Acknowledgements

Dataset: [UCI Machine Learning Repository — Air Quality](https://archive.ics.uci.edu/dataset/387/air+quality).
