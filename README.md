# NEXUS-CX: E-Commerce Customer Satisfaction Prediction

NEXUS-CX explores customer support interactions and trains machine learning and neural network models to predict customer satisfaction (CSAT) scores. The project includes the exploratory data analysis, model experiments, a compact end-to-end notebook, and the final project report.

## Project files

- `eda_process.py` — exploratory analysis, cleaning, feature engineering, and prepared dataset export.
- `experiment01.py` — neural network experiment.
- `ML_pipleline.py` — machine learning and neural network pipeline.
- `NEXUS_CX_Compact.ipynb` — compact notebook for the end-to-end workflow.
- `NEXUS_CX_Project_Report.pdf` and `.docx` — project report.

## Data

The source and prepared CSV files are intentionally excluded from this repository because their redistribution terms and privacy characteristics have not been established. Obtain the dataset from its authorized source before running the project. The EDA script expects `eCommerce_Customer_support_data.csv` in its working directory and writes `Shopzilla_EDA_Prepared.csv`. The modeling scripts and notebook currently expect the prepared file at `/content/Shopzilla_EDA_Prepared.csv` (Google Colab); update `DATA_PATH` for another environment.

## Running

The notebooks and scripts were authored for Google Colab. Upload the authorized dataset(s), install the required Python packages, and run the EDA workflow before the modeling workflow. Model scripts save generated artifacts and metrics under their configured output directories; generated artifacts are excluded from Git.

The modeling code uses common scientific Python packages including NumPy, pandas, scikit-learn, SciPy, Matplotlib, Seaborn, TensorFlow, and Joblib. The EDA notebook also uses IPython/Jupyter.

## Notes

The Python files are exported from Colab notebooks and retain their original notebook metadata and paths. Use `NEXUS_CX_Compact.ipynb` for the shorter walkthrough.
