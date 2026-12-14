# 💰 FinOps Cloud Cost Optimization & Anomaly Engine

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688.svg?logo=fastapi)](https://fastapi.tiangolo.com)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-FF4B4B.svg?logo=streamlit)](https://streamlit.io)
[![SQL Models](https://img.shields.io/badge/SQL-Transformations-blue.svg)](finops_transformations/models.sql)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **A prototype that flags underused cloud resources and estimates possible savings, with a FastAPI service and a Streamlit dashboard. It runs on generated sample billing data, not a real cloud account.**

---

## 📌 Summary

The project:
1. **Generates sample billing data** for services such as Compute Engine, Spanner, BigQuery, AWS EC2 and Azure VMs.
2. **Flags idle resources** running below 15% CPU.
3. **Estimates possible savings** by assuming 70% of the spend on those resources could be cut. This is an assumption, not a measured result.
4. **Shows the results** through a FastAPI service and a Streamlit dashboard, with optional recommendations from a Groq-hosted LLM.

Related SQL views are in `finops_transformations/models.sql`. The app itself does these calculations in Pandas.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A["Sample data generator (src/data_gen.py)"] --> B["Pandas pipeline (src/pipeline.py)"]
    B --> C["FastAPI service (api.py)"]
    B --> D["Streamlit dashboard (app.py)"]
```

---

## 🛠️ Tech Stack & Key Technologies

| Category | Technologies |
|---|---|
| **Data Pipelines & Processing** | Python 3.10+, Pandas, NumPy |
| **SQL & Data Modeling** | SQL views for idle resources and spend by environment |
| **Backend & Microservices** | FastAPI, Uvicorn, RESTful OpenAPI |
| **Frontend & Visualization** | Streamlit, Bar Charts, Metric Cards |

---

## 🚀 Quickstart Guide

### 1. Clone Repository & Install Dependencies
```bash
git clone https://github.com/aarthis20040708-collab/finops-cost-optimization-engine.git
cd finops-cost-optimization-engine
pip install -r requirements.txt
```

### 2. Run Streamlit Spend & Optimization Dashboard
```bash
streamlit run app.py
```
Open `http://localhost:8501`.

### 3. Run FastAPI Microservice
```bash
uvicorn api:app --host 0.0.0.0 --port 8002 --reload
```
Interactive Swagger API documentation: `http://localhost:8002/docs`.

---

## 📡 API Reference

- `GET /health`: service status
- `GET /api/v1/costs/summary`: total spend, estimated savings and spend by service
- `GET /api/v1/costs/idle-resources?threshold_cpu=15`: resources below the CPU threshold

---

## 👤 Author
**Aarthi S** — AI & ML Engineer  
* B.Tech in Artificial Intelligence & Data Science, Panimalar Engineering College  
* 📧 Email: [aarthi784197@gmail.com](mailto:aarthi784197@gmail.com)  
* 💼 LinkedIn: [linkedin.com/in/s-aarthi-](https://www.linkedin.com/in/s-aarthi-)  
* 🌐 Portfolio: [aarthis20040708-collab.github.io](https://aarthis20040708-collab.github.io/)
