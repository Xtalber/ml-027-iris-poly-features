# Iris Botanical — Polynomial Feature Interaction

Botanical Taxonomy: Degree-2 interaction feature expansion with L2 regularization on the Iris Botanical dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`LogisticRegression`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9333, f1=0.9333 |
| RandomForest | accuracy=0.9333, f1=0.9333 |
| ExtraTrees | accuracy=0.9, f1=0.8997 |
| HistGradientBoosting | accuracy=0.9333, f1=0.9333 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-02-20`) represent a synthetic retrospective demonstration timeline.
