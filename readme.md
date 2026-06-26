# Forest Fire Weather Index (FWI) Prediction

A Machine Learning web application built using **Flask** that predicts the **Fire Weather Index (FWI)** based on meteorological parameters. The application is deployed on **AWS Elastic Beanstalk** using **AWS CodePipeline** for Continuous Deployment.

---

## 🚀 Live Demo

**Application URL:**

http://testml-env.eba-uamyuyja.eu-north-1.elasticbeanstalk.com/predictdata

---

## 📌 Project Overview

The Fire Weather Index (FWI) is used to estimate the potential risk of forest fires based on weather conditions.

This application accepts the following input parameters:

* Temperature
* Relative Humidity (RH)
* Wind Speed (Ws)
* Rain
* Fine Fuel Moisture Code (FFMC)
* Duff Moisture Code (DMC)
* Initial Spread Index (ISI)
* Classes
* Region

The inputs are standardized using a saved `StandardScaler` and then passed to a trained **Ridge Regression** model to predict the Fire Weather Index.

---

## 🛠️ Tech Stack

* Python
* Flask
* Scikit-Learn
* NumPy
* Pandas
* HTML
* AWS Elastic Beanstalk
* AWS CodePipeline
* GitHub

---

## 📂 Project Structure

```
.
├── application.py
├── requirements.txt
├── Procfile
├── README.md
│
├── models
│   ├── ridge.pkl
│   └── scaler.pkl
│
├── notebooks
│   ├── Algerian_forest_fires_dataset.csv
│   └── *.ipynb
│
├── templates
│   ├── index.html
│   └── home.html
│
└── .ebextensions
    └── python.config
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone <your-repository-url>
```

Move into the project directory

```bash
cd <repository-name>
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
python application.py
```

Open your browser and navigate to

```
http://127.0.0.1:5000/predictdata
```

---

## 📈 Machine Learning Pipeline

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Training
6. Standardization using StandardScaler
7. Ridge Regression Model
8. Model Serialization using Pickle
9. Flask Web Application
10. AWS Deployment

---

## 📦 Dependencies

```
Flask
numpy
pandas
scikit-learn
```

---

## ☁️ Deployment

The application is deployed using:

* AWS Elastic Beanstalk
* AWS CodePipeline
* GitHub Webhooks

Every push to the configured GitHub branch automatically triggers a deployment through CodePipeline.

---

## 📷 Application Preview

The application provides a simple interface where users enter weather-related parameters and receive the predicted Fire Weather Index.

---

## 👨‍💻 Author

**Guddu Shakar Paul**

GitHub: https://github.com/Raiden126

LinkedIn: https://linkedin.com/in/guddu-shakar-paul

---

## ⭐ Acknowledgements

This project was developed as part of an end-to-end Machine Learning deployment workflow using Flask and AWS, demonstrating model development, serialization, web application integration, and cloud deployment.