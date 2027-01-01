# Iris Flower Classification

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

Predict iris species from four flower measurements using standardization and a five-neighbor classifier.

## Problem statement and objectives

- Inspect and deduplicate the flower dataset.
- Evaluate a multiclass KNN baseline on held-out observations.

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

`iris (1).csv` contains 150 records, four numerical features, and `species`; each of `setosa`, `versicolor`, and `virginica` has 50 raw records. One exact duplicate is removed, leaving 149 rows. No missing values occur. The local file's download source, measurement units, and license are not recorded.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### iris (1).csv

[iris (1).csv](iris%20%281%29.csv) is a CSV with **150 records**, **5 columns**, and **1 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `sepal_length` | decimal | 0 | Sepal length; input |
| `sepal_width` | decimal | 0 | Sepal width; input |
| `petal_length` | decimal | 0 | Petal length; input |
| `petal_width` | decimal | 0 | Petal width; input |
| `species` | text | 0 | Species name; multiclass target |

## File and folder structure

```text
iris-species-classification/
├── iris (1).csv  # Local tabular dataset used by the notebook
├── iris_flower_classification.ipynb  # Main analysis with embedded tables, plots, and saved outputs
└── README.md  # Project documentation, dataset schema, results, setup, and limitations
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [iris (1).csv](iris%20%281%29.csv) | CSV dataset | Local tabular dataset used by the notebook |
| [iris_flower_classification.ipynb](iris_flower_classification.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |

## Project workflow

1. Inspect distributions and frequencies; remove one duplicate and check missingness.
2. Plot numerical correlations and box plots, then separate measurements from species.
3. Use the holdout split, fit `StandardScaler` on training data, and train KNN.
4. Predict test species and record a confusion matrix and accuracy.

## Exploratory analysis and visualization

An annotated numerical correlation heatmap and a box plot of the numerical columns are implemented. The box-plot cell references `plt.show` without calling it, although notebook output is saved.

## Preprocessing and feature engineering

The four input fields are `sepal_length`, `sepal_width`, `petal_length`, and `petal_width`, in that order. Species remains a string target. Scaling is fitted on training rows only; no other engineered features are added.

## Model training and testing

**Learning type:** Supervised multiclass classification. **Algorithm:** K-nearest neighbors (k=5).

`KNeighborsClassifier(n_neighbors=5)` uses other defaults. After deduplication, the 80/20 split with `random_state=42` gives 119 training and 30 test rows. Stratification and hyperparameter tuning are not specified.

## Model evaluation and results

Results come from the saved outputs of [iris_flower_classification.ipynb](iris_flower_classification.ipynb), cell 25 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| Accuracy | 100.00% |

### Confusion matrix (actual class order: setosa, versicolor, virginica)

Saved output, cell 23:

```text
array([[10,  0,  0],
       [ 0,  9,  0],
       [ 0,  0, 11]])
```

Matrix rows are actual classes and columns are predicted classes, in the stated class order.

## Saved models and artifacts

No model, scaler, or prediction export is present.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "iris-species-classification"
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

This folder has no requirements file. The command lists packages needed by its imports and the notebook interface; no dependency file was created.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [iris_flower_classification.ipynb](iris_flower_classification.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("iris (1).csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The stored matrix contains 10, 9, and 11 correct predictions on the diagonal with no errors. This is perfect performance on 30 test observations, not evidence of universal accuracy.

## Limitations

- The confusion-matrix display labels are manually set to `versicolor`, `virginica`, `setosa`, which differs from the default sorted order used to calculate the matrix. The numeric matrix above uses the correct order.
- Only one small, non-stratified holdout is evaluated.

## Future enhancements

These are proposals, not implemented functionality.

- Align display labels with the classifier's actual class order.
- Use stratified cross-validation and tune the neighborhood size.
