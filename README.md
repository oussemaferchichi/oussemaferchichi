# Data Science & AI Engineering Student | Azure · ML · Full-Stack AI

Final-year Data Science & AI Engineering student at TEK-UP University (graduating 2027), building hands-on experience across cloud data pipelines, machine learning systems, and full-stack AI applications. Currently completing Microsoft Azure certifications and actively seeking a PFE internship in Europe (Feb/Mar 2027).

---

### 💻 Core Competencies & Stack

```
 Cloud Platforms   ➔  Microsoft Azure (ADF, ADLS Gen2, Azure SQL) — learning
 Data Engineering  ➔  ETL/ELT pipelines, Delta Lake basics, Apache Spark fundamentals
 AI & ML           ➔  scikit-learn, XGBoost, RAG pipelines, LangGraph, LangChain
 Backend & APIs    ➔  FastAPI, Django (Python), PostgreSQL, SQLAlchemy
 Frontend & Mobile ➔  React, React Native (Expo), TypeScript
 DevOps & Tools    ➔  Docker, Docker Compose, Git & GitHub, MLflow, Jupyter
```

---

### 🏆 Certifications & Learning Path

```
[DP-900]  Microsoft Azure Data Fundamentals          — in progress, target Jul 2026
[AI-102]  Microsoft Azure AI Engineer Associate      — planned, target Aug 2026
[DP-203]  Microsoft Azure Data Engineering Associate — planned, target Sep 2026
[ADB-SP]  Databricks Certified: Data Engineer Assoc — planned, target Oct 2026
[TOEFL]   TOEFL iBT                                  — planned, target Aug 2026
```

---

### 🛠️ Projects

#### 🛒 Online Shopper Purchase Intention Prediction
*End-to-end ML pipeline predicting e-commerce purchase intent on the UCI Online Shoppers dataset (12,330 sessions).*
```
                        [Pipeline Flow]
Raw Data ➔ EDA ➔ SMOTE Balancing ➔ GridSearchCV Tuning ➔ MLflow Tracking ➔ FastAPI ➔ React Dashboard
```
* **ML**: Trained and compared 4 models (Logistic Regression, Decision Tree, Random Forest, HistGradientBoosting). Best: **89.3% accuracy · 0.928 ROC-AUC**.
* **Ops**: All 4 runs tracked in a single MLflow experiment with comparison tags; best model auto-tagged and persisted.
* **Deployment**: FastAPI backend (5 endpoints including batch prediction) + React + Vite dashboard with grouped bar charts, radar chart, and a 17-field prediction form; fully containerized with Docker Compose.
* **Tooling**: Python, scikit-learn, MLflow, SMOTE, FastAPI, React, Vite, Docker.
* **Code Repository**: [Online-Shopper-Purchase-Intention-Prediction](https://github.com/oussemaferchichi/Online-Shopper-Purchase-Intention-Prediction-using-an-End-to-End-ML-Pipeline)

---

#### 👗 Closet — Smart Fashion BI/AI Application
*Full-stack mobile app merging zero-shot AI garment classification, real-time weather integration, and wardrobe business intelligence.*
```
                        [Architecture Flow]
React Native App ➔ FastAPI Backend ➔ PostgreSQL / MinIO (S3)
                        ↕
          AI Service (FashionSigLIP) · Weather Service · Recommendation Engine
```
* **AI**: Zero-shot garment classification using **Marqo FashionSigLIP** — automatically extracts category, color, style, pattern, and fabric with no prior training. Background removal via **rembg (U²-Net)**.
* **Stylist Engine**: Daily outfit generator using color harmony rules (complementary + analogous); weather-synced suggestions via OpenWeatherMap with city autocomplete.
* **BI Dashboard**: Proprietary style-score metric, wardrobe composition pie charts, color palette breakdown, sleeping-item detection, and cost-per-wear tracking.
* **Tooling**: React Native, Expo SDK 54, TypeScript, FastAPI, PostgreSQL, MinIO, Docker Compose.
* **Team Project**: Built as a capstone BI & AI project with [Khaled Briki](https://github.com/Bril3d) and Mohamed Amine Guesmi.

---

#### 🍽️ Recipe Sharing Platform with AI Ingredient Substituter
*Collaborative web platform for sharing and discovering recipes, featuring an AI-powered ingredient substitution module adapting recipes to dietary needs and allergies.*
```
                        [Sprint 1 — Completed]
Repo Setup · Django + PostgreSQL Architecture · User Auth (Registration / Login / Hashed Passwords)
```
* **Sprint 1 scope**: Initialized GitHub repository, defined Scrum workflow with Jira, set up Django + PostgreSQL backend, and implemented secure user authentication (registration, login, hashed passwords, session management).
* **Full roadmap**: Recipe CRUD with images and tags, search & filters by category/ingredient/diet, favorites & ratings, AI ingredient substituter (click-to-suggest alternatives based on user allergy profile), personal preferences dashboard.
* **Tooling**: Django (Python), PostgreSQL, HTML5/CSS3/JavaScript, GitHub, Jira.
* **Team Project**: Agile team project (Scrum); Sprint 1 delivered.

---

### 🌐 Profile Parameters
* **Quality bar**: All ML projects include experiment tracking (MLflow), Docker packaging, and documented pipelines.
* **Language stack**: Arabic (Native) · English (C1 — Full Professional) · French (Basic — improving) · German (A1 — beginner)

---

### 📫 Contact & Availability
* **Availability**: Open to European PFE internships (starting Feb/Mar 2027) and graduate roles.
* **Relocation**: Fully prepared — Netherlands 🇳🇱 / Belgium 🇧🇪 / France 🇫🇷 *(Netherlands: IND-recognized sponsorship pathway, no blocked account required).*
* **LinkedIn**: [/in/ooussamafferchichi/](https://www.linkedin.com/in/ooussamafferchichi/) | **Email**: [oussemagd4@gmail.com](mailto:oussemagd4@gmail.com) | **GitHub**: [github.com/oussemaferchichi](https://github.com/oussemaferchichi)
