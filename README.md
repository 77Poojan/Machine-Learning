# Machine Learning Practice

A collection of Jupyter notebooks for learning and practicing machine learning concepts, data preparation techniques, and model building.

## Topics

- **Understanding Data** - Exploratory data analysis, univariate and multivariate analysis
- **Feature Engineering** - Encoding, pipelines, date features, binning, and transformers
- **Feature Construction** - Feature creation and train/test splitting
- **Feature Extraction** - Dimensionality reduction with PCA
- **Handling Missing Values** - CCA, imputation, missing indicators, and KNN imputation
- **Outliers** - IQR, Z-score, percentile, and winsorization techniques
- **Linear Regression** - Simple, multiple, and from-scratch implementations
- **Gradient Descent** - Gradient descent examples

## Project Structure

```text
.
├── csv_files/                 # Sample datasets used by the notebooks
├── models/                    # Saved model and pipeline objects
├── Understanding Data/
├── Feature Construction/
├── Feature Engineering/
├── Feature Extraction/
├── Handling Missing Values/
├── Outliers/
├── Linear Regression/
├── Gradient Descent/
├── placement.ipynb
└── model.pkl
```

## Getting Started

1. Install Python 3 and Jupyter Notebook or JupyterLab.
2. Install common data science packages:

   ```bash
   pip install jupyter numpy pandas matplotlib seaborn scikit-learn
   ```

3. Start Jupyter from this folder:

   ```bash
   jupyter notebook
   ```

4. Open a notebook and run its cells in order.

## Notes

- Dataset paths are generally relative to the notebooks or this repository folder.
- The files are intended for learning and experimentation, so their organization and approaches may vary.
