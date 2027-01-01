# Loan Approval Classification

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)

[Back to project index](../README.md#project-index)

## Contents

- [Project overview](#project-overview)
- [Problem statement and objectives](#problem-statement-and-objectives)
- [Technologies used](#technologies-used)
- [Dataset description](#dataset-description)
- [File and folder structure](#file-and-folder-structure)
- [File descriptions](#file-descriptions)
- [Project workflow](#project-workflow)
- [Exploratory analysis and visualization](#exploratory-analysis-and-visualization)
- [Preprocessing and feature engineering](#preprocessing-and-feature-engineering)
- [Model training and testing](#model-training-and-testing)
- [Model evaluation and results](#model-evaluation-and-results)
- [Saved models and artifacts](#saved-models-and-artifacts)
- [Installation and dependencies](#installation-and-dependencies)
- [How to run](#how-to-run)
- [Key findings](#key-findings)
- [Limitations](#limitations)
- [Future enhancements](#future-enhancements)

## Project overview

Predict recorded loan approval status from applicant attributes with label encoding, training-set oversampling, and Bernoulli Naive Bayes.

## Problem statement and objectives

- Prepare incomplete categorical and numerical application fields.
- Balance the training labels with SMOTE and evaluate approval classification on the original holdout.

## Technologies used

| Technology | Category | Purpose in this project |
| --- | --- | --- |
| Python 3 | Language | Notebook code and data-processing workflow |
| pandas | Data analysis | DataFrames, inspection, and tabular transformations |
| NumPy | Numerical computing | Imported; no direct NumPy API calls in the saved notebook code |
| Matplotlib | Visualization | Plot creation and display; see the visualization section |
| Seaborn | Visualization | Statistical charts and exploratory visualization |
| Jupyter Notebook / Google Colab | Development environment | Python kernel and Colab metadata are recorded |
| scikit-learn | Machine learning | Feature preparation, fitting, prediction, and implemented metrics |
| imbalanced-learn | Resampling | SMOTE on training inputs |

## Dataset description

`LoanApprovalPrediction.csv` contains 614 records and 13 columns: one identifier, 11 candidate inputs, and `Loan_Status` (`Y`: 422, `N`: 192). Seven fields contain missing values. Source, license, income/loan units, and the exact credit-history code definition are not supplied.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### LoanApprovalPrediction.csv

[LoanApprovalPrediction.csv](LoanApprovalPrediction.csv) is a CSV with **614 records**, **13 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `Loan_ID` | text | 0 | Application identifier; dropped |
| `Gender` | text | 13 | Gender category; mode-imputed and label-encoded |
| `Married` | text | 3 | Marital-status category; mode-imputed and label-encoded |
| `Dependents` | text | 15 | Dependent-count category; 3+ mapped to 4 |
| `Education` | text | 0 | Education category; label-encoded |
| `Self_Employed` | text | 32 | Self-employment category; mode-imputed and label-encoded |
| `ApplicantIncome` | integer-valued | 0 | Applicant income; input, unit unspecified |
| `CoapplicantIncome` | decimal | 0 | Coapplicant income; input, unit unspecified |
| `LoanAmount` | integer-valued | 22 | Loan amount; mode-imputed, unit unspecified |
| `Loan_Amount_Term` | integer-valued | 14 | Loan term; mode-imputed, unit unspecified |
| `Credit_History` | integer-valued | 50 | Recorded credit-history code; mode-imputed |
| `Property_Area` | text | 0 | Property-area category; label-encoded |
| `Loan_Status` | text | 0 | Y/N approval label; target |

## File and folder structure

```text
loan-approval-classification/
├── loan_approval (1).ipynb  # Main analysis with embedded tables, plots, and saved outputs
├── LoanApprovalPrediction.csv  # Local tabular dataset used by the notebook
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
└── requirements.txt  # Existing pip dependency list; not a locked environment
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [loan_approval (1).ipynb](loan_approval%20%281%29.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [LoanApprovalPrediction.csv](LoanApprovalPrediction.csv) | CSV dataset | Local tabular dataset used by the notebook |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [requirements.txt](requirements.txt) | Dependency manifest | Existing pip dependency list; not a locked environment |

## Project workflow

1. Drop `Loan_ID`; inspect all remaining fields, missingness, and descriptive summaries.
2. Fill categorical gaps with modes; map `Dependents` value `3+` to string `4`, then cast to integer. Fill `LoanAmount`, `Loan_Amount_Term`, and `Credit_History` gaps with modes.
3. Explore correlations and category distributions. Apply `LabelEncoder` separately to `Gender`, `Married`, `Education`, `Self_Employed`, and `Property_Area`.
4. Split the dataset and apply `SMOTE(random_state=42)` only to training rows, balancing 332 Y / 159 N to 332 / 332.
5. Fit `BernoulliNB()` on the 664 resampled rows, predict the original test set, and record accuracy.

## Exploratory analysis and visualization

A numerical correlation heatmap, per-field box-plot calls, a gender/self-employment count plot, and an applicant-income violin plot grouped by gender are implemented. Some box-plot inputs are categorical and may behave differently across Seaborn versions.

## Preprocessing and feature engineering

The 11 inputs are all fields except `Loan_ID` and `Loan_Status`. Encoders are fitted before the split and reused by refitting one `LabelEncoder` variable; no per-column encoders are retained for inference. No scaler is used. Default Bernoulli Naive Bayes binarizes inputs at zero, so positive income and loan amounts lose their magnitude.

## Model training and testing

**Learning type:** Supervised binary classification. **Algorithm:** SMOTE + Bernoulli Naive Bayes.

The initial 80/20 split uses `random_state=0`: 491 training and 123 test rows. SMOTE uses `random_state=42` and otherwise default parameters. `BernoulliNB()` uses library defaults, including `alpha=1.0` and `binarize=0.0`. No cross-validation or tuning is implemented.

## Model evaluation and results

Results come from the saved outputs of [loan_approval (1).ipynb](loan_approval%20%281%29.ipynb), cell 48 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| Accuracy (fraction) | 0.7642276422764228 |

## Saved models and artifacts

No model, encoder, resampled dataset, or prediction export is present.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "loan-approval-classification"
python -m pip install -r requirements.txt
jupyter notebook
```

The existing [requirements.txt](requirements.txt) lists:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
imbalanced-learn
jupyter
```

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [loan_approval (1).ipynb](loan_approval%20%281%29.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("LoanApprovalPrediction.csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The recorded test accuracy is about 76.42%. SMOTE balances only the training labels; the 123-row holdout remains unchanged. Precision, recall, F1, and a confusion matrix are not recorded.

## Limitations

- Mode imputation and label encoding are fitted before splitting.
- Regular SMOTE interpolates encoded categorical values and uses unscaled distances across mixed features.
- Mapping `3+` to 4 is an implementation convention, not a verified count of dependents.
- Bernoulli binarization discards positive numerical magnitudes and collapses some encoded categories; the preprocessing/model pairing needs review.
- No fairness or deployment validation is recorded.

## Future enhancements

These are proposals, not implemented functionality.

- Use training-only preprocessing and an approach suitable for mixed categorical/numerical inputs.
- Document category mappings and units; assess per-class errors and subgroup performance.
- Use cross-validation to compare appropriate classification baselines.
