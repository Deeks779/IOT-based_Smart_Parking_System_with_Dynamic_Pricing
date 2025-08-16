IoT-based Smart Parking System with Dynamic Pricing
This project uses a machine learning model to predict parking occupancy from IoT sensor data and sets a dynamic price based on a hybrid, rule-based system.

📋 Table of Contents
Overview

Project Structure

System Architecture

Dataset

Setup & Installation

How to Run

Output

Future Work

📝 Overview
This system provides an end-to-end solution for smart parking management. It processes raw sensor event logs, trains a predictive model, and uses a hybrid pricing engine to calculate demand-based prices.

Key Features:

Occupancy Prediction: A LightGBM model forecasts future occupancy rates based on historical data and time-based features.

Hybrid Pricing: Combines the ML prediction with business rules (e.g., peak hour bonuses) to calculate a final, dynamic price.

Time-Series Analysis: Implements advanced feature engineering, including lag features and rolling averages, for improved accuracy.

📁 Project Structure
.
├── data/
│   └── dataset.csv         # Raw input data
├── notebooks/
│   └── analysis.ipynb      # Jupyter Notebook for exploratory data analysis (optional)
├── src/
│   └── main.py             # Main Python script for the entire pipeline
├── requirements.txt        # List of Python dependencies
└── README.md               # This file

🏗️ System Architecture
The project follows a sequential pipeline:

Data Ingestion: Loads raw parking event data from a .csv file.

Preprocessing: Converts the sparse event log into a continuous, hourly time series, calculating the running occupancy and handling data errors.

Feature Engineering: Creates basic (hour, day of week) and advanced (lag, rolling average) features to prepare the data for modeling.

Model Training: Trains a LightGBM Regressor on the feature-rich dataset to predict the occupancy_rate. The model is evaluated using Mean Absolute Error (MAE).

Pricing & Output: Uses the trained model to make predictions on a test set and applies the hybrid pricing logic to generate the final dynamic prices, which are saved to predictions.csv.

📊 Dataset
This project uses the IoT based Smart Parking System Dataset from Kaggle.

Link: https://www.kaggle.com/datasets/suwesh/iot-based-smart-parking-system-dataset

The input must be a .csv file with the following essential columns:

created_at: The timestamp of the parking event (e.g., 2020-01-01 00:00:00 UTC).

field1: A unique identifier for the parking spot (e.g., IR20).

field2: The availability status of the spot (1 for occupied, 0 for free).

⚙️ Setup & Installation
This project is written in Python 3.8+ and requires the following libraries.

Clone the repository:

git clone https://your-repository-url.git
cd your-repository-folder

Create and activate a virtual environment (recommended):

python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`

Install the required dependencies from requirements.txt:

pip install -r requirements.txt

(Note: You will need to create a requirements.txt file containing pandas, numpy, scikit-learn, and lightgbm).

▶️ How to Run
Place your data file (dataset.csv) in the data/ directory.

Run the main script from the root directory of the project:

python src/main.py

The script will automatically load the data, run the entire pipeline, and save the output.

📤 Output
The script will generate a new file named predictions.csv in the root directory. This file contains the results for the test portion of your dataset and includes the following columns:

ActualOccupancyRate: The true, historical occupancy rate.

PredictedOccupancyRate: The occupancy rate predicted by the model.

FinalPrice: The final, dynamically calculated price based on the hybrid model.

🚀 Future Work
Hyperparameter Tuning: Optimize the LightGBM model's parameters to further reduce the MAE.

Add External Features: Integrate external data like public holidays or weather forecasts to improve prediction accuracy.

API Deployment: Wrap the prediction pipeline in a REST API (using Flask or FastAPI) to serve real-time price predictions.

Dashboarding: Create a dashboard (using Streamlit or Dash) to visualize the predictions and historical data.