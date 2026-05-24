# Alumni Sessions User Guide

Welcome to the Alumni Sessions repository. This project is a collection of educational workshops and experiments covering Financial Data Analysis, MLOps, and Unsupervised Deep Learning.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Environment Setup](#environment-setup)
4. [Sessions Details](#sessions-details)
    - [Financial Data Analysis & Prediction](#financial-data-analysis--prediction)
    - [MLOps Experiment](#mlops-experiment)
    - [Unsupervised Deep Learning](#unsupervised-deep-learning)

---

## Project Overview
This repository contains resources from various alumni sessions, focusing on practical applications of Data Science and Machine Learning. It ranges from exploratory data analysis in finance to advanced MLOps practices like model versioning and serving.

## Repository Structure
```text
.
├── Financial Data Analysis & Prediction/  # Financial EDA and stock prediction
├── MLOps/                                 # MLOps project with MLflow and BentoML
└── Unsupervised Deep Learning/            # Deep Learning sessions (GANs, Autoencoders, NLP)
```

## Environment Setup

### Prerequisites
- Python 3.8+
- Conda (recommended for environment management)
- Docker (required for MLOps model deployment)

### General Setup
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Alumni-Sessions
   ```

2. Create a virtual environment:
   ```bash
   conda create -n alumni-sessions python=3.8
   conda activate alumni-sessions
   ```

3. Install dependencies:
   Each session might have its own `requirements.txt`. For the MLOps project:
   ```bash
   cd MLOps/Session01/project/mlops_experiment
   pip install -r requirements.txt
   ```

## Sessions Details

### Financial Data Analysis & Prediction
This session focuses on analyzing financial data, specifically using `NSEPY` for Indian stock market data.
- **Key Notebooks:**
  - `Financial Data Analysis Session 02_01.ipynb`
  - `NSEPY Experiment Session 01.ipynb`
- **Setup Note:** Windows users may need Microsoft Visual C++ build tools for certain dependencies like `prophet`.

### MLOps Experiment
A structured project demonstrating the end-to-end ML lifecycle.
- **Workflow:**
  1. **Data Exploration:** See `notebooks/Churn Prediction Final.ipynb`.
  2. **Model Tracking:** Uses **MLflow** for experiment tracking.
  3. **Model Serving:** Uses **BentoML** for packaging and serving models as APIs.
- **Running BentoML:**
  ```bash
  cd MLOps/Session01/project/mlops_experiment
  bentoml serve customer_churn_service:ChurnPredictionModel --reload
  ```

### Unsupervised Deep Learning
Advanced sessions covering unsupervised techniques.
- **Session 1:** Credit Card Fraud Detection using Autoencoders.
- **Session 2:** ELMo Contextual Embeddings.
- **Session 3:** Generative Adversarial Networks (GANs).

---
*For technical details, refer to [TECHNICAL_DESIGN.md](./TECHNICAL_DESIGN.md).*
