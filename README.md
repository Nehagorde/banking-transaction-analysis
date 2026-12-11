# Banking & Financial Transaction Analysis

End-to-end analysis of 50,000 banking transactions (1,000 customers, 1 year): spending trends, channel usage, **fraud/anomaly detection** and **customer segmentation**.

> Dataset is **synthetic** (generated in `src/generate_data.py`), with ~1% injected suspicious transactions to validate the detection model. No real customer data is used.

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Key Features
- Monthly volume & category-wise spend analysis
- Channel mix (UPI / Card / NetBanking / ATM / Branch)
- Day-vs-hour activity heatmap
- Anomaly detection with **Isolation Forest** (precision/recall 0.72 on injected fraud)
- Customer segmentation with **KMeans** (Low / Mid / High value)

## Results
| Metric | Value |
|---|---|
| Transactions analysed | 50,000 |
| Total volume | ~Rs 23.4 Cr |
| Anomaly detection F1 (fraud class) | 0.72 |
| Customer segments | 3 (Low / Mid / High value) |

## Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
python src/generate_data.py
python src/analysis.py
```
Charts and CSVs are saved in `outputs/`.

## Future Work
Streamlit/Power BI dashboard, supervised fraud model (XGBoost), SQL layer.
