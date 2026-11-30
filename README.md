
# 🐾 VetAI
### AI-Enabled Veterinary Clinical Decision Support System

<p align="center">
  An intelligent, full-stack veterinary platform designed to assist
  veterinarians with disease prediction, clinical decision support,
  treatment recommendations and automated medical documentation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-blue?logo=python" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb" />
  <img src="https://img.shields.io/badge/Machine_Learning-XGBoost-orange" />
  <img src="https://img.shields.io/badge/Deep_Learning-TensorFlow-FF6F00?logo=tensorflow" />
</p>

---

## 📌 Overview

VetAI is a full-stack AI-enabled Veterinary Clinical Decision Support System (CDSS) developed to support veterinary professionals in managing clinical workflows and making informed decisions.

The system integrates machine learning, deep learning, natural language processing and web technologies to provide an intelligent platform for veterinary clinics.

It supports multiple user roles, including administrators, doctors and reception staff, with dedicated interfaces and functionalities.

## ✨ Key Features

### 🩺 AI-Powered Disease Prediction
- Symptom-based disease prediction using XGBoost.
- Multi-species support.
- Probability-ranked prediction results.
- Intelligent follow-up questions to refine predictions.

### 🖼️ Medical Image Classification
- Deep learning-based image classification.
- DenseNet121 architecture.
- Supports the project's trained image classes.

### 💊 Treatment Recommendation
- Knowledge-base-driven treatment guidance.
- Weight-based dosage calculations.
- Age and species considerations.
- Contraindication and drug-interaction alerts where configured.

### 🎙️ Multi-Modal Input Processing
- Symptom information through text.
- Voice input processing using Whisper.
- Medical image input.

### 📋 Automated Clinical Documentation
- SOAP report generation.
- Structured clinical documentation.
- PDF, HTML and JSON export.

### 👥 Role-Based Management
- **Admin:** System and user management.
- **Doctor:** Diagnosis, treatment and clinical reports.
- **Staff:** Patient registration and token management.

---

## 🖥️ Application Screenshots

<!-- Add your actual screenshots inside docs/images/ -->

### Reception / Staff Dashboard
![Staff Dashboard](docs/images/staff-dashboard.png)

### Doctor Dashboard
![Doctor Dashboard](docs/images/doctor-dashboard.png)

### Admin Dashboard
![Admin Dashboard](docs/images/admin-dashboard.png)

### AI Disease Prediction
![AI Diagnosis](docs/images/ai-diagnosis.png)

### SOAP Clinical Report
![SOAP Report](docs/images/soap-report.png)

---

## 🏗️ System Architecture

VetAI follows a full-stack architecture consisting of a React frontend, FastAPI backend, AI processing pipelines and MongoDB database.

```mermaid
flowchart TD
    A[Users: Admin / Doctor / Staff]
    B[React Frontend]
    C[FastAPI Backend]
    D[Authentication & API Routers]
    E[AI Processing Pipeline]
    F[XGBoost Disease Prediction]
    G[DenseNet121 Image Classification]
    H[Whisper Voice Processing]
    I[Treatment Knowledge Base]
    J[MongoDB Database]
    K[SOAP Report Generation]

    A --> B
    B <-->|REST API| C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    D <--> J
    E --> K
    K --> J
```

---

## 🤖 Machine Learning Models

### 1. Disease Prediction – XGBoost

A machine learning pipeline processes clinical symptom information and generates disease predictions.

**Reported evaluation results:**

| Metric | Result |
|---|---:|
| Accuracy | 89.4% |
| Precision (Macro) | 88.7% |
| Recall (Macro) | 89.1% |
| F1-score (Macro) | 88.9% |

### 2. Medical Image Classification – DenseNet121

A transfer-learning-based image classification model is used to classify supported veterinary medical images.

**Reported validation accuracy: 92.5%**

### 3. Hybrid Clinical Decision Support

VetAI combines knowledge-base guidance and machine learning predictions to support the clinical decision workflow.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | MongoDB |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | TensorFlow, Keras, DenseNet121 |
| NLP / Voice | TF-IDF, Whisper, spaCy |
| API Communication | REST APIs |
| Development Tools | Git, GitHub, VS Code |

---

## 📂 Project Structure

```text
vetai/
│
├── backend/
│   ├── app/
│   │   ├── models/
│   │   ├── routers/
│   │   ├── services/
│   │   └── ai/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   └── styles/
│   └── package.json
│
├── trained_model/
├── docs/
│   └── images/
├── docker-compose.yml
├── mongo-init.js
├── prepare_dataset.py
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.11+
- Node.js 18+
- MongoDB 7.0+
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/rifavs/vetai.git
cd vetai
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the spaCy model:

```bash
python -m spacy download en_core_web_sm
```

Configure the environment:

```bash
copy .env.example .env
```

Edit `.env` with your local MongoDB connection and other required configuration values.

Start the backend:

```bash
uvicorn app.main:app --reload
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

### 4. Access the Application

- Frontend: Use the local URL displayed by Vite.
- Backend API: http://localhost:8000
- API Documentation: http://localhost:8000/docs

Ensure MongoDB is running and the environment variables are configured before starting the application.

---

## 🔌 API Endpoints

| Module | Endpoint | Description |
|---|---|---|
| Authentication | `POST /auth/login` | User login |
| Authentication | `POST /auth/register` | User registration |
| Queue | `POST /queue/tokens` | Issue patient token |
| Queue | `GET /queue/display` | Display queue |
| Patients | `POST /patients` | Register patient |
| Patients | `GET /patients` | Search patients |
| Diagnosis | `POST /diagnosis/predict` | Disease prediction |
| Treatment | `POST /treatment/recommend` | Treatment guidance |
| Treatment | `POST /treatment/dosage` | Dosage calculation |
| Reports | `POST /reports/generate` | Generate SOAP report |
| Reports | `POST /reports/export` | Export clinical report |

For interactive API documentation, visit `/docs` after starting the backend.

---

## 🚀 Future Enhancements

- Expand the supported animal species and disease datasets.
- Improve model evaluation using larger and more diverse datasets.
- Enhance clinical reporting and analytics.
- Improve deployment, monitoring and security.
- Add further integrations for veterinary healthcare workflows.

---

## ⚠️ Disclaimer

VetAI is an academic software project and a clinical decision-support prototype. Its predictions and recommendations are intended for research and demonstration purposes only. They must not replace professional veterinary examination, diagnosis or treatment decisions.

---

## 👩‍💻 Developer

**Rifa V S**

MCA Graduate | Software Development | AI & Machine Learning

GitHub: [@rifavs](https://github.com/rifavs)

Project Repository: [VetAI](https://github.com/rifavs/vetai)
