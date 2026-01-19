# Identify Customer Segments

Unsupervised learning project for Udacity's AI Programming nanodegree.

## Project Overview

Use unsupervised learning techniques to identify segments of the German population that form the core customer base for a mail-order sales company. Data provided by Bertelsmann Arvato Analytics.

## Setup Instructions

### 1. Create the conda environment

```bash
conda env create -f environment.yml
conda activate customer-segments
```

### 2. Add your data files

Copy your downloaded CSV files to this directory:
- `Udacity_AZDIAS_Subset.csv` (891,211 rows × 85 columns)
- `Udacity_CUSTOMERS_Subset.csv` (191,652 rows × 85 columns)

**Important:** These files are already in `.gitignore` and will NOT be committed.

### 3. Launch Jupyter

```bash
jupyter notebook Identify_Customer_Segments.ipynb
```

## Project Structure

```
identify-customer-segments/
├── .gitignore                      # Protects data files from git
├── environment.yml                 # Conda environment specification
├── README.md                       # This file
├── Data_Dictionary.md              # Feature descriptions
├── AZDIAS_Feature_Summary.csv      # Feature types and missing value codes
├── Identify_Customer_Segments.ipynb # Main project notebook
├── Udacity_AZDIAS_Subset.csv       # [YOU ADD] General population data
└── Udacity_CUSTOMERS_Subset.csv    # [YOU ADD] Customer data
```

## Data Reminder

Per the Arvato Bertelsmann agreement:
- Data must be deleted within 2 weeks of project completion
- Data must NOT be uploaded to any public repository

## Workflow Summary

1. **Preprocessing** - Clean data, handle missing values, re-encode features
2. **Feature Transformation** - Scale features, apply PCA
3. **Clustering** - K-means on general population, apply to customers
4. **Analysis** - Compare cluster distributions to identify target segments
