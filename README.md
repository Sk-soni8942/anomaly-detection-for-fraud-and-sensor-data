# Anomaly Detection for Fraud and Sensor Data

## Project Overview

This project focuses on detecting anomalous and fraudulent transactions using statistical methods and machine learning-based anomaly detection algorithms. The objective is to identify unusual transaction patterns that may indicate fraud by analyzing features such as transaction amount, transaction time, transaction frequency, and distance from home.

The project demonstrates the complete workflow of anomaly detection, including synthetic data generation, exploratory data analysis, statistical outlier detection, machine learning-based anomaly detection, and model evaluation.

---

## Features

* Synthetic fraud transaction dataset generation
* Exploratory Data Analysis (EDA)
* Z-Score based anomaly detection
* Interquartile Range (IQR) based outlier detection
* Feature scaling using StandardScaler
* Isolation Forest implementation
* Local Outlier Factor (LOF) implementation
* Fraud detection model evaluation
* Precision, Recall, F1-Score, and Accuracy analysis

---

## Dataset Description

The synthetic dataset contains 1,000 transaction records with the following features:

| Feature               | Description                                      |
| --------------------- | ------------------------------------------------ |
| amount                | Transaction amount                               |
| hour_of_day           | Hour when the transaction occurred               |
| transactions_last_24h | Number of transactions made in the last 24 hours |
| distance_from_home_km | Distance of transaction from user's home         |
| is_fraud              | Fraud label (0 = Normal, 1 = Fraud)              |

Dataset Composition:

* Normal Transactions: 950
* Fraudulent Transactions: 50
* Total Transactions: 1000

---

## Technologies Used

* Python
* NumPy
* Pandas
* SciPy
* Scikit-learn
* Jupyter Notebook

---

## Anomaly Detection Techniques

### 1. Z-Score Analysis

Detects anomalies based on the number of standard deviations a data point lies away from the mean.

### 2. Interquartile Range (IQR)

Identifies outliers using quartile-based statistical boundaries.

### 3. Isolation Forest

An unsupervised machine learning algorithm that isolates anomalies through random partitioning.

### 4. Local Outlier Factor (LOF)

A density-based anomaly detection algorithm that identifies observations with significantly lower density than their neighbors.

---

## Workflow

1. Import required libraries.
2. Generate synthetic transaction data.
3. Perform exploratory data analysis.
4. Apply Z-Score anomaly detection.
5. Apply IQR-based outlier detection.
6. Scale features using StandardScaler.
7. Train Isolation Forest model.
8. Evaluate Isolation Forest performance.
9. Train Local Outlier Factor (LOF) model.
10. Evaluate LOF performance.
11. Compare anomaly detection approaches.

---

## Results

The project successfully identified suspicious transactions using both statistical and machine learning-based techniques.

Key observations:

* Fraudulent transactions generally had higher transaction amounts.
* Fraudulent transactions occurred farther from home.
* Isolation Forest effectively detected multidimensional anomalies.
* LOF successfully identified density-based local anomalies.
* Machine learning methods provided more comprehensive anomaly detection compared to statistical approaches.

---

## Repository Structure

```text
anomaly-detection-for-fraud-and-sensor-data/
│
├── 12-Anomaly_Detection_Fraud_Sensor_Data_Summer_2026.ipynb
├── README.md
└── requirements.txt
```

## Future Improvements

* Use real-world credit card fraud datasets.
* Implement Autoencoders for anomaly detection.
* Develop real-time fraud monitoring systems.
* Explore deep learning-based anomaly detection methods.
* Create interactive dashboards for fraud analytics.

---

## Author

**Shyam Kumar Soni**

B.Tech, Electrical Engineering

Indian Institute of Engineering Science and Technology (IIEST), Shibpur

GitHub: https://github.com/Sk-soni8942

---

## License

This project is intended for educational and learning purposes.
