# Mental Health Score Predictor

A machine learning web app that predicts a student's mental health score (0–10 scale) from social media use, lifestyle habits and stress level.

## Live Demo
- **Web app:** https://mental-health-score-predictor-1-837g.onrender.com
- **API:** https://mental-health-score-predictor-2xhq.onrender.com
- **API docs:** https://mental-health-score-predictor-2xhq.onrender.com/docs

The first request may be slow if the server has been idle.

> **Disclaimer:** For informational purposes only. This is not a clinical assessment. If you are struggling, please talk to someone you trust or a mental health professional.

## Features
- Random Forest regression model inside a scikit-learn pipeline
- REST API built with FastAPI, with input validation using Pydantic
- Web form with a score gauge, built in HTML, CSS and JavaScript

## Tech Stack
- **Machine learning:** Python, pandas, scikit-learn, joblib
- **Backend:** FastAPI, Pydantic, Uvicorn
- **Frontend:** HTML, CSS, JavaScript
- **Hosting:** Render

## Dataset
`Student Social Media And Mental Health Impact.csv`: 5,000 rows, 13 columns, no missing values.

| Group | Features |
|---|---|
| Profile | Age (18–24), Gender, Country, Academic_Level |
| Digital habits | Most_Used_Platform, Purpose_Of_Use, Avg_Daily_Usage_Hours, Daily_Unlocks |
| Lifestyle | Study_Hours, Physical_Activity_Hours, Sleep_Hours_Per_Night, Stress_Level |
| **Target** | **Mental_Health_Score** |

## Approach
1. **Cleaning:** removed 2 duplicate rows and clipped negative physical activity hours to 0.
2. **Feature engineering:** kept the 10 most frequent `Country` values and grouped the rest as `Other`.
3. **Preprocessing:**
   - `Study_Hours`: log transform, then standard scaling
   - Other numeric features: standard scaling
   - `Stress_Level`: ordinal encoding (Low < Medium < High < Very High)
   - Categorical features: one-hot encoding
4. **Split:** 70% training, 30% testing (`random_state=42`).
5. **Modelling:** compared Linear Regression, a default Random Forest and a tuned Random Forest (`RandomizedSearchCV`, 15 iterations, 5-fold).

## Results
| Model | Train R² | Test R² | MAE | RMSE |
|---|---|---|---|---|
| Linear Regression | 0.724 | 0.740 | 0.536 | 0.676 |
| **Random Forest (default)** | 0.981 | **0.878** | **0.347** | **0.464** |
| Random Forest (tuned) | 0.955 | 0.865 | 0.369 | 0.487 |

The default Random Forest scored best on the test set and is the saved model. The gap between its training and test R² suggests some overfitting.

## Project Structure
```
ML Project/
├── Mental_Health_Score.ipynb   # EDA, preprocessing and training
├── Mental_Health_Model.pkl     # Trained pipeline
├── Student Social Media And Mental Health Impact.csv
├── main.py                     # FastAPI backend
├── requirements.txt
├── index.html                  # Frontend
├── style.css
└── script.js
```

## Getting Started
```bash
git clone https://github.com/ThalluriKeerthi/Mental-Health-Score-Predictor.git
cd "Mental-Health-Score-Predictor/ML Project"
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --port 2200 --reload
```

The API runs at `http://127.0.0.1:2200`, with interactive docs at `/docs`.

The frontend calls the hosted API at `https://mental-health-score-predictor-2xhq.onrender.com`. To use your local backend, set `API_BASE` in `script.js` to `http://127.0.0.1:2200`. Then open `index.html` in a browser.

## API
`POST /predict`

```json
{
  "age": 21,
  "gender": "Female",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Entertainment",
  "avg_daily_usage_hours": 4.5,
  "daily_unlocks": 140,
  "study_hours": 3.0,
  "physical_activity_hours": 1.5,
  "sleep_hours_per_night": 7.0,
  "stress_level": "Medium"
}
```

The response contains `predicted_mental_health_score`, rounded to 2 decimal places.

## Deployment
Both parts are hosted on Render:

| Service | Type | Serves |
|---|---|---|
| Backend | Web Service | `main.py` and the saved model |
| Frontend | Static Site | `index.html`, `style.css`, `script.js` |

The frontend reaches the backend through `API_BASE` in `script.js`.

## Limitations
- The data covers ages 18–24, so predictions outside that range are unreliable, although the API accepts ages 10–100.
- Results show associations in this dataset, not causes.

## Author
[Thalluri Keerthi](https://github.com/ThalluriKeerthi)
