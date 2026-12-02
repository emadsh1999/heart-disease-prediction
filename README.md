# Heart Disease Prediction

A small educational machine-learning project that compares classifiers for the
`HeartDisease` label in `data/heart.csv`.

## Results

The notebook uses a stratified 80/20 train/test split with `random_state=42`.
Hyperparameters are selected with 5-fold cross-validation on the training data.
On the held-out test split:

| Model | Accuracy |
| --- | ---: |
| Logistic Regression | 88.59% |
| Gradient Boosting | 87.50% |
| Random Forest | 86.41% |

Logistic Regression had 0.91 precision and 0.88 recall for the disease class on
this test split. These are results from one split, not a guarantee of
generalization or clinical performance.

## Run the notebook

Install the packages listed in `requirements.txt`, then open and run
`heart_disease.ipynb` from the project root. The notebook reads
`./data/heart.csv` and writes `heart_disease_results.png`.

## Dataset and limitations

The dataset is included in `data/heart.csv`. Its original source and
redistribution terms were not documented in this project; verify and add the
appropriate attribution/license information before redistributing it.

This project is for educational purposes only. It is not a medical device and
must not be used for diagnosis, treatment, or clinical decision-making.
