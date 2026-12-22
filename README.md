# Machine Learning

This repository contains Jupyter Notebook examples for machine-learning preprocessing, with a focus on categorical encoding techniques.

## Repository structure

```text
MachineLearning/
|-- Encoders/
|   |-- Label_encoder.ipynb
|   |-- one_hot_encoder.ipynb
|   `-- encoding_dataset.csv
|-- .gitignore
|-- requirements.txt
`-- README.md
```

## Encoder notebooks

### Label Encoder

`Encoders/Label_encoder.ipynb` demonstrates:

- loading `encoding_dataset.csv` with pandas;
- separating features and target data;
- splitting the data into training and testing sets;
- identifying categorical and numeric columns;
- selecting ordinal and one-hot encoding columns;
- using `LabelEncoder` with a single 1-D training column;
- assigning encoded training values and applying the fitted encoder to test data; and
- illustrating the one-dimensional-input and unseen-category errors that can occur with `LabelEncoder`.

The notebook was re-executed and its saved execution counts and outputs were refreshed.

Pandas may emit a backward-compatibility warning for `select_dtypes(include='object')`. A future pandas 3 release may require string dtype to be specified explicitly.

### One-Hot Encoder

`Encoders/one_hot_encoder.ipynb` demonstrates:

- loading `encoding_dataset.csv`;
- splitting data into training and testing sets;
- identifying categorical and numeric columns;
- applying `OneHotEncoder` to selected categorical columns;
- sparse and dense output;
- retrieving generated feature names;
- handling unknown categories with `handle_unknown='ignore'`; and
- the difference between `handle_unknown='error'` and `handle_unknown='ignore'`.

The notebook also shows input-shape requirements and a test containing categories not present during fitting.

## Dataset

`Encoders/encoding_dataset.csv` is the shared dataset used by the encoder notebooks.

The two employee-specific CSV files previously present under `Encoders/` are not included in the current working tree and are recorded as deletions in Git. Confirm whether those datasets should be restored before publishing the repository if they are still required.

## Setup

Create and activate a virtual environment, then install dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If PowerShell blocks virtual-environment activation, activate it through a permitted shell or adjust the execution policy for the local environment.

Install Jupyter if needed and start the notebook server:

```powershell
python -m pip install jupyter
python -m jupyter notebook
```

The encoder notebooks can also be opened in VS Code by selecting the project Python environment.

## Dependencies

`requirements.txt` contains:

- NumPy
- pandas
- scikit-learn
- Matplotlib
- seaborn

## Recent changes

- Replaced the initial ignore-all virtual-environment template with Python-specific ignore rules.
- Ignored Python bytecode/cache directories and common virtual-environment directories (`.venv`, `venv`, `env`, `Include`, `Lib`, `Scripts`, `share`, and `pyvenv.cfg`).
- Added the project `.gitignore`, README, requirements, encoder notebooks, and shared dataset to the repository.
- Added `Encoders/one_hot_encoder.ipynb` for categorical one-hot encoding examples.
- Re-executed and refreshed `Encoders/Label_encoder.ipynb`, including saved execution counts and outputs.
- Removed `Encoders/employee_encoding_dataset.csv` and `Encoders/employee_salary_dataset.csv` from the current working tree.

## GitHub authentication and push

If GitHub CLI is installed:

```powershell
gh auth login
```

After authentication:

```powershell
git push -u origin main
```

HTTPS push may also use a configured Windows or VS Code credential provider. Personal access tokens and passwords should not be written in repository documentation or committed to source control.
