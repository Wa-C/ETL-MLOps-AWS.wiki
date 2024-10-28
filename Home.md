# End-To-End ETL - MLOps + Docker + AWS

Welcome to the **End-To-End ETL - MLOps + Docker + AWS** project Wiki! This guide will walk you through building an end-to-end machine learning pipeline that includes data ingestion, validation, transformation, model training, and deployment using Docker and AWS services.

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [Step-by-Step Guide](#step-by-step-guide)
  - [1. Initial Setup](#1-initial-setup)
  - [2. Data Ingestion](#2-data-ingestion)
  - [3. Data Validation](#3-data-validation)
  - [4. Data Transformation](#4-data-transformation)
  - [5. Model Training](#5-model-training)
  - [6. Model Deployment](#6-model-deployment)
  - [7. AWS Integration](#7-aws-integration)
  - [8. Dockerization and Deployment](#8-dockerization-and-deployment)
- [Testing the Application](#testing-the-application)
- [Additional Notes](#additional-notes)
- [References](#references)

---

## Overview

This project demonstrates how to build and deploy a machine learning pipeline with MLOps practices, containerization using Docker, and cloud deployment on AWS. The pipeline includes:

- Data ingestion from various sources into MongoDB.
- Data validation against predefined schemas.
- Data transformation for model readiness.
- Model training with hyperparameter tuning.
- Model deployment with a FastAPI application.
- Continuous Integration/Continuous Deployment (CI/CD) using GitHub Actions.
- Deployment to AWS services including S3, ECR, and EC2.

---

## Project Structure

```
EndToEndMLOpsAWSDocker/
├── .github/
│   └── workflows/
│       └── main.yaml
├── Network_Data/  # Folder for your datasets
├── Notebooks/    # Optional for exploratory data analysis
├── Networksecurity/  # Replace with specific network security configuration
│   └── __init__.py   # Empty file to mark the directory as a package
├── Components/     # Reusable code components for ETL and MLOps pipeline
│   ├── Constants/
│   │   └── __init__.py  # Empty file to mark the directory as a package
│   ├── Entity/       # Data representation classes
│   │   ├── config_entity.py
│   │   └── artifact_entity.py
│   ├── Exceptions/   # Custom exceptions for error handling
│   │   └── exception.py
│   ├── Logging/      # Logging configuration and utilities
│   │   └── logger.py
│   ├── Pipeline/     # Pipeline orchestration logic
│   │   └── training_pipeline.py
│   ├── Utils/        # Generic utilities for data manipulation, etc.
│   │   ├── __init__.py   # Empty file to mark the directory as a package
│   │   ├── main_utils.py
│   │   └── ml_utils/     # Subfolder for machine learning utilities
│   │       ├── __init__.py  # Empty file to mark the directory as a package
│   │       ├── metric/      # Subfolder for model evaluation metrics
│   │       │   └── classification_metric.py
│   │       └── model/        # Subfolder for model-related utilities
│   │           ├── __init__.py  # Empty file to mark the directory as a package
│   │           └── estimator.py
│   ├── data_ingestion.py
│   ├── data_transformation.py
│   ├── data_validation.py
│   └── model_trainer.py
├── Cloud/
│   └── s3_syncer.py  # Script for S3 artifact synchronization (AWS-specific)
├── Dockerfile
├── .gitignore
├── requirements.txt
├── README.md  # Project overview and instructions
├── setup.py  # Optional for packaging your project
├── app.py     # FastAPI application for training pipeline triggering and prediction
├── batch_prediction.py  # Script for batch predictions (optional)
├── data_schema/
│   └── schema.yaml  # Data schema definition (e.g., using YAML)
├── prediction_output/   # Output directory for batch predictions (optional)
├── templates/   # Templates for UI (e.g., Jinja2 for FastAPI)
│   └── table.html  # HTML template for displaying predictions (optional)
└── valid_data/   # Folder for test data without the "result" column (optional)
     └── test.csv

---
```

## Prerequisites

- **Programming Language**: Python 3.x
- **Package Manager**: pip
- **Virtual Environment**: venv or conda
- **Databases**: MongoDB Atlas account
- **Cloud Services**: AWS account (S3, ECR, EC2)
- **Containerization**: Docker
- **Version Control**: Git
- **Others**: MLflow, FastAPI, GitHub Actions

---

## Setup Instructions

1. **Clone the Repository**

   ```bash
   git clone https://github.com/Wa-C/ETL-MLOps-AWS
   cd EndToEndMLOpsAWSDocker
   ```

2. **Create a Virtual Environment**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Upgrade setuptools**

   ```bash
   pip install --upgrade setuptools
   ```

4. **Install Required Packages**

   ```bash
   pip install -r requirements.txt
   ```

   > **Note**: Ensure that `-e .` is present in `requirements.txt` for editable installs.

5. **Set Up MongoDB Atlas**

   - Create a new cluster and database.
   - Whitelist your IP address.
   - Update the connection string in your configuration files.

6. **Configure AWS CLI**

   - Install AWS CLI:

     ```bash
     pip install awscli
     ```

   - Configure AWS CLI with your credentials:

     ```bash
     aws configure
     ```

---

## Step-by-Step Guide

### 1. Initial Setup

**Files and Folders:**

- Create the initial folder structure as described in the [Project Structure](#project-structure).
- Remove any `*.egg-info` directories that may have been created during setup.

**Logging and Exceptions:**

- **Logging**: Create `logger.py` in `Networksecurity/Logging` and set up basic logging configurations.
- **Exceptions**: Create `exception.py` in `Networksecurity/Exception` to define custom exception handling.

### 2. Data Ingestion

**Objective**: Ingest data from CSV files into MongoDB.

**Steps:**

1. **Update Requirements**:

   ```plaintext
   pymongo[srv]==3.6
   ```

2. **Create Data Ingestion Scripts**:

   - Create `push_data_to_mongo.py` to connect to MongoDB and push data.
   - Move reusable code to `test_mongodb.py` for testing connections.

3. **Run Data Ingestion**:

   - Execute `push_data_to_mongo.py` to upload data to MongoDB.

4. **Set Up Data Ingestion Component**:

   - Create `data_ingestion.py` in `Components/`.
   - Define data ingestion configurations in `config_entity.py`.

### 3. Data Validation

**Objective**: Validate the ingested data against a predefined schema.

**Steps:**

1. **Define Data Schema**:

   - Create `schema.yaml` in `data_schema/`.
   - Specify the data types and required fields.

2. **Update Constants and Configurations**:

   - Update `Constants/training_pipeline/__init__.py` for data validation constants.
   - Update `config_entity.py` with `DataValidationConfig`.

3. **Create Data Validation Component**:

   - Implement `data_validation.py` in `Components/`.
   - Use utilities from `Utils/main_utils/utils.py` for schema validation.

4. **Install Additional Packages**:

   ```plaintext
   dill
   pyaml
   ```

   ```bash
   pip install dill pyaml
   ```

### 4. Data Transformation

**Objective**: Transform the validated data for model training.

**Steps:**

1. **Update Configurations**:

   - Update `config_entity.py` with `DataTransformationConfig`.
   - Set transformation parameters in `Constants/training_pipeline/__init__.py`.

2. **Create Data Transformation Component**:

   - Implement `data_transformation.py` in `Components/`.
   - Include preprocessing steps like encoding and scaling.

3. **Update Utilities**:

   - Add `save_numpy_array_data()` and `save_object()` functions in `Utils/main_utils/utils.py`.

4. **Run Data Transformation**:

   - Update `main.py` to include data transformation.
   - Execute `main.py` to test the transformation process.

### 5. Model Training

**Objective**: Train machine learning models and evaluate performance.

**Steps:**

1. **Install scikit-learn**:

   ```bash
   pip install scikit-learn
   ```

2. **Configure Model Training**:

   - Update `config_entity.py` with `ModelTrainerConfig`.
   - Set expected accuracy and model parameters in `Constants/training_pipeline/__init__.py`.

3. **Create Model Trainer Component**:

   - Implement `model_trainer.py` in `Components/`.
   - Include logic for model selection and hyperparameter tuning.

4. **Set Up MLflow Tracking**:

   - Install MLflow:

     ```bash
     pip install mlflow
     ```

   - Update `model_trainer.py` to include MLflow tracking.

5. **Add Model Evaluation Utilities**:

   - Create `classification_metric.py` in `Utils/ml_utils/metric/` for evaluation metrics.
   - Implement `evaluate_models()` in `Utils/main_utils/utils.py`.

6. **Run Model Training**:

   - Update `main.py` to include model training.
   - Execute `main.py` and monitor MLflow UI:

     ```bash
     mlflow ui
     ```

### 6. Model Deployment

**Objective**: Deploy the trained model locally using FastAPI.

**Steps:**

1. **Set Up FastAPI Application**:

   - Install FastAPI and Uvicorn:

     ```bash
     pip install fastapi uvicorn
     ```

   - Create `app.py` in the root directory.

2. **Implement API Endpoints**:

   - `/train`: Trigger the training pipeline.
   - `/predict`: Perform batch predictions.

3. **Create Templates for Prediction**:

   - Add `table.html` in `templates/` for rendering predictions.
   - Prepare test data in `valid_data/test.csv`.

4. **Run the Application**:

   ```bash
   uvicorn app:app --reload
   ```

5. **Test Endpoints**:

   - Access `http://localhost:8000/train` to start training.
   - Access `http://localhost:8000/predict` to perform predictions.

### 7. AWS Integration

**Objective**: Sync artifacts and models to AWS S3.

**Steps:**

1. **Update Training Pipeline**:

   - In `training_pipeline.py`, add functions to sync artifacts:

     - `sync_artifact_dir_to_s3()`
     - `sync_saved_model_dir_to_s3()`

2. **Create S3 Sync Utility**:

   - Implement `s3_syncer.py` in `Cloud/`.

3. **Configure AWS S3 Bucket**:

   - Define `TRAINING_BUCKET_NAME` in `Constants/training_pipeline/__init__.py`.
   - Create the S3 bucket in AWS.

4. **Run AWS Sync**:

   - Ensure AWS CLI is configured.
   - Trigger the `/train` endpoint to sync data to S3.

### 8. Dockerization and Deployment

**Objective**: Containerize the application and deploy it to AWS ECR and EC2.

**Steps:**

1. **Create Dockerfile**:

   - Define the Docker image setup in `Dockerfile`.

2. **Set Up GitHub Actions Workflow**:

   - Update `main.yaml` in `.github/workflows/` for CI/CD pipeline.
   - Add jobs for building and pushing Docker images to ECR.

3. **Create AWS ECR Repository**:

   - In AWS ECR, create a new repository.
   - Update `ECR_REPOSITORY_NAME` in GitHub secrets.

4. **Configure GitHub Secrets**:

   - Add the following secrets in GitHub repository settings:

     - `AWS_ACCESS_KEY_ID`
     - `AWS_SECRET_ACCESS_KEY`
     - `AWS_REGION`
     - `AWS_ECR_LOGIN_URI`
     - `ECR_REPOSITORY_NAME`

5. **Push Code to GitHub**:

   - Commit and push code to trigger the GitHub Actions workflow.

6. **Set Up EC2 Instance**:

   - Launch an Ubuntu EC2 instance.
   - Install Docker:

     ```bash
     sudo apt-get update -y
     sudo apt-get upgrade -y
     curl -fsSL https://get.docker.com -o get-docker.sh
     sudo sh get-docker.sh
     sudo usermod -aG docker ubuntu
     newgrp docker
     ```

7. **Configure Self-Hosted Runner**:

   - In GitHub, set up a self-hosted runner on the EC2 instance.
   - Follow instructions provided by GitHub.

8. **Update Security Groups**:

   - In AWS EC2 settings, edit inbound rules to allow traffic on port `8080`.

9. **Deploy Application**:

   - After pushing to GitHub, the CI/CD pipeline will deploy the Docker image to EC2.
   - Access the application using the EC2 public IP and port `8080`.

---

## Testing the Application

- **Local Testing**:

  - Run the FastAPI application locally:

    ```bash
    uvicorn app:app --reload
    ```

  - Access endpoints:

    - Training: `http://localhost:8000/train`
    - Prediction: `http://localhost:8000/predict`

- **Remote Testing**:

  - Access the application via the EC2 instance:

    ```plaintext
    http://<EC2_PUBLIC_IP>:8080/train
    http://<EC2_PUBLIC_IP>:8080/predict
    ```

---

## Additional Notes

- **Security**:

  - Ensure AWS credentials and other sensitive information are secured and not exposed in code repositories.

- **Monitoring**:

  - Use AWS CloudWatch for monitoring EC2 instances and application logs.

- **Scaling**:

  - For production, consider using AWS ECS or Kubernetes for container orchestration.


---

## References

- **FastAPI Documentation**: [https://fastapi.tiangolo.com/](https://fastapi.tiangolo.com/)
- **Docker Documentation**: [https://docs.docker.com/](https://docs.docker.com/)
- **AWS CLI Documentation**: [https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- **MLflow Documentation**: [https://mlflow.org/docs/latest/index.html](https://mlflow.org/docs/latest/index.html)
- **GitHub Actions**: [https://docs.github.com/en/actions](https://docs.github.com/en/actions)

---
