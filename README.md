# TAKE HOME 
 
## SUMMARY
This project develops a machine learning solution for a retail business client to identify two income groups (≤$50k and >$50k) and create customer segments for targeted marketing campaigns using Census Bureau demographic data. 
 
## Data set
- `census-bureau.data` - Dataset containing 40 demographic and employment variables
- `census-bureau.columns` - Column names/headers for the dataset
## Dependencies
```
pandas
numpy
scikit-learn
xgboost
lightgbm
matplotlib
seaborn
jupyter
```
 
## Installation
```bash

python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
 
pip install pandas numpy scikit-learn xgboost lightgbm matplotlib seaborn jupyter
```
 
## Run code
 
### Option 1: Jupyter Notebook
```bash
jupyter notebook models.ipynb
jupyter notebook data analysis.ipynb

```
Execute cells sequentially to run classification and segmentation models.

## Project Structure
 
### Part 1: Classification Model
- **Objective**: Predict whether individuals earn <$50k or ≥$50k
- **Models Trained**: 
  - HistGradientBoostingClassifier
  - XGBoost
  - LightGBM
  - Logistic Regression (baseline)
- **Evaluation Metrics**: Accuracy, Precision, Recall, AUC-ROC, Confusion Matrix
### Part 2: Segmentation Model
- **Objective**: Create customer segments for targeted marketing
- **Methods Explored**:
  - K-Means Clustering
  - Gaussian Mixture Models (GMM)
  - Hierarchical Clustering
- **Dimensionality Reduction**: PCA
- **Evaluation**: Silhouette scores

## Key Findings Summary
- The report can be accessed using report.pdf file
- Best performing classification model: **XGBoost** with superior AUC-ROC
- Optimal number of segments: **3-4 clusters** based on silhouette analysis
- Top predictive features: Age, hours per week, education level, occupation, capital income
- Segment profiles reveal distinct demographic and employment patterns useful for targeted marketing
