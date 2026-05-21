# aisip-week6-nn

**Africa AI Hub — AI Skills Immersion Programme, Cohort 1**  
**Scholar:** Gift Osei Agyemang | Ghana  
**Pathway:** Pathway 4 — AI Engineering & Development  
**Week:** 6 — Neural Networks  

---

## Overview

This repository contains a neural network classification project built on an African maternal health dataset spanning 10 countries. The task is to predict whether a skilled birth attendant was present at delivery, using maternal health indicators.

---

## Models Built

| Model | Architecture | Test Accuracy |
|---|---|---|
| Logistic Regression | Scikit-learn baseline | 0.6500 |
| Random Forest | 100 estimators | 0.6200 |
| Baseline Neural Net | Input → Dense(64, ReLU) → Dense(1, Sigmoid) | 0.6000 |
| Experiment Neural Net | Input → Dense(128) → Dropout(0.3) → Dense(64) → Dropout(0.2) → Dense(32) → Dense(1) | 0.6000 |

---

## Key Finding

On this 500-record tabular dataset, logistic regression outperformed both neural network architectures. This is expected and instructive — neural networks require larger datasets and more complex feature relationships to justify their additional complexity. See the 300-word analysis in the notebook for full discussion.

---

## Visualisations

| File | Description |
|---|---|
| `01_baseline_loss_curves.png` | Training and validation loss/accuracy for baseline NN |
| `02_experiment_loss_curves.png` | Training and validation loss/accuracy for experiment NN |
| `03_model_comparison.png` | Accuracy comparison across all 4 models |

---

## How to Run

Open `african_maternal_health_nn.ipynb` in Google Colab. No external data file needed.

```
pip install tensorflow scikit-learn pandas numpy matplotlib
```

---

*Africa AI Hub | Defining Africa's Future in the Age of AI*
