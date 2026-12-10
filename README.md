# Cyber Threat Predictive Analytics Using Machine Learning

BSc final-year project (University of West London). Tests whether classical machine learning

models can predict attack severity, attack signature and anomaly score from network security

log features, and evaluates every result against a majority-class baseline.

**Author:** Aryan Hariname | LinkedIn

## Results

Each task uses an 8,000-record test set from an 80/20 split of the 40,000-record dataset. The classification tasks use stratified splits; the regression task uses a standard train/test split.

| Task | Model | Accuracy | Majority-class baseline |

|---|---|---|---|

| Severity level (3 classes) | Decision Tree | 33.20% | 33.59% |

| Severity level (3 classes) | Logistic Regression | 33.35% | 33.59% |

| Attack signature (2 classes) | SVM | 50.89% | 50.19% |

| Attack signature (2 classes) | KNN | 49.05% | 50.19% |

Anomaly score (Linear Regression): MSE = 840.56, R² = -0.0002.

**No model meaningfully outperformed its baseline.** The SVM achieved only a 0.70-percentage-point improvement over the majority-class baseline. The small difference does not establish meaningful predictive improvement. The severity models also performed slightly below their baseline.

## Dataset

[Incribo's synthetic cybersecurity attacks dataset](https://www.kaggle.com/datasets/teamincribo/cyber-security-attacks): 40,000 records, 25 columns, **synthetic**, so findings describe this dataset and not real network traffic.

The CSV is not included; download cybersecurity_attacks.csv from the source above.

Five columns (Malware Indicators, Alerts/Warnings, Proxy Information, Firewall Logs,

IDS/IPS Alerts) appear to be blank when nothing is recorded, so blanks are filled with "None" and

not dropped. The geo-location labels pair Indian cities with states they don't belong to (for example "Agra, Sikkim" and "Ghaziabad, Meghalaya"), and each location appears only a few times, which is consistent with randomly generated data.

## Method
- Exploratory analysis: severity against anomaly score, malware indicators and attack type
  against severity, and geo-location heatmaps.
- One-hot encoding of the categorical features; stratified 80/20 split for the classifiers and a plain 80/20 split for the regression (random_state=50)
- Severity: Decision Tree and Logistic Regression on Malware Indicators and Attack Type
  (balanced class weights).
- Attack signature: SVM and KNN (k=3) on Alerts/Warnings and Attack Type.
- Anomaly score: Linear Regression on Attack Type and Malware Indicators.
- Metrics: accuracy, confusion matrix, precision, recall and F1, MSE and R², with the
  majority-class baseline printed for every classifier.
## What changed from the submitted project

The submitted notebook dropped every row containing a missing value; its output showed a dataframe of shape (1237, 25). Because the five columns above are blank when nothing was recorded, this discarded about 97% of the data (1,237 of 40,000 rows retained) and left some features constant, so the models were trained on about 990 records and tested on 248. It reported 33.5% (Decision Tree), 31.5% (Logistic

Regression), 52.82% (SVM), 47.18% (KNN) and R² of about 0.00006. This repository contains a corrected run using all 40,000 records, with majority-class baselines and stratified train/test splits for classification. The regression task uses a standard train/test split. Consequently, the results differ from the submitted version.


## Limitations
- Single synthetic dataset; the results say nothing about real attack data.
- Two features per classifier and no hyperparameter tuning or cross-validation.
- The results suggest the selected features may have limited predictive value for the target labels; other feature combinations and modelling approaches have not been explored.
## Run it

```bash
pip install -r requirements.txt
```

Download the dataset, place cybersecurity_attacks.csv next to the notebook, and run cyber_threat_predictive_analytics.ipynb from top to bottom.


## Files
- cyber_threat_predictive_analytics.ipynb: full pipeline with outputs
- requirements.txt: Python dependencies
