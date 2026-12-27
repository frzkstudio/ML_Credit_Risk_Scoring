# Credit risk scoring · LendingClub

[View notebook](source%20code%20-%20Credit%20risk%20scoring.ipynb) · [Presentation (PDF)](presentation.pdf) · [Portfolio](https://github.com/frzkstudio/portofolio)

Which historical loan statuses should count as a risk event, and how often does a classifier miss one? This project compares four classifiers and examines a tuned decision tree.

## Defining the outcome

The notebook maps default, charge-off (including the credit-policy variant), and payments 31–120 days late to the positive class. Recall measures the share of those flagged cases the model detects. Precision measures how many predicted positives match the label.

## Analysis

- Derive the target from `loan_status` and remove that column from the predictors.
- Compare logistic regression, Gaussian Naive Bayes, a decision tree and XGBoost.
- Explore tree hyperparameters with randomized search. Compare confusion matrices, recall and ROC curves.

## Reproducing the analysis

The notebook expects `loan_data_2007_2014.csv` alongside it. The original loan records are external. The saved notebook and slides contain the analysis for review.

For an independent evaluation, keep the test rows outside every preprocessing and tuning step. The original notebook includes a search on the full dataset as well as a search on the training split.
