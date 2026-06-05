# WEATHER-DATA-
# Weather Data Analysis and Temperature Prediction

## Project Overview

This project analyzes historical weather data and predicts future temperature trends using Machine Learning. The goal is to explore weather patterns, identify relationships between weather variables, and build a predictive model for temperature forecasting.

## Features

* Data preprocessing and cleaning
* Exploratory Data Analysis (EDA)
* Correlation analysis
* Temperature trend visualization
* Feature engineering from date attributes
* Linear Regression model for temperature prediction
* Model evaluation using standard metrics
* Future temperature forecasting
* Model saving and loading

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* OpenPyXL
* Joblib

## Dataset

The dataset contains historical weather information such as:

* Date
* Temperature
* Humidity
* Wind Speed
* Pressure
* Location (if available)

**Dataset File:** `WEATHER.xlsx`

## Project Structure

```text
Weather-Data-Analysis/
│
├── WEATHER.xlsx
├── weather_analysis.py
├── weather_prediction_model.pkl
├── README.md
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/weather-data-analysis.git
cd weather-data-analysis
```

Install required packages:

```bash
pip install -r requirements.txt
```

## Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl joblib
```

## Data Preprocessing

The following preprocessing steps are performed:

1. Load weather dataset
2. Handle missing values
3. Convert date columns into datetime format
4. Extract Year, Month, and Day features
5. Encode categorical variables using One-Hot Encoding
6. Split data into training and testing sets

## Exploratory Data Analysis

The project includes:

* Dataset statistics
* Correlation matrix
* Temperature trend visualization
* Feature relationship analysis

## Model Training

A Linear Regression model is trained using weather-related features to predict temperature values.

### Training Process

```python
model = LinearRegression()
model.fit(X_train, y_train)
```

## Model Evaluation

The following metrics are used:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

Example:

```python
print("MAE:", mae)
print("RMSE:", rmse)
print("R2 Score:", r2)
```

## Prediction

The trained model can be used to predict future temperatures based on weather conditions.

Example:

```python
future_data = [[2026, 6, 10, 70, 15, 1012]]
prediction = model.predict(future_data)
```

## Results

The model successfully learns relationships between weather variables and temperature, providing temperature predictions for unseen data.

## Future Improvements

* Random Forest Regression
* XGBoost Regressor
* LSTM for Time Series Forecasting
* Hyperparameter Tuning
* Weather Forecast Dashboard
* Deployment using Flask or Streamlit

## Author

Kotturu Sanmitha

## License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute this project for educational and research purposes.

pandas
numpy
matplotlib
seaborn
scikit-learn
openpyxl
joblib
