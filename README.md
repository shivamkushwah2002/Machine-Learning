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
## Dependencies

`requirements.txt` contains:

- NumPy
- pandas
- scikit-learn
- Matplotlib
- seaborn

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


## New Encoding Techniques Notebook

### Encoding Techniques Notebook

`Encoders/encoding_techniques.ipynb` adds an end-to-end comparison of three categorical encoding approaches using the Students Performance dataset:

- `LabelEncoder` is applied to `gender`, `lunch`, and `test preparation course`;
- `OneHotEncoder` is applied to `race/ethnicity` with unknown-category handling and dense output enabled;
- `OrdinalEncoder` is applied to `parental level of education` using an explicit education-level category order; and
- the encoded training and test frames are prepared as the final dataset.

The notebook reads `Encoders/StudentsPerformance.csv`, uses `math score` as the target column, and creates an 80/20 train-test split with `random_state=42`.

The explicit ordinal category order used by the notebook is:

1. `high school`
2. `some high school`
3. `some college`
4. `associate's degree`
5. `bachelor's degree`
6. `master's degree`

### Students Performance Dataset

`Encoders/StudentsPerformance.csv` contains 1,000 rows and these columns:

- `gender`
- `race/ethnicity`
- `parental level of education`
- `lunch`
- `test preparation course`
- `math score`
- `reading score`
- `writing score`

The notebook selects `math score` as the target and uses the remaining columns as features.
