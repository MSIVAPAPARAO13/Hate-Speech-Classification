# Hate Speech Classification

A modular machine-learning project structure for **Hate Speech Classification**, organized as an end-to-end ML pipeline covering data ingestion, transformation, model training, evaluation, model pushing and prediction.

**GitHub:** https://github.com/MSIVAPAPARAO13/Hate-Speech-Classification

---

## Project Overview

Hate speech classification is an NLP task that identifies harmful or hateful language in text.

This repository is organized around a production-style machine-learning workflow:

```text
Raw Data
   ↓
Data Ingestion
   ↓
Data Transformation
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Model Pusher
   ↓
Prediction
```

The project separates each stage into dedicated modules to improve maintainability and future extensibility.

---

## Pipeline Components

### 1. Data Ingestion

Responsible for bringing source data into the ML pipeline.

```text
data_ingestion.py
```

### 2. Data Transformation

Responsible for preparing and transforming data before model training.

```text
data_transformation.py
```

### 3. Model Training

Dedicated module for training the classification model.

```text
model_trainer.py
```

### 4. Model Evaluation

Separate component intended for evaluating trained models.

```text
model_evaluation.py
```

### 5. Model Pusher

Dedicated component for moving/publishing trained model artifacts.

```text
model_pusher.py
```

### 6. Prediction Pipeline

Separate pipeline for inference.

```text
prediction_pipeline.py
```

---

## Architecture

```text
                 ┌─────────────────────┐
                 │     Source Data      │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │   Data Ingestion    │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │ Data Transformation │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │   Model Training    │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │  Model Evaluation   │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │    Model Pusher     │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │ Prediction Pipeline │
                 └─────────────────────┘
```

---

## Project Structure

```text
Hate-Speech-Classification/
│
├── .dockerignore
├── .gitignore
├── Dockerfile
├── LICENSE
├── README.md
├── app.py
├── demo.py
├── requirements.txt
├── setup.py
│
├── flowcharts/
│   ├── 01_Data_Ingestion.png
│   ├── 02_Data_transformation.png
│   ├── 03_Model_trainer.png
│   ├── 04_Model_evaluation.png
│   └── 05_Model_pusher.png
│
├── notebooks/
│   └── Experiment.ipynb
│
└── hate/
    │
    ├── components/
    │   ├── __init__.py
    │   ├── data_ingestion.py
    │   ├── data_transformation.py
    │   ├── model_trainer.py
    │   ├── model_evaluation.py
    │   └── model_pusher.py
    │
    ├── configuration/
    │   ├── __init__.py
    │   └── gcloud_syncer.py
    │
    ├── constants/
    │   └── __init__.py
    │
    ├── entity/
    │   ├── __init__.py
    │   ├── artifact_entity.py
    │   └── config_entity.py
    │
    ├── exception/
    │   └── __init__.py
    │
    ├── logger/
    │   └── __init__.py
    │
    ├── ml/
    │   ├── __init__.py
    │   └── model.py
    │
    └── pipeline/
        ├── __init__.py
        ├── train_pipeline.py
        └── prediction_pipeline.py
```

---

## Flowcharts

The repository includes visual documentation for the intended ML workflow.

### Data Ingestion

`flowcharts/01_Data_Ingestion.png`

### Data Transformation

`flowcharts/02_Data_transformation.png`

### Model Training

`flowcharts/03_Model_trainer.png`

### Model Evaluation

`flowcharts/04_Model_evaluation.png`

### Model Pushing

`flowcharts/05_Model_pusher.png`

---

## Key Concepts

* Natural Language Processing
* Text Classification
* Machine Learning Pipelines
* Data Ingestion
* Data Transformation
* Model Training
* Model Evaluation
* Model Deployment
* Prediction Pipelines
* Modular Software Architecture
* Cloud Model Synchronization

---

## Technologies

The repository is structured for a Python-based machine-learning workflow with deployment and cloud integration components.

**Core:**

* Python
* NLP
* Machine Learning

**Engineering:**

* Modular ML Pipeline
* Configuration Management
* Artifact Management
* Docker
* Git/GitHub

**Cloud Structure:**

* Google Cloud synchronization component

---

## Current Repository Status

The current `main` branch is a project scaffold and does not yet contain populated implementation code for the principal ML pipeline modules.

The following files are currently empty in the repository:

```text
hate/components/data_ingestion.py
hate/components/data_transformation.py
hate/components/model_trainer.py
hate/components/model_evaluation.py
hate/components/model_pusher.py

hate/configuration/gcloud_syncer.py

hate/entity/artifact_entity.py
hate/entity/config_entity.py

hate/ml/model.py

hate/pipeline/train_pipeline.py
hate/pipeline/prediction_pipeline.py

app.py
demo.py
requirements.txt
setup.py
notebooks/Experiment.ipynb
```

Because of this, this repository currently does not provide verified:

* Dataset size
* Model type
* Training configuration
* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC
* Confusion matrix
* Inference latency
* Deployment result

No such metrics are claimed here.

---

## Future Implementation

The intended project can be extended with:

1. Dataset ingestion and validation.
2. Text cleaning and normalization.
3. Feature extraction using TF-IDF, embeddings or transformer representations.
4. Hate-speech classification model training.
5. Validation using precision, recall and F1-score.
6. Model artifact persistence.
7. Prediction API or web interface.
8. Docker-based deployment.
9. Cloud artifact/model synchronization.
10. Automated testing and CI/CD.

---

## Author

**Siva Paparao Medisetti**

GitHub:

https://github.com/MSIVAPAPARAO13

Project Repository:

https://github.com/MSIVAPAPARAO13/Hate-Speech-Classification
