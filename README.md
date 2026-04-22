# Customer Insights API & Real-Time Decision Platform

## 🚀 Overview
This project is a production-style Machine Learning API system built using FastAPI. It predicts customer-related outcomes in real time through REST APIs and simulates how ML models are deployed in backend systems.

---

## 🧠 Key Features
- End-to-end ML pipeline (training + inference)
- REST API using FastAPI
- Real-time prediction endpoint
- Structured backend architecture
- Model serialization using Pickle
- Feature-safe input handling

---

## 📊 Dataset
Public Insurance Dataset:
https://raw.githubusercontent.com/stedy/Machine-Learning-with-R-datasets/master/insurance.csv

---

## ⚙️ Tech Stack
- Python
- FastAPI
- Scikit-learn
- NumPy
- Pandas
- Uvicorn

---

## 🏗️ System Architecture
Data → Preprocessing → Model Training → API Layer → Prediction Output

---

## 🚀 API Endpoints

### 🔹 Health Check
GET /

Response:

{"status": "API is running"}
---

###  Prediction Endpoint

POST /predict

Request Body:

{
  "age": 25,
  "bmi": 30,
  "children": 1,
  "sex_male": 1,
  "smoker_yes": 0,
  "region_northwest": 0,
  "region_southeast": 1,
  "region_southwest": 0
}

Response:

{
  "predicted_cost": 12345.67
}


### ▶️ How to Run Locally
1. Install dependencies
pip install -r requirements.txt
2. Run FastAPI server
uvicorn app:app --reload
3. Open API documentation
http://127.0.0.1:8000/docs


### 🌐 Deployment Options

This project can be deployed using:

Render
AWS EC2
Docker
Ngrok (for testing purposes)


### 📌 Project Highlights
Demonstrates real-world backend engineering with ML integration
Shows API development skills using FastAPI
Implements production-style model serving
Clean separation of ML logic and API layer
Handles real-time prediction requests


### 🔮 Future Improvements
Add PostgreSQL database for logging predictions
Add JWT authentication for secure API access
Deploy on AWS or Docker containers
Build a React-based frontend dashboard
Add monitoring and logging system
