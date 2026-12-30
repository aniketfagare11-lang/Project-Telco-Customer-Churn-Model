# 📞 Telco Customer Churn Prediction

An end-to-end machine learning web application that predicts whether a telecom customer is likely to **churn** (leave the service) and estimates their **churn probability**. The project covers data preprocessing, a `scikit-learn` classification pipeline, a FastAPI backend, a Streamlit web interface, and Docker containerization.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://9vn899oznvhkkzyjiljxld.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.46.1-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML%20Pipeline-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

---

## 🌐 Live Demo & Links

* **Live App (Streamlit):** [https://9vn899oznvhkkzyjiljxld.streamlit.app/](https://9vn899oznvhkkzyjiljxld.streamlit.app/)
* **GitHub Repository:** [https://github.com/aniketfagare11-lang/Project-Telco-Customer-Churn-Model](https://github.com/aniketfagare11-lang/Project-Telco-Customer-Churn-Model)

### App Preview

![Telco Customer Churn Prediction UI](Screenshot%202026-12-30%20153023.png)

*(Example shown: Tenure `2` months, Monthly charges `70.50`, Total charges `141.00`, Contract `Month-to-month` → Estimated churn probability **`58.1%`**, Predicted churn: **`Yes`**.)*

---

## ✨ Key Features

* **Interactive Streamlit UI (`ui.py`):** Collects customer tenure, monthly charges, total charges (with a **"Total charges unavailable"** option for new/missing records), and contract type (`Month-to-month`, `One year`, `Two year`), then displays the estimated churn probability and binary prediction (`Yes`/`No`).
* **FastAPI Prediction Backend (`main.py`):** Loads the serialized pipeline (`telco-churn.joblib`) once at startup, validates incoming payloads with Pydantic, and serves predictions over REST endpoints.
* **Leak-Free ML Pipeline (`train.py`):** Combines numeric imputation/scaling and categorical one-hot encoding inside a `scikit-learn` `Pipeline`, serialized with `joblib` so training and serving use identical preprocessing.
* **Dockerized Deployment (`Dockerfile`, `Dockerfile.ui`, `compose.yaml`):** Runs the FastAPI backend (port `8000`) and Streamlit frontend (port `8501`) in separate lightweight containers wired together with Docker Compose.

---

## 🏗️ Architecture & Data Flow

```text
Telco-Customer-Churn.csv
        │
        ▼
train.py
  • Preprocesses numeric & categorical features inside a scikit-learn Pipeline
  • Trains classification model & evaluates performance
  │
  ▼ saves pipeline
telco-churn.joblib
  │
  ▼ loaded at startup
main.py (FastAPI on port 8000)
  ▲
  │  HTTP POST /predict (JSON)
  ▼
ui.py (Streamlit on port 8501)
```

---

## 📁 Project Structure

```text
Project-Telco-Customer-Churn-Model/
├── Telco-Customer-Churn.csv          # Telco customer churn dataset
├── train.py                          # Model training & evaluation script
├── main.py                           # FastAPI backend server
├── ui.py                             # Streamlit frontend application
├── telco-churn.joblib                # Serialized scikit-learn pipeline
├── requirements.txt                  # Backend Python dependencies
├── Dockerfile                        # FastAPI backend container image
├── Dockerfile.ui                     # Streamlit frontend container image
├── compose.yaml                      # Multi-container Docker Compose setup
├── Screenshot 2026-12-30 153023.png  # UI preview screenshot
└── README.md                         # Project documentation
```

*(Update any filenames above if you renamed or reorganized them in your repository.)*

---

## 📊 Dataset & Inputs

* **Dataset:** `Telco-Customer-Churn.csv`
* **Target:** `Churn` (binary classification: `Yes` / `No`)
* **UI / API Input Features:**
  * `tenure` — Tenure in months (numeric)
  * `MonthlyCharges` — Monthly charge amount (numeric)
  * `TotalCharges` — Total charges accrued (numeric, nullable when unavailable)
  * `Contract` — Contract type (`Month-to-month`, `One year`, `Two year`)

---

## 🚀 Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/aniketfagare11-lang/Project-Telco-Customer-Churn-Model.git
cd Project-Telco-Customer-Churn-Model
```

### 2. Install dependencies
```bash
python -m venv venv
# Windows (PowerShell)
venv\Scripts\Activate.ps1
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
pip install streamlit==1.46.1 requests
```

### 3. Train the model (optional if `telco-churn.joblib` is already present)
```bash
python train.py
```

### 4. Start the FastAPI backend
```bash
uvicorn main:app --reload
```
* Interactive API docs: `http://127.0.0.1:8000/docs`

### 5. Launch the Streamlit UI (in a second terminal)
```bash
streamlit run ui.py
```
Open `http://localhost:8501` in your browser.

---

## 🐳 Run with Docker Compose

Build and start both services with one command:

```bash
docker compose up --build
```

* **Streamlit UI:** `http://localhost:8501`
* **FastAPI Backend:** `http://localhost:8000`
* **API Docs:** `http://localhost:8000/docs`

To stop the containers:
```bash
docker compose down
```

---

## ⚙️ Environment Variables

| Variable | Service | Default | Description |
| :--- | :--- | :--- | :--- |
| `API_URL` | `ui.py` | `http://127.0.0.1:8000` | Base URL of the FastAPI backend (`http://api:8000` in `compose.yaml`) |

---

## 👤 Author

**Aniket Fagare**  
* GitHub: [@aniketfagare11-lang](https://github.com/aniketfagare11-lang)
