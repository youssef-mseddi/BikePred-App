# BikePred – Bike Demand Prediction

Web application that predicts hourly bike demand from the time of day and the weather, and suggests how a rental agency could adapt its fleet.

The interface is in French.

## Features

- Demand prediction with a Random Forest model
- Demand segment and fleet recommendation for each prediction
- User accounts, with a prediction history for each user
- Statistics and CSV export of the history

## Models

The models were trained on 16,938 hourly records from 2011 and 2012 (`bike_sharing_final_with_clusters.csv`).

| Model | Goal | Test result | Used by the app |
|---|---|---|---|
| Random Forest, 11 features (`models/rf_regressor.pkl`) | Predict demand | R² = 0.74, MAE = 58 bikes | Yes |
| Random Forest, 14 features (`DSO1_prediction_demande.pkl`) | Predict demand | R² = 0.78, RMSE = 86 bikes | No |
| KMeans, 4 clusters, with PCA (`DSO2_segmentation_clusters.pkl`) | Segment usage | Silhouette = 0.16 | No |

The application assigns segments with rules based on time, temperature, humidity and holidays. The KMeans clusters come from the analysis phase.

## Installation

Requirements: Python 3.11 and a MySQL server (XAMPP works).

```bash
git clone https://github.com/youssef-mseddi/BikePred-App.git
cd BikePred-App
python -m venv .venv
```

Activate the environment:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Linux / macOS
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt pymysql
```

Create an empty MySQL database named `bikepred_prod`. The default connection is `root` without a password on `localhost:3306`; change it in `config.py` if needed. Then start the application:

```bash
python app_pro.py
```

The tables are created at startup, and the application opens at http://localhost:5000.

To retrain the models used by the application:

```bash
python train_and_save_model.py
```

## Project structure

| Path | Role |
|---|---|
| `app_pro.py` | Flask application, prediction engine and routes |
| `config.py` | Application and database configuration |
| `train_and_save_model.py` | Training of the models used by the application |
| `models/` | Models loaded by the application |
| `templates/` | HTML pages |
| `regression_results.csv`, `classification_results.csv` | Results of the model comparison |

## Technologies

Python, Scikit-learn, Pandas, Flask, SQLAlchemy, MySQL

## Limitations

- The training data uses a temperature scaled between 0 and 1, while the form sends degrees Celsius without converting them. The temperature therefore has almost no effect on the predictions.
- The season is estimated from the hour, and the wind is approximated.
- The confidence score is a rule based on the spread between trees, not a calibrated probability.
- This is an academic project, not a production service.
