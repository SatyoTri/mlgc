# Mental Health Disorder Classification (Decision Forests)

Machine learning notebook exploring tabular classification of mental health disorders using **TensorFlow Decision Forests (TF-DF)** and **scikit-learn**.

## Overview

This repository contains the data preprocessing, training, and evaluation workflow (`Decesion_Forest.ipynb`) for predicting mental health disorder categories from behavioral and psychological symptom features.

## Workflow Summary

1. **Data Ingestion**: Loads the cleaned mental health survey dataset with `pandas`.
2. **Preprocessing**: Normalizes feature column names to valid TensorFlow feature identifiers and splits the dataset into train/test sets (80/20) with `scikit-learn`.
3. **Modeling**: Converts DataFrames into TensorFlow datasets and trains a **CART** (`tfdf.keras.CartModel`) classifier using TensorFlow Decision Forests.
4. **Evaluation**: Evaluates model performance on the held-out test set.

## Tech Stack

- **Language**: Python
- **Libraries**: TensorFlow, TensorFlow Decision Forests (`tensorflow_decision_forests`), scikit-learn, pandas, NumPy, Matplotlib, Seaborn
- **Environment**: Jupyter Notebook / Google Colab

## Getting Started

Open `Decesion_Forest.ipynb` in **Google Colab** or a local **Jupyter Notebook** environment and install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow tensorflow_decision_forests requests
```
