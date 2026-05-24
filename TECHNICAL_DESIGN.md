# Technical Design Document: MLOps Experiment

## 1. Introduction
The MLOps experiment within the Alumni Sessions repository demonstrates a robust pipeline for machine learning lifecycle management. It integrates standard data science practices with industrial-grade tools for tracking and serving.

## 2. System Architecture

The following diagram illustrates the high-level architecture of the MLOps pipeline, showing the interaction between the data sources, the experimentation phase, and the deployment layer.

```mermaid
graph TD
    A[Raw Data] --> B[Data Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Model Training]
    D --> E{Experiment Tracking}
    E -->|Metrics/Params| F[MLflow Tracking Server]
    E -->|Artifacts| G[MLflow Artifact Store]
    D --> H[Model Packaging]
    H --> I[BentoML Model Registry]
    I --> J[BentoML Service]
    J --> K[API Endpoint / Docker Container]
```

## 3. Component Breakdown

### 3.1 Data Layer
- **Source:** Raw datasets (e.g., customer churn data).
- **Processing:** Scripts in `src/data` handle cleaning and transformation.
- **Features:** `src/features` contains logic for feature extraction and selection.

### 3.2 Experimentation & Tracking
- **MLflow:** Used to log hyperparameters, metrics (accuracy, F1-score), and the trained model artifacts.
- **Notebooks:** Jupyter notebooks in `notebooks/` serve as the primary environment for rapid prototyping and visualization.

### 3.3 Model Serving (BentoML)
- **Service Definition:** `customer_churn_service.py` defines the API contract and the model artifact requirements.
- **Packaging:** BentoML packages the model, dependencies, and service logic into a "Bento."
- **Deployment:** The resulting Bento can be served locally or containerized via Docker.

## 4. Model Lifecycle Sequence

```mermaid
sequenceDiagram
    participant DS as Data Scientist
    participant NB as Notebook / Script
    participant MF as MLflow
    participant BML as BentoML
    participant API as API Service

    DS->>NB: Run Training Script
    NB->>MF: Log Parameters & Metrics
    NB->>MF: Save Model Artifact
    DS->>BML: Define Service & Pack Model
    BML->>BML: Create Bento Archive
    DS->>API: Serve/Deploy Bento
    API-->>DS: HTTP Endpoint Ready
```

## 5. Technology Stack
- **Language:** Python 3.8
- **Data Manipulation:** Pandas, Scikit-learn
- **Experiment Tracking:** MLflow
- **Model Serving:** BentoML
- **Workflow Management:** Makefile
- **Environment Management:** Conda / pip

## 6. Directory Design (Cookiecutter)
The project follows the `cookiecutter-data-science` template, ensuring a consistent and reproducible structure:
- `src/`: Core logic modules.
- `models/`: Local storage for serialized models.
- `notebooks/`: Exploratory analysis.
- `reports/`: Generated insights and figures.
