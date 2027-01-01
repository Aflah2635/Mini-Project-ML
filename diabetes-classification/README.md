# Diabetes Outcome Classification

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

Classify the dataset's diabetes outcome from eight numerical measurements using scaled K-nearest neighbors (KNN). This is an educational classification experiment with stored holdout metrics.

## Problem statement and objectives

- Inspect numerical distributions and feature correlations.
- Fit a scaled KNN model and evaluate both overall accuracy and class-specific errors.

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

## Dataset description

`diabetes.csv` has 768 records, eight input columns, and the binary target `Outcome` (500 zeros and 268 ones). No explicit missing tokens occur, but zero-valued measurements remain: `Glucose` 5, `BloodPressure` 35, `SkinThickness` 227, `Insulin` 374, and `BMI` 11. Original source, measurement units, collection details, and license are not documented locally.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### diabetes.csv

[diabetes.csv](diabetes.csv) is a CSV with **768 records**, **9 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `Pregnancies` | integer-valued | 0 | Recorded pregnancy count; input |
| `Glucose` | integer-valued | 0 | Recorded glucose measurement; input |
| `BloodPressure` | integer-valued | 0 | Recorded blood-pressure measurement; input |
| `SkinThickness` | integer-valued | 0 | Recorded skin-thickness measurement; input |
| `Insulin` | integer-valued | 0 | Recorded insulin measurement; input |
| `BMI` | decimal | 0 | Body mass index field; input |
| `DiabetesPedigreeFunction` | decimal | 0 | Recorded pedigree-function score; input |
| `Age` | integer-valued | 0 | Recorded age field; input |
| `Outcome` | integer-valued | 0 | Binary outcome label; target |

## File and folder structure

```text
diabetes-classification/
├── diabetes.csv  # Local tabular dataset used by the notebook
├── diabetics_prediction.ipynb  # Main analysis with embedded tables, plots, and saved outputs
└── README.md  # Project documentation, dataset schema, results, setup, and limitations
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [diabetes.csv](diabetes.csv) | CSV dataset | Local tabular dataset used by the notebook |
| [diabetics_prediction.ipynb](diabetics_prediction.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |

## Project workflow

1. Inspect descriptive statistics, unique values, frequencies, and missing values.
2. Visualize box plots and correlations without removing outliers or converting zero measurements to missing values.
3. Separate the eight features from `Outcome`, split the data, and fit `StandardScaler` only on the training features.
4. Train KNN with seven neighbors; predict the transformed test set and display the confusion matrix, accuracy, and classification report.

## Exploratory analysis and visualization

Per-column box plots, including the outcome, and an annotated numerical correlation heatmap are implemented.

## Preprocessing and feature engineering

Input order: `Pregnancies`, `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`, `DiabetesPedigreeFunction`, `Age`. `StandardScaler` learns training-set means and scales and transforms both subsets. No encoding or additional feature selection is implemented.

## Model training and testing

**Learning type:** Supervised binary classification. **Algorithm:** K-nearest neighbors (k=7).

`KNeighborsClassifier(n_neighbors=7)` uses other library defaults. The 70/30 split has `random_state=1`: 537 training rows and 231 test rows. No stratification, cross-validation, or tuning is specified.

## Model evaluation and results

Results come from the saved outputs of [diabetics_prediction.ipynb](diabetics_prediction.ipynb), cell 28 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| Accuracy | 79.65% |

### Confusion matrix (class order: 0, 1)

Saved output, cell 26:

```text
array([[133,  13],
       [ 34,  51]])
```

### Classification report

Saved output, cell 29:

```text
              precision    recall  f1-score   support

           0       0.80      0.91      0.85       146
           1       0.80      0.60      0.68        85

    accuracy                           0.80       231
   macro avg       0.80      0.76      0.77       231
weighted avg       0.80      0.80      0.79       231
```

Matrix rows are actual classes and columns are predicted classes, in the stated class order.

## Saved models and artifacts

No model or scaler export is implemented in this folder. The similarly named diabetes artifacts elsewhere in the repository must not be treated as exports of this notebook.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "diabetes-classification"
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

This folder has no requirements file. The command lists packages needed by its imports and the notebook interface; no dependency file was created.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [diabetics_prediction.ipynb](diabetics_prediction.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("diabetes.csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The recorded report gives class 1 recall of 0.60 and F1 of 0.68, compared with class 0 recall of 0.91. Overall accuracy therefore hides uneven class performance.

## Limitations

- Zero-valued measurements are kept as ordinary values, and their meaning is not resolved.
- There is one holdout split and no external validation; the experiment is not a clinically validated diagnostic system.
- The diabetes artifacts in the lung-cancer folder do not match this notebook's k=7 / 537-row training configuration.

## Future enhancements

These are proposals, not implemented functionality.

- Document the meaning of zero values and fit any justified imputation on training data.
- Evaluate stratified cross-validation and tune k using a pipeline.
