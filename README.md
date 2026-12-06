# Cancer Biomarker Prediction and Classification of Lung Cancer Using Machine Learning on TCGA RNA-Seq Data

Machine-learning workflow to classify lung adenocarcinoma (LUAD), lung squamous cell carcinoma (LUSC) and normal lung tissue from TCGA RNA-Seq data, and to prioritise candidate biomarker genes.

## Dataset
- Source: The Cancer Genome Atlas (TCGA), obtained through UCSC Xena
- 1,139 samples (LUAD, LUSC, Normal) and 38,629 genes
- Split: 911 training samples and 228 independent test samples

## Workflow
1. Data collection and cleaning
2. Exploratory data analysis
3. ANOVA F-test feature selection (top 500 genes)
4. Model training and evaluation (Logistic Regression, Random Forest and other classifiers)
5. Consensus biomarker ranking (ANOVA + Random Forest importance + Logistic Regression weights)

## Results (test set)

| Model | Accuracy (%) | Macro F1 | Weighted F1 |
|---|---|---|---|
| Logistic Regression | 94.74 | 0.9552 | 0.9473 |
| Random Forest | 94.74 | 0.9551 | 0.9472 |

Logistic Regression also reached a ROC-AUC of 0.9918 and a 5-fold cross-validation score of 0.9616.

![Confusion matrices](confusion_matrices_comparison.svg)

## Candidate biomarkers
KRT5, DSC3, BNC1, NECTIN1, KRT6A, MIR205HG, CLCA2, TRIM29 and DSG3 were ranked highly by the consensus approach. These genes are model-selected candidates, not confirmed diagnostic biomarkers.

![Top 15 consensus biomarkers](top15_biomarkers_consensus.png)

![Top 6 biomarker expression](top6_biomarkers_class_expression.png)

## Files
- `model _evaluation_summary`: overall model performance
- `top_biomarkers_consensus.csv`: consensus biomarker ranking
- Jupyter notebook: full analysis code

## How to run
1. Download the TCGA LUAD and LUSC expression data from UCSC Xena.
2. Install the libraries: pandas, numpy, scikit-learn, matplotlib, seaborn, xgboost, jupyter.
3. Open the notebook and run the cells in order.

## Author
Samreen Bhurgri, MS Bioinformatics
