# AI Smart Civic Services 🏛️🤖
> **An Intelligent Municipal Civic Complaint Classification, Prioritization & Automated Dispatching Platform.**

![Python](https://img.shields.io/badge/Python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.109-green)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-orange)
![License](https://img.shields.io/badge/License-MIT-purple)

---

## 📌 Problem Statement
Municipal city halls and civic administration offices receive thousands of complaints daily—ranging from dangerous open potholes and water pipe bursts to dangling live electrical wires and uncollected waste. 

Traditional civic portals suffer from:
1. **Manual Categorization Overhead**: Administrative staff spend hours triaging reports manually.
2. **Delayed Emergency Response**: Severe hazards (like exposed power wires or major flooding) get queued behind routine low-priority requests.
3. **Mismatched Department Routing**: Reports are frequently routed to the wrong municipal office, causing delays.
4. **Vague Action Orders**: Descriptions submitted by citizens often lack standardized summaries for field maintenance crews.

---

## 💡 Solution: AI Smart Civic Services
**AI Smart Civic Services** solves these challenges using a **100% local, privacy-centric Machine Learning pipeline** built with `scikit-learn`. 

The platform requires **zero external API keys** (no OpenAI/Gemini dependencies or cost), running completely offline or on local municipal servers.

### 🌟 Key Features

#### 👤 Citizen Portal
- **Modern Landing Page**: High-performance overview of civic infrastructure services.
- **Interactive Issue Reporter**: Real-time live AI preview box that predicts Category, Priority, Department, Confidence score, and AI Summary *as the citizen types*.
- **Official Ticket Tracker**: Detailed view of complaint progress, AI confidence breakdown, and actionable work order summary.

#### ⚙️ Admin Operations Dashboard
- **Live Metric Overview Cards**: Total, Open, In Progress, Resolved, and Critical/High priority counts.
- **Chart.js Visual Analytics**: Interactive category distribution (Doughnut), priority breakdown (Bar Chart), and 7-day complaint inflow trends (Line Chart).
- **Complaints Management Table**: Dynamic multi-criteria search and filter table (filter by category, priority, status, or department) with instant inline status updates.

---

## 🤖 Machine Learning Pipeline & Technology

The AI engine uses natural language processing (NLP) and supervised classification models:

1. **TF-IDF Vectorization**: Transforms raw complaint text into n-gram term frequency-inverse document frequency feature vectors.
2. **Category Classifier**: Multi-class `LogisticRegression` model predicting 7 civic domains:
   - `Road` (Public Works & Roads Dept)
   - `Water` (Water Supply & Sanitation Dept)
   - `Waste` (Waste Management & Environment Dept)
   - `Electricity` (Power & Energy Distribution Dept)
   - `Drainage` (Stormwater & Drainage Dept)
   - `Safety` (Public Safety & Municipal Law Dept)
   - `Other` (General Municipal Services Dept)
3. **Priority Predictor**: Multi-class `LogisticRegression` model assigning urgency:
   - `Critical` (Immediate emergency dispatch required)
   - `High` (24-hour service window)
   - `Medium` (Standard 72-hour maintenance)
   - `Low` (Routine civic maintenance)
4. **Actionable AI Summarizer**: Extractive key-phrase algorithm that converts unstructured citizen text into a concise work order for municipal field crews.
5. **Confidence Score**: Probability metric ($\text{Probability} \in [0.65, 0.99]$) calculated via `predict_proba()`.

---

## 📊 Dataset Disclaimer
> [!IMPORTANT]
> The dataset provided in `data/civic_complaints_dataset.csv` is a **demonstration synthetic dataset** created specifically for hackathon demonstrations, prototyping, and testing.
> For actual municipal production deployment, the ML model pipeline must be retrained on validated, real-world historical municipal complaint archives.

---

## 🏗️ Technical Stack & OOP Architecture

- **Backend**: Python 3.12, FastAPI, Uvicorn
- **Database**: SQLite, SQLAlchemy ORM
- **Machine Learning**: scikit-learn (`TfidfVectorizer`, `LogisticRegression`), pandas, joblib
- **Frontend**: HTML5, Jinja2 Templates, Vanilla CSS3 (Glassmorphism design system), JavaScript (Fetch API)
- **Data Visualization**: Chart.js
- **Testing**: Pytest, HTTPX

---

## 🚀 Quick Start Guide

### 1. Prerequisites
Ensure Python 3.10+ is installed on your machine.

### 2. Installation
Clone or open the workspace directory and install dependencies:
```bash
pip install -r requirements.txt
```

### 3. Generate Dataset & Train ML Models (Optional)
Models train automatically on startup if missing, but you can manually generate the dataset and train models by running:
```bash
python data/generate_dataset.py
```

### 4. Run the Application
Start the server with a single command:
```bash
uvicorn app.main:app --reload --port 8000
```
Open your browser and navigate to:
👉 **`http://127.0.0.1:8000/`**

---

## 🧪 Running Automated Tests

Run the complete Pytest suite covering ML predictions, DB CRUD operations, and REST API endpoints:
```bash
python -m pytest tests/ -v
```

---

## 🔗 Main URLs

- **Home Page**: `http://127.0.0.1:8000/`
- **Report Issue Form**: `http://127.0.0.1:8000/report`
- **Admin Dashboard**: `http://127.0.0.1:8000/admin`
- **Complaints Management**: `http://127.0.0.1:8000/admin/complaints`
- **Interactive API Documentation (Swagger)**: `http://127.0.0.1:8000/docs`

---

## 📄 License
This project is released under the MIT License for hackathon demonstration and educational purposes.
