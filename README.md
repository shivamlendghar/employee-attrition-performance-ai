# HR Insight AI: Employee Attrition & Performance Decision Support

[![CI](https://github.com/shivamlendghar/employee-attrition-performance-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/shivamlendghar/employee-attrition-performance-ai/actions/workflows/ci.yml)

An academic prototype that estimates employee attrition risk and performance rating, explains predictions with SHAP, and searches HR policy documents.

## Features

- **Attrition and performance prediction**, single employee or batch
- **SHAP explanations** (KernelExplainer) for individual predictions
- **Risk simulator** to compare current and what-if scenarios
- **HR knowledge search** using BM25, TF-IDF and a language model
- **HR recommendations** linked to relevant policy documents
- **Dashboard, employee roster and model evidence pages**

## Tech Stack

- **Backend:** Python, Flask
- **ML:** TensorFlow/Keras, scikit-learn, SHAP, pandas, NumPy
- **Frontend:** HTML, CSS, JavaScript, Chart.js, Lucide icons
- **Tooling:** pytest, Docker, GitHub Actions

## Dataset

`data/employee_attrition_hr_2026.csv` has 5,000 records and 29 columns, with no missing values. The attrition rate is 17.9%. `employee_id` is not used as a model feature.

## Models and Results

Deep neural networks serve the predictions. Logistic Regression and Random Forest were trained for comparison. Figures below come from the files in `results/`.

### Attrition

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.726 | 0.363 | 0.704 | 0.479 | 0.807 |
| Random Forest | 0.824 | 0.512 | 0.363 | 0.425 | 0.793 |
| Deep Neural Network | 0.673 | 0.326 | 0.777 | 0.460 | 0.789 |

The neural network catches the most leavers (highest recall) but raises many false alarms (low precision).

### Performance rating (classes 2 to 5)

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 |
|---|---:|---:|---:|---:|---:|
| Deep Neural Network | 0.420 | 0.328 | 0.384 | 0.328 | 0.439 |
| Logistic Regression | 0.362 | 0.353 | 0.490 | 0.316 | 0.403 |
| Random Forest | 0.553 | 0.304 | 0.308 | 0.296 | 0.527 |

Performance prediction is weak and should be treated as experimental.

## HR Knowledge Search

The search index covers 20 HR documents on leave, performance, benefits, training and compensation (234 unique terms, 597 postings).

## Getting Started

Requires Python 3.12 or newer.

```bash
git clone https://github.com/shivamlendghar/employee-attrition-performance-ai.git
cd employee-attrition-performance-ai

python -m venv .venv
.\.venv\Scripts\activate        # Windows PowerShell
# source .venv/Scripts/activate   # Windows Git Bash
# source .venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
cp .env.example .env            # then set SECRET_KEY
python app.py
```

Open http://127.0.0.1:5000. Trained models are included in `models/`.

### Retraining (optional)

```bash
python preprocess_attrition.py
python preprocess_performance.py
python train_attrition.py
python train_performance.py
python build_inverted_index.py
```

## Pages

| Page | Route |
|---|---|
| Dashboard | `/` |
| Prediction Lab | `/prediction` |
| Risk Simulator | `/simulator` |
| Employee Roster | `/employees` |
| HR Knowledge | `/knowledge-search` |
| Model Evidence | `/model-evidence` |

## Main API Endpoints

| Method | Endpoint |
|---|---|
| GET | `/api/health` |
| GET | `/api/employees`, `/api/employees/<employee_id>` |
| POST | `/api/predict`, `/api/predict/batch` |
| POST | `/api/employees/<employee_id>/explain` |
| POST | `/api/employees/<employee_id>/action-center` |
| POST | `/api/search`, `/api/simulate` |
| GET | `/api/document/<document_id>` |
| GET | `/api/dashboard`, `/api/model-evidence` |

## Tests

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

Tests cover configuration, input validation, business KPIs and the model registry.

## Limitations

This is not ready for real HR decisions. It has no authentication, role-based access, audit logging, fairness or bias assessment, or model monitoring. SHAP values describe model behaviour, not causes. Predictions should only support human review.
