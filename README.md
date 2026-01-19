# End-to-End Malicious URL Detection using XGBoost

This project is a production-oriented machine learning system that detects whether a URL is **safe or malicious** by combining feature engineering, supervised learning, automated pipelines, and cloud deployment. It is designed to go beyond notebook-based modeling and demonstrate how an ML model can be trained, evaluated, deployed, and operated as a real service.

The system supports both **real-time inference** through an API and UI, and **batch processing** through scheduled pipelines, making it suitable for security, fraud, and risk analytics use cases.

---

## Project Objectives

- Build a robust ML model to classify malicious and safe URLs using engineered lexical and host-based features
- Track and compare model performance across training runs using experiment tracking
- Serve predictions through a production-ready API and user interface
- Automate training and inference pipelines with workflow orchestration
- Deploy the system using containerization and cloud infrastructure
- Evaluate model variants using offline A/B testing before production rollout

---

## System Architecture

**High-Level Flow:**

1. Data Ingestion
   - Raw URL data is ingested from a data source or database
   - Features are extracted and validated before being passed to the modeling pipeline

2. Feature Engineering
   - Lexical features: URL length, special characters, token patterns
   - Host-based features: domain age, HTTPS presence, redirect count, DNS properties

3. Model Training and Evaluation
   - XGBoost classifier trained on engineered feature vectors
   - Performance evaluated using F1 score, Precision, Recall, and ROC-AUC
   - Metrics and model versions logged using MLflow

4. A/B Testing Framework
   - Multiple model variants are evaluated offline
   - Precision, recall, and confidence tradeoffs are compared
   - Best-performing model is selected for production deployment

5. Inference Services
   - FastAPI backend for real-time and batch URL scoring
   - Streamlit frontend for interactive, non-technical user access

6. Automation and Deployment
   - Apache Airflow orchestrates training and batch inference workflows
   - Docker containers package services
   - GitHub Actions automates CI/CD
   - AWS EC2 and AWS ECR handle deployment and image hosting

---

## Technology Stack

**Programming Language:**
- Python

**Machine Learning:**
- XGBoost
- Scikit-learn

**Feature Engineering:**
- Lexical URL parsing
- Domain and host-based feature extraction

**Experiment Tracking:**
- MLflow

**API and UI:**
- FastAPI (REST inference service)
- Streamlit (web interface)

**Orchestration and Automation:**
- Apache Airflow (DAGs for training and batch inference)

**DevOps and Cloud:**
- Docker
- GitHub Actions (CI/CD)
- AWS EC2
- AWS ECR
- AWS S3

---

## Repository Structure

```
.
├── airflow_dags/        # Airflow DAGs for training and batch inference
├── app/                # FastAPI backend service
├── streamlit_ui/      # Streamlit web interface
├── data/              # Sample datasets and feature artifacts
├── models/            # Trained model artifacts
├── pipelines/        # Training and evaluation pipelines
├── experiments/      # MLflow experiment logs
├── docker/           # Dockerfiles and container configs
├── .github/          # GitHub Actions workflows
└── README.md
```

---

## Setup Instructions

### Prerequisites

- Python 3.9+
- Docker
- AWS CLI configured
- MLflow
- Apache Airflow

---

### Local Setup

1. Clone the repository

```
git clone https://github.com/Theepankumargandhi/malicious-detection.git
cd malicious-url-detection
```

2. Create a virtual environment

```
python -m venv venv
source venv/bin/activate
```

3. Install dependencies

```
pip install -r requirements.txt
```

---

## Running the System

### Train the Model

You can trigger training through the API or Airflow:

- API Endpoint:
  - `POST /train`

- Airflow:
  - Enable and trigger the training DAG

---

### Run FastAPI Service

```
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Access API docs:

```
http://localhost:8000/docs
```

---

### Run Streamlit UI

```
streamlit run streamlit_ui/app.py
```

Open in browser:

```
http://localhost:8501
```

---

## A/B Testing Workflow

The project includes an **offline A/B testing framework** for model comparison before deployment.

1. Train multiple XGBoost model variants
2. Run evaluation on a labeled validation dataset
3. Compare metrics:
   - Precision
   - Recall
   - F1 Score
   - Confidence distribution
4. Select the best-performing model
5. Promote the selected model to production

This ensures only validated models are deployed to the live system.

---

## CI/CD Pipeline

The GitHub Actions workflow automates:

- Code linting and validation
- Docker image builds
- Pushing images to AWS ECR
- Deployment to AWS EC2

This enables consistent, repeatable production deployments.

---

## Performance Metrics

Typical evaluation metrics tracked:

- F1 Score
- Precision
- Recall
- ROC-AUC
- Inference Latency

All metrics are logged and versioned using MLflow for traceability and auditability.

---

## Use Cases

- Phishing and malicious link detection
- Fraud prevention systems
- Enterprise security monitoring
- Risk analytics platforms

---

## Future Extensions

- Online A/B testing with live traffic routing
- Data drift and concept drift detection
- SHAP-based model explainability
- Feature store integration
- Real-time monitoring dashboards

---

## License and Attribution

This project is built using open-source tools and libraries. Any external code or references are credited in accordance with their respective licenses.

---

## Contact

For questions, contributions, or collaboration opportunities, feel free to reac