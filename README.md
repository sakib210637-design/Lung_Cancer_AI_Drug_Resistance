# NSCLC Cell-State Transition and Drug Resistance Analysis

## Project Overview
This repository contains the computational pipeline to model therapy-induced drug resistance in Non-Small Cell Lung Cancer (NSCLC). Using single-cell RNA-seq data (GSE134839), we analyze the PC9 cell line treated with Erlotinib over an 11-day time course (D0 to D11).

## Methodology
1. **Data Loading & QC**: Merged data from 6 distinct timepoints. Handled missing values carefully and filtered out dying cells using a 20% mitochondrial threshold.
2. **Dimensionality Reduction**: Selected the top 2,000 highly variable genes. Applied Scikit-Learn PCA and UMAP for visualization, followed by Leiden clustering to identify distinct cell states.
3. **Mathematical Modelling**: Tracked population shifts using Stacked Bar Charts, clearly plotting the progression from the sensitive state (D0) to the resistant state (D11).
4. **Machine Learning (Random Forest)**: Trained a classifier to distinguish between early (D0-D4) and late (D9-D11) resistant states, extracting feature importances to find biomarker genes.

## Key Results
- **Model Accuracy:** 80.98%
- **ROC-AUC Score:** 0.9293
- **Top 10 Biomarker Genes:** `TPM1`, `S100A6`, `EMP1`, `ANXA1`, `NPC2`, `HMGA1`, `S100A4`, `CYP1B1`, `ALDOA`, `RPS27`.
- **Validation:** Feature plots visually confirmed the high expression of these genes in the late-stage D11 clusters.

## Repository Structure
- `NSCLC_CellState_AI_Modelling.ipynb`: The main Jupyter Notebook containing the complete, reproducible pipeline from data loading to ML model training.
- `README.md`: Project documentation and key findings.

## Reproducibility
To reproduce these results, clone this repository and open the notebook in Google Colab. Ensure that the required dataset (GSE134839) is available in your Google Drive.

## Known Limitations
- The model is trained on a single cell line (PC9). External validation on patient-derived datasets is required for clinical relevance.
- The pipeline uses standard normalization; future iterations may incorporate batch effect correction.
