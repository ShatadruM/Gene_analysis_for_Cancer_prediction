# Pan-Cancer Gene Expression Classifier

Classifying five tumor types from RNA-Seq gene expression data using statistical feature selection and machine learning.

## Overview

This project uses the [TCGA Pan-Cancer RNA-Seq dataset](https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq) to classify tumor samples into five cancer types based on the expression levels of over 20,000 genes. The core challenge is a classic high-dimensional, low-sample-size problem — 801 patient samples, but 20,531 gene features — which required careful dimensionality reduction before any model could be trained effectively.

**Cancer types classified:**
- BRCA (Breast invasive carcinoma) — 300 samples
- KIRC (Kidney renal clear cell carcinoma) — 146 samples
- LUAD (Lung adenocarcinoma) — 141 samples
- PRAD (Prostate adenocarcinoma) — 136 samples
- COAD (Colon adenocarcinoma) — 78 samples

## Dataset

- **Samples:** 801
- **Features:** 20,531 gene expression values per sample (RNA-Seq)
- **Source:** TCGA (The Cancer Genome Atlas) Pan-Cancer dataset

## Workflow

### 1. Data Cleaning
- Merged expression data with class labels on sample ID.
- Checked for and confirmed no missing values across the full 20,531-gene matrix.

### 2. Variance Filtering
- Computed per-gene variance across all samples.
- Found **267 genes with zero variance** (no expression differences across any sample) — these carry no classification signal and were dropped immediately.
- Explored the variance distribution: heavily right-skewed, with a small number of high-variance genes and a long tail of low-variance ones (median variance ≈ 0.80, max ≈ 44.76).

### 3. Dimensionality Reduction & Visualization
- Standardized the feature matrix (zero mean, unit variance) and applied **PCA** to visualize class separability.
- The first two principal components captured **~19.3% of total variance** (PC1: 10.5%, PC2: 8.8%) — a 2D scatter plot showed visible clustering by cancer type, especially for PRAD, confirming that the classes are genuinely separable in gene expression space rather than randomly distributed.

### 4. Train/Test Split
- Stratified 80/20 split (640 train / 161 test) to preserve class proportions, done **before** feature selection to avoid data leakage.

### 5. Feature Selection
- Applied **ANOVA F-test (`SelectKBest`)** on the training set to rank genes by how well each one discriminates between the five tumor classes.
- Selected the **top 500 genes** out of 20,531 — a ~97.5% reduction in feature space.
- Top-ranked gene (`gene_9175`) had an F-score of **3836**, far above the next tier — a boxplot confirmed this gene shows a distinct, elevated expression pattern specifically in PRAD samples compared to the other four cancer types.

### 6. Modeling
Three classifiers were trained on the 500 selected genes and evaluated on the held-out test set:
 
| Model | Accuracy |
|---|---|
| **Logistic Regression** | **99.38%** |
| Random Forest | 98.76% |
| **SVM (RBF kernel)** | **99.38%** |
 
Logistic Regression and SVM tied for the best performance, each misclassifying only 1 of 161 test samples. Random Forest performed marginally behind, with its main confusion between BRCA and LUAD. All three models achieved near-perfect precision and recall for COAD, KIRC, and PRAD, suggesting the 500 selected genes carry a strong, largely linearly-separable signal — which is consistent with the clean class separation already visible in the PCA projection.

### 7. Feature Importance Validation
To sanity-check whether the statistically selected genes were actually meaningful to the model (and not just artifacts of the ANOVA test), Random Forest feature importances were compared against the ANOVA F-scores using **Spearman rank correlation**:

- **Spearman ρ = 0.338** (p < 0.001)

This moderate, statistically significant correlation indicates that while the two methods don't agree perfectly, they converge on many of the same genes. Random Forest — being a nonlinear, interaction-aware model — surfaces some genes that ANOVA misses (and vice versa), but several genes were flagged as important by **both** independent methods:

- `gene_7964`, `gene_220`, `gene_15895`, `gene_18135`, `gene_7896`

Genes agreed upon by two fundamentally different selection approaches are stronger candidates for genuine biological relevance than genes ranked highly by only one method.

## Key Findings

1. **Massive dimensionality reduction is achievable without hurting accuracy.** Cutting the feature space from 20,531 genes down to 500 (via ANOVA F-test) still enabled ~99% classification accuracy — most of the raw gene expression data was redundant or non-discriminative for this task.
2. **Zero-variance genes are common in RNA-Seq data.** Over 1% of all genes (267/20,531) showed no expression variance at all across 801 samples and were pure noise from a modeling perspective.
3. **Tumor types are linearly separable in reduced expression space.** Even a simple 2-component PCA projection — capturing less than 20% of total variance — showed visible clustering by cancer type, suggesting the underlying biological signal is strong.
4. **Ensemble methods slightly outperform linear models on this data**, and cross-validating feature importance across two different selection methods (ANOVA vs. Random Forest) is a useful way to build confidence in which genes are driving predictions, rather than trusting a single ranking method in isolation.

## Tech Stack

`Python` · `Pandas` · `NumPy` · `Scikit-learn` · `Matplotlib` · `Seaborn`

## Repository Structure

```
├── data.csv          # Gene expression matrix (801 x 20531)
├── labels.csv         # Cancer type labels per sample
├── notebooks         # Full analysis: EDA, PCA, feature selection, modeling
├── tinkering.ipynb      
└── README.md
```
