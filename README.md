# 🏡 HousePrice AI — Intelligent Real Estate Price Prediction

An AI-powered house price prediction and real estate analytics dashboard built using Python, Machine Learning, and Streamlit.

HousePrice AI analyzes property features from the Ames Housing dataset and uses a trained machine learning model to estimate house prices through an interactive dashboard.

## 🚀 Project Overview

HousePrice AI is designed to make house price prediction simple, interactive, and accessible.

The application allows users to explore housing data, understand important property features, analyze model performance, and estimate property prices using a trained regression model.

## ✨ Features

- AI-powered house price prediction
- Interactive property input form
- Real estate analytics dashboard
- House price distribution visualization
- Property feature analysis
- Model performance metrics
- Interactive charts using Plotly
- Professional dark-themed UI
- Dataset insights and summary statistics
- Prediction results displayed in a dashboard

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application framework |
| Pandas | Data analysis and preprocessing |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning |
| Plotly | Interactive visualizations |
| Joblib | Model serialization |

## 📊 Machine Learning Model

The project uses a regression model trained on the Ames Housing dataset.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | $21,888.54 |
| Root Mean Squared Error (RMSE) | $35,972.04 |
| R² Score | 83.13% |

These metrics were obtained from the model training and evaluation run.

## 🏠 Prediction Features

The model uses property-related features such as:

- Overall Quality
- Living Area
- Garage Capacity
- Total Basement Area
- Year Built
- Full Bathrooms
- Bedrooms
- Lot Area
- Neighborhood

The application uses these property details to generate a predicted sale price.

## 📁 Project Structure

```text
HousePriceAI/
│
├── app.py
├── train_model.py
├── requirements.txt
│
├── data/
│   └── train.csv
│
├── models/
│   └── house_price_model.pkl
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd HousePriceAI
```

### Step 3: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

## 🧠 Train the Model

To train the machine learning model again, run:

```bash
python train_model.py
```

The trained model will be saved in the `models` directory.

## 📈 Dashboard Modules

### 1. Overview
Displays important project statistics and model performance.

### 2. Predict Price
Allows users to enter property details and estimate house prices.

### 3. Market Analytics
Provides visual insights into housing prices and property features
