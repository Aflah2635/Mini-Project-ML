# Lung Classification Notebook and Diabetes Demo App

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
- [Diabetes app](#diabetes-app)
- [Installation and dependencies](#installation-and-dependencies)
- [How to run](#how-to-run)
- [Key findings](#key-findings)
- [Limitations](#limitations)
- [Future enhancements](#future-enhancements)

## Project overview

This folder contains two different workflows: a small lung-related KNN notebook and a Streamlit diabetes prediction app backed by MySQL. Their features, saved artifacts, and training histories are different.

## Problem statement and objectives

- Demonstrate scaled KNN on a 20-row lung-related example dataset.
- Document the separate eight-input diabetes app and the artifacts it actually loads.

## Technologies used

| Technology | Category | Purpose in this project |
| --- | --- | --- |
| Python 3 | Language | Notebook code and data-processing workflow |
| pandas | Data analysis | DataFrames, inspection, and tabular transformations |
| NumPy | Numerical computing | Imported; no direct NumPy API calls in the saved notebook code |
| Matplotlib | Visualization | Confusion-matrix plotting backend |
| Seaborn | Visualization | Imported; no Seaborn calls are made |
| Jupyter Notebook / Google Colab | Development environment | Python kernel and Colab metadata are recorded |
| scikit-learn | Machine learning | Feature preparation, fitting, prediction, and implemented metrics |
| pickle | Python standard library | Lung export code and diabetes-artifact loading |
| Streamlit | Application UI | Number inputs, prediction button, image, and result display |
| Pillow | Image handling | PIL.Image opens diabetic.jpg |
| PyMySQL / MySQL | Database client / storage | Connects and inserts prediction history |
| python-dotenv / os | Configuration | Reads database environment variables |
| SQL | Database language | Parameterized prediction-history INSERT |

## Dataset description

`lung_cancer_examples.csv` contains 20 records and seven columns. `Name` and `Surname` are discarded, leaving four inputs (`Age`, `Smokes`, `AreaQ`, `Alcohol`) and the binary `Result` (10 zeros and 10 ones). No missing values or exact duplicates occur. The notebook reads a different filename, `a2302a64-7da3-4002-9a44-054c6c680288.csv`, which is absent. Its displayed feature rows match the bundled example table, but the original named input file and its provenance cannot be verified. Units, category meanings, source, and license are not documented. Personal name values are deliberately not reproduced here.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### lung_cancer_examples.csv

[lung_cancer_examples.csv](lung_cancer_examples.csv) is a CSV with **20 records**, **7 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `Name` | text | 0 | Name/identifier text; original column dropped |
| `Surname` | text | 0 | Surname text; dropped |
| `Age` | integer-valued | 0 | Recorded age field; input |
| `Smokes` | integer-valued | 0 | Recorded smoking-related value; scale not supplied |
| `AreaQ` | integer-valued | 0 | Recorded AreaQ value; definition and scale not supplied |
| `Alcohol` | integer-valued | 0 | Recorded alcohol-related value; scale not supplied |
| `Result` | integer-valued | 0 | Binary lung-example result; target |

## File and folder structure

```text
lung-cancer-and-diabetes-demo/
├── app.py  # Streamlit diabetes inference UI and MySQL history inserts
├── diabetic.jpg  # Diabetes-themed illustration displayed by app.py
├── gitignore_lung.txt  # Ignore-pattern reference; filename is not recognized as .gitignore
├── knn_diabetics.sav  # Separate diabetes KNN artifact; loaded by app.py
├── lung_cancer_examples.csv  # Bundled 20-row example table; filename differs from notebook input
├── lung_cancer_prediction.ipynb  # Main analysis with embedded tables, plots, and saved outputs
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
└── scaler_diabetics.sav  # Separate diabetes StandardScaler; loaded by app.py
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [app.py](app.py) | Python application | Streamlit diabetes inference UI and MySQL history inserts |
| [diabetic.jpg](diabetic.jpg) | JPEG image | Diabetes-themed illustration displayed by app.py |
| [gitignore_lung.txt](gitignore_lung.txt) | Text | Ignore-pattern reference; filename is not recognized as .gitignore |
| [knn_diabetics.sav](knn_diabetics.sav) | Pickle model | Separate diabetes KNN artifact; loaded by app.py |
| [lung_cancer_examples.csv](lung_cancer_examples.csv) | CSV dataset | Bundled 20-row example table; filename differs from notebook input |
| [lung_cancer_prediction.ipynb](lung_cancer_prediction.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [scaler_diabetics.sav](scaler_diabetics.sav) | Pickle preprocessing | Separate diabetes StandardScaler; loaded by app.py |

## Project workflow

1. Load the lung-related table and remove `Name` and `Surname`.
2. Select the four inputs and `Result`; split into training and test subsets.
3. Fit `StandardScaler` on the training inputs, then fit five-neighbor KNN.
4. Predict the test labels, display the confusion matrix and accuracy, and include pickle export calls for lung-specific filenames.

## Exploratory analysis and visualization

The notebook displays the dataset, input table, target counts, and scaled arrays. Its only implemented chart is the confusion-matrix display; Seaborn is imported without being called.

## Preprocessing and feature engineering

Lung input order is `Age`, `Smokes`, `AreaQ`, `Alcohol`. No imputation or additional encoding is performed. The app instead requires eight diabetes measurements; the two feature schemas are not interchangeable.

## Model training and testing

**Learning type:** Supervised binary classification; local app. **Algorithm:** KNN (lung k=5; separate diabetes k=5).

The lung notebook uses an 80/20 split with `random_state=1`: 16 training rows and four test rows. `KNeighborsClassifier(n_neighbors=5)` uses other defaults, with training-only standardization. No cross-validation or tuning is implemented.

## Model evaluation and results

Results come from the saved outputs of [lung_cancer_prediction.ipynb](lung_cancer_prediction.ipynb), cell 20 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| Lung notebook accuracy | 100.0% |

### Lung confusion matrix (class order: 0, 1)

Saved output, cell 18:

```text
array([[1, 0],
       [0, 3]])
```

Matrix rows are actual classes and columns are predicted classes, in the stated class order.

## Saved models and artifacts

The notebook calls `pickle.dump` for `knn_lung.sav` and `scaler_lung.sav`; neither file exists in the current folder. The existing `knn_diabetics.sav` and `scaler_diabetics.sav` belong to the separate diabetes app. Static pickle inspection identifies KNN (k=5, eight features, 708 fitted samples) and StandardScaler, both recording scikit-learn 1.6.1. The scaler's feature names match the app's eight-input order. Files were inspected without deserializing or running them.

## Diabetes app

The [app.py](app.py) interface is titled **DIABETIC PATIENT PREDICTION**. It displays [diabetic.jpg](diabetic.jpg), gathers eight values, loads the diabetes pickle files, applies the saved scaler, and predicts a binary result. It then inserts the inputs/result into MySQL and commits the row.

Input order is `Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age`.

Database settings are read through `load_dotenv()` and `os.getenv`. Supply `DB_HOST`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME` in the process environment or a private local configuration file. No credentials or configuration values are included here.

The database and `prediction_history` table must already exist. The insert references these exact columns:

```text
pregnancies, glucose, bp, skintickness, insulin, bmi, dpf, age, result
```

`skintickness` is the spelling in the source. No database schema/migration is supplied, so SQL types and provisioning are external prerequisites. The application connects before displaying the interface.

Install the app's imported dependencies in a separate environment. The scikit-learn pin comes from static metadata in the diabetes artifacts; it is not a tested environment lock:

```bash
python -m pip install streamlit pillow pymysql python-dotenv numpy scikit-learn==1.6.1
python -m streamlit run app.py
```

Run from this project directory so relative image/artifact paths resolve. Prediction requests write database history. The app and database were not executed during documentation. Only load serialized files from a trusted source; pickle loading can execute code.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "lung-cancer-and-diabetes-demo"
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

This folder has no requirements file. The command lists packages needed by its imports and the notebook interface; no dependency file was created.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [lung_cancer_prediction.ipynb](lung_cancer_prediction.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("lung_cancer_examples.csv")
```

The data-loading cell must use `pd.read_csv("lung_cancer_examples.csv")` in a separate working copy for local execution, or the equivalent Colab upload path. The UUID-named CSV referenced by the original notebook is absent. Its export cells would create lung artifacts if deliberately executed later; this documentation task did not run them.

The [diabetes app](#diabetes-app) has separate setup and database prerequisites.

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The lung notebook correctly predicts all four held-out examples in the stored output. This tiny test set cannot establish generalization. No evaluation result for the bundled diabetes app's saved model is provided.

## Limitations

- The lung notebook's CSV filename does not match the bundled file, and its two exported lung artifacts are absent.
- The Streamlit app predicts diabetes, not lung cancer; it must not be presented as a deployed version of the lung notebook.
- The diabetes pickle metadata records k=5, eight inputs, 708 fitted samples, and scikit-learn 1.6.1. Its training source is unavailable; it does not match the separate diabetes notebook's k=7 and 537 training rows.
- Database provisioning/schema, input validation, and database error handling are absent. The app attempts a database connection at import/startup.
- Neither workflow has documented clinical validation.

## Future enhancements

These are proposals, not implemented functionality.

- Separate the lung notebook and diabetes app into clearly scoped projects in a future structural revision.
- Document dataset provenance and the saved diabetes model's training procedure.
- Add database setup instructions, validated inputs, and reproducible environments in a future implementation revision.
