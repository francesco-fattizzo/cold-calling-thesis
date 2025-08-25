# cold-calling-thesis

This repository contains the R scripts used in my Bachelor thesis:  
**"Does the Timing of B2B Cold Calls Influence Conversion Outcomes?"**

## Contents
- scripts/ → R code for data preparation, model training (MNL, Random Forest, XGBoost), and evaluation.
- results/ → Selected figures and tables exported from R.
- data/→ (Not shared due to confidentiality. A synthetic sample dataset is provided instead.)

## How to Run
1. Clone or download this repository.
2. Open the `.R` or `.Rmd` file in RStudio.
3. Install the required R packages:
   ```r
   install.packages(c("tidyverse", "caret", "nnet", "pROC", "randomForest", "xgboost", "smotefamily"))
