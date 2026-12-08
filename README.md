# ReliefF Feature Selection: Does It Help?

An experiment that measures whether **ReliefF feature selection** improves five standard classifiers on 16 datasets. It was the final project for CS 6735 (Machine Learning & Data Mining) at the University of New Brunswick, Winter 2026, built on topic FS6: Relief / ReliefF.

Each classifier is trained twice on every dataset:

1. **Baseline:** on every feature.
2. **ReliefF:** on only the top-*k* features ReliefF ranks as most relevant.

Both versions are compared on accuracy and macro-F1.

## How it works

<div align="center">

| Step | What happens |
|---|---|
| Outer loop | Stratified 10-fold cross-validation on each dataset's `train.csv` |
| Feature ranking | [`skrebate.ReliefF`](https://github.com/EpistasisLab/scikit-rebate) (10 neighbours) scores every feature on the fold's **training split only**, so no test data leaks in. It ranks on a random 1,250-row subsample to keep run time practical |
| Choosing *k* | A 50-tree random forest picks *k* by its macro-F1 in a 3-fold inner CV. The choices are 5 / 10 / 15 for datasets 1–8 (19 features) and 50 / 100 / 150 for datasets 9–16 (265 features) |
| Training | Each classifier is tuned with a 3-fold grid search on macro-F1, inside a mean-impute → standardize → classify pipeline |
| Final test | Each model is retrained on the full `train.csv` and scored once on the held-out `test.csv`, using the median *k* from the folds |

</div>

**Classifiers:** linear SVM, k-nearest neighbours, decision tree, random forest and a multilayer perceptron (scikit-learn).

## Results

These are the mean 10-fold cross-validation scores, averaged over each dataset group. The source is [`results/Results_Submission.xlsx`](results/Results_Submission.xlsx).

<div align="center">

**Datasets 1–8** (19 features, ReliefF keeps 5–15)

| Classifier | Accuracy: baseline → ReliefF | Macro-F1: baseline → ReliefF |
|---|---|---|
| Linear SVM | 0.940 → 0.868 | 0.705 → 0.506 |
| kNN | 0.954 → 0.960 | 0.762 → **0.831** |
| Decision tree | 0.964 → 0.964 | 0.832 → 0.837 |
| Random forest | 0.965 → 0.965 | 0.837 → 0.835 |
| MLP | 0.950 → 0.950 | 0.764 → 0.769 |

**Datasets 9–16** (265 features, ReliefF keeps 50–150)

| Classifier | Accuracy: baseline → ReliefF | Macro-F1: baseline → ReliefF |
|---|---|---|
| Linear SVM | 0.929 → 0.913 | 0.624 → 0.579 |
| kNN | 0.925 → 0.924 | 0.634 → 0.630 |
| Decision tree | 0.940 → 0.935 | 0.642 → 0.637 |
| Random forest | 0.946 → 0.945 | 0.682 → 0.685 |
| MLP | 0.933 → 0.929 | 0.643 → 0.630 |

</div>

**Takeaways**

- **kNN gained the most.** Its distance metric no longer weighs irrelevant features, so its macro-F1 on datasets 1–8 rose from 0.76 to 0.83.
- **Tree models were unaffected.** Decision trees and random forests already pick their own splits, so they held their scores with as little as a quarter of the features.
- **The linear SVM lost ground.** ReliefF ranks features by how well they separate classes locally, near each sample. That doesn't guarantee they're useful to a single linear boundary.
- **Macro-F1 sits well below accuracy throughout.** The classes are imbalanced, so macro-F1 is the more honest metric here.

## Repository layout

```
relieff_experiment.ipynb   Main experiment: cross-validation, then the final held-out test
export_results.ipynb       Turns a results checkpoint into a formatted Excel sheet
Datasets/<1-16>/           train.csv and test.csv for each dataset (label column: Label)
results/                   Checkpoints (.pkl) and formatted result sheets (.xlsx) from our runs
report/                    Primary project report (background on Relief / ReliefF and the plan)
requirements.txt
```

## Running it

```bash
pip install -r requirements.txt
```

Open `relieff_experiment.ipynb` from the repository root, set `GROUP` to `'1-8'` or `'9-16'`, and run all cells. To rerun a single outer fold, set `TARGET_FOLD` to a number from 1 to 10.

The run writes `results/results_checkpoint_<group>.pkl` after each dataset, so an interrupted run keeps its progress, and `results/final_test_results_<group>.pkl` after the held-out test. To turn a checkpoint into an Excel sheet, point `export_results.ipynb` at it.
## Team

- **Sudhish Poojary**
- **Aadesh Kumar**

## References

- R. J. Urbanowicz, M. Meeker, W. La Cava, R. S. Olson and J. H. Moore, "Relief-Based Feature Selection: Introduction and Review," *Journal of Biomedical Informatics*, 2018. [arXiv:1711.08421](https://arxiv.org/abs/1711.08421)
- V. Bolón-Canedo, N. Sánchez-Maroño and A. Alonso-Betanzos, "A review of feature selection methods on synthetic data," *Knowledge and Information Systems*, vol. 34, 2013.
