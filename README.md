# Server Failure Prediction & Intelligent Load Management

An ML-based project focused on server failure-risk classification, anomaly detection, and intelligent load management across multiple servers.

## Project Overview

This project aims to develop a system that analyzes server operational metrics, identifies potential failure risks, detects anomalous behavior, and supports intelligent workload management.

The project uses two datasets for separate machine learning tasks:

- **Hyperscale Dataset:** Server failure-risk classification.
- **Server Machine Dataset (SMD):** Server anomaly detection.

## Current Development Progress

### 1. Hyperscale Dataset – Exploratory Data Analysis

**Objective:** Multiclass classification of server failure-risk categories.

**Target Variable:** `failure_risk_level`

Target classes:

- Low
- Medium
- High

**Dataset Analysis Completed:**

- Loaded and inspected the Hyperscale dataset.
- Identified missing values across columns.
- Analyzed categorical feature distributions.
- Examined the target variable distribution.
- Investigated missing values in `datacenter_region`.

**Dataset Observations:**

- `datacenter_region` contains 28,801 missing values.
- Missing region values have been represented as `unknown` for exploratory analysis.
- All other inspected columns have zero missing values.

**Target Distribution:**

| Risk Category |     Records | Percentage |
| ------------- | ----------: | ---------: |
| Low           |      49,253 |     49.25% |
| Medium        |      34,479 |     34.48% |
| High          |      16,268 |     16.27% |
| **Total**     | **100,000** |   **100%** |

**Categorical Features Analyzed:**

- `server_type`
- `cooling_type`
- `datacenter_region`
- `time_of_day`
- `maintenance_status`
- `energy_source_primary`
- `energy_efficiency_class`

## Datasets

| Dataset                      | Intended Purpose            | Status          |
| ---------------------------- | --------------------------- | --------------- |
| Hyperscale Dataset           | Failure-risk classification | EDA in progress |
| Server Machine Dataset (SMD) | Anomaly detection           | Planned         |

Dataset files are not included in this repository.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

## Project Structure

```text
Server-Failure-Prediction/
│
├── datasets/
│   └── README.md
│
├── server-failover/
│   └── 01_hyperscale_eda.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Future Work

### Hyperscale – Failure Risk Classification

- Numerical feature analysis.
- Outlier and skewness investigation.
- Feature-target relationship analysis.
- Correlation analysis.
- Data preprocessing and feature engineering.
- Model training and comparison.
- Model evaluation and optimization.
- SHAP-based model explainability.

### SMD – Anomaly Detection

- Dataset exploration and preprocessing.
- Time-series analysis.
- Anomaly detection model development.
- Anomaly evaluation and explanation.

### System Development

- Multi-server system architecture.
- Server metric collection and monitoring.
- ML model integration.
- Centralized decision-making engine.
- Intelligent load balancing and workload redistribution.
- Dashboard development.
- System integration and deployment.

## Team

Developed by a team of three members:

| Role          | Responsibility                      |
| ------------- | ----------------------------------- |
| ML Engineer 1 | Server failure-risk classification  |
| ML Engineer 2 | Server anomaly detection            |
| SDE Engineer  | System architecture and integration |

## Important Note

The current classification task predicts predefined server failure-risk categories (Low, Medium, High). Actual future server failure prediction would require independently verified historical failure outcomes.
