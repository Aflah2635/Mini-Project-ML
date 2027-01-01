# Salary Prediction from Experience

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

Fit a straight-line relationship between years of experience and salary, then inspect six held-out predictions and their absolute errors.

## Problem statement and objectives

- Demonstrate feature/target separation and a basic regression holdout.
- Visualize the fitted line and compare individual prediction errors.

## Technologies used

| Technology | Category | Purpose in this project |
| --- | --- | --- |
| Python 3 | Language | Notebook code and data-processing workflow |
| pandas | Data analysis | DataFrames, inspection, and tabular transformations |
| NumPy | Numerical computing | Imported; no direct NumPy API calls in the saved notebook code |
| Matplotlib | Visualization | Plot creation and display; see the visualization section |
| Seaborn | Visualization | Imported; no Seaborn calls are made |
| Jupyter Notebook / Google Colab | Development environment | Python kernel and Colab metadata are recorded |
| scikit-learn | Machine learning | Feature preparation, fitting, prediction, and implemented metrics |

## Dataset description

`Salary_Data.csv` contains 30 records, one predictor (`YearsExperience`), and one target (`Salary`). There are no missing values or duplicate rows. The original source, salary currency/time basis, population details, and license are not recorded.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### Salary_Data.csv

[Salary_Data.csv](Salary_Data.csv) is a CSV with **30 records**, **2 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `YearsExperience` | decimal | 0 | Years of experience; input |
| `Salary` | decimal | 0 | Salary; target, currency/time basis unspecified |

## File and folder structure

```text
salary-experience-regression/
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
├── Salary_Data.csv  # Local tabular dataset used by the notebook
└── salary_data.ipynb  # Main analysis with embedded tables, plots, and saved outputs
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [Salary_Data.csv](Salary_Data.csv) | CSV dataset | Local tabular dataset used by the notebook |
| [salary_data.ipynb](salary_data.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |

## Project workflow

1. Read the CSV and check duplicates and missing values.
2. Select experience as a two-dimensional input table and salary as the target.
3. Create an 80/20 holdout and fit `LinearRegression()`.
4. Predict test salaries, draw the fitted line against the full dataset, and build an actual/predicted/absolute-error table.

## Exploratory analysis and visualization

A Matplotlib scatter plot shows all observed salaries with the fitted regression line, labels, legend, and grid. Seaborn is imported but never called.

## Preprocessing and feature engineering

Only `YearsExperience` is used. There is no scaling, encoding, imputation, or feature selection.

## Model training and testing

**Learning type:** Supervised regression. **Algorithm:** Simple linear regression.

`LinearRegression()` uses default parameters. The split uses `test_size=0.20, random_state=42`: 24 training rows and six test rows. No cross-validation or tuning is implemented.

## Model evaluation and results

Results come from the saved outputs of [salary_data.ipynb](salary_data.ipynb), cell 16 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

No aggregate evaluation metric is recorded. The existing per-observation comparison is reproduced below.

### Recorded held-out predictions and absolute errors

Saved output, cell 16:

```text
    actual_value      predicted         error
27      112635.0  115790.210113   3155.210113
15       67938.0   71498.278095   3560.278095
23      113812.0  102596.868661  11215.131339
17       83088.0   75267.804224   7820.195776
8        64445.0   55477.792045   8967.207955
9        57189.0   60189.699707   3000.699707
```

## Saved models and artifacts

No model or prediction file is exported; the comparison table and chart are embedded notebook outputs.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "salary-experience-regression"
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

This folder has no requirements file. The command lists packages needed by its imports and the notebook interface; no dependency file was created.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [salary_data.ipynb](salary_data.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("Salary_Data.csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The notebook records six individual absolute errors, from approximately 3,000.70 to 11,215.13 in the unspecified salary unit. It does not calculate an aggregate MAE, MSE, RMSE, or R²; no aggregate score has been inferred here.

## Limitations

- The sample is small and represents a single-variable relationship.
- The fitted line is drawn over all observations, while only the six-row table corresponds to held-out predictions.
- Salary units and population coverage are unavailable.

## Future enhancements

These are proposals, not implemented functionality.

- Add aggregate error metrics and residual plots.
- Use repeated validation and document the dataset's scope and units.
