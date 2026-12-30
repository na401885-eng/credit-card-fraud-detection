# Credit Card Fraud Detection

Course project for AI and Data Analytics (15350), Princess Sumaya University for Technology.

**Authors:**  Nooraldeen Majdalany (20240377) ,Anas Abdulraheem (20240373)

## The problem

Detect fraudulent card transactions when only about 0.17% of them are fraud. We compare a simple baseline (logistic regression) with a random forest.

## The dataset

Credit Card Fraud Detection, Machine Learning Group, Université Libre de Bruxelles:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

The file is too large for this repository. Download it from the link and put `creditcard.csv` in the same folder as the notebook.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook fraud_detection.ipynb
```

Then choose **Run > Run All Cells**. It takes a few minutes, mostly to train the random forests. The plots are saved in `figures/`.

Tested with Python 3.13, scikit-learn 1.9.1, pandas 3.0.5, numpy 2.5.3 and matplotlib 3.11.2. Other versions may give slightly different numbers.

## Results on the test set

| Model | Precision | Recall | F1 | ROC AUC | PR AUC |
|---|---|---|---|---|---|
| Logistic regression | 0.829 | 0.716 | 0.768 | 0.951 | 0.694 |
| Random forest | 0.985 | 0.705 | 0.822 | 0.943 | 0.813 |

The random forest catches 67 of 95 frauds with 1 false alarm. Logistic regression catches 68 with 14 false alarms.

## Files

- `fraud_detection.ipynb`: all the code, step by step
- `requirements.txt`: Python packages
- `figures/`: plots used in the report

## AI use

We used an AI assistant (Claude, by Anthropic) to draft the code and the report.
