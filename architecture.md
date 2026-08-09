# System Architecture & Technical Specifications

## 1. High-Level Architecture Overview

The **AI Smart Civic Services** platform operates on a modular, multi-tier Object-Oriented Architecture designed for high performance, local ML inference, and transparent municipal management.

```mermaid
graph TD
    A[Citizen User / Browser] -->|HTML/CSS/JS Form Submit| B[FastAPI Web Server]
    A -->|Debounced AJAX Preview| C[Live AI Analysis Endpoint]
    D[Admin / Municipal Staff] -->|Dashboard & Filtering UI| B
    
    subgraph Backend Core (Python / FastAPI)
        B --> E[ComplaintManager Service]
        C --> F[AIService Engine]
        B --> G[StatisticsService Aggregator]
        E --> F
    end

    subgraph Local Machine Learning Pipeline (scikit-learn)
        F --> H[TF-IDF Text Vectorizer]
        H --> I[Category Classifier - LogisticRegression]
        H --> J[Priority Classifier - LogisticRegression]
        F --> K[Actionable Summary Generator]
    end

    subgraph Data & Storage Layer
        E --> L[(SQLite Database - civic_services.db)]
        G --> L
        F --> M[Joblib Model Artifacts - ml_models/]
    end
```

---

## 2. Core OOP Components & Responsibilities

| Class / Service | File Location | Responsibility |
| :--- | :--- | :--- |
| **`AIService` / `AIAnalyzer`** | `app/services/ai_service.py` | Encapsulates scikit-learn TF-IDF vectorizer and Logistic Regression models. Handles local category prediction, priority classification, confidence calculation, and NLP summary generation. |
| **`ComplaintManager`** | `app/services/complaint_manager.py` | Manages business logic for complaint lifecycle: ID generation (`CIV-2026-XXXX`), DB storage, fetching by ticket ID, multi-criteria filtering, and status transitions. |
| **`DatabaseManager`** | `app/database.py` | Manages SQLite connection pooling, SQLAlchemy ORM mappings, table creation, and pre-seeding sample municipal data. |
| **`StatisticsService`** | `app/services/statistics_service.py` | Aggregates database metrics into JSON payloads formatted for Chart.js doughnut, bar, and trend charts. |
| **`Complaint` (ORM)** | `app/models/complaint.py` | SQLAlchemy model representing civic complaint records with status, priority, category, confidence, and department attributes. |

---

## 3. Local Machine Learning Pipeline

### Model Pipeline Design
- **Vectorizer**: `TfidfVectorizer` (Sublinear TF scaling, n-gram range 1-2, English stop-words removal, max 1000 features).
- **Category Classifier**: Multi-class `LogisticRegression` predicting 7 municipal domains (`Road`, `Water`, `Waste`, `Electricity`, `Drainage`, `Safety`, `Other`).
- **Priority Predictor**: Multi-class `LogisticRegression` predicting 4 urgency levels (`Low`, `Medium`, `High`, `Critical`).
- **Confidence Scoring**: Combined mean class probability output via `predict_proba()` normalized between 0.65 and 0.99.
- **Action Summary Engine**: Extractive key-clause parsing paired with structured municipal work order templates.

### Category-to-Department Routing Table
- **Road** $\rightarrow$ `Public Works & Roads Dept`
- **Water** $\rightarrow$ `Water Supply & Sanitation Dept`
- **Waste** $\rightarrow$ `Waste Management & Environment Dept`
- **Electricity** $\rightarrow$ `Power & Energy Distribution Dept`
- **Drainage** $\rightarrow$ `Stormwater & Drainage Dept`
- **Safety** $\rightarrow$ `Public Safety & Municipal Law Dept`
- **Other** $\rightarrow$ `General Municipal Services Dept`

---

## 4. Sample AI Classification Matrix

| Raw Input Text | Predicted Category | Predicted Priority | Auto-Assigned Department |
| :--- | :--- | :--- | :--- |
| *"Massive open pothole on Main Street near 5th Avenue causing tire blowouts"* | **Road** | **High** | Public Works & Roads Dept |
| *"Major underground water pipe burst flooding the entire main road"* | **Water** | **Critical** | Water Supply & Sanitation Dept |
| *"Exposed live electric wire dangling from utility pole near primary school"* | **Electricity** | **Critical** | Power & Energy Distribution Dept |
| *"Overflowing garbage dumpster blocking sidewalk and attracting rats"* | **Waste** | **High** | Waste Management & Environment Dept |
| *"Storm drain completely clogged causing severe knee-deep flooding during heavy rain"* | **Drainage** | **Critical** | Stormwater & Drainage Dept |
| *"Broken playground equipment with sharp metal edges in public children park"* | **Safety** | **High** | Public Safety & Municipal Law Dept |
