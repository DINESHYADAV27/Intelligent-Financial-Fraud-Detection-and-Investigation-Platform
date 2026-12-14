# Intelligent Financial Fraud Detection & Investigation Platform

A reproducible end-to-end fraud analytics project using Python, SQL, machine learning,
Streamlit, FastAPI, Microsoft Excel and Power BI.

## Dataset
Use the public **Credit Card Fraud Detection** dataset (ULB / Worldline), commonly
distributed through Kaggle as `creditcard.csv`. It contains anonymized features
`V1`–`V28`, `Time`, `Amount`, and target `Class` (1 = fraud, 0 = legitimate).

Download the CSV from the dataset's public Kaggle page:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Place the file at `data/raw/creditcard.csv`. The dataset is not bundled in this
repository. Review the dataset license/terms before redistribution.

## Quick start
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m src.train
python -m src.export_excel
streamlit run app/streamlit_app.py
```

Run the API separately:
```bash
uvicorn api.main:app --reload
```
Open API docs at http://127.0.0.1:8000/docs.

## Project workflow
1. Put `creditcard.csv` in `data/raw/`.
2. `python -m src.train` validates/cleans data, performs a stratified train/test split,
   compares Logistic Regression, Random Forest and (when installed) XGBoost, selects
   the best model by average precision, fits an Isolation Forest, calculates risk
   scores, and writes evaluation artifacts.
3. `python -m src.export_excel` creates a multi-sheet Excel workbook.
4. Open `outputs/powerbi/` in Power BI Desktop and follow `docs/POWER_BI_GUIDE.md`.
5. Launch Streamlit for transaction review and case investigation.

## Important methodology
- Split data before resampling. SMOTE is applied only to the training partition.
- The test set retains the original class distribution.
- Model selection uses average precision (PR-AUC), not accuracy.
- Report precision, recall, F1, average precision, ROC-AUC and confusion matrix.
- The default alert threshold is configurable in `config.py`. Tune it against
  investigation capacity and the cost of missed fraud vs false alerts.
- This is an educational prototype, not a production banking control. Validate
  security, drift, fairness, latency, governance and regulatory requirements before use.

## Outputs
- `outputs/metrics.json`: evaluation metrics for each model.
- `outputs/predictions.csv`: held-out test transactions, labels, probabilities,
  anomaly score, risk score and alert status.
- `outputs/feature_importance.csv`: model feature importance when available.
- `outputs/fraud_investigation.xlsx`: Excel workbook.
- `outputs/powerbi/`: clean CSV tables for Power BI.
- `models/`: trained model and preprocessing artifacts.

## Suggested Power BI pages
1. Executive Overview: transactions, fraud count, fraud rate, flagged value, precision/recall.
2. Fraud Trends: fraud by time bucket, amount band and transaction sequence.
3. Investigation Queue: searchable table with risk score, probability, anomaly score and status.
4. Model Performance: precision, recall, F1, PR-AUC and confusion matrix.

## Suggested Excel use
The workbook includes KPI summary, model comparison, investigation queue and all scored
test transactions. Use filters, conditional formatting and PivotTables to investigate.
