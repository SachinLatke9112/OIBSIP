# OIBSIP Data Science – Task 1: Iris Flower Classification

## Objective
Predict Iris flower species (Setosa, Versicolor, Virginica) from four measurements using supervised machine learning.

## Files
- `Iris_Classification.ipynb` – complete notebook with data inspection, EDA, feature analysis, model training and evaluation.
- `requirements.txt` – Python dependencies.
- `images/` – place exported charts or screenshots here if desired.

## Setup
Python 3.9+ is recommended.

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install packages:
```bash
pip install -r requirements.txt
```

Start Jupyter:
```bash
jupyter notebook
```

Open `Iris_Classification.ipynb` and run all cells from top to bottom.

## Dataset
The notebook loads the Iris dataset directly from `sklearn.datasets.load_iris()`. No external dataset download is required.

## Models
- Logistic Regression
- K-Nearest Neighbours
- Decision Tree
- Random Forest

Models are compared using stratified 5-fold cross-validation on the training set. Each model is then evaluated on a held-out test set using accuracy, macro precision, macro recall, macro F1-score, classification report and confusion matrix.

## Important
Do not submit without running the notebook yourself. Review the actual output, add your own observations to the conclusion, and make sure you can explain the code and metrics.
