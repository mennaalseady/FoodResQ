# 🍃 FoodResQ – Smart Food Waste Intelligence

**An AI-Powered Food Waste Prediction and Analytics Platform**

FoodResQ is an intelligent web application designed to help restaurants, catering businesses, and food service providers reduce food waste through machine learning, predictive analytics, and interactive data visualization.

The platform uses an XGBoost regression model to predict food waste based on event and food-related information, helping businesses make data-driven decisions, optimize food preparation, and improve resource management.

---

## 🚀 Key Features

### 🤖 AI-Powered Food Waste Prediction
- Predicts expected food waste using a trained XGBoost regression pipeline.
- Provides real-time predictions through an interactive interface.
- Uses event-related and food-related inputs.
- Helps optimize food quantities and minimize unnecessary waste.

### 📊 Interactive Analytics Dashboard
- Displays key performance indicators (KPIs).
- Visualizes food waste patterns and trends.
- Provides insights into food consumption and waste.
- Uses interactive charts powered by Recharts.

### 💡 Smart Insights
- Generates data-driven insights from the available dataset.
- Highlights important food waste patterns.
- Supports better planning and resource allocation.

### 🌤️ Weather Integration
- Retrieves real-time weather information directly from Open-Meteo.
- Provides additional environmental context for food planning.

### 🖥️ Modern User Interface
- Responsive and user-friendly design.
- Built with React and Tailwind CSS.
- Interactive charts and visual components.
- Designed to provide a smooth user experience.

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, Tailwind CSS, Recharts |
| Backend | Python, FastAPI |
| Machine Learning | XGBoost, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| Weather API | Open-Meteo |
| Development Tools | Jupyter Notebook, npm, Uvicorn |

---

## 🧠 Machine Learning Model

FoodResQ uses an **XGBoost Regressor** trained on the food waste dataset.

### Model Pipeline

The training pipeline includes:

1. Data preprocessing and duplicate removal.
2. Feature engineering using the `Food per Guest` feature.
3. Splitting the dataset into training and testing sets (80/20).
4. Categorical feature encoding using OneHotEncoder.
5. Training the XGBoost regression model.
6. Evaluating model performance using regression metrics.
7. Saving the trained pipeline for integration with the FastAPI backend.

### XGBoost Configuration

| Parameter | Value |
|---|---:|
| n_estimators | 400 |
| max_depth | 4 |
| learning_rate | 0.05 |
| subsample | 0.8 |
| colsample_bytree | 0.8 |
| random_state | 42 |

### Model Performance

The retrained XGBoost model achieved the following results on the test dataset:

| Evaluation Metric | Score |
|---|---:|
| MAE | 2.011 |
| RMSE | 2.837 |
| R² Score | 0.925 |

**Performance Interpretation:**
- **MAE:** Measures the average absolute difference between actual and predicted food waste values.
- **RMSE:** Measures prediction errors while giving larger errors more weight.
- **R² Score:** Indicates that the model explains approximately 92.5% of the variance in the target variable on the test set.

---

## 📂 Project Structure

```text
FoodResQ/
│
├── backend/
│   ├── main.py
│   ├── train_model.py
│   ├── requirements.txt
│   │
│   └── models/
│       ├── food_waste_model_xgb.pkl
│       └── food_waste_model_rf_uploaded.pkl
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── food_project.ipynb
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Python 3.10+
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd FoodResQ
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

### 3. Train the Machine Learning Model (Optional)

To rebuild the XGBoost model from the dataset:

```bash
python train_model.py
```

This generates:

```text
models/food_waste_model_xgb.pkl
```

**Note:** Model training is optional if the trained XGBoost model is already available in the models directory.

### 4. Start the Backend Server

```bash
uvicorn main:app --reload --port 8000
```

The backend API will be available at:

```text
http://localhost:8000
```

### 5. Set Up the Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will be available at:

```text
http://localhost:5173
```

The frontend development server proxies `/api` requests to the FastAPI backend on port `8000`.

---

## 🔌 API Endpoints

FoodResQ provides the following REST API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/meta` | Retrieves application metadata. |
| GET | `/api/dashboard` | Returns dashboard statistics and analytics. |
| GET | `/api/insights` | Retrieves data-driven insights. |
| POST | `/api/predict` | Generates food waste predictions. |
| GET | `/api/health` | Checks backend health status. |

The API is built with FastAPI and supports communication between the React frontend and the machine learning model.

---

## 🌦️ External API Integration

FoodResQ integrates with **Open-Meteo** to retrieve weather information.

Weather data is fetched directly from the browser, providing environmental information without requiring an additional backend weather service.

---

## ⚠️ Important Model Note

The originally uploaded file named `food_waste_model_xgb.pkl` contains a **RandomForestRegressor pipeline**, rather than the intended XGBoost model.

This happened because the final notebook cell saved the variable `model`, which referred to the Random Forest model and overwrote the earlier XGBoost file.

To ensure the application uses the correct XGBoost model:

- The uploaded Random Forest model is preserved separately as `food_waste_model_rf_uploaded.pkl`.
- The `train_model.py` script rebuilds the intended XGBoost pipeline.
- The backend uses the retrained XGBoost model by default.

To use the uploaded Random Forest model instead, run:

```bash
FOODRESQ_MODEL=models/food_waste_model_rf_uploaded.pkl uvicorn main:app
```

On Windows PowerShell:

```powershell
$env:FOODRESQ_MODEL="models/food_waste_model_rf_uploaded.pkl"
uvicorn main:app
```

---

## 🎯 Project Objectives

FoodResQ aims to:

- Reduce food waste through predictive analytics.
- Improve food preparation and quantity planning.
- Support sustainable food management practices.
- Help businesses make informed, data-driven decisions.
- Demonstrate the practical application of machine learning in sustainability.

---

## 🌱 Future Improvements

Potential future enhancements include:

- Integration with additional real-time data sources.
- Advanced food waste forecasting.
- Personalized recommendations for food quantity optimization.
- Historical prediction tracking.
- More advanced analytics and reporting.
- Automated waste reduction recommendations.

---

## 👩‍💻 Author

- Menna Allah Emad Alsaedy
- Malak Khaled El-zoghby
- Maram Ibrahim
- Ibtesam Basem

---

### 💚 FoodResQ
**Predict Smarter. Waste Less. Build a Sustainable Future.**
