# Titanic Survival Classification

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

Explore passenger survival patterns, prepare a compact feature set, and classify the recorded survival outcome using scaled KNN.

## Problem statement and objectives

- Inspect missing passenger attributes and explore survival by passenger groups.
- Train and evaluate a six-feature KNN baseline.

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

`Titanic-Dataset.csv` contains 891 rows and 12 fields, including `Survived`. `Age` is missing in 177 rows, `Cabin` in 687, and `Embarked` in two. After dropping selected columns, filling embarkation gaps, and removing rows with missing age, 714 records remain (424 target zeros and 290 ones). Six model inputs are retained. Original source URL, fare currency, category-code documentation, and license are not provided.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### Titanic-Dataset.csv

[Titanic-Dataset.csv](Titanic-Dataset.csv) is a CSV with **891 records**, **12 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `PassengerId` | integer-valued | 0 | Passenger identifier; dropped |
| `Survived` | integer-valued | 0 | Binary survival label; target |
| `Pclass` | integer-valued | 0 | Passenger class code; input |
| `Name` | text | 0 | Name/identifier text; original column dropped |
| `Sex` | text | 0 | Sex category; mapped to integer |
| `Age` | decimal | 177 | Recorded age field; input |
| `SibSp` | integer-valued | 0 | Sibling/spouse count field; input |
| `Parch` | integer-valued | 0 | Parent/child count field; input |
| `Ticket` | text | 0 | Ticket text; dropped |
| `Fare` | decimal | 0 | Fare value; dropped |
| `Cabin` | text | 687 | Cabin text; dropped |
| `Embarked` | text | 2 | Embarkation code; mode-imputed and mapped |

## File and folder structure

```text
titanic-survival-classification/
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
├── requirements.txt  # Existing pip dependency list; not a locked environment
├── Titanic-Dataset.csv  # Local tabular dataset used by the notebook
└── titanic_survival_prediction.ipynb  # Main analysis with embedded tables, plots, and saved outputs
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [requirements.txt](requirements.txt) | Dependency manifest | Existing pip dependency list; not a locked environment |
| [Titanic-Dataset.csv](Titanic-Dataset.csv) | CSV dataset | Local tabular dataset used by the notebook |
| [titanic_survival_prediction.ipynb](titanic_survival_prediction.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |

## Project workflow

1. Inspect types, missing values, and category values; drop `PassengerId`, `Name`, and `Cabin`.
2. Fill `Embarked` with its mode, then call `dropna()` to remove rows with missing age. Drop `Ticket` and `Fare`.
3. Explore survival by sex, passenger class, age, and embarkation.
4. Map `Sex` as male=1/female=0 and `Embarked` as S=2/C=0/Q=1. Cast age to integer.
5. Split the remaining data, fit a training-only `StandardScaler`, train five-neighbor KNN, and evaluate test predictions.

## Exploratory analysis and visualization

Count plots compare survival by sex, class, and embarkation; a faceted count plot separates sex/survival by passenger class. Age box plots and an annotated correlation heatmap are also present.

## Preprocessing and feature engineering

Input order: `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Embarked`. The notebook drops fare rather than using it and truncates fractional ages to integers. Numeric category codes and continuous/count fields are all standardized.

## Model training and testing

**Learning type:** Supervised binary classification. **Algorithm:** K-nearest neighbors (k=5).

`KNeighborsClassifier(n_neighbors=5)` uses other defaults. An 80/20 split with `random_state=42` produces 571 training rows and 143 test rows from the 714 retained records. There is no stratification, cross-validation, or tuning.

## Model evaluation and results

Results come from the saved outputs of [titanic_survival_prediction.ipynb](titanic_survival_prediction.ipynb), cell 44 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| Accuracy (%) | 80.41958041958041 |

### Confusion matrix (class order: 0, 1)

Saved output, cell 42:

```text
array([[73, 14],
       [14, 42]])
```

Matrix rows are actual classes and columns are predicted classes, in the stated class order.

## Saved models and artifacts

No model, scaler, or prediction export is present.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "titanic-survival-classification"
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
jupyter
```

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [titanic_survival_prediction.ipynb](titanic_survival_prediction.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("Titanic-Dataset.csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The saved test matrix records 73 and 42 correct predictions for the two classes, with 14 errors in each direction. Survival is 40.61624649859944% of the retained 714-row dataset; this descriptive statistic is distinct from model accuracy.

## Limitations

- Removing missing-age rows changes the dataset composition.
- Embarkation mode is estimated before splitting, and nominal embarkation codes impose artificial distances for KNN.
- Casting age to integer loses information; useful fare information is discarded.
- Only one holdout result is recorded; precision, recall, and F1 are not explicitly calculated.

## Future enhancements

These are proposals, not implemented functionality.

- Use training-only age imputation and categorical encoding suited to distance-based models.
- Assess additional features and stratified cross-validation.
