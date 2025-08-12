# Codon Usage Classification - CAP6545 Final Project

This project analyzes codon usage frequencies across species to classify their biological kingdoms using multiple machine learning approaches, including deep learning models. The work follows the CRISP-DM methodology and is part of the CAP6545 course.

## 📁 Project Structure

- **Dataset**: Curated from the CUTG database and preprocessed to categorize entries into specific biological groups (e.g., bacteria, archaea, plasmids).
- **Notebook**: `CAP6545_Final_Project_Final_Version.ipynb` contains all steps from preprocessing to evaluation.
- **Models Used**:
  - Random Forest (Baseline)
  - XGBoost
  - CatBoost with Optuna tuning
  - Multi-Layer Perceptron (PyTorch)
  - TabTransformer (pytorch-tabular)

## 🧪 Methodology

### 1. Data Preparation
- Loaded codon usage dataset and reclassified taxonomic groups.
- Extracted features from normalized codon frequencies.
- Applied `LabelEncoder`, `StandardScaler`, and SMOTE for balancing.

### 2. Model Training
- Trained various classifiers with stratified train-test splits.
- Used PyTorch for deep learning models and `pytorch-tabular` for TabTransformer.
- Applied Optuna for hyperparameter tuning on CatBoost and TabTransformer.

### 3. Evaluation
- Metrics: Accuracy, Precision, Recall, Macro/Micro/Weighted F1-score, AUC.
- Visualization: Confusion matrices and learning curves.

## 🛠️ Key Technologies

- Python (pandas, scikit-learn, matplotlib, seaborn)
- PyTorch + Optuna + pytorch-tabular
- CatBoost, XGBoost, Random Forest

## 📊 Results Summary

- MLP and TabTransformer performed best in macro F1-score after applying SMOTE and tuning.
- TabTransformer captured both categorical (DNAtype) and continuous codon patterns well.
- CatBoost was efficient and robust with GPU support and early stopping.

## 🚀 How to Run

1. Clone the repository or open the notebook in a Jupyter environment.
2. Install dependencies:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn catboost optuna pytorch-tabular
   ```
3. Run each cell sequentially to preprocess, train, and evaluate.

## 📌 Notes

- The dataset is derived from manually curated CUTG files.
- SMOTE is only applied to training data to avoid data leakage.
- Evaluation includes both statistical metrics and visual analysis.
