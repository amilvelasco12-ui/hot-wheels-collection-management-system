# Preliminary Architecture Sketch

## Proposed application architecture

```text
[Android User]
      |
      v
[Flutter Application]
      |
      v
[PHP Backend API - Apache/XAMPP]
      |
      v
[MariaDB Database]
```

## Proposed data and machine-learning workflow

```text
[Permitted Data Sources]
          |
          v
[CSV Dataset + Source/Permission Log]
          |
          v
[Python + Pandas: Cleaning and Analysis]
          |
          v
[Scikit-learn: Baseline and Regression Models]
          |
          v
[Model Evaluation: MAE / RMSE / R-squared]
          |
          v
[Prediction Component or API]
          |
          v
[PHP API / Flutter Application]
```

## Component responsibilities
- Flutter: user interface and collection-management screens.
- PHP API: application requests, validation, and database communication.
- MariaDB: collection records and related application data.
- Python/Pandas: data cleaning, analysis, and feature preparation.
- Scikit-learn: baseline comparison and candidate regression models.

## Important implementation note
XAMPP provides the PHP/Apache/database environment; it does not itself run Python Scikit-learn. The group must choose and test a separate Python execution or prediction-service approach before claiming integration is complete.

## Status
This is a proposed architecture for planning. It is not evidence of an implemented or deployed system.
