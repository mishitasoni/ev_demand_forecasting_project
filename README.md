⚡ EV Charging Demand Forecasting

This project focuses on forecasting electricity demand at EV charging stations to support better grid load management and energy planning. With the rapid growth of electric vehicles, predicting demand is critical to avoid overloading the grid, reduce energy wastage, and improve user experience at charging stations.

🚀 Problem Statement

The rising adoption of electric vehicles (EVs) is putting significant stress on the existing power grid. Electricity demand at charging stations fluctuates with factors like weather, holidays, local events, EV density, and pricing.

Goal: Build a machine learning pipeline that forecasts the demand for the next hour at EV charging stations, using historical + contextual features.

🛠️ Features in Dataset

The synthetic dataset (10,000 rows, hourly granularity) was generated to simulate real-world conditions. Key features include:

🌡️ Temperature and Humidity

☀️ Weather conditions (Sunny, Rainy, Cloudy)

📅 Holiday flag and Local events index

⚡ Station utilization & Energy supplied in last 30 min

🚗 EV count nearby

💰 Charging price per kWh

⏰ Time features: hour of day, day of week

Target variable:

Demand for the next hour (kWh equivalent)

🔬 Approach

Data Preparation

Synthetic dataset generation (10,000 hourly records).

Feature engineering (time features, utilization, events, EV density).

Preprocessing

Missing value handling using SimpleImputer.

Scaling numerical features (StandardScaler).

Encoding categorical features (OneHotEncoder).

Modeling

Built a Linear Regression pipeline with preprocessing using ColumnTransformer and Pipeline.

Train-test split (80-20).

Evaluation

Metrics: R² Score and RMSE.

Visualization: scatterplots, regression plots, and boxplots for feature relationships.

📊 Results

R² Score: 0.9002 (baseline linear regression)

RMSE: 4.53

Visual insights showed strong correlations with station utilization, EV count, and local events.


⚙️ Tools & Libraries

Python (NumPy, Pandas, Scikit-learn)

Matplotlib, Seaborn (visualization)

Scikit-learn Pipelines (preprocessing + modeling)

✨ This project was developed as part of my internship at SolvusAI Technologies Pvt. Ltd.