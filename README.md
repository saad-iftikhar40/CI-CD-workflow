# Fraud Detection Pipeline

A compact ML pipeline for the IEEE CIS Fraud Detection dataset.

## Repository structure

- `data/` — raw input files and submission templates
- `pipeline/fraud_pipeline.py` — Kubeflow pipeline definition + YAML compiler
- `pipeline/src/` — executable pipeline components:
  - `ingestion.py` — merge transaction and identity data
  - `preprocessing.py` — impute, encode, split, and resample
  - `train_models.py` — train XGBoost, LightGBM, and hybrid models
  - `evaluate.py` — compute AUC, precision, recall, F1, and business cost
  - `explainability.py` — generate SHAP feature importance output
  - `drift_simulation.py` — simulate time-based distribution drift
- `infrastructure/` — Kubernetes deployment manifest
- `monitoring/` — Prometheus and Grafana observability config
- `deliverables/` — final deliverables folder

## Key workflow

1. Ingest `data/train_transaction.csv` and `data/train_identity.csv`
2. Preprocess merged data with missing-value handling, target encoding, and SMOTE
3. Train baseline and cost-sensitive models with XGBoost, LightGBM, and a feature-selection hybrid
4. Evaluate performance and business impact on validation data
5. Generate explainability plots via SHAP
6. Simulate distribution drift for post-deployment testing
7. Compile the Kubeflow pipeline YAML from `pipeline/fraud_pipeline.py`

## Running the components

Install dependencies:

```bash
pip install -r requirements.txt
```

Example execution:

```bash
python pipeline/src/ingestion.py \
  --transaction_path data/train_transaction.csv \
  --identity_path data/train_identity.csv \
  --output_path data/processed/merged.parquet

python pipeline/src/preprocessing.py \
  --input_path data/processed/merged.parquet \
  --output_dir data/processed

python pipeline/src/train_models.py \
  --input_dir data/processed \
  --output_dir models

python pipeline/src/evaluate.py \
  --model_path models/xgb_cost.joblib \
  --data_dir data/processed

python pipeline/src/explainability.py \
  --model_path models/xgb_cost.joblib \
  --data_dir data/processed \
  --output_dir explainability

python pipeline/src/drift_simulation.py \
  --input_path data/processed/merged.parquet \
  --output_dir data/drift
```

Compile the pipeline definition:

```bash
python pipeline/fraud_pipeline.py
```

## Notes

- The pipeline uses Python 3.9 in its Kubeflow component definitions.
- The code is designed for the IEEE CIS Fraud Detection training dataset and produces parquet-formatted intermediate datasets.
- `requirements.txt` lists the needed ML, explainability, and monitoring libraries.
