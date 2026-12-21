# Stellar Object Classification

A Machine Learning project to classify astronomical objects into **GALAXY, QSO, and STAR** using observational and photometric data.

Built using the **Kaggle Playground Series – S6E6** dataset.

## Tech Stack
- Python, NumPy, Pandas
- Scikit-learn, LightGBM
- YData Profiling
- Kaggle Notebooks

## Approach

- **EDA:** Explored dataset distributions and feature relationships using YData Profiling.
- **Feature Engineering:** Created photometric colour indices (`g-r`, `r-i`, `u-g`), Cartesian astronomical coordinates, and trigonometric coordinate transformations.
- **Preprocessing:** Applied Label Encoding, One-Hot Encoding, and StandardScaler.
- **Model Development:** Experimented with Logistic Regression and LightGBM.

## Model Performance

| Metric | Logistic Regression | LightGBM |
|---|---:|---:|
| Accuracy | 90% | **97%** |
| Macro F1-score | 0.87 | **0.96** |
| Weighted F1-score | 0.90 | **0.97** |

*Evaluated on a held-out validation set of 115,470 samples.*

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <repository-name>
```

### 2. Install dependencies

```bash
pip install numpy pandas scikit-learn lightgbm ydata-profiling notebook
```

### 3. Download the dataset

Download the dataset from [Kaggle – Playground Series S6E6](https://www.kaggle.com/competitions/playground-series-s6e6).

Place `train.csv` and `test.csv` in your project directory.

### 4. Run the notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells to train the models and generate `submission.csv`.

**Note:** Update the dataset file paths in the notebook to match your local directory.

## Key Learnings

- Feature engineering for astronomical datasets.
- Multi-class classification and model evaluation.
- Working with large-scale structured datasets.
- Comparing traditional ML algorithms with gradient boosting.

## Author

**Ridima Jain**

[GitHub](https://github.com/Logitghost)
