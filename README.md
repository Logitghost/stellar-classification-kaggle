# Stellar Classification — Kaggle Playground Series (S6E6)

## Overview
Multi-class classification to predict stellar object type from photometric and spatial data,
built for Kaggle's Playground Series S6E6 competition.

## Dataset
- Source: Kaggle (playground-series-s6e6)
- Type: Tabular, multi-class classification
- Target: `class` (stellar object type)

## What I Did

### Feature Engineering
- Color indices from photometric bands: `g - r`, `r - i`, `u - g`
- Converted equatorial coordinates (RA/Dec) to 3D Cartesian (x, y, z) to capture spatial structure
- Derived redshift indicator flag and trigonometric encodings (sin/cos) of right ascension
- One-hot encoded categorical fields (`galaxy_population`, `spectral_type`)

### Preprocessing
- Standard scaling on numeric features
- Train/test split with stratification handled via `class_weight='balanced'`

### Models Used
- Logistic Regression (baseline)
- LightGBM (tuned: 5000 estimators, learning rate 0.05, max depth 8, L1/L2 regularization)

## Results
Benchmarked classifiers on precision/recall/F1 across all three stellar classes, using
domain-informed features to improve separability — placed in the top 44% of the competition.

## Key Learnings
- Domain-specific feature engineering (astronomical color indices, coordinate transforms)
  moved the needle more than model complexity
- Balanced class weighting mattered more than resampling here

## How to Run
