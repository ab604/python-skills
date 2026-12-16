---
name: python-machine-learning
description: Machine learning in Python with scikit-learn, XGBoost and LightGBM — leakage-safe grouped and longitudinal cross-validation, early stopping on inner splits, past-only features in polars, stacking, and honest evaluation. Use when building ML models in Python.
---

# Machine Learning in Python

The Python mirror of the r-machine-learning skill. Examples use a binary
outcome and longitudinal data (repeated rows per subject); column names are
placeholders: `subject_id`, `time`, `outcome`, `score`.

## Core Packages

```bash
uv add scikit-learn xgboost lightgbm polars numpy
```

## The Leakage Rules

1. **Split by subject, not by row** (`StratifiedGroupKFold`, `GroupKFold`).
2. **Fit every learned step inside the training fold**: encoders, scalers,
   imputers, feature selection, tuning. Put them in a `Pipeline`.
3. **Never early-stop on the test fold**: hold out an inner validation split
   of the training fold's subjects.
4. **Features at time t use only data up to t.**
5. **The meta-learner trains on out-of-fold predictions**, and needs its own
   out-of-sample estimate.

## Past-only Longitudinal Features (polars)

Every window function runs per subject with `.over()` after sorting by time.
Without `.over()`, cumulative and rolling functions run across subjects.

```python
import polars as pl
import polars.selectors as cs


def past_only_features(frame: pl.DataFrame, g: str = "subject_id") -> pl.DataFrame:
    return (
        frame.sort(g, "time")
        .with_columns(
            score_lag1=pl.col("score").shift(1).over(g),
            score_change=pl.col("score").diff().over(g),
            score_mean_to_date=(pl.col("score").cum_sum() / pl.col("score").cum_count()).over(g),
            score_roll_mean=pl.col("score").rolling_mean(window_size=3, min_samples=1).over(g),
            score_roll_sd=pl.col("score").rolling_std(window_size=3, min_samples=2).over(g),
            # running sums for an expanding OLS slope (trend to date)
            _n=pl.col("score").cum_count().over(g),
            _st=pl.col("time").cum_sum().over(g),
            _sy=pl.col("score").cum_sum().over(g),
            _sty=(pl.col("time") * pl.col("score")).cum_sum().over(g),
            _stt=(pl.col("time") ** 2).cum_sum().over(g),
        )
        .with_columns(
            score_slope_to_date=pl.when(pl.col("_n") >= 2).then(
                (pl.col("_n") * pl.col("_sty") - pl.col("_st") * pl.col("_sy"))
                / (pl.col("_n") * pl.col("_stt") - pl.col("_st") ** 2)
            )
        )
        .drop(cs.starts_with("_"))
    )
```

The running-sum slope equals `np.polyfit` on the rows up to t, without a
Python loop. It assumes `score` has no nulls; drop or impute them first.

These features assume the outcome is measured after the row's predictors
(for example at t + 1). If the outcome is at t and `score` at t is not known
before it, shift every feature by one more step.

A whole-series `pl.col("score").mean().over(g)` is fine for inference models
but leaks the future into a prediction model.

## Grouped Stratified CV with Inner Early Stopping

```python
import numpy as np
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import GroupShuffleSplit, StratifiedGroupKFold
from xgboost import XGBClassifier

X = features.select(cs.starts_with("score")).to_numpy()
y = features["outcome"].to_numpy()
groups = features["subject_id"].to_numpy()

outer = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=1)
oof = np.zeros(len(y))
fold_of = np.zeros(len(y), dtype=int)

for k, (train, test) in enumerate(outer.split(X, y, groups)):
    inner = GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=1)
    fit_idx, valid_idx = next(inner.split(X[train], y[train], groups[train]))

    model = XGBClassifier(
        n_estimators=1000,
        learning_rate=0.05,
        max_depth=4,
        min_child_weight=5,
        subsample=0.8,
        colsample_bytree=0.8,
        early_stopping_rounds=20,     # constructor argument in xgboost >= 2
        eval_metric="auc",
        random_state=1,
    )
    model.fit(
        X[train][fit_idx], y[train][fit_idx],
        eval_set=[(X[train][valid_idx], y[train][valid_idx])],  # inner split, not test
        verbose=False,
    )
    oof[test] = model.predict_proba(X[test])[:, 1]
    fold_of[test] = k
```

For LightGBM (>= 4.7), pass the inner split as `eval_X=` and `eval_y=` (the
older `eval_set=` is deprecated) and use
`callbacks=[lightgbm.early_stopping(20)]`.

scikit-learn 1.10 removed `penalty=` from `LogisticRegression` (the penalty
follows from `l1_ratio`: 0 ridge, 1 lasso) and deprecated `C` in favour of
`alpha` (`alpha = 1 / C`).

For models with preprocessing, wrap it in a `Pipeline` so it is refitted in
every fold:

```python
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_predict
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

enet = make_pipeline(
    StandardScaler(),
    LogisticRegression(l1_ratio=0.9, alpha=2.0, solver="saga", max_iter=5000),
)
oof_enet = cross_val_predict(enet, X, y, groups=groups, cv=outer, method="predict_proba")[:, 1]
```

## Evaluation

### Pooled vs Per-fold AUC

Report both; they can differ noticeably. In a synthetic test the pooled OOF
AUC was 0.771 and the per-fold mean 0.802 (SD 0.034).

```python
pooled = roc_auc_score(y, oof)
per_fold = [roc_auc_score(y[fold_of == k], oof[fold_of == k]) for k in range(5)]
print(f"pooled {pooled:.3f}; per-fold {np.mean(per_fold):.3f} ± {np.std(per_fold, ddof=1):.3f}")
```

Differences between models smaller than the per-fold SD are not evidence
that one model is better.

### Calibration

With class reweighting (`scale_pos_weight`, `class_weight="balanced"`),
predicted probabilities are distorted. If probabilities matter, recalibrate
on held-out data (`CalibratedClassifierCV` with grouped CV) and report the
Brier score (`sklearn.metrics.brier_score_loss`) alongside AUC.

## Stacking

Train the meta-learner on OOF predictions, then estimate **its** performance
out of sample with the same grouped CV:

```python
meta_X = np.column_stack([oof_xgb, oof_lgb, oof_enet])
stack = LogisticRegression()

stack_oof = cross_val_predict(
    stack, meta_X, y, groups=groups,
    cv=StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=2),
    method="predict_proba",
)[:, 1]
print("stack OOF AUC:", roc_auc_score(y, stack_oof))
print("weights:", stack.fit(meta_X, y).coef_)   # negative weight: drop that model
```

Always compare against the simple average of the base models; with few models
the learned stack is often within noise of it.

## Hyperparameter Tuning

Tuning is a learned step. Use nested CV: tune inside each outer training fold
(`GridSearchCV(..., cv=StratifiedGroupKFold(...))` fitted with `groups=`),
score once on the outer test fold.

## Saving Models

```python
model.save_model("models/xgb.ubj")          # xgboost: portable native format
lgb_model.booster_.save_model("models/lgb.txt")  # lightgbm
import skops.io as sio                      # sklearn: safer than pickle
sio.dump(enet, "models/enet.skops")
```

Never load a pickle or joblib file from an untrusted source: loading runs code.

## Anti-Patterns

```python
KFold(5).split(X)                           # rows from one subject on both sides
model.fit(X_tr, y_tr, eval_set=[(X_te, y_te)])  # early stopping on the test fold
scaler.fit(X)                               # fitted on all data before splitting
pl.col("score").cum_sum()                   # missing .over("subject_id"): crosses subjects
roc_auc_score(y, stack.fit(meta_X, y).predict_proba(meta_X)[:, 1])  # in-sample stack AUC
```
