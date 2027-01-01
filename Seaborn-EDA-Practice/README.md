# Seaborn Exploratory Data Analysis Practice

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-EDA-4C72B0)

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
- [Generated outputs](#generated-outputs)
- [Installation and dependencies](#installation-and-dependencies)
- [How to run](#how-to-run)
- [Key findings](#key-findings)
- [Limitations](#limitations)
- [Future enhancements](#future-enhancements)

## Project overview

Practice data inspection, categorical and numerical visualization, correlation analysis, and interquartile-range outlier filtering. There is no predictive model or training/test split.

## Problem statement and objectives

- Explore restaurant tipping data with complementary visualizations.
- Demonstrate duplicate removal and IQR bounds on a separate, small study-hour example.

## Technologies used

| Technology | Category | Purpose in this project |
| --- | --- | --- |
| Python 3 | Language | Notebook code and data-processing workflow |
| pandas | Data analysis | DataFrames, inspection, and tabular transformations |
| NumPy | Numerical computing | Imported; no direct NumPy API calls in the saved notebook code |
| Matplotlib | Visualization | Plot display, count-plot loops, and the study-hour box plot |
| Seaborn | Visualization | Statistical charts and exploratory visualization |
| Jupyter Notebook / Google Colab | Development environment | Python kernel and Colab metadata are recorded |

## Dataset description

The main dataset is Seaborn's `tips`, loaded through `sns.load_dataset('tips')`. No local CSV is included. Saved outputs show 244 rows and seven fields; one duplicate is removed, leaving 243 rows, with no missing values. The notebook also constructs 11 `study_hour` values in code: `[1, 2, 3, 4, 5, 6, 7, 8, 10, 20, 23]`. Neither table has a modelling target. Tips data availability depends on Seaborn's remote dataset source or an existing local cache; source version and license are not documented in the notebook.

| Field | Saved dtype | Description |
| --- | --- | --- |
| total_bill | float64 | Recorded total bill |
| tip | float64 | Recorded tip |
| sex | category | Recorded sex category |
| smoker | category | Smoking category |
| day | category | Day category |
| time | category | Meal-time category |
| size | int64 | Party size |
| study_hour (separate example) | int64 | Synthetic study-hour value |

## File and folder structure

```text
Seaborn-EDA-Practice/
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
└── Seaborn_EDA_Practice.ipynb  # Main analysis with embedded tables, plots, and saved outputs
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [Seaborn_EDA_Practice.ipynb](Seaborn_EDA_Practice.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |

## Project workflow

1. Load tips and inspect descriptive statistics, data types, unique values, and missingness.
2. Remove the duplicate row and compute numerical correlations.
3. Explore pairwise numerical relationships and categorical counts using multiple plot types.
4. Create the separate study-hour DataFrame, inspect its box plot, calculate quartiles and IQR bounds, and filter values outside those bounds.

## Exploratory analysis and visualization

Implemented plots include a correlation heatmap, tip/total-bill joint plot, regression pair plot, pair plots colored by `time`, `sex`, `smoker`, and `day`, categorical count plots, and a study-hour box plot. Chi-square and ANOVA appear only in comments; neither statistical test is executed.

## Preprocessing and feature engineering

The IQR example computes Q1=3.5, median=6.0, Q3=9.0, and IQR=5.5. Bounds are -4.75 and 17.25. Values 20 and 23 are removed, leaving nine rows. This filter is applied to the study-hour example, not to the tips table.

## Generated outputs

Charts, tables, and the filtered DataFrame are embedded in notebook outputs. No plot image files, cleaned datasets, models, or scalers are exported.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "Seaborn-EDA-Practice"
python -m pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook
```

This folder has no requirements file. The command lists packages needed by its imports and the notebook interface; no dependency file was created.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [Seaborn_EDA_Practice.ipynb](Seaborn_EDA_Practice.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. No notebook was executed for this documentation.

The dataset loads from a remote source or Seaborn cache. Network access is needed unless the data is already available locally; no dataset file is bundled.

Run the inspection and plotting cells in order. The final IQR cells operate on the separate study-hour DataFrame; no model is trained.

## Key findings

The stored tips correlation matrix shows total bill/tip correlation of 0.674998, total bill/party size of 0.597589, and tip/party size of 0.488400 after duplicate removal. These describe associations, not causal effects.

## Limitations

- The tips dataset is not bundled or pinned to a source version.
- The synthetic study-hour example demonstrates a rule; it does not establish that all outliers in real data should be deleted.
- No formal hypothesis tests or predictive models are implemented.

## Future enhancements

These are proposals, not implemented functionality.

- Add documented interpretations for each plot and distinguish data errors from legitimate extremes.
- Version the tips dataset reference and extend the examples with missing-value handling.
