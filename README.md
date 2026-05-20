# Temperature-Forecasting-LSTM-DTW
# Regional Temperature Forecasting using LSTM, XGBoost, and DTW

This repository contains the research project focused on forecasting regional temperatures for three key meteorological stations in Sri Lanka: **Colombo, Avissawella, and Ratmalana**. 

##  Project Overview
Accurate temperature forecasting is crucial for understanding micro-climatic shifts. This project leverages advanced Machine Learning and Deep Learning architectures to capture sequential trends and spatial-temporal relationships between different weather stations.

## Tech Stack & Models
* **Language:** Python
* **Deep Learning:** LSTM (Long Short-Term Memory) for capturing long-term sequential dependencies.
* **Machine Learning:** XGBoost for robust non-linear regression.
* **Time-Series Alignment:** DTW (Dynamic Time Warping) to analyze and align structural similarities between the stations.

## Evaluation Metrics
The models were evaluated using standard metrics:
* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

## Repository Structure
* `/notebooks`: Contains Jupyter Notebooks for Data Preprocessing, Feature Engineering, and Model Training.
* `/models`: Saved model architectures and hyperparameters.
* `/plots`: Visualizations of forecasted vs actual temperatures.
