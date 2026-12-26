# OIBSIP Data Science – Task 4: Email Spam Detection

This project uses the UCI SMS Spam Collection, a public labelled ham/spam text dataset recommended by the Oasis Infobyte task brief. It contains SMS messages rather than full email bodies; describe the project accurately as SMS spam detection.

Dataset: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

## Files
- `Email_Spam_Detection.ipynb` – complete notebook
- `README.md` – setup and project notes
- `requirements.txt` – dependencies

## Setup
Python 3.9+ recommended:
```bash
python -m venv .venv
```
Windows: `.venv\\Scripts\\activate`
macOS/Linux: `source .venv/bin/activate`

Install and launch:
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `Email_Spam_Detection.ipynb` and run all cells. The notebook downloads the UCI dataset automatically. If download fails, download the dataset ZIP from the UCI page, extract `SMSSpamCollection`, and place it beside the notebook or in `data/`.

## Models and evaluation
Multinomial Naive Bayes and Logistic Regression with TF-IDF. Evaluation includes accuracy, spam precision, spam recall, spam F1, classification reports, confusion matrices and error examples. TF-IDF is fitted inside pipelines to avoid test-data leakage.
