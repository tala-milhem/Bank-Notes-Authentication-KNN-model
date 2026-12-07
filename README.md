
# Banknote Authentication Using KNN

## Overview
A Machine Learning project that classifies genuine and counterfeit banknotes using the K-Nearest Neighbors (KNN) algorithm.

## Dataset
- Source: UCI Machine Learning Repository
- Original observations: 1,372
- Cleaned observations: 1,348
- Features: Variance, Skewness, Curtosis, Entropy
- Target: Class (Genuine / Counterfeit)

## Methodology
- Data cleaning and duplicate removal
- 80/20 train-test split
- Feature standardization using StandardScaler
- KNN classification (K=3)
- Euclidean distance and majority voting
- 5-fold cross-validation

## Results
- Test Accuracy: 100%
- Cross-Validation Accuracy: 99.85%
- Correct predictions: 270/270

## Project Files

**Google Colab Notebook:** https://colab.research.google.com/drive/1XpIAVBB1Kz0e3OTtzMXQKEOBI6vwAX-2?usp=sharing

**Presentation:** Coming soon!

## Tools & Technologies
Python, Pandas, NumPy, Scikit-learn, Google Colab
