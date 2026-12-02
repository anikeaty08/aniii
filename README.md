# Phishing Website Detection

Case study for **Machine Learning (BAI503)**, BMS Institute of Technology and Management (VTU), Dept. of AI & ML.

**Problem:** identify legitimate and phishing websites using URL length, IP addresses in the URL, URL-shortening services, SSL information and suspicious URL patterns. Perform feature selection and evaluate detection performance.

## Run it

Everything is in one notebook: [`phishing_pipeline.ipynb`](phishing_pipeline.ipynb). The first cell downloads the dataset from UCI (internet needed). Open it and choose **Run All** (about 5 minutes on a laptop CPU).

The notebook has about 140 cells: loading, cleaning, EDA, grouped splits, encoding, feature selection, 17 models, tuning, ensembles, confusion matrices, error analysis and importance. The numbers in this README come from the full study.

## Dataset

- **UCI Phishing Websites** (donated 2015), file `Training Dataset.arff`: https://archive.ics.uci.edu/dataset/327/phishing+websites
- 11,055 websites, 30 features plus the label. No missing values.
- Feature values are rule-based scores: `-1` phishing-like, `0` suspicious, `1` legitimate-like. The features fall into four groups: URL and address bar (12), page content links (6), HTML and JavaScript (5), domain reputation (7).
- Target recoded as phishing = 1, legitimate = 0.

## What we did

1. **Cleaning.** 5,206 of 11,055 rows (47%) were exact duplicates. Removing them left 5,849 unique rows (51.6% phishing). 64 feature patterns appear with both labels, so no model can get below a 1.09% error.
2. **Leakage-safe split.** Rows with identical features form a group and always stay on the same side of a split. We held out 20% for testing (1,176 rows) and used 5 grouped, stratified folds on the rest. The test set was scored once, at the end.
3. **Feature selection.** We compared five methods (mutual information, chi-squared, L1 logistic regression, tree importance, RFE). 25 features score almost the same as all 30 (ROC-AUC 0.9919 vs 0.9922). Dropped: `double_slash_redirecting`, `port`, `on_mouseover`, `RightClick`, `Iframe`.
4. **Models.** 19 models from a baseline up to FT-Transformer, tuned with Optuna on the same 5 folds. The final model averages the probabilities of LightGBM, XGBoost, CatBoost, AdaBoost and Extra Trees.

![Workflow](images/d_flowchart.png)

## Results

Final model on the untouched test set:

| Metric | Score |
|---|---|
| Accuracy | 0.9549 |
| F1 | 0.9562 |
| ROC-AUC | 0.9939 |
| MCC | 0.9098 |
| Precision / Recall | 0.9586 / 0.9539 |

5-fold CV ROC-AUC matched this (0.9936), so we saw no sign of overfitting our choices. The top eight models were within the fold-to-fold spread (0.0012 to 0.0025), so we cannot say one of them is truly better. Every tree ensemble beat every neural model and the SVM.

![Confusion matrix](images/f_confusion.png)

The test confusion matrix has 544 true negatives, 25 safe sites flagged, 28 phishing sites missed and 579 caught.

## Key findings

**Duplicates inflate scores.** On the raw data, a random split scored 96.99% accuracy. The same data with a grouped split scored 95.54%. The 1.45-point gap is leakage: 65% of validation rows had an exact copy in training.

![Leakage](images/f_leakage.png)

**Two features carry most of the signal.** `SSLfinal_State` (24.8%) and `URL_of_Anchor` (22.6%) make up 47% of the average importance across four tree models. The FT-Transformer's attention picked the same two.

![Feature importance](images/f_importance.png)

**Class balance changed after cleaning.** Removing duplicates took out far more legitimate rows (3,327) than phishing rows (1,879), so phishing went from 44.3% to 51.6%.

![Class balance](images/f_class_balance.png)

**Where the model fails.** 82% of the missed phishing sites had a good SSL score, so phishing sites with valid certificates fool the strongest feature.

## Limitations

- The dataset is old and has only 30 rule scores, with no URL text or page content.
- 51.6% phishing is not real life. With a 1% phishing rate most alerts would be false alarms.
- The transformers were lightly tuned (2 to 3 trials, CPU only).
- CV scores are slightly optimistic because tuning used the same folds.

## Files

| File | Purpose |
|---|---|
| `phishing_pipeline.ipynb` | Runnable pipeline that downloads the dataset |
| `images/` | Figures used in this README |
