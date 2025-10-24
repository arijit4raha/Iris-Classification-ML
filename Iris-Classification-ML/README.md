# 🌸 Iris Flower Classification — End-to-End ML Project

## Overview
This repository demonstrates a complete end-to-end machine learning workflow using the classic Iris dataset. It includes data exploration, feature correlation, model training (Logistic Regression and Decision Tree), evaluation, interpretation, and business impact articulation.

## Problem Statement
Automate the classification of iris species (Setosa, Versicolor, Virginica) from morphological measurements (sepal length/width, petal length/width) to reduce manual effort and mislabeling in floriculture and research contexts.

## Objectives
- Build robust classification models to predict species.
- Identify the most influential features.
- Communicate insights and business implications in a clear, decision-oriented format.

## Data
- Source: `sklearn.datasets.load_iris()` (150 samples; 4 numeric features; 3 classes).
- No missing values; balanced class distribution (50 per class).

## Methods
- **EDA**: histograms, scatter plots, pairplot, correlation heatmap.
- **Models**: Logistic Regression (with StandardScaler), Decision Tree (entropy, max_depth=3).
- **Metrics**: Accuracy, Precision, Recall, F1-Score, Confusion Matrix.

## Results (Test Set)
- **Accuracy**: 100% (both Logistic Regression and Decision Tree).
- **Most influential features**: Petal length, Petal width.
- **Interpretability**: Decision Tree visualization confirms petal dimensions drive separability.

## Key Insights (Simple)
- Petal measurements alone can separate the three species with perfect accuracy.
- The Decision Tree is easy to explain to non-technical stakeholders.
- The approach generalizes to other plant/produce classification problems with similar morphology.

## Business Impact
- **Operational Efficiency**: Automates species identification during sorting/packaging; reduces manual errors and time.
- **Quality Assurance**: Accurate segregation prevents mislabeling in export/horticulture workflows.
- **Scalability**: The same pipeline can extend to other agricultural classification tasks or embedded into mobile/IoT solutions.

## Repository Structure
