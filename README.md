# attrition_prediction_framework

An Explainable and Optimised Attrition Prediction Framework for Academic Project Management Using Ensemble Learning, SMOTE and XAI.

## Dataset

`employee_data.csv` (version 2) from Kaggle:
https://www.kaggle.com/datasets/ravindrasinghrana/employeedataset

The notebook downloads it automatically using KaggleHub.

## Run in Google Colab

1. Download `Siddanta_Attrition_Prediction_Framework.ipynb` from this repository.
2. In [Google Colab](https://colab.research.google.com), choose **File > Upload notebook**.
3. Make sure this has been run in a cell at the top:
   ```
   !pip install catboost
   ```
4. Choose **Runtime > Run all**.

## Run locally

1. Download or clone this repository.
2. Install the libraries:
   ```
   pip install notebook numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost lightgbm catboost shap kagglehub
   ```
3. Start Jupyter with `jupyter notebook`.
4. Open `Siddanta_Attrition_Prediction_Framework.ipynb` and run all cells.

## If the dataset download fails

- Add your Kaggle credentials (`KAGGLE_USERNAME` and `KAGGLE_KEY`), using **Secrets** in Colab or environment variables locally, or
- Download `employee_data.csv` manually and set `LOCAL_CSV` in the notebook to its file path.

## Outputs

Figures and result tables are saved in the `outputs` folder. Model tuning may take several minutes or longer. Results may differ slightly with different library versions.
