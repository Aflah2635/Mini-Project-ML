# Machine Learning Projects

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)

A collection of Python learning projects covering tabular regression, binary and multiclass classification, exploratory data analysis, and a local prediction application. There are **12 project folders and 12 notebooks**: 11 modelling notebooks and one EDA notebook. A separate diabetes Streamlit app lives inside the lung-cancer folder.

The collection demonstrates data inspection, cleaning, visualization, feature preparation, baseline modelling, and interpretation of saved results. Domains include advertising, vehicle pricing, salary and startup-profit estimation, loan approval, flowers, wine quality, passenger survival, and educational health-related classification.

## Contents

- [Project index](#project-index)
- [Recorded results](#recorded-results)
- [Combined technology stack](#combined-technology-stack)
- [Repository structure](#repository-structure)
- [Datasets and artifacts](#datasets-and-artifacts)
- [Machine learning concepts and data science skills](#machine-learning-concepts-and-data-science-skills)
- [Installation](#installation)
- [Running the projects](#running-the-projects)
- [Reproducibility and known limitations](#reproducibility-and-known-limitations)
- [Documentation scope and verification](#documentation-scope-and-verification)
- [Author information](#author-information)

## Project index

| Project name | Description | ML category | Algorithm | Technologies | Project link |
| --- | --- | --- | --- | --- | --- |
| Advertising Sales Prediction | Estimate product sales from TV, radio, and newspaper advertising budgets. The notebook combines exploratory plots with an ordinary least-squares regression baseline. | Supervised regression | Multiple linear regression | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](Advertising/README.md) |
| Used Car Price Prediction | Explore vehicle specifications and ownership details, engineer numerical and categorical features, and estimate used-car prices with linear regression. | Supervised regression | Multiple linear regression | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](Car-Price-Prediction/README.md) |
| Diabetes Outcome Classification | Classify the dataset's diabetes outcome from eight numerical measurements using scaled K-nearest neighbors (KNN). This is an educational classification experiment with stored holdout metrics. | Supervised binary classification | K-nearest neighbors (k=7) | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](Diabetic_prediction/README.md) |
| Heart Dataset Classification | Compare several classifiers for the dataset's binary heart-related target using 13 numerical or coded input attributes. KNN, Random Forest, and AdaBoost are fitted; Gradient Boosting and XGBoost are only instantiated. | Supervised binary classification | KNN, Random Forest, AdaBoost | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost (unfitted) | [Project](heart_patient/README.md) |
| Iris Flower Classification | Predict iris species from four flower measurements using standardization and a five-neighbor classifier. | Supervised multiclass classification | K-nearest neighbors (k=5) | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](Iris_classification/README.md) |
| Loan Approval Classification | Predict recorded loan approval status from applicant attributes with label encoding, training-set oversampling, and Bernoulli Naive Bayes. | Supervised binary classification | SMOTE + Bernoulli Naive Bayes | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, imbalanced-learn | [Project](Loan_approval_prediction/README.md) |
| Lung Classification Notebook and Diabetes Demo App | This folder contains two different workflows: a small lung-related KNN notebook and a Streamlit diabetes prediction app backed by MySQL. Their features, saved artifacts, and training histories are different. | Supervised binary classification; local app | KNN (lung k=5; separate diabetes k=5) | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](Lung_cancer_prediction/README.md) |
| Startup Profit Prediction | Estimate startup profit from research and development spending, administration spending, marketing spending, and state. The notebook demonstrates categorical encoding alongside a multiple linear regression model. | Supervised regression | Multiple linear regression | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](profit_analysis/README.md) |
| Salary Prediction from Experience | Fit a straight-line relationship between years of experience and salary, then inspect six held-out predictions and their absolute errors. | Supervised regression | Simple linear regression | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](salary_prediction/README.md) |
| Seaborn Exploratory Data Analysis Practice | Practice data inspection, categorical and numerical visualization, correlation analysis, and interquartile-range outlier filtering. There is no predictive model or training/test split. | Exploratory data analysis | Descriptive statistics; IQR filtering | Python, pandas, NumPy, Matplotlib, Seaborn | [Project](Seaborn-EDA-Practice/README.md) |
| Titanic Survival Classification | Explore passenger survival patterns, prepare a compact feature set, and classify the recorded survival outcome using scaled KNN. | Supervised binary classification | K-nearest neighbors (k=5) | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn | [Project](Titanic_survival_prediction/README.md) |
| Wine Quality Classification | Classify integer wine-quality scores using wine type and 11 physicochemical measurements. The notebook includes deduplication, clipping, scaling, KNN evaluation, and Joblib exports. | Supervised multiclass classification | K-nearest neighbors (k=5) | Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Joblib | [Project](Wine_quality_prediction/README.md) |
| Diabetes demo app (within lung folder) | Eight-input inference UI; records predictions in an existing MySQL database | Binary classification inference / application | Saved KNN (k=5), StandardScaler | Streamlit, scikit-learn, Pillow, PyMySQL, MySQL, python-dotenv, pickle | [App documentation](Lung_cancer_prediction/README.md#diabetes-app) |

## Recorded results

These are historical notebook outputs, not newly trained or independently reproduced scores. Cell references, complete recorded metrics, confusion matrices, and available classification reports appear in each project README. R² is a regression score, not classification accuracy.

| Project | Recorded results |
| --- | --- |
| [Advertising](Advertising/README.md#model-evaluation-and-results) | MAE: 1.2748262109549338; MAPE (fraction): 0.10880888971170635; MSE: 2.9077569102710896; RMSE: 1.7052146229349223; R²: 0.9059011844150826 |
| [Car-Price-Prediction](Car-Price-Prediction/README.md#model-evaluation-and-results) | MAE: 3.1540307087237927; MSE: 53.315980347269274; RMSE: 7.301779259007305; R²: 0.5667462986640094 |
| [Diabetic_prediction](Diabetic_prediction/README.md#model-evaluation-and-results) | Accuracy: 79.65% |
| [heart_patient](heart_patient/README.md#model-evaluation-and-results) | KNN accuracy: 88.29%; Random Forest accuracy: 99.02%; AdaBoost accuracy (%): 88.78048780487805 |
| [Iris_classification](Iris_classification/README.md#model-evaluation-and-results) | Accuracy: 100.00% |
| [Loan_approval_prediction](Loan_approval_prediction/README.md#model-evaluation-and-results) | Accuracy (fraction): 0.7642276422764228 |
| [Lung_cancer_prediction](Lung_cancer_prediction/README.md#model-evaluation-and-results) | Lung notebook accuracy: 100.0% |
| [profit_analysis](profit_analysis/README.md#model-evaluation-and-results) | R²: 0.8987266414319133 |
| [salary_prediction](salary_prediction/README.md#model-evaluation-and-results) | No aggregate metric; six prediction/error rows |
| [Seaborn-EDA-Practice](Seaborn-EDA-Practice/README.md#key-findings) | EDA only; no predictive evaluation |
| [Titanic_survival_prediction](Titanic_survival_prediction/README.md#model-evaluation-and-results) | Accuracy (%): 80.41958041958041 |
| [Wine_quality_prediction](Wine_quality_prediction/README.md#model-evaluation-and-results) | Accuracy: 51.28% |

The saved diabetes app model has no documented evaluation result. Its k=5 / 708-sample metadata differs from the separate diabetes notebook's k=7 / 537-row configuration. The lung notebook's 100% result covers four test examples. The heart dataset contains 717 raw duplicate rows, which limits interpretation of its 99.02% Random Forest accuracy.

## Combined technology stack

| Category | Technology | Verified role |
| --- | --- | --- |
| Programming languages | Python 3; SQL | Notebook/app logic; parameterized INSERT in app.py |
| Data analysis | pandas; NumPy | DataFrames, CSV input, statistics, transformations; NumPy is often imported only |
| Visualization | Matplotlib; Seaborn | Scatter, regression, bar, pie, histogram, box, violin, count, pair, joint, heatmap, and confusion-matrix plots |
| Machine learning | scikit-learn | Linear regression, KNN, Random Forest, AdaBoost, preprocessing, splitting, and metrics |
| Resampling | imbalanced-learn | SMOTE in loan classification |
| Additional ML library | XGBoost | Imported and instantiated in the heart notebook; not trained or evaluated |
| Development environments | Jupyter Notebook; Google Colab | Notebook kernels, saved outputs, Colab metadata and path conventions |
| Application framework | Streamlit | Local diabetes prediction interface; no hosted deployment is documented |
| Image handling | Pillow | Loads the diabetes illustration |
| Database / storage | MySQL; PyMySQL; local CSV files | Prediction-history inserts via PyMySQL; local tabular inputs; database schema absent |
| Configuration | python-dotenv; os | Environment-based database configuration |
| Serialization | pickle; Joblib | Diabetes app artifacts and lung export code; wine exports |
| Version control | Git | Existing repository metadata; this task makes no commit or push |

No deep-learning framework, neural-network implementation, clustering model, or dimensionality-reduction model was found. Gradient Boosting and XGBoost objects in the heart notebook are unfinished experiments. Descriptive EDA and IQR filtering are not trained unsupervised models.

## Repository structure

This tree reflects all project files after README creation. Git internals, virtual environments, caches, and sensitive configuration files are excluded. Names preserve the workspace spelling and capitalization.

```text
ML-Projects/
├── README.md  # Repository overview and project index
├── Advertising/  # Advertising Sales Prediction
│   ├── a5334f6b-a236-474f-ad88-3974a2627ecc.csv  # Tabular dataset
│   ├── advertising.ipynb  # Analysis notebook and saved outputs
│   ├── README.md  # Documentation and setup
│   └── requirements.txt  # Existing Python dependency list
├── Car-Price-Prediction/  # Used Car Price Prediction
│   ├── Car_price_prediction.ipynb  # Analysis notebook and saved outputs
│   ├── README.md  # Documentation and setup
│   ├── requirements.txt  # Existing Python dependency list
│   ├── test-data (1).csv  # Tabular dataset
│   └── train-data.csv  # Tabular dataset
├── Diabetic_prediction/  # Diabetes Outcome Classification
│   ├── diabetes.csv  # Tabular dataset
│   ├── diabetics_prediction.ipynb  # Analysis notebook and saved outputs
│   └── README.md  # Documentation and setup
├── heart_patient/  # Heart Dataset Classification
│   ├── heart_missining.csv  # Tabular dataset
│   ├── heart_patient.ipynb  # Analysis notebook and saved outputs
│   ├── README.md  # Documentation and setup
│   └── requirements.txt  # Existing Python dependency list
├── Iris_classification/  # Iris Flower Classification
│   ├── iris (1).csv  # Tabular dataset
│   ├── iris_flower_classification.ipynb  # Analysis notebook and saved outputs
│   └── README.md  # Documentation and setup
├── Loan_approval_prediction/  # Loan Approval Classification
│   ├── loan_approval (1).ipynb  # Analysis notebook and saved outputs
│   ├── LoanApprovalPrediction.csv  # Tabular dataset
│   ├── README.md  # Documentation and setup
│   └── requirements.txt  # Existing Python dependency list
├── Lung_cancer_prediction/  # Lung Classification Notebook and Diabetes Demo App
│   ├── app.py  # Separate diabetes app and MySQL persistence
│   ├── diabetic.jpg  # App illustration
│   ├── gitignore_lung.txt  # Ignore-pattern reference (not an active .gitignore)
│   ├── knn_diabetics.sav  # Diabetes KNN artifact
│   ├── lung_cancer_examples.csv  # Tabular dataset
│   ├── lung_cancer_prediction.ipynb  # Analysis notebook and saved outputs
│   ├── README.md  # Documentation and setup
│   └── scaler_diabetics.sav  # Diabetes StandardScaler artifact
├── profit_analysis/  # Startup Profit Prediction
│   ├── profit_calculation.ipynb  # Analysis notebook and saved outputs
│   └── README.md  # Documentation and setup
├── salary_prediction/  # Salary Prediction from Experience
│   ├── README.md  # Documentation and setup
│   ├── Salary_Data.csv  # Tabular dataset
│   └── salary_data.ipynb  # Analysis notebook and saved outputs
├── Seaborn-EDA-Practice/  # Seaborn Exploratory Data Analysis Practice
│   ├── README.md  # Documentation and setup
│   └── Seaborn_EDA_Practice.ipynb  # Analysis notebook and saved outputs
├── Titanic_survival_prediction/  # Titanic Survival Classification
│   ├── README.md  # Documentation and setup
│   ├── requirements.txt  # Existing Python dependency list
│   ├── titanic_survival_prediction.ipynb  # Analysis notebook and saved outputs
│   └── Titanic-Dataset.csv  # Tabular dataset
└── Wine_quality_prediction/  # Wine Quality Classification
    ├── knn_wine.pkl  # Wine KNN artifact (Joblib)
    ├── README.md  # Documentation and setup
    ├── scaler_wine.pkl  # Wine StandardScaler artifact (Joblib)
    ├── wine_quality_prediction.ipynb  # Analysis notebook and saved outputs
    └── winequalityN.csv  # Tabular dataset
```

## Datasets and artifacts

| Dataset | Records | Columns | Target |
| --- | --- | --- | --- |
| [Advertising/a5334f6b-a236-474f-ad88-3974a2627ecc.csv](Advertising/a5334f6b-a236-474f-ad88-3974a2627ecc.csv) | 200 | 4 | Sales |
| [Car-Price-Prediction/test-data (1).csv](Car-Price-Prediction/test-data%20%281%29.csv) | 1,234 | 13 | Absent (unlabelled) |
| [Car-Price-Prediction/train-data.csv](Car-Price-Prediction/train-data.csv) | 6,019 | 14 | Price |
| [Diabetic_prediction/diabetes.csv](Diabetic_prediction/diabetes.csv) | 768 | 9 | Outcome |
| [heart_patient/heart_missining.csv](heart_patient/heart_missining.csv) | 1,025 | 14 | target |
| [Iris_classification/iris (1).csv](Iris_classification/iris%20%281%29.csv) | 150 | 5 | species |
| [Loan_approval_prediction/LoanApprovalPrediction.csv](Loan_approval_prediction/LoanApprovalPrediction.csv) | 614 | 13 | Loan_Status |
| [Lung_cancer_prediction/lung_cancer_examples.csv](Lung_cancer_prediction/lung_cancer_examples.csv) | 20 | 7 | Result |
| [salary_prediction/Salary_Data.csv](salary_prediction/Salary_Data.csv) | 30 | 2 | Salary |
| [Titanic_survival_prediction/Titanic-Dataset.csv](Titanic_survival_prediction/Titanic-Dataset.csv) | 891 | 12 | Survived |
| [Wine_quality_prediction/winequalityN.csv](Wine_quality_prediction/winequalityN.csv) | 6,497 | 13 | quality |
| 50_Startups.csv (remote; profit notebook) | 50 (saved output) | 5 | Profit |
| Seaborn tips (remote/cache; EDA notebook) | 244 raw / 243 deduplicated (saved outputs) | 7 | None |
| Study-hour example (inline data) | 11 raw / 9 retained | 1 | None |

There are **11 local CSVs**, plus two remotely loaded datasets and one inline example. Local statistics were counted read-only. Remote statistics come from saved notebook outputs; remote contents were not fetched. Project READMEs document every local column, inferred value types, missing counts, preprocessing, and source limitations. Original source URLs and licenses for the local CSV copies are unavailable; no publisher is inferred solely from a familiar schema.

The four bundled serialized files are:

| Artifact | Purpose | Evidence / limitation |
| --- | --- | --- |
| [knn_wine.pkl](Wine_quality_prediction/knn_wine.pkl) | Wine KNN classifier | Notebook Joblib export and static class metadata; no inference test |
| [scaler_wine.pkl](Wine_quality_prediction/scaler_wine.pkl) | Wine StandardScaler | Does not contain preceding imputation/mapping/clipping |
| [knn_diabetics.sav](Lung_cancer_prediction/knn_diabetics.sav) | Separate diabetes app KNN | Static metadata: k=5, 8 inputs, 708 fitted samples, scikit-learn 1.6.1 |
| [scaler_diabetics.sav](Lung_cancer_prediction/scaler_diabetics.sav) | Separate diabetes app StandardScaler | Eight diabetes feature names; scikit-learn 1.6.1 |

The lung notebook includes export calls for `knn_lung.sav` and `scaler_lung.sav`, but these files are absent. Other modelling folders do not contain model/scaler files. Plots and tables are embedded notebook outputs, not separate exported images or reports.

## Machine learning concepts and data science skills

- **Supervised learning:** simple/multiple linear regression, binary/multiclass KNN, Random Forest, AdaBoost, and Bernoulli Naive Bayes.
- **Data quality:** schema/type inspection, missing counts, duplicate checks/removal, mode filling, text-to-number conversion, and outlier inspection/clipping.
- **Feature preparation:** brand extraction, one-hot encoding, label encoding, category maps, input/target separation, and training-only standardization.
- **Imbalanced classification:** SMOTE on the loan training subset; unequal target frequencies and class-specific errors.
- **Evaluation:** seeded holdouts, actual/predicted error tables, MAE, MAPE, MSE, RMSE, R², accuracy, confusion matrices, and selected classification reports.
- **EDA:** descriptive statistics, frequency analysis, correlations, complementary plots, and an IQR example.
- **Application integration:** saved-model inference, a Streamlit UI, image handling, environment configuration, and parameterized SQL persistence.

Cross-validation, systematic hyperparameter search, automated feature selection, production deployment, and clinical validation are not implemented. Proposed enhancements in project READMEs are separated from existing functionality.

## Installation

Use a dedicated Python 3 environment. The notebooks do not record an exact Python version or a complete environment lock.

From the repository directory:

```bash
python -m venv .venv
```

Activate it in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or in a POSIX shell:

```bash
source .venv/bin/activate
```

Install the notebooks' common imports and interface:

```bash
python -m pip install numpy pandas matplotlib seaborn "scikit-learn>=1.4" jupyter
```

Use the selected project's existing `requirements.txt` where present. Only Advertising, Car-Price-Prediction, heart_patient, Loan_approval_prediction, and Titanic_survival_prediction have one. The lists are mostly unpinned, and the heart manifest does not include Jupyter.

| Project | Additional package |
| --- | --- |
| Loan_approval_prediction | `imbalanced-learn` |
| heart_patient | `xgboost` (imported even though it is not trained) |
| Wine_quality_prediction | `joblib` |
| Lung_cancer_prediction diabetes app | `streamlit`, `pillow`, `pymysql`, `python-dotenv`; see artifact-version instructions |

The 1.4 lower bound supports `root_mean_squared_error`, imported by Advertising and profit_analysis. The separate diabetes app artifacts record scikit-learn 1.6.1; follow the [app setup](Lung_cancer_prediction/README.md#diabetes-app) in a separate environment when reproducing that runtime. No packages were installed during documentation.

## Running the projects

1. Select a project and read its dataset and limitation sections.
2. Open its notebook to inspect saved outputs without rerunning it.
3. For later execution, install dependencies and start `jupyter notebook` from the project folder.
4. Resolve paths in a separate working copy. Ten notebooks use `/content/` paths from Colab. Use the actual local CSV filenames listed in each README, or upload the CSVs to Colab. The lung notebook also references an absent UUID-named CSV.
5. Run cells in order only when deliberately reproducing the analysis. Modelling cells fit estimators, and wine/lung export cells write artifacts. Resolve the car notebook's missing metric imports before a clean execution.

Startup profit requires its recorded remote CSV URL. EDA loads Seaborn tips from the network or cache. No network fetch is needed to read existing notebook outputs.

Follow the [diabetes app instructions](Lung_cancer_prediction/README.md#diabetes-app) for its separate runtime. It needs a provisioned MySQL database/table and database environment variables, and writes history when a prediction is requested. It is separate from the lung notebook.

## Reproducibility and known limitations

- **Saved outputs are historical evidence.** They may reflect prior interactive kernel state; no notebook was rerun or model retrained for documentation.
- **Car evaluation has missing imports.** Its metric functions are not imported in the saved source. Independent dummy encoding, full-data imputation, and mixed mileage units also limit the workflow.
- **Wine preprocessing has an imputation defect.** Sequential execution uses the mean of the target `quality` to fill several input fields. This and full-data clipping precede splitting.
- **Heart validation can be affected by duplicates.** The raw CSV contains 717 repeated rows beyond their first occurrences, and no deduplication precedes splitting.
- **Iris display labels are misordered.** Manually supplied matrix labels differ from the computed order; its README supplies the correct order.
- **Some preprocessing uses the entire dataset.** Individual READMEs distinguish this from scalers fitted only on training rows.
- **Artifact provenance is incomplete.** The diabetes app model differs from the diabetes notebook; lung-specific exports are absent. Wine artifacts omit parts of preprocessing.
- **Data and environment details are incomplete.** Dataset provenance/licenses, several units/code definitions, database schema, and full package versions are unavailable.
- **Scope is educational.** Health examples have no documented clinical validation; loan classification has no recorded fairness or deployment assessment.

No source or data fixes are included in this documentation change.

## Documentation scope and verification

The review covered **35 existing project files**: 12 notebooks, 11 CSVs, one Python app, five requirements files, four serialized artifacts, one JPEG, and one ignore-pattern text file. Notebook source, metadata, and saved textual outputs were inspected; artifacts were examined without deserialization, and the image was reviewed. Earlier Git README versions were consulted to preserve useful explanations and attribution while correcting obsolete claims.

The final layout contains **13 README.md files**: one root overview and one per project folder. The app is documented in its containing folder's README. Trees and file tables reflect the actual final layout.

Verification covers project-index completeness, trees/tables, relative links and heading anchors, metric provenance, algorithms/dependencies, Markdown structure, and sensitive-information checks. SHA-256 hashes of all 35 original files are compared against the starting snapshot. Pre-existing non-README working-tree deletions are left in place. No notebooks, datasets, source, models, or dependency files are edited; no commit or push is performed.

## Author information

Repository-wide author/contact details are not established by the current files. Earlier documentation for [startup profit analysis](profit_analysis/README.md#attribution) credits **Ajith**; that attribution is preserved for that project only. No account handle, personal path, or repository-wide authorship is inferred from the execution environment.
