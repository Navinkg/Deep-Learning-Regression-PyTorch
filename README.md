# 🚖 Taxi Trip Price Prediction using Deep Learning

## 📖 Overview

This project predicts taxi trip prices based on trip-related features such as trip distance, passenger count, trip duration, weather conditions, traffic conditions, time of day, and fare-related information. The project uses **PyTorch** and the **TabNetRegressor** deep learning model to learn complex relationships within tabular data and accurately estimate taxi fares.

---

## 🎯 Objectives

* Load and explore the taxi trip dataset.
* Clean and preprocess the data.
* Handle missing values in numerical and categorical features.
* Perform Exploratory Data Analysis (EDA).
* Encode categorical variables.
* Train a deep learning model for taxi fare prediction.
* Evaluate model performance using regression metrics.
* Save the trained model for future predictions.

---

## 📂 Dataset Features

The dataset includes features such as:

* Trip Distance (km)
* Passenger Count
* Base Fare
* Per Km Rate
* Per Minute Rate
* Trip Duration (Minutes)
* Time of Day
* Day of Week
* Traffic Conditions
* Weather
* **Target:** Trip Price

---

## ⚙️ Framework

* **PyTorch**

PyTorch is an open-source deep learning framework used to build, train, and evaluate neural network models efficiently.

---

## 🤖 Model

* **TabNetRegressor**

TabNet is a deep learning architecture specifically designed for tabular data. It uses sequential attention to automatically identify the most important features during training, reducing the need for extensive feature engineering.

---

## 🛠️ Approach

1. Import required libraries.
2. Load the dataset.
3. Explore dataset information and statistics.
4. Handle missing values.
5. Encode categorical features.
6. Perform Exploratory Data Analysis (EDA).
7. Split the dataset into training and testing sets.
8. Train the **TabNetRegressor** model using PyTorch.
9. Evaluate the model using MAE, RMSE, and R² Score.
10. Save the trained model for future use.

---

## 📊 Evaluation Metrics

The model performance is evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

---

## 📦 Technologies Used

* Python
* PyTorch
* PyTorch TabNet
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## 📁 Project Structure

```
Taxi-Trip-Price-Prediction/
│
├── taxi_trip_pricing.ipynb
├── taxi_trip_pricing.csv
├── tabnet_taxi_model.zip
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

4. Run all cells in sequence.

5. The trained model will be saved after successful training.

---

## 📌 Results

The TabNetRegressor model successfully learned the relationship between taxi trip features and trip prices. Model performance was evaluated using regression metrics, demonstrating the effectiveness of PyTorch and TabNet for tabular regression tasks.

